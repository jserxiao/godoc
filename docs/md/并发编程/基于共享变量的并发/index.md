# 基于共享变量的并发

> 本章节介绍Go语言基于共享变量的并发编程，包括互斥锁、原子操作和并发安全容器

---

## 目录

- [9.1 竞争条件](#91-竞争条件)
- [9.2 互斥锁](#92-互斥锁)
- [9.3 读写锁](#93-读写锁)
- [9.4 内存同步](#94-内存同步)
- [9.5 初始化](#95-初始化)
- [9.6 原子操作](#96-原子操作)
- [9.7 WaitGroup与并发控制](#97-waitgroup与并发控制)
- [9.8 并发安全容器](#98-并发安全容器)

---

## 9.1 竞争条件

### 学习清单

- [ ] 数据竞争
- [ ] 竞争条件检测（go run -race、go build -race）
- [ ] 竞争条件示例分析

### 竞争条件示例

```go
// 有问题的代码
var counter int
for i := 0; i < 1000; i++ {
    go func() {
        counter++  // 数据竞争！
    }()
}

// 检测方法
// go run -race main.go
// go build -race main.go
```

---

## 9.2 互斥锁

### 学习清单

- [ ] sync.Mutex
- [ ] Lock/Unlock
- [ ] 临界区保护
- [ ] 死锁避免
- [ ] tryLock（Go 1.18+）

### Mutex示例

```go
var (
    counter int
    mu      sync.Mutex
)

func increment() {
    mu.Lock()
    defer mu.Unlock()
    counter++
}

// tryLock（Go 1.18+）
if mu.TryLock() {
    defer mu.Unlock()
    // 获取锁成功
} else {
    // 获取锁失败
}
```

---

## 9.3 读写锁

### 学习清单

- [ ] sync.RWMutex
- [ ] RLock/RUnlock
- [ ] 读写分离
- [ ] 适用场景

### RWMutex示例

```go
var (
    data map[string]string
    mu   sync.RWMutex
)

// 读操作 - 使用读锁
func read(key string) string {
    mu.RLock()
    defer mu.RUnlock()
    return data[key]
}

// 写操作 - 使用写锁
func write(key, value string) {
    mu.Lock()
    defer mu.Unlock()
    data[key] = value
}
```

---

## 9.4 内存同步

### 学习清单

- [ ] 内存可见性
- [ ] happens-before原则
- [ ] 内存屏障

### Happens-Before原则

1. goroutine创建 happens-before goroutine开始执行
2. channel发送 happens-before 对应的channel接收
3. Lock happens-before Unlock
4. 接收关闭的channel happens-before 接收返回零值

---

## 9.5 初始化

### 学习清单

- [ ] sync.Once
- [ ] 懒加载
- [ ] 单例模式实现

### sync.Once示例

```go
var (
    instance *Singleton
    once     sync.Once
)

func GetInstance() *Singleton {
    once.Do(func() {
        instance = &Singleton{}
    })
    return instance
}
```

---

## 9.6 原子操作

### 学习清单

- [ ] sync/atomic包
- [ ] 原子操作类型
- [ ] Add、Load、Store、Swap
- [ ] 比较并交换（CAS）
- [ ] atomic.Value
- [ ] 原子操作 vs 互斥锁

### atomic示例

```go
var counter int64

// 加载
val := atomic.LoadInt64(&counter)

// 存储
atomic.StoreInt64(&counter, 100)

// 加法
atomic.AddInt64(&counter, 1)

// 交换
old := atomic.SwapInt64(&counter, 200)

// 比较并交换（CAS）
swapped := atomic.CompareAndSwapInt64(&counter, 200, 300)

// atomic.Value（任意类型）
var value atomic.Value
value.Store("hello")
v := value.Load().(string)
```

---

## 9.7 WaitGroup与并发控制

### 学习清单

- [ ] sync.WaitGroup
- [ ] Add、Wait、Done
- [ ] 并发任务同步
- [ ] sync.Cond条件变量
- [ ] Broadcast、Signal

### WaitGroup示例

```go
var wg sync.WaitGroup

for i := 0; i < 5; i++ {
    wg.Add(1)
    go func(id int) {
        defer wg.Done()
        fmt.Println("worker", id)
    }(i)
}

wg.Wait()
fmt.Println("all done")
```

### sync.Cond示例

```go
var (
    ready = false
    mu    sync.Mutex
    cond  = sync.NewCond(&mu)
)

// 等待条件
func wait() {
    mu.Lock()
    for !ready {
        cond.Wait()
    }
    mu.Unlock()
}

// 通知条件满足
func signal() {
    mu.Lock()
    ready = true
    cond.Broadcast()  // 或 cond.Signal()
    mu.Unlock()
}
```

---

## 9.8 并发安全容器

### 学习清单

- [ ] sync.Map
- [ ] sync.Map使用场景
- [ ] sync.Pool对象池
- [ ] sync.Pool GC行为

### sync.Map示例

```go
var m sync.Map

// 存储
m.Store("key", "value")

// 加载
v, ok := m.Load("key")

// 加载或存储
actual, loaded := m.LoadOrStore("key", "default")

// 删除
m.Delete("key")

// 遍历
m.Range(func(key, value interface{}) bool {
    fmt.Println(key, value)
    return true  // 继续遍历
})
```

### sync.Pool示例

```go
var pool = sync.Pool{
    New: func() interface{} {
        return &Object{}
    },
}

// 获取对象
obj := pool.Get().(*Object)

// 使用对象...

// 放回池中
pool.Put(obj)
```

---

## 参考资料

- 《Go语言圣经》第九章
- [Go by Example - Mutexes](https://gobyexample.com/mutexes)
- [Go by Example - Atomic](https://gobyexample.com/atomic)
