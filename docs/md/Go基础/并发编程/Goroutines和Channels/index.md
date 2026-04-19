# Goroutines和Channels

> Go语言的并发基础：Goroutine轻量级协程和Channel通信机制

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

### 什么是Goroutine

Goroutine是Go语言的**轻量级线程**，由Go运行时管理。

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

### 启动Goroutine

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

### 什么是Channel

Channel是**goroutine之间的通信机制**，遵循CSP模型。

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

### 特点

- 发送和接收**同步进行**
- 发送操作阻塞直到有人接收
- 接收操作阻塞直到有人发送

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

### 特点

- 拥有**固定容量**的缓冲区
- 缓冲区未满时，发送不阻塞
- 缓冲区不为空时，接收不阻塞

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
