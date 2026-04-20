# Go内存模型

> Go语言内存模型与happens-before
>
> **什么是内存模型？** 内存模型定义了在多线程/多 Goroutine 环境下，读写操作的可见性规则。简单说，它回答了"一个 Goroutine 的写操作，什么时候能被另一个 Goroutine 看到"这个问题。
>
> **为什么需要内存模型？** 现代 CPU 和编译器会对指令进行优化重排，导致代码执行顺序与源代码顺序不一致。在单线程环境下这没问题，但在多线程环境下可能导致数据竞争和不可预测的结果。
>
> **初学者提示：** 这是一个进阶主题。如果你刚开始学习 Go 并发，可以先了解基本概念，不必深入。重点是记住：在多个 Goroutine 之间共享变量时，必须使用同步原语（Channel、Mutex、atomic）来保证数据可见性。

---

## 目录

- [内存模型概述](#内存模型概述)
- [happens-before规则](#happens-before规则)
- [同步原语](#同步原语)
- [常见陷阱](#常见陷阱)

---

## 内存模型概述

### 为什么需要内存模型

```
问题：多线程环境下的数据竞争

Goroutine 1:
x = 1       // 写操作
ready = true

Goroutine 2:
if ready {  // 可能读到旧值！
    print(x)  // 可能打印0！
}

原因：
1. 编译器优化可能重排指令
2. CPU可能乱序执行
3. 缓存可能不一致
```

### Go内存模型保证

```
Go内存模型保证：
┌─────────────────────────────────────────┐
│  在一个Goroutine中：                    │
│  - 代码按顺序执行                       │
│  - 没有数据竞争                         │
│                                         │
│  在多个Goroutine之间：                  │
│  - 需要同步原语建立顺序保证             │
│  - happens-before关系                   │
└─────────────────────────────────────────┘
```

---

## happens-before规则

### 基本规则

```
happens-before定义：
如果操作A happens-before 操作B，
那么A的效果在B之前可见。

传递性：
如果 A happens-before B
且 B happens-before C
则 A happens-before C
```

### 主要规则

```
Go happens-before规则：

1. Goroutine创建
   go f() happens-before f()开始执行

2. Channel发送
   发送操作 happens-before 对应接收操作完成

3. Channel关闭
   关闭操作 happens-before 从channel收到零值

4. 无缓冲Channel接收
   接收操作 happens-before 发送操作完成

5. 有缓冲Channel
   第k次接收 happens-before 第(k+C)次发送完成
   （C是缓冲区容量）

6. Mutex
   Unlock happens-before 下一次Lock

7. RWMutex
   Unlock happens-before 下一次Lock
   RUnlock happens-before 下一次Lock（写锁）

8. Once
   once.Do(f)中的f返回 happens-before 其他once.Do返回
```

### Channel规则图解

```
无缓冲Channel：
┌─────────────┐              ┌─────────────┐
│ Goroutine 1 │              │ Goroutine 2 │
│  ch <- x    │─────────────▶│  <-ch       │
│  (发送)     │              │  (接收)     │
└─────────────┘              └─────────────┘
     │                            │
     │   发送 happens-before 接收 │
     └────────────────────────────┘

有缓冲Channel (容量=1)：
┌─────────────┐              ┌─────────────┐
│ Goroutine 1 │              │ Goroutine 2 │
│  ch <- x    │─────────────▶│  <-ch       │
│  (第1次发送)│              │  (第1次接收)│
└─────────────┘              └─────────────┘
     │                            │
     │ 接收 happens-before 第2次发送│
     │                            │
     ▼                            │
┌─────────────┐                   │
│  ch <- y    │◀──────────────────┘
│  (第2次发送)│
└─────────────┘
```

---

## 同步原语

### sync.Mutex

```go
var mu sync.Mutex
var x int

// Goroutine 1
mu.Lock()
x = 1        // A
mu.Unlock()  // Unlock happens-before 下一次Lock

// Goroutine 2
mu.Lock()    // 下一次Lock
fmt.Println(x)  // 保证能看到x=1
mu.Unlock()
```

### sync.RWMutex

```go
var rwmu sync.RWMutex
var data int

// 写者
rwmu.Lock()
data = 42
rwmu.Unlock()  // Unlock happens-before 下一个RLock或Lock

// 读者
rwmu.RLock()
fmt.Println(data)  // 保证能看到data=42
rwmu.RUnlock()
```

### sync.WaitGroup

```go
var wg sync.WaitGroup
var x int

wg.Add(1)
go func() {
    x = 1
    wg.Done()  // Done happens-before Wait返回
}()

wg.Wait()  // Wait返回后，保证x=1可见
fmt.Println(x)
```

### sync.Once

```go
var once sync.Once
var instance *Singleton

func GetInstance() *Singleton {
    once.Do(func() {
        instance = &Singleton{}
    })
    // once.Do返回后，instance一定已初始化
    return instance
}
```

---

## 常见陷阱

### 错误同步

```go
// 错误：没有同步
var x int
go func() { x = 1 }()
fmt.Println(x)  // 可能是0

// 正确：使用Channel同步
var x int
ch := make(chan struct{})
go func() {
    x = 1
    close(ch)
}()
<-ch
fmt.Println(x)  // 一定是1
```

### 双重检查锁

```go
// 错误：双重检查锁不安全
var instance *Singleton
var mu sync.Mutex

func GetInstance() *Singleton {
    if instance == nil {  // 第一次检查：无锁！
        mu.Lock()
        if instance == nil {
            instance = &Singleton{}
        }
        mu.Unlock()
    }
    return instance
}

// 正确：使用sync.Once
var once sync.Once
var instance *Singleton

func GetInstance() *Singleton {
    once.Do(func() {
        instance = &Singleton{}
    })
    return instance
}
```

### 原子操作

```go
// 使用atomic保证原子性
import "sync/atomic"

var flag int32

// Goroutine 1
atomic.StoreInt32(&flag, 1)  // 原子存储

// Goroutine 2
if atomic.LoadInt32(&flag) == 1 {  // 原子加载
    // ...
}
```

---

## 学习清单

- [ ] 理解内存模型概念
- [ ] 理解happens-before规则
- [ ] 掌握同步原语使用
- [ ] 避免常见陷阱

---

## 参考资料

- [Go内存模型](https://go.dev/ref/mem)
- [sync包](https://pkg.go.dev/sync)
