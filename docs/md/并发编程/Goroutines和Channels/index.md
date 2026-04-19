# Goroutines和Channels

> 本章节介绍Go语言的并发编程基础，包括Goroutines和Channels的使用

---

## 目录

- [8.1 Goroutines](#81-goroutines)
- [8.2 Channels](#82-channels)
- [8.3 并发模式](#83-并发模式)
- [8.4 Select多路复用](#84-select多路复用)
- [8.5 并发退出](#85-并发退出)

---

## 8.1 Goroutines

### 学习清单

- [ ] Goroutine概念
- [ ] Goroutine创建（go关键字）
- [ ] Goroutine调度（GMP模型）
- [ ] Goroutine与线程的区别
- [ ] Goroutine开销
- [ ] Goroutine泄漏
- [ ] runtime.NumGoroutine

### Goroutine基础

```go
// 启动goroutine
go func() {
    fmt.Println("Hello from goroutine")
}()

// 带参数的goroutine
go func(msg string) {
    fmt.Println(msg)
}("Hello")

// 查看goroutine数量
fmt.Println(runtime.NumGoroutine())
```

### Goroutine vs 线程

| 特性 | Goroutine | 线程 |
|------|-----------|------|
| 内存占用 | ~2KB初始栈 | ~1MB栈 |
| 调度 | Go运行时调度 | 操作系统调度 |
| 创建开销 | 很小 | 较大 |
| 切换开销 | 很小 | 较大 |

---

## 8.2 Channels

### 学习清单

- [ ] Channel概念
- [ ] Channel创建（make）
- [ ] Channel操作（发送、接收、关闭）
- [ ] 无缓冲Channel（同步）
- [ ] 有缓冲Channel（异步）
- [ ] 单向Channel（只读、只写）
- [ ] Channel的零值与nil
- [ ] 关闭Channel的规则
- [ ] Channel底层实现

### Channel基础

```go
// 创建channel
ch := make(chan int)        // 无缓冲
ch := make(chan int, 10)    // 有缓冲

// 发送
ch <- 42

// 接收
v := <-ch
v, ok := <-ch  // ok表示channel是否已关闭

// 关闭
close(ch)

// 遍历
for v := range ch {
    fmt.Println(v)
}
```

### 单向Channel

```go
// 只读channel
func receive(ch <-chan int) {
    v := <-ch
}

// 只写channel
func send(ch chan<- int) {
    ch <- 42
}
```

### 关闭规则

1. 关闭已关闭的channel会panic
2. 向已关闭的channel发送会panic
3. 从已关闭的channel接收会返回零值
4. 关闭nil channel会panic

---

## 8.3 并发模式

### 学习清单

- [ ] 生产者-消费者模式
- [ ] 工作池模式（Worker Pool）
- [ ] 扇出扇入模式
- [ ] 管道模式
- [ ] 取消模式
- [ ] 超时模式
- [ ] 心跳模式
- [ ] 速率限制模式

### 工作池模式

```go
func worker(id int, jobs <-chan int, results chan<- int) {
    for j := range jobs {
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

    // 获取结果
    for r := 1; r <= 5; r++ {
        fmt.Println(<-results)
    }
}
```

### 扇出扇入

```go
// 扇出：多个goroutine从同一channel读取
func fanOut(in <-chan int, n int) []<-chan int {
    var channels []<-chan int
    for i := 0; i < n; i++ {
        ch := make(chan int)
        channels = append(channels, ch)
        go func(c chan<- int) {
            for v := range in {
                c <- process(v)
            }
            close(c)
        }(ch)
    }
    return channels
}

// 扇入：合并多个channel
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

---

## 8.4 Select多路复用

### 学习清单

- [ ] select语句
- [ ] 超时处理（time.After）
- [ ] 非阻塞操作
- [ ] 默认分支
- [ ] select随机选择
- [ ] 空select（永久阻塞）

### Select示例

```go
select {
case v := <-ch1:
    fmt.Println("from ch1:", v)
case ch2 <- 42:
    fmt.Println("sent to ch2")
case <-time.After(time.Second):
    fmt.Println("timeout")
default:
    fmt.Println("no communication")
}
```

### 非阻塞操作

```go
select {
case v := <-ch:
    fmt.Println(v)
default:
    fmt.Println("no value ready")
}
```

---

## 8.5 并发退出

### 学习清单

- [ ] 退出信号（done channel）
- [ ] context包详解
- [ ] context.Background
- [ ] context.TODO
- [ ] context.WithCancel
- [ ] context.WithTimeout
- [ ] context.WithDeadline
- [ ] context.WithValue
- [ ] 优雅退出

### Done Channel模式

```go
func worker(done <-chan struct{}) {
    for {
        select {
        case <-done:
            return
        default:
            // 工作
        }
    }
}

func main() {
    done := make(chan struct{})
    go worker(done)
    
    time.Sleep(time.Second)
    close(done)  // 通知退出
}
```

### Context包

```go
func main() {
    // 创建根context
    ctx := context.Background()
    
    // 带取消
    ctx, cancel := context.WithCancel(ctx)
    defer cancel()
    
    // 带超时
    ctx, cancel := context.WithTimeout(ctx, time.Second)
    defer cancel()
    
    // 带截止时间
    ctx, cancel := context.WithDeadline(ctx, time.Now().Add(time.Second))
    defer cancel()
    
    // 带值
    ctx = context.WithValue(ctx, "key", "value")
}

func worker(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            return
        default:
            // 工作
        }
    }
}
```

---

## 参考资料

- 《Go语言圣经》第八章
- [Go by Example - Goroutines](https://gobyexample.com/goroutines)
- [Go Concurrency Patterns](https://blog.golang.org/pipelines)
