# 并发编程

> Go语言的并发模型：Goroutine、Channel和同步原语
>
> **什么是并发？** 并发是指多个任务在同一时间段内交替执行，看起来像是同时进行的。想象你在做饭：你在炖汤的同时切菜，不时还要看看汤有没有溢出来——这就是并发。Go 语言天生支持并发，通过 **Goroutine**（轻量级线程）和 **Channel**（通信管道）让并发编程变得简单。
>
> **并发 vs 并行：** 并发是"同时处理多件事"（一个CPU核心快速切换），并行是"同时做多件事"（多个CPU核心同时执行）。Go 的并发模型让你不必关心底层是并发还是并行——调度器会自动处理。
>
> **Go 并发哲学："通过通信来共享内存"** 这是 Go 语言创始人 Rob Pike 的名言。传统语言通过锁来保护共享内存，容易出错（死锁、竞态条件）。Go 提倡用 Channel 在 Goroutine 之间传递数据，就像人们通过电话沟通而不是在一个白板上写字。这种方式更安全，代码更容易理解。
>
> **为什么并发很重要？** 现代 CPU 都是多核的，单线程程序无法充分利用硬件性能。掌握并发编程，才能写出高性能的服务器程序、处理大量用户请求。

---

## 目录

- [9.1 Goroutines和Channels](./Goroutines和Channels/index.md)
- [9.2 基于共享变量的并发](./基于共享变量的并发/index.md)
- [9.3 Context](./Context/index.md)
- [9.4 并发安全](./并发安全/index.md)
- [9.5 并发模式](./并发模式/index.md)

---

## 模块概览

Go语言的核心特性之一是**原生支持并发**，通过 Goroutine 和 Channel 实现 CSP（通信顺序进程）模型。Go的并发模型强调"**通过通信来共享内存，而不是通过共享内存来通信**"。

**初学者提示：** 学习并发编程时，请按顺序学习：先理解 Goroutine（如何启动并发任务），再学 Channel（如何让任务之间通信），然后学习同步原语（如何在必要时使用锁），最后学习 Context（如何控制任务的生命周期）。不要急于学习高级模式，基础打牢最重要。

### 核心概念图解

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Go 并发编程核心概念                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐  │
│   │   Goroutine     │     │    Channel      │     │   同步原语       │  │
│   │   (执行单元)    │     │   (通信管道)    │     │   (锁与等待)    │  │
│   │                 │     │                 │     │                 │  │
│   │  go func() {}() │     │  ch := make()   │     │  sync.Mutex     │  │
│   │                 │     │  ch <- data     │     │  sync.WaitGroup │  │
│   │  轻量级线程     │     │  data := <-ch   │     │  sync.Once      │  │
│   └────────┬────────┘     └────────┬────────┘     └────────┬────────┘  │
│            │                       │                       │            │
│            └───────────────────────┼───────────────────────┘            │
│                                    │                                    │
│                                    ▼                                    │
│                        ┌─────────────────┐                              │
│                        │    Context      │                              │
│                        │   (生命周期控制) │                              │
│                        │                 │                              │
│                        │  context.With   │                              │
│                        │  Timeout/Cancel │                              │
│                        └─────────────────┘                              │
│                                                                         │
│   学习顺序：Goroutine → Channel → 同步原语 → Context → 并发模式        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 核心概念

```
并发编程
├── Goroutine
│   ├── 创建与调度
│   ├── 生命周期
│   ├── 与线程的区别
│   └── Goroutine泄漏
├── Channel
│   ├── 创建与使用
│   ├── 缓冲与无缓冲
│   ├── 单向通道
│   ├── select 多路复用
│   └── Channel原理
├── 同步原语
│   ├── sync.Mutex (互斥锁)
│   ├── sync.RWMutex (读写锁)
│   ├── sync.WaitGroup (等待组)
│   ├── sync.Once (单次执行)
│   ├── sync.Cond (条件变量)
│   ├── sync.Pool (对象池)
│   └── sync.Map (并发Map)
├── Context
│   ├── 取消信号
│   ├── 超时控制
│   ├── 截止时间
│   └── 值传递
├── 原子操作
│   ├── atomic包
│   └── Compare-And-Swap
└── 并发模式
    ├── Worker Pool
    ├── Pipeline
    ├── Fan-out/Fan-in
    ├── Timeout
    ├── Cancellation
    └── ErrGroup
```

