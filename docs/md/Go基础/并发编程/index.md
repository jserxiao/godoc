# 并发编程

> Go语言的并发模型：Goroutine、Channel和同步原语

---

## 目录

- [9.1 Goroutines和Channels](./Goroutines和Channels/index.md)
- [9.2 基于共享变量的并发](./基于共享变量的并发/index.md)

---

## 模块概览

Go语言的核心特性之一是**原生支持并发**，通过 Goroutine 和 Channel 实现 CSP（通信顺序进程）模型。

### 核心概念

```
并发编程
├── Goroutine
│   ├── 创建与调度
│   ├── 生命周期
│   └── 与线程的区别
├── Channel
│   ├── 创建与使用
│   ├── 缓冲与无缓冲
│   ├── 单向通道
│   └── select 多路复用
├── 同步原语
│   ├── sync.Mutex
│   ├── sync.RWMutex
│   ├── sync.WaitGroup
│   ├── sync.Once
│   ├── sync.Cond
│   └── sync.Pool
└── 并发模式
    ├── Worker Pool
    ├── Pipeline
    ├── Fan-out/Fan-in
    └── Context
```

### 学习目标

- 理解 Goroutine 的原理和使用
- 掌握 Channel 的各种用法
- 掌握同步原语的使用
- 能够设计并发程序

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
v, ok := <-ch

// 关闭
close(ch)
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
}
```

### sync.WaitGroup

```go
var wg sync.WaitGroup

for i := 0; i < 10; i++ {
    wg.Add(1)
    go func() {
        defer wg.Done()
        // 工作
    }()
}
wg.Wait()
```

---

## 参考资料

- 《Go语言圣经》第八章、第九章
- [Go Blog - Share Memory By Communicating](https://go.dev/blog/share-memory-by-communicating)
