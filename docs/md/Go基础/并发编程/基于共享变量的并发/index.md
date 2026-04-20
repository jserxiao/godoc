# 基于共享变量的并发

> Go语言的同步原语：Mutex、WaitGroup、Once、Cond、Pool等
>
> **什么是共享变量并发？** 当多个 Goroutine 需要访问同一个变量时，就需要同步机制来避免数据竞争。Go 提倡"通过通信来共享内存"（使用 Channel），但有时也需要传统的锁机制（Mutex）来保护共享资源。
>
> **什么时候用锁？** 1) 共享状态必须由多个 Goroutine 修改；2) Channel 开销太大或性能不足；3) 与外部系统交互需要同步；4) 保护临界区代码。
>
> **初学者提示：** 虽然 Go 提倡"通过通信来共享内存"，但锁在某些场景下仍然很有用。学习顺序：先掌握 Mutex（最基本的锁），再学习 RWMutex（读写分离），然后是 WaitGroup（等待一组 Goroutine），最后是 Once、Cond、Pool 等高级原语。记住：能用 Channel 解决的优先用 Channel。

---

## 目录

- [竞态条件](#竞态条件)
- [sync.Mutex](#syncmutex)
- [sync.RWMutex](#syncrwmutex)
- [sync.WaitGroup](#syncwaitgroup)
- [sync.Once](#synconce)
- [sync.Cond](#synccond)
- [sync.Pool](#syncpool)
- [atomic包](#atomic包)

---

## 竞态条件

> **本节要点：** 理解竞态条件的本质——多个 Goroutine 并发访问共享变量，且至少有一个写操作。

### 什么是竞态条件

**竞态条件图解：**

```
┌─────────────────────────────────────────────────────────────┐
│                    竞态条件产生过程                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   counter++ 实际是三步操作：                                │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ 1. 读取 counter 的值（比如 0）                       │  │
│   │ 2. 将值加 1（得到 1）                                │  │
│   │ 3. 将新值写回 counter                               │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   两个 Goroutine 同时执行 counter++：                       │
│                                                             │
│   时间线:                                                   │
│   ┌────────────────────────────────────────────────────┐   │
│   │ 时刻1  时刻2  时刻3  时刻4  时刻5                  │   │
│   │   │      │      │      │      │                    │   │
│   │   ▼      ▼      ▼      ▼      ▼                    │   │
│   │ G1: 读取0 → 加1 → 写入1                             │   │
│   │ G2:      读取0 → 加1 → 写入1                        │   │
│   │                                    │                │   │
│   │                                    ▼                │   │
│   │                            counter = 1（期望值 2）   │   │
│   └────────────────────────────────────────────────────┘   │
│                                                             │
│   问题：两个 Goroutine 都读到了 0，都写入了 1              │
│         最终结果丢失了一次计数                              │
│                                                             │
│   解决方案：使用锁或原子操作                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

多个goroutine并发访问共享变量，且至少有一个是写操作。

```go
// 竞态条件示例
var counter int

func increment() {
    counter++  // 非原子操作
}

func main() {
    var wg sync.WaitGroup
    
    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            increment()
        }()
    }
    
    wg.Wait()
    fmt.Println(counter)  // 可能不是1000
}
```

### 检测竞态条件

```bash
# 运行时检测
go run -race main.go

# 测试时检测
go test -race ./...
```

---

## sync.Mutex

> **本节要点：** Mutex（互斥锁）是最基本的同步原语。Lock() 获取锁，Unlock() 释放锁。同一时刻只有一个 Goroutine 能持有锁。

### 基本用法

**Mutex 工作原理图解：**

```
┌─────────────────────────────────────────────────────────────┐
│                    Mutex 工作原理                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   无锁时的问题：                                            │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ counter = 0                                         │  │
│   │                                                     │  │
│   │ Goroutine A: counter++ ──────┐                      │  │
│   │                              │                      │  │
│   │ Goroutine B: counter++ ──────┼──→ 同时修改!         │  │
│   │                              │                      │  │
│   │                              ▼                      │  │
│   │                         结果不确定                   │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   使用 Mutex 保护：                                         │
│   ┌─────────────────────────────────────────────────────┐  │
│   │                                                     │  │
│   │ Goroutine A: Lock() ─→ 访问counter ─→ Unlock()     │  │
│   │                    │                                │  │
│   │                    │ 锁已持有                       │  │
│   │                    ▼                                │  │
│   │ Goroutine B: Lock() ─→ 阻塞等待... ─→ 获取锁 ─→ 访问│  │
│   │                                                     │  │
│   │ 结果：串行访问，数据一致                            │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   使用模式：                                               │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ mu.Lock()                                           │  │
│   │ defer mu.Unlock()  // 确保 Unlock 被调用            │  │
│   │ // 临界区代码                                       │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```go
var (
    mu      sync.Mutex
    counter int
)

func increment() {
    mu.Lock()
    defer mu.Unlock()
    counter++
}

func main() {
    var wg sync.WaitGroup
    
    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            increment()
        }()
    }
    
    wg.Wait()
    fmt.Println(counter)  // 1000
}
```

### 保护资源

```go
type SafeCounter struct {
    mu    sync.Mutex
    count int
}

func (c *SafeCounter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.count++
}

func (c *SafeCounter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.count
}
```

### 避免死锁

```go
// 错误：在持有锁时再次获取
func bad() {
    mu.Lock()
    defer mu.Unlock()
    
    // 调用需要同一锁的函数
    badHelper()  // 死锁
}

func badHelper() {
    mu.Lock()
    defer mu.Unlock()
}
```

---

## sync.RWMutex

### 读写锁

允许多个读操作或单个写操作。

```go
var (
    mu    sync.RWMutex
    data  map[string]int
)

func read(key string) int {
    mu.RLock()  // 读锁
    defer mu.RUnlock()
    return data[key]
}

func write(key string, value int) {
    mu.Lock()  // 写锁
    defer mu.Unlock()
    data[key] = value
}
```

### 性能对比

```go
type Cache struct {
    mu    sync.RWMutex
    items map[string]int
}

func (c *Cache) Get(key string) (int, bool) {
    c.mu.RLock()  // 允许并发读
    defer c.mu.RUnlock()
    v, ok := c.items[key]
    return v, ok
}

func (c *Cache) Set(key string, value int) {
    c.mu.Lock()  // 独占写
    defer c.mu.Unlock()
    c.items[key] = value
}
```

---

## sync.WaitGroup

### 基本用法

```go
func main() {
    var wg sync.WaitGroup
    
    for i := 0; i < 5; i++ {
        wg.Add(1)  // 计数器+1
        go func(id int) {
            defer wg.Done()  // 计数器-1
            fmt.Printf("Worker %d\n", id)
        }(i)
    }
    
    wg.Wait()  // 阻塞直到计数器为0
    fmt.Println("All done")
}
```

### 传参注意

```go
// 错误：循环变量捕获
for i := 0; i < 5; i++ {
    wg.Add(1)
    go func() {
        defer wg.Done()
        fmt.Println(i)  // 可能打印相同值
    }()
}

// 正确：传参
for i := 0; i < 5; i++ {
    wg.Add(1)
    go func(id int) {
        defer wg.Done()
        fmt.Println(id)
    }(i)
}
```

### 嵌套使用

```go
func main() {
    var wg sync.WaitGroup
    
    wg.Add(2)
    
    go func() {
        defer wg.Done()
        // 子任务
        var subWg sync.WaitGroup
        for i := 0; i < 3; i++ {
            subWg.Add(1)
            go func() {
                defer subWg.Done()
                // 工作
            }()
        }
        subWg.Wait()
    }()
    
    go func() {
        defer wg.Done()
        // 工作
    }()
    
    wg.Wait()
}
```

---

## sync.Once

### 单次执行

确保函数只执行一次。

```go
var (
    once sync.Once
    instance *Singleton
)

func GetInstance() *Singleton {
    once.Do(func() {
        instance = &Singleton{}
    })
    return instance
}

// 多次调用，只执行一次
GetInstance()
GetInstance()  // 不会再次执行
```

### 初始化

```go
type Config struct {
    settings map[string]string
}

var (
    config     *Config
    configOnce sync.Once
)

func GetConfig() *Config {
    configOnce.Do(func() {
        config = &Config{
            settings: make(map[string]string),
        }
        // 加载配置
    })
    return config
}
```

---

## sync.Cond

### 条件变量

等待某个条件的goroutine。

```go
type Queue struct {
    mu    sync.Mutex
    cond  *sync.Cond
    items []int
}

func NewQueue() *Queue {
    q := &Queue{}
    q.cond = sync.NewCond(&q.mu)
    return q
}

func (q *Queue) Put(item int) {
    q.mu.Lock()
    defer q.mu.Unlock()
    q.items = append(q.items, item)
    q.cond.Signal()  // 通知等待者
}

func (q *Queue) Get() int {
    q.mu.Lock()
    defer q.mu.Unlock()
    
    for len(q.items) == 0 {
        q.cond.Wait()  // 等待
    }
    
    item := q.items[0]
    q.items = q.items[1:]
    return item
}
```

### Signal vs Broadcast

```go
// Signal：唤醒一个等待者
cond.Signal()

// Broadcast：唤醒所有等待者
cond.Broadcast()
```

---

## sync.Pool

### 对象池

复用对象，减少内存分配。

```go
var pool = sync.Pool{
    New: func() interface{} {
        return &Buffer{data: make([]byte, 1024)}
    },
}

type Buffer struct {
    data []byte
}

func process() {
    // 获取对象
    buf := pool.Get().(*Buffer)
    defer pool.Put(buf)  // 放回池中
    
    // 使用对象
    // 注意：对象可能被其他goroutine修改
}
```

### 使用场景

```go
var bytePool = sync.Pool{
    New: func() interface{} {
        return make([]byte, 1024)
    },
}

func process(data []byte) {
    buf := bytePool.Get().([]byte)
    defer bytePool.Put(buf)
    
    // 使用 buf 处理
    copy(buf, data)
}
```

---

## atomic包

### 原子操作

```go
import "sync/atomic"

var counter int64

// 加法
atomic.AddInt64(&counter, 1)

// 读取
v := atomic.LoadInt64(&counter)

// 存储
atomic.StoreInt64(&counter, 100)

// 交换
old := atomic.SwapInt64(&counter, 200)

// 比较并交换
swapped := atomic.CompareAndSwapInt64(&counter, 200, 300)
```

### 原子指针

```go
type Config struct {
    settings map[string]string
}

var configPtr unsafe.Pointer

func UpdateConfig(c *Config) {
    atomic.StorePointer(&configPtr, unsafe.Pointer(c))
}

func GetConfig() *Config {
    return (*Config)(atomic.LoadPointer(&configPtr))
}
```

### atomic.Value

```go
var config atomic.Value

type Config struct {
    Timeout time.Duration
}

func init() {
    config.Store(&Config{Timeout: time.Second})
}

func GetConfig() *Config {
    return config.Load().(*Config)
}

func UpdateConfig(c *Config) {
    config.Store(c)
}
```

---

## 学习清单

- [ ] 理解竞态条件和检测方法
- [ ] 掌握 sync.Mutex 的使用
- [ ] 掌握 sync.RWMutex 的使用
- [ ] 掌握 sync.WaitGroup 的使用
- [ ] 掌握 sync.Once 的使用
- [ ] 理解 sync.Cond 的使用场景
- [ ] 掌握 sync.Pool 的使用
- [ ] 掌握 atomic 包的使用

---

## 参考资料

- 《Go语言圣经》第九章
- [sync包文档](https://pkg.go.dev/sync)
- [atomic包文档](https://pkg.go.dev/sync/atomic)