### 学习目标

- 深入理解 Goroutine 的原理和使用
- 掌握 Channel 的各种用法和原理
- 掌握同步原语的使用场景
- 熟练使用 Context 进行并发控制
- 能够设计安全高效的并发程序

---

## 快速参考

### Goroutine

```go
// 启动 goroutine
go func() {
    fmt.Println("Hello from goroutine")
}()

// 带参数
go func(msg string) {
    fmt.Println(msg)
}("hello")

// 等待goroutine完成
var wg sync.WaitGroup
wg.Add(1)
go func() {
    defer wg.Done()
    // 工作
}()
wg.Wait()
```

### Channel

```go
// 无缓冲
ch := make(chan int)

// 有缓冲
ch := make(chan int, 10)

// 发送
ch <- 42

// 接收
v := <-ch
v, ok := <-ch  // ok=false表示channel已关闭

// 关闭
close(ch)

// 遍历
for v := range ch {
    fmt.Println(v)
}
```

### select

```go
select {
case v := <-ch1:
    fmt.Println(v)
case ch2 <- 42:
    fmt.Println("sent")
case <-time.After(time.Second):
    fmt.Println("timeout")
default:
    fmt.Println("non-blocking")
}
```

### Context

```go
// 创建Context
ctx := context.Background()
ctx := context.TODO()

// 取消
ctx, cancel := context.WithCancel(ctx)
cancel()  // 取消

// 超时
ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
defer cancel()

// 截止时间
ctx, cancel := context.WithDeadline(ctx, time.Now().Add(time.Hour))

// 值传递
ctx := context.WithValue(ctx, "key", "value")
value := ctx.Value("key")
```

### 同步原语

```go
// Mutex
var mu sync.Mutex
mu.Lock()
defer mu.Unlock()

// RWMutex
var rwmu sync.RWMutex
rwmu.RLock()   // 读锁
rwmu.RUnlock()
rwmu.Lock()    // 写锁
rwmu.Unlock()

// WaitGroup
var wg sync.WaitGroup
wg.Add(1)
go func() {
    defer wg.Done()
}()
wg.Wait()

// Once
var once sync.Once
once.Do(func() {
    // 只执行一次
})

// Pool
var pool = sync.Pool{
    New: func() interface{} {
        return &Object{}
    },
}
obj := pool.Get().(*Object)
pool.Put(obj)
```

### 原子操作

```go
import "sync/atomic"

// 加载
v := atomic.LoadInt64(&x)

// 存储
atomic.StoreInt64(&x, 42)

// 增加
atomic.AddInt64(&x, 1)

// 比较并交换
swapped := atomic.CompareAndSwapInt64(&x, old, new)

// 自定义类型
var value atomic.Value
value.Store("hello")
v := value.Load().(string)
```

---

## 并发安全原则

### 不要通过共享内存来通信

```go
// ❌ 不推荐：共享变量
var counter int
var mu sync.Mutex

func increment() {
    mu.Lock()
    counter++
    mu.Unlock()
}

// ✅ 推荐：通过通信
func counterService(increment <-chan struct{}, result chan<- int) {
    counter := 0
    for range increment {
        counter++
    }
    result <- counter
}
```

### 避免Goroutine泄漏

```go
// ❌ 可能泄漏
func process(ch chan int) {
    go func() {
        for v := range ch {
            // 如果ch永不关闭，goroutine泄漏
            fmt.Println(v)
        }
    }()
}

// ✅ 使用Context控制
func process(ctx context.Context, ch chan int) {
    go func() {
        for {
            select {
            case v, ok := <-ch:
                if !ok {
                    return
                }
                fmt.Println(v)
            case <-ctx.Done():
                return
            }
        }
    }()
}
```

