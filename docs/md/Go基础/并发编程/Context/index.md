# Context

> Go语言Context上下文管理
>
> **什么是 Context？** Context 是 Go 语言中用于在 Goroutine 之间传递请求范围数据、取消信号和超时控制的机制。想象你在餐厅点餐——你的订单号就是 Context，它贯穿整个服务流程：点餐、备菜、上菜、结账。如果取消订单，所有环节都要停止。
>
> **Context 解决什么问题？** 在并发程序中，一个请求可能启动多个 Goroutine：主 Goroutine 接收请求，子 Goroutine 查数据库，孙 Goroutine 调用外部 API。如果用户取消请求或超时，如何通知所有相关 Goroutine 停止工作？Context 就是答案——它像一根绳子，把所有 Goroutine 串起来，一端拉一下，整条绳子的 Goroutine 都收到信号。
>
> **初学者提示：** Context 是 Go 并发编程的"控制中心"。学习时重点掌握三种用法：1) 创建超时控制（WithTimeout）；2) 手动取消（WithCancel）；3) 在函数间传递（作为第一个参数）。记住一个重要规则：永远不要把 Context 存储在结构体中，应该作为参数传递。

---

## 目录

- [Context概念](#context概念)
- [创建Context](#创建context)
- [Context传播](#context传播)
- [Context内部原理](#context内部原理)
- [最佳实践](#最佳实践)

---

## Context概念

> **本节要点：** 理解 Context 的核心作用——在 Goroutine 树中传递取消信号、超时和请求范围数据。

### 什么是Context

Context是Go语言中用于**传递请求范围数据、取消信号、截止时间**的机制。

**形象比喻：** Context 就像一根"绳子"，把处理同一个请求的所有 Goroutine 串在一起。当用户取消请求或请求超时时，这根绳子一拉，所有相关的 Goroutine 都能收到信号并停止工作。

**Context 解决的问题：**

```
┌─────────────────────────────────────────────────────────────┐
│                  为什么需要 Context？                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   没有 Context 时的问题:                                    │
│                                                             │
│   HTTP请求 → Goroutine A → Goroutine B → Goroutine C       │
│       │                                                       │
│       └── 用户取消请求，但 B 和 C 不知道，继续工作...        │
│           浪费资源，可能导致数据不一致                       │
│                                                             │
│   有 Context 后:                                            │
│                                                             │
│   HTTP请求 → Goroutine A → Goroutine B → Goroutine C       │
│       │           │             │             │             │
│       └───────────┴─────────────┴─────────────┘             │
│                    同一个 Context                           │
│                                                             │
│       用户取消请求 → Context.Done() 关闭                    │
│                    ↓                                        │
│       A、B、C 同时收到取消信号，优雅退出                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```
Context用途：
├── 取消信号传递  ← 最核心的功能
├── 超时控制      ← 自动取消超时请求
├── 截止时间      ← 设置绝对时间点
├── 请求范围数据  ← 传递 traceID、userID 等
└── 跨API边界传递 ← 在函数调用链中传递
```

### Context接口

> **四个核心方法：** 理解每个方法的作用

```go
type Context interface {
    // Deadline: 返回截止时间
    // ok=false 表示没有设置截止时间
    Deadline() (deadline time.Time, ok bool)
    
    // Done: 返回一个只读通道
    // 当 Context 被取消或超时时，这个通道会被关闭
    Done() <-chan struct{}
    
    // Err: 返回取消原因
    // context.Canceled: 被手动取消
    // context.DeadlineExceeded: 超时
    Err() error
    
    // Value: 获取请求范围数据
    // key 通常是自定义类型，避免冲突
    Value(key any) any
}
```

**Done() 通道的用法：**

```
┌─────────────────────────────────────────────────────────────┐
│                    Done() 通道工作原理                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   正常情况:                                                 │
│   ctx.Done() → 返回一个 channel                            │
│   这个 channel 还没关闭，读取会阻塞                         │
│                                                             │
│   取消时:                                                   │
│   cancel() 被调用                                           │
│       ↓                                                     │
│   ctx.Done() 返回的 channel 被关闭                          │
│       ↓                                                     │
│   所有等待 <-ctx.Done() 的 goroutine 收到信号              │
│                                                             │
│   使用示例:                                                 │
│   select {                                                  │
│   case <-ctx.Done():      // Context 被取消                │
│       return ctx.Err()                                     │
│   case result := <-ch:    // 正常完成                      │
│       return result                                        │
│   }                                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Context传播链

```
┌─────────────────────────────────────────────────────────────┐
│                    Context传播链                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   HTTP请求                                                  │
│       │                                                     │
│       ▼                                                     │
│   ┌─────────────┐                                          │
│   │ Background  │  根Context                               │
│   │  (永不取消) │                                          │
│   └─────────────┘                                          │
│         │                                                   │
│         ▼                                                   │
│   ┌─────────────┐                                          │
│   │WithTimeout  │  5秒超时                                  │
│   │  (5s)       │                                          │
│   └─────────────┘                                          │
│         │                                                   │
│    ┌────┴────┐                                             │
│    ▼         ▼                                             │
│ ┌───────┐ ┌───────┐                                        │
│ │ DB查询│ │ API调用│                                       │
│ └───────┘ └───────┘                                        │
│    │         │                                             │
│    ▼         ▼                                             │
│ ┌───────┐ ┌───────┐                                        │
│ │ 子任务│ │ 子任务│                                        │
│ └───────┘ └───────┘                                        │
│                                                             │
│   取消信号自上而下传播:                                      │
│   父Context取消 → 所有子Context都会收到取消信号              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 创建Context

> **本节要点：** 掌握 Context 的创建方式，理解 Background、WithCancel、WithTimeout 等函数的区别。

### Background和TODO

> **根 Context：** 所有 Context 树的起点

```go
// Background: 根Context，永远不会取消
// 通常在 main 函数、测试用例、初始化函数中使用
ctx := context.Background()

// TODO: 占位Context，表示"还不知道用什么Context"
// 当你不确定应该传递哪个 Context 时使用
// 静态分析工具会发现 TODO 并提醒你
ctx := context.TODO()

// 使用场景
func main() {
    ctx := context.Background()  // 程序入口
    process(ctx)
}

func TestSomething(t *testing.T) {
    ctx := context.Background()  // 测试入口
    process(ctx)
}

func legacyFunction() {
    // 旧代码改造，还没确定 Context 来源
    process(context.TODO())
}
```

### WithCancel

> **手动取消：** 最灵活的取消方式

```go
// 创建可取消的Context
ctx, cancel := context.WithCancel(context.Background())
defer cancel()  // 重要：确保资源释放

// 启动一个 goroutine 监听取消信号
go func() {
    select {
    case <-ctx.Done():
        fmt.Println("收到取消信号:", ctx.Err())
    }
}()

// 在需要时取消
time.Sleep(time.Second)
cancel()  // 调用取消，所有使用 ctx 的 goroutine 都会收到信号
```

**WithCancel 的典型应用：**

```
┌─────────────────────────────────────────────────────────────┐
│                   WithCancel 应用场景                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1. 用户取消请求                                           │
│      ctx, cancel := context.WithCancel(parentCtx)          │
│      defer cancel()  // 请求结束时取消                      │
│                                                             │
│   2. 优雅关闭服务                                           │
│      ctx, cancel := context.WithCancel(context.Background())│
│      go handleSignals(cancel)  // 收到信号时调用 cancel    │
│      <-ctx.Done()  // 等待取消                             │
│                                                             │
│   3. 控制子任务生命周期                                     │
│      ctx, cancel := context.WithCancel(parentCtx)          │
│      defer cancel()  // 函数返回时取消所有子任务            │
│      go task1(ctx)                                         │
│      go task2(ctx)                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### WithTimeout

> **自动超时：** 设置时间限制，时间到自动取消

```go
// 创建带超时的Context
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()  // 重要：即使操作成功也要调用，释放资源

// 使用
select {
case <-ctx.Done():
    fmt.Println("超时:", ctx.Err())  // context.DeadlineExceeded
case result := <-ch:
    fmt.Println("结果:", result)
}
```

**WithTimeout 内部原理：**

```
┌─────────────────────────────────────────────────────────────┐
│                  WithTimeout 工作原理                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ctx, cancel := context.WithTimeout(parent, 5*time.Second)│
│                                                             │
│   内部创建:                                                 │
│   ┌─────────────────────────────────────┐                  │
│   │ timerCtx {                          │                  │
│   │     cancelCtx                       │                  │
│   │     timer: time.AfterFunc(5s, cancel)│ ← 定时器自动调用 │
│   │     deadline: now + 5s              │                  │
│   │ }                                   │                  │
│   └─────────────────────────────────────┘                  │
│                                                             │
│   时间线:                                                   │
│   0s    ────────────────────────▶ 5s                      │
│   │    正常执行           │        │                       │
│   │                       │        timer 触发              │
│   │                       │        cancel() 被调用         │
│   │                       │        ctx.Done() 关闭        │
│   │                       │        ctx.Err() = DeadlineExceeded│
│                                                             │
│   手动调用 cancel() 会取消定时器，提前结束                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### WithDeadline

```go
// 创建带截止时间的Context
deadline := time.Now().Add(30 * time.Second)
ctx, cancel := context.WithDeadline(context.Background(), deadline)
defer cancel()
```

### WithValue

```go
// 创建带值的Context
type key string

const userIDKey key = "userID"

ctx := context.WithValue(context.Background(), userIDKey, "12345")

// 获取值
if v := ctx.Value(userIDKey); v != nil {
    userID := v.(string)
    fmt.Println(userID)
}
```

### Context类型对比

```
┌─────────────────────────────────────────────────────────────┐
│                    Context类型对比                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌───────────────┬───────────────────────────────────┐    │
│   │  函数         │  用途                              │    │
│   ├───────────────┼───────────────────────────────────┤    │
│   │ Background    │  根Context，永不取消               │    │
│   │ TODO          │  占位Context，表示待确定           │    │
│   │ WithCancel    │  创建可手动取消的Context           │    │
│   │ WithTimeout   │  创建带超时的Context               │    │
│   │ WithDeadline  │  创建带截止时间的Context           │    │
│   │ WithValue     │  创建带值的Context                │    │
│   └───────────────┴───────────────────────────────────┘    │
│                                                             │
│   Context链:                                                │
│                                                             │
│   Background → WithTimeout → WithValue → 派生Context       │
│       │            │            │                           │
│       │            │            └── 携带请求范围数据        │
│       │            └── 5秒后自动取消                       │
│       └── 根Context                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Context传播

### HTTP请求

```go
func handler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    
    // 添加超时
    ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()
    
    // 传递给下游
    result, err := processRequest(ctx)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    json.NewEncoder(w).Encode(result)
}

func processRequest(ctx context.Context) (*Result, error) {
    // 检查是否已取消
    select {
    case <-ctx.Done():
        return nil, ctx.Err()
    default:
    }
    
    // 数据库查询
    return db.QueryContext(ctx, "SELECT ...")
}
```

### 数据库操作

```go
func GetUser(ctx context.Context, id int) (*User, error) {
    db, _ := sql.Open("mysql", dsn)
    
    var user User
    err := db.QueryRowContext(ctx, 
        "SELECT id, name FROM users WHERE id = ?", id).
        Scan(&user.ID, &user.Name)
    
    if err != nil {
        return nil, err
    }
    
    return &user, nil
}
```

### gRPC调用

```go
// 客户端
ctx, cancel := context.WithTimeout(context.Background(), time.Second)
defer cancel()

response, err := client.GetUser(ctx, &pb.GetUserRequest{Id: 1})

// 服务端
func (s *server) GetUser(ctx context.Context, req *pb.GetUserRequest) (*pb.User, error) {
    // 检查Context
    if ctx.Err() == context.Canceled {
        return nil, status.Error(codes.Canceled, "request canceled")
    }
    
    // 处理请求
    return &pb.User{Id: req.Id, Name: "Alice"}, nil
}
```

---

## Context内部原理

### Context结构体

```
┌─────────────────────────────────────────────────────────────┐
│                    Context内部结构                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   emptyCtx (Background/TODO):                               │
│   ┌──────────────────────────────────────┐                  │
│   │          type emptyCtx int           │                  │
│   │                                      │                  │
│   │  Deadline() → (time.Time, false)    │                  │
│   │  Done() → nil                       │                  │
│   │  Err() → nil                        │                  │
│   │  Value() → nil                      │                  │
│   └──────────────────────────────────────┘                  │
│                                                             │
│   cancelCtx (WithCancel):                                   │
│   ┌──────────────────────────────────────┐                  │
│   │  mu       sync.Mutex                 │                  │
│   │  done     chan struct{}              │  ← 取消信号通道  │
│   │  children map[canceler]struct{}      │  ← 子Context    │
│   │  err      error                      │  ← 取消原因     │
│   └──────────────────────────────────────┘                  │
│                                                             │
│   timerCtx (WithTimeout/WithDeadline):                      │
│   ┌──────────────────────────────────────┐                  │
│   │  cancelCtx                           │  ← 嵌入cancelCtx │
│   │  timer    *time.Timer                │  ← 定时器       │
│   │  deadline time.Time                  │  ← 截止时间     │
│   └──────────────────────────────────────┘                  │
│                                                             │
│   valueCtx (WithValue):                                     │
│   ┌──────────────────────────────────────┐                  │
│   │  Context                             │  ← 父Context    │
│   │  key      interface{}                │                  │
│   │  val      interface{}                │                  │
│   └──────────────────────────────────────┘                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 取消传播机制

```
┌─────────────────────────────────────────────────────────────┐
│                    取消传播机制                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   父Context取消时:                                          │
│                                                             │
│   ┌─────────────┐                                          │
│   │ parentCtx   │                                          │
│   │ cancel()    │──────────────┐                           │
│   └─────────────┘              │                           │
│         │                      │                           │
│         │ 关闭done channel     │                           │
│         ▼                      ▼                           │
│   ┌─────────────┐      ┌─────────────┐                    │
│   │ child1      │      │ child2      │                    │
│   │ <-done      │      │ <-done      │                    │
│   │ 被取消      │      │ 被取消      │                    │
│   └─────────────┘      └─────────────┘                    │
│         │                      │                           │
│         ▼                      ▼                           │
│   ┌─────────────┐      ┌─────────────┐                    │
│   │ grandchild1 │      │ grandchild2 │                    │
│   │ 被取消      │      │ 被取消      │                    │
│   └─────────────┘      └─────────────┘                    │
│                                                             │
│   取消信号递归传播到所有子孙Context                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 最佳实践

> **本节要点：** 掌握 Context 的使用规则，避免常见陷阱。

### 规则1：不存储Context

```go
// 错误：存储Context
type Service struct {
    ctx context.Context  // 不要这样做
}

// 正确：作为参数传递
func (s *Service) Process(ctx context.Context) error {
    // ...
}
```

### 规则2：Context作为第一个参数

```go
// 正确
func Process(ctx context.Context, data string) error

// 错误
func Process(data string, ctx context.Context) error
```

### 规则3：不要传递nil

```go
// 错误
Process(nil, data)

// 正确
Process(context.Background(), data)

// 或使用TODO
Process(context.TODO(), data)
```

### 规则4：Value只用于请求范围数据

```go
// 正确：请求范围数据
ctx = context.WithValue(ctx, traceIDKey, traceID)
ctx = context.WithValue(ctx, userIDKey, userID)

// 错误：非请求范围数据
ctx = context.WithValue(ctx, configKey, config)  // 应该作为参数
ctx = context.WithValue(ctx, dbKey, db)          // 应该作为依赖
```

### 规则5：及时调用cancel

```go
// 正确：使用defer
ctx, cancel := context.WithTimeout(parent, time.Second)
defer cancel()  // 确保资源释放

// 即使操作成功也要调用
result, err := doSomething(ctx)
```

### Context使用模式

```
┌─────────────────────────────────────────────────────────────┐
│                    Context使用模式                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   模式1: 超时控制                                           │
│   ┌──────────────────────────────────────────┐             │
│   │ func QueryWithTimeout(ctx context.Context) {           │
│   │     ctx, cancel := context.WithTimeout(ctx, 5*time.Second)│
│   │     defer cancel()                                     │
│   │     // 使用ctx进行查询                                 │
│   │ }                                                      │
│   └──────────────────────────────────────────┘             │
│                                                             │
│   模式2: 手动取消                                           │
│   ┌──────────────────────────────────────────┐             │
│   │ func ProcessWithCancel() {                             │
│   │     ctx, cancel := context.WithCancel(context.Background())│
│   │     defer cancel()                                     │
│   │                                                        │
│   │     go func() {                                        │
│   │         // 监听取消信号                                │
│   │         <-ctx.Done()                                   │
│   │         // 清理资源                                    │
│   │     }()                                                │
│   │ }                                                      │
│   └──────────────────────────────────────────┘             │
│                                                             │
│   模式3: 请求追踪                                           │
│   ┌──────────────────────────────────────────┐             │
│   │ func HandleRequest(r *http.Request) {                  │
│   │     ctx := r.Context()                                 │
│   │     traceID := generateTraceID()                       │
│   │     ctx = context.WithValue(ctx, traceIDKey, traceID) │
│   │     // 传递给下游服务                                  │
│   │ }                                                      │
│   └──────────────────────────────────────────┘             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 学习清单

- [ ] 理解Context的作用和用途
- [ ] 掌握Context的创建方式
- [ ] 理解Context传播链机制
- [ ] 理解Context内部结构
- [ ] 掌握Context最佳实践
- [ ] 能够正确处理Context取消信号

---

## 参考资料

- [context包文档](https://pkg.go.dev/context)
- [Go并发模式：Context](https://go.dev/blog/context)
- [Go Context实现原理](https://go.dev/src/context/context.go)
