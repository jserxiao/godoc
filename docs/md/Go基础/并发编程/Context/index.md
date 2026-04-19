# Context

> Go语言Context上下文管理

---

## 目录

- [Context概念](#context概念)
- [创建Context](#创建context)
- [Context传播](#context传播)
- [最佳实践](#最佳实践)

---

## Context概念

### 什么是Context

Context是Go语言中用于**传递请求范围数据、取消信号、截止时间**的机制。

```
Context用途：
├── 取消信号传递
├── 超时控制
├── 截止时间
├── 请求范围数据
└── 跨API边界传递
```

### Context接口

```go
type Context interface {
    // 返回截止时间
    Deadline() (deadline time.Time, ok bool)
    
    // 返回关闭通道
    Done() <-chan struct{}
    
    // 返回错误原因
    Err() error
    
    // 返回关联值
    Value(key any) any
}
```

---

## 创建Context

### Background和TODO

```go
// Background: 根Context，永远不会取消
ctx := context.Background()

// TODO: 表示不确定使用哪个Context
ctx := context.TODO()

// 通常在main函数或测试中使用Background
// 在不确定时使用TODO
```

### WithCancel

```go
// 创建可取消的Context
ctx, cancel := context.WithCancel(context.Background())
defer cancel()  // 确保资源释放

// 使用
go func() {
    select {
    case <-ctx.Done():
        fmt.Println("canceled:", ctx.Err())
    }
}()

// 取消
cancel()
```

### WithTimeout

```go
// 创建带超时的Context
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

// 使用
select {
case <-ctx.Done():
    fmt.Println("timeout:", ctx.Err())
case result := <-ch:
    fmt.Println("result:", result)
}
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

## 最佳实践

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

---

## 学习清单

- [ ] 理解Context的作用
- [ ] 掌握Context的创建方式
- [ ] 掌握Context的传播机制
- [ ] 掌握Context最佳实践

---

## 参考资料

- [context包文档](https://pkg.go.dev/context)
- [Go并发模式：Context](https://go.dev/blog/context)