### 正确使用WaitGroup

```go
// ❌ 错误用法
for _, task := range tasks {
    wg.Add(1)
    go func() {
        defer wg.Done()
        process(task)  // task变量被所有goroutine共享
    }()
}

// ✅ 正确用法
for _, task := range tasks {
    task := task  // 捕获变量
    wg.Add(1)
    go func() {
        defer wg.Done()
        process(task)
    }()
}
```

---

## 常见并发模式

### Worker Pool

```go
func worker(id int, jobs <-chan Job, results chan<- Result) {
    for job := range jobs {
        results <- process(job)
    }
}

// 启动固定数量的worker
for w := 1; w <= numWorkers; w++ {
    go worker(w, jobs, results)
}
```

### Pipeline

```go
// Stage 1: 生成
func generate(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        for _, n := range nums {
            out <- n
        }
        close(out)
    }()
    return out
}

// Stage 2: 处理
func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            out <- n * n
        }
        close(out)
    }()
    return out
}

// 使用
nums := generate(1, 2, 3)
squares := square(nums)
for n := range squares {
    fmt.Println(n)
}
```

### Fan-out/Fan-in

```go
// Fan-out: 多个goroutine读取同一channel
func fanOut(in <-chan int, n int) []<-chan int {
    channels := make([]<-chan int, n)
    for i := 0; i < n; i++ {
        channels[i] = process(in)
    }
    return channels
}

// Fan-in: 合并多个channel
func fanIn(channels ...<-chan int) <-chan int {
    out := make(chan int)
    var wg sync.WaitGroup
    
    for _, ch := range channels {
        wg.Add(1)
        go func(c <-chan int) {
            defer wg.Done()
            for v := range c {
                out <- v
            }
        }(ch)
    }
    
    go func() {
        wg.Wait()
        close(out)
    }()
    
    return out
}
```

### ErrGroup

```go
import "golang.org/x/sync/errgroup"

func processAll(urls []string) error {
    g, ctx := errgroup.WithContext(context.Background())
    
    for _, url := range urls {
        url := url
        g.Go(func() error {
            return processURL(ctx, url)
        })
    }
    
    return g.Wait()  // 返回第一个错误
}
```

---

## 调试与排查

### 查看Goroutine状态

```go
// 获取goroutine数量
n := runtime.NumGoroutine()

// 打印所有goroutine堆栈
buf := make([]byte, 1<<16)
n := runtime.Stack(buf, true)
fmt.Printf("%s\n", buf[:n])

// 通过pprof分析
// http://localhost:6060/debug/pprof/goroutine
```

### 竞态检测

```bash
# 运行时检测竞态条件
go run -race main.go
go test -race ./...
```

### 死锁排查

```go
import "runtime"

// 检测死锁
func init() {
    go func() {
        for {
            time.Sleep(time.Second)
            n := runtime.NumGoroutine()
            if n > 100 {
                buf := make([]byte, 1<<16)
                runtime.Stack(buf, true)
                log.Printf("Too many goroutines: %d\n%s", n, buf)
            }
        }
    }()
}
```

---

## 学习清单

- [ ] 理解Goroutine和线程的区别
- [ ] 掌握Channel的使用和原理
- [ ] 掌握sync包的使用
- [ ] 掌握Context的使用场景
- [ ] 理解竞态条件和数据竞争
- [ ] 掌握常见并发模式
- [ ] 能够排查并发问题

---

## 参考资料

- 《Go语言圣经》第八章、第九章
- 《Go语言并发编程实战》
- [Go Blog - Share Memory By Communicating](https://go.dev/blog/share-memory-by-communicating)
- [Go Blog - Go Concurrency Patterns](https://go.dev/blog/pipelines)
- [Go Concurrency Patterns - Context](https://go.dev/blog/context)
