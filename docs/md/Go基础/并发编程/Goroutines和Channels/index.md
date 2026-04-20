# Goroutines和Channels

> Go语言的并发基础：Goroutine轻量级协程和Channel通信机制
>
> **Goroutine 是什么？** Goroutine 是 Go 语言特有的轻量级线程。与操作系统线程不同，Goroutine 由 Go 运行时管理，初始栈只有 2KB，创建成本极低。你可以在一个程序中启动成千上万个 Goroutine，就像打开成千上万个浏览器标签页一样轻松。
>
> **Channel 是什么？** Channel 是 Goroutine 之间的通信管道。你可以把它想象成一根水管——一端放水（发送数据），另一端接水（接收数据）。Channel 是线程安全的，多个 Goroutine 可以同时读写而不会冲突。Go 的并发哲学是"通过通信来共享内存"，Channel 就是这个哲学的核心实现。
>
> **初学者提示：** 这是 Go 并发编程最核心的两个概念。请务必先掌握 Goroutine 的基本用法（如何启动、如何等待），再学习 Channel 的三种操作（发送、接收、关闭）。理解"阻塞"的概念很重要——发送和接收都可能导致 Goroutine 暂停等待，直到对方准备好。

---

## 目录

- [Goroutine基础](#goroutine基础)
- [Channel基础](#channel基础)
- [无缓冲Channel](#无缓冲channel)
- [缓冲Channel](#缓冲channel)
- [单向Channel](#单向channel)
- [select多路复用](#select多路复用)
- [并发模式](#并发模式)

---

## Goroutine基础

> **本节要点：** 理解 Goroutine 与操作系统线程的区别，掌握 Goroutine 的启动和生命周期管理。

### 什么是Goroutine

Goroutine是Go语言的**轻量级线程**，由Go运行时管理。

**为什么 Goroutine 这么轻？**

```
┌─────────────────────────────────────────────────────────────┐
│               Goroutine vs 操作系统线程                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   操作系统线程:                                              │
│   ┌───────────────────────────────────────────────────┐     │
│   │ 固定栈: 1-8MB                                      │     │
│   │ 创建: 需要系统调用，毫秒级                          │     │
│   │ 切换: 需要进入内核，微秒级                          │     │
│   │ 数量: 几千个就可能导致系统资源耗尽                  │     │
│   └───────────────────────────────────────────────────┘     │
│                                                             │
│   Goroutine:                                                │
│   ┌───────────────────────────────────────────────────┐     │
│   │ 动态栈: 初始2KB，最大可达GB                         │     │
│   │ 创建: 用户态操作，微秒级                            │     │
│   │ 切换: 用户态操作，纳秒级                            │     │
│   │ 数量: 轻松创建百万个                                │     │
│   └───────────────────────────────────────────────────┘     │
│                                                             │
│   一个 Goroutine ≈ 一个函数调用 + 少量管理信息              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**形象比喻：** 如果操作系统线程是一辆大卡车（重型、启动慢、占空间），那么 Goroutine 就是一辆自行车（轻便、启动快、随处可停）。

```go
// 启动 goroutine
go func() {
    fmt.Println("Hello from goroutine")
}()
```

### Goroutine vs 线程

| 特性 | Goroutine | OS线程 |
|------|-----------|--------|
| 初始栈大小 | 2KB | 1-8MB |
| 创建开销 | 微秒级 | 毫秒级 |
| 切换开销 | 纳秒级 | 微秒级 |
| 调度器 | Go运行时 | 操作系统 |
| 数量上限 | 百万级 | 千级 |

**初学者常见问题：**

```
问：什么时候该用 Goroutine？
答：需要并发执行的任务都可以，如：
    - 处理网络请求（每个请求一个 Goroutine）
    - 执行耗时操作（避免阻塞主流程）
    - 并行计算（充分利用多核）

问：能创建多少个 Goroutine？
答：理论上可达百万级，实际受内存限制。
    每个 Goroutine 至少占用 2KB 栈空间，
    1GB 内存可创建约 50 万个 Goroutine。

问：Goroutine 会自动销毁吗？
答：会。Goroutine 执行完毕后自动销毁，
    不需要手动回收。
```

### 启动Goroutine

> **语法：** 在函数调用前加 `go` 关键字

```go
// 1. 匿名函数

go func() {
    fmt.Println("匿名函数")
}()

// 2. 带参数
go func(msg string) {
    fmt.Println(msg)
}("hello")

// 3. 函数调用
func worker() {
    fmt.Println("worker")
}
go worker()

// 4. 方法调用
type Service struct{}
func (s *Service) Run() {}
s := &Service{}
go s.Run()
```

### Goroutine生命周期

> **重要：** 主 Goroutine 结束时，所有其他 Goroutine 也会立即结束，不会等待它们完成。

```
┌─────────────────────────────────────────────────────────────┐
│                  Goroutine 生命周期                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   main Goroutine                                            │
│   ┌──────────────────────────────────────────────────┐      │
│   │ 启动 → 执行 → 结束 (程序退出)                      │      │
│   └──────────────────────────────────────────────────┘      │
│         │                                                    │
│         ├────── goroutine A                                  │
│         │        ┌──────────────────┐                        │
│         │        │ 启动 → 执行中...  │ 被强制终止!            │
│         │        └──────────────────┘                        │
│         │                                                    │
│         ├────── goroutine B                                  │
│         │        ┌────────────┐                              │
│         │        │ 还没启动    │ 没机会执行!                  │
│         │        └────────────┘                              │
│         │                                                    │
│         └────── goroutine C                                  │
│                  ┌──────────────┐                            │
│                  │ 已完成 ✓     │ 幸运!                       │
│                  └──────────────┘                            │
│                                                             │
│   结论: 必须使用同步机制等待 Goroutine 完成                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```go
func main() {
    go func() {
        fmt.Println("goroutine started")
        time.Sleep(100 * time.Millisecond)
        fmt.Println("goroutine finished")
    }()
    
    // 主goroutine退出，程序退出
    // 等待子goroutine完成
    time.Sleep(200 * time.Millisecond)
}
```

### 等待Goroutine完成

> **最佳实践：** 使用 `sync.WaitGroup` 等待多个 Goroutine 完成

```go
func main() {
    var wg sync.WaitGroup
    
    for i := 0; i < 5; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            fmt.Printf("Worker %d\n", id)
        }(i)
    }
    
    wg.Wait()
    fmt.Println("All done")
}
```

---

## Channel基础

> **本节要点：** 理解 Channel 的通信模型，掌握 Channel 的基本操作：发送、接收、关闭。

### 什么是Channel

Channel是**goroutine之间的通信机制**，遵循CSP模型。

**CSP 模型简介：** CSP（Communicating Sequential Processes）是一种并发模型，核心思想是"**不要通过共享内存来通信，而要通过通信来共享内存**"。Channel 就是这个理念的实现。

```
┌─────────────────────────────────────────────────────────────┐
│                    Channel 通信模型                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   传统方式: 共享内存 + 锁                                    │
│   ┌─────────────────────────────────────────────────────┐   │
│   │                    共享变量                          │   │
│   │                   ┌─────┐                           │   │
│   │                   │  42  │                           │   │
│   │                   └─────┘                           │   │
│   │                      ▲                               │   │
│   │         ┌───────────┼───────────┐                   │   │
│   │         │           │           │                   │   │
│   │    Goroutine A  Goroutine B  Goroutine C            │   │
│   │    (加锁读取)    (加锁写入)    (加锁读取)             │   │
│   │         │           │           │                   │   │
│   │         └───────────┼───────────┘                   │   │
│   │                     锁竞争                            │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                             │
│   Go 方式: Channel 通信                                     │
│   ┌─────────────────────────────────────────────────────┐   │
│   │                                                     │   │
│   │   Goroutine A          Channel          Goroutine B │   │
│   │   ┌─────────┐         ┌─────┐           ┌─────────┐ │   │
│   │   │ 发送 42  │────────▶│  42 │───────────▶│ 接收 42  │ │   │
│   │   └─────────┘         └─────┘           └─────────┘ │   │
│   │                                                     │   │
│   │   数据流动清晰，无需加锁                              │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```go
// 创建channel
ch := make(chan int)

// 发送
ch <- 42

// 接收
v := <-ch

// 关闭
close(ch)
```

### Channel操作

> **三种基本操作：** 发送、接收、关闭

```go
ch := make(chan int)

// 发送（阻塞直到有人接收）
ch <- 42

// 接收（阻塞直到有数据）
v := <-ch

// 接收并检查是否关闭
v, ok := <-ch
if !ok {
    fmt.Println("channel closed")
}

// 遍历（channel关闭后自动结束）
for v := range ch {
    fmt.Println(v)
}
```

---

## 无缓冲Channel

> **本节要点：** 理解无缓冲 Channel 的同步特性——发送和接收必须同时准备好。

### 特点

- 发送和接收**同步进行**
- 发送操作阻塞直到有人接收
- 接收操作阻塞直到有人发送

**形象比喻：** 无缓冲 Channel 就像接力赛中的交接棒——发送者必须等待接收者准备好，两人必须同时在场才能完成交接。

```
┌─────────────────────────────────────────────────────────────┐
│                 无缓冲 Channel 的工作方式                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   时刻1: 发送者准备发送                                      │
│   ┌─────────┐         ┌─────┐         ┌─────────┐          │
│   │ 发送者   │───?───▶│     │───?───▶│ 接收者   │          │
│   │ (等待中) │         │空    │         │ (未就绪) │          │
│   └─────────┘         └─────┘         └─────────┘          │
│   发送者阻塞等待...                                         │
│                                                             │
│   时刻2: 接收者准备接收                                      │
│   ┌─────────┐         ┌─────┐         ┌─────────┐          │
│   │ 发送者   │═══════▶│ 数据 │═══════▶│ 接收者   │          │
│   │ (就绪)   │   传递  │     │   传递  │ (就绪)   │          │
│   └─────────┘         └─────┘         └─────────┘          │
│                      数据交换完成!                          │
│                      两个 Goroutine 继续执行                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```go
// 无缓冲channel
ch := make(chan int)

// 发送和接收必须同时准备好
go func() {
    ch <- 42  // 阻塞直到有人接收
}()

v := <-ch  // 阻塞直到有数据
fmt.Println(v)  // 42
```

### 同步原语

```go
// 用于同步
done := make(chan struct{})

go func() {
    // 工作...
    done <- struct{}{}  // 信号完成
}()

<-done  // 等待完成
fmt.Println("Done")
```

### 握手模式

```go
func handshake() {
    ch := make(chan int)
    
    go func() {
        ch <- 1  // 第一次握手
        fmt.Println(<-ch)  // 接收响应
        ch <- 3  // 第二次握手
    }()
    
    fmt.Println(<-ch)  // 接收1
    ch <- 2  // 响应
    fmt.Println(<-ch)  // 接收3
}
```

---

## 缓冲Channel

> **本节要点：** 理解缓冲 Channel 的异步特性——在缓冲区未满时，发送不会阻塞。

### 特点

- 拥有**固定容量**的缓冲区
- 缓冲区未满时，发送不阻塞
- 缓冲区不为空时，接收不阻塞

**形象比喻：** 缓冲 Channel 就像一个信箱——发送者把信投进去就可以离开，不必等接收者；只有信箱满了才需要等待。

```
┌─────────────────────────────────────────────────────────────┐
│                 缓冲 Channel 的工作方式                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ch := make(chan int, 3)  // 容量为3的缓冲Channel          │
│                                                             │
│   发送过程 (缓冲区未满时不阻塞):                            │
│   ┌─────┬─────┬─────┐                                      │
│   │     │     │     │  初始: 空                            │
│   └─────┴─────┴─────┘                                      │
│   ┌─────┬─────┬─────┐                                      │
│   │  1  │     │     │  发送1: 成功，继续                    │
│   └─────┴─────┴─────┘                                      │
│   ┌─────┬─────┬─────┐                                      │
│   │  1  │  2  │     │  发送2: 成功，继续                    │
│   └─────┴─────┴─────┘                                      │
│   ┌─────┬─────┬─────┐                                      │
│   │  1  │  2  │  3  │  发送3: 成功，继续                    │
│   └─────┴─────┴─────┘                                      │
│                                                             │
│   发送4: 阻塞! 等待缓冲区有空位                             │
│                                                             │
│   接收过程:                                                 │
│   ┌─────┬─────┬─────┐      接收1: 得到1，继续               │
│   │     │  2  │  3  │      ↓                               │
│   └─────┴─────┴─────┘      发送4可以继续了!                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```go
// 缓冲channel
ch := make(chan int, 3)

// 发送（缓冲区未满时不阻塞）
ch <- 1
ch <- 2
ch <- 3
// ch <- 4  // 阻塞，缓冲区已满

// 接收
fmt.Println(<-ch)  // 1
fmt.Println(<-ch)  // 2
fmt.Println(<-ch)  // 3
// <-ch  // 阻塞，缓冲区为空
```

### 容量与长度

```go
ch := make(chan int, 5)

ch <- 1
ch <- 2

fmt.Println(len(ch))  // 2（当前元素数）
fmt.Println(cap(ch))  // 5（容量）
```

### 使用场景

```go
// 1. 生产者-消费者
func producer(ch chan<- int) {
    for i := 0; i < 10; i++ {
        ch <- i
    }
    close(ch)
}

func consumer(ch <-chan int) {
    for v := range ch {
        fmt.Println(v)
    }
}

// 2. 任务队列
tasks := make(chan Task, 100)

// 提交任务
tasks <- task

// 处理任务
for task := range tasks {
    process(task)
}
```

---

## 单向Channel

> **本节要点：** 理解单向 Channel 的类型安全性——限制 Channel 只能发送或只能接收。

### 类型声明

```go
// 只发送
func sender(ch chan<- int) {
    ch <- 42
}

// 只接收
func receiver(ch <-chan int) {
    v := <-ch
    fmt.Println(v)
}

// 使用
ch := make(chan int)
go sender(ch)
receiver(ch)
```

### 转换规则

```go
ch := make(chan int)

// 双向转单向（隐式）
var sendOnly chan<- int = ch
var recvOnly <-chan int = ch

// 单向不能转双向
// var bidir chan int = sendOnly  // 错误
```

### close位置

```go
// 只能在发送端关闭
func producer(ch chan<- int) {
    for i := 0; i < 10; i++ {
        ch <- i
    }
    close(ch)  // OK
}

// 接收端不能关闭
func consumer(ch <-chan int) {
    // close(ch)  // 错误：不能关闭只接收channel
    for v := range ch {
        fmt.Println(v)
    }
}
```

---

## select多路复用

> **本节要点：** 掌握 select 语句，实现多 Channel 的同时监听和超时处理。

### 基本语法

```go
select {
case v := <-ch1:
    fmt.Println("ch1:", v)
case v := <-ch2:
    fmt.Println("ch2:", v)
case ch3 <- 42:
    fmt.Println("sent to ch3")
default:
    fmt.Println("no activity")
}
```

### 随机选择

```go
ch1 := make(chan int)
ch2 := make(chan int)

go func() {
    ch1 <- 1
}()

go func() {
    ch2 <- 2
}()

// 随机选择一个就绪的case
select {
case v := <-ch1:
    fmt.Println("ch1:", v)
case v := <-ch2:
    fmt.Println("ch2:", v)
}
```

### 超时处理

```go
select {
case v := <-ch:
    fmt.Println(v)
case <-time.After(time.Second):
    fmt.Println("timeout")
}
```

### 非阻塞操作

```go
select {
case v := <-ch:
    fmt.Println(v)
default:
    fmt.Println("no data")
}
```

### 退出信号

```go
done := make(chan struct{})

go func() {
    for {
        select {
        case <-done:
            return  // 退出
        case v := <-ch:
            process(v)
        }
    }
}()

// 发送退出信号
close(done)
```

---

## 并发模式

> **本节要点：** 学习常见的并发设计模式，理解如何组合使用 Goroutine 和 Channel。

### Worker Pool

```go
func worker(id int, jobs <-chan int, results chan<- int) {
    for j := range jobs {
        fmt.Printf("worker %d: job %d\n", id, j)
        results <- j * 2
    }
}

func main() {
    jobs := make(chan int, 100)
    results := make(chan int, 100)
    
    // 启动worker
    for w := 1; w <= 3; w++ {
        go worker(w, jobs, results)
    }
    
    // 发送任务
    for j := 1; j <= 5; j++ {
        jobs <- j
    }
    close(jobs)
    
    // 收集结果
    for r := 1; r <= 5; r++ {
        fmt.Println("result:", <-results)
    }
}
```

### Pipeline

```go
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

func main() {
    nums := generate(1, 2, 3, 4, 5)
    squares := square(nums)
    
    for s := range squares {
        fmt.Println(s)
    }
}
```

### Fan-out/Fan-in

```go
// Fan-out: 多个goroutine从同一channel读取
func fanOut(in <-chan int, n int) []<-chan int {
    channels := make([]<-chan int, n)
    for i := 0; i < n; i++ {
        channels[i] = worker(in)
    }
    return channels
}

// Fan-in: 多个channel合并为一个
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

### Context取消

```go
func worker(ctx context.Context, ch <-chan int) {
    for {
        select {
        case <-ctx.Done():
            fmt.Println("worker canceled")
            return
        case v := <-ch:
            fmt.Println(v)
        }
    }
}

func main() {
    ctx, cancel := context.WithTimeout(context.Background(), time.Second)
    defer cancel()
    
    ch := make(chan int)
    go worker(ctx, ch)
    
    // 超时或调用cancel()会取消worker
    time.Sleep(2 * time.Second)
}
```

---

## 学习清单

- [ ] 理解Goroutine的概念和特点
- [ ] 掌握Channel的基本操作
- [ ] 理解无缓冲和缓冲Channel的区别
- [ ] 掌握单向Channel的使用
- [ ] 掌握select多路复用
- [ ] 掌握常见并发模式

---

## 参考资料

- 《Go语言圣经》第八章
- [Go Blog - Share Memory By Communicating](https://go.dev/blog/share-memory-by-communicating)
