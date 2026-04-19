# 并发安全

> Go语言并发安全和同步原语详解

---

## 目录

- [竞态条件检测](#竞态条件检测)
- [互斥锁原理](#互斥锁原理)
- [读写锁原理](#读写锁原理)
- [原子操作原理](#原子操作原理)
- [并发安全容器](#并发安全容器)

---

## 竞态条件检测

### 什么是竞态条件

```
竞态条件：多个goroutine并发访问共享变量，
且至少有一个是写操作，导致结果不确定。

示例：
Goroutine 1: counter++ (读-改-写)
Goroutine 2: counter++ (读-改-写)

可能的执行顺序：
1. G1读取counter=0
2. G2读取counter=0
3. G1写入counter=1
4. G2写入counter=1
结果: counter=1，期望值2
```

### 检测方法

```bash
# 运行时检测
go run -race main.go

# 测试时检测
go test -race ./...

# 编译时检测
go build -race
```

### 检测报告

```
==================
WARNING: DATA RACE
Write at 0x00c0000b2008 by goroutine 8:
  main.increment()
      /path/main.go:10 +0x4d

Previous read at 0x00c0000b2008 by goroutine 7:
  main.main.func1()
      /path/main.go:16 +0x39
==================
```

---

## 互斥锁原理

### sync.Mutex结构

```go
type Mutex struct {
    state int32  // 锁状态
    sema  uint32 // 信号量
}

// state的位含义
// 最低位: 是否锁定
// 第2位: 是否被唤醒
// 第3位: 是否处于饥饿模式
// 其他位: 等待者数量
```

### 锁状态图解

```
正常模式：
┌─────────┐                      ┌─────────┐
│ Goroutine│ ──── 抢占 ────▶    │  Lock   │
└─────────┘                      └─────────┘
     │                                │
     │         ┌─────────┐            │
     └───────▶ │ 等待队列 │ ◀──────────┘
               └─────────┘

饥饿模式：
┌─────────┐     直接获取      ┌─────────┐
│ 等待者1 │ ──────────────▶  │  Lock   │
└─────────┘                   └─────────┘
     │
     ▼
┌─────────┐
│ 等待者2 │
└─────────┘
```

### 加锁流程

```go
// 简化的加锁逻辑
func (m *Mutex) Lock() {
    // 快速路径：尝试CAS
    if atomic.CompareAndSwapInt32(&m.state, 0, mutexLocked) {
        return
    }
    
    // 慢速路径
    m.lockSlow()
}

func (m *Mutex) lockSlow() {
    for {
        old := m.state
        new := old | mutexLocked
        
        // 如果已锁定，加入等待
        if old&mutexLocked != 0 {
            new = old + mutexWaiterShift
        }
        
        if atomic.CompareAndSwapInt32(&m.state, old, new) {
            if old&mutexLocked == 0 {
                return // 获取锁成功
            }
            // 等待唤醒
            runtime.SemacquireMutex(&m.sema, ...)
        }
    }
}
```

---

## 读写锁原理

### sync.RWMutex结构

```go
type RWMutex struct {
    w           Mutex  // 写锁
    writerSem   uint32 // 写者信号量
    readerSem   uint32 // 读者信号量
    readerCount int32  // 读者计数
    readerWait  int32  // 写者等待读者数
}
```

### 读写锁状态图解

```
读锁获取：
                 readerCount++
                      │
┌─────────┐           ▼           ┌─────────┐
│ Reader  │ ──── ───────────────▶ │  读操作  │
└─────────┘                       └─────────┘
                      │
                 readerCount--

写锁获取：
                 获取w锁
                      │
┌─────────┐           ▼           等待读者完成
│ Writer  │ ──── ───────────────▶ ┌─────────┐
└─────────┘                       │ 写操作  │
                                  └─────────┘
```

### 实现原理

```go
// 读锁
func (rw *RWMutex) RLock() {
    // 增加读者计数
    if atomic.AddInt32(&rw.readerCount, 1) < 0 {
        // 有写者，等待
        runtime.SemacquireMutex(&rw.readerSem, ...)
    }
}

func (rw *RWMutex) RUnlock() {
    // 减少读者计数
    if r := atomic.AddInt32(&rw.readerCount, -1); r < 0 {
        // 有等待的写者，尝试唤醒
        rw.rUnlockSlow(r)
    }
}

// 写锁
func (rw *RWMutex) Lock() {
    // 获取互斥锁
    rw.w.Lock()
    // 禁止新读者
    r := atomic.AddInt32(&rw.readerCount, -rwmutexMaxReaders)
    // 等待现有读者完成
    if r != 0 && atomic.AddInt32(&rw.readerWait, r) != 0 {
        runtime.SemacquireMutex(&rw.writerSem, ...)
    }
}
```

---

## 原子操作原理

### CAS原理

```
Compare And Swap (CAS)：

伪代码：
func CAS(ptr *int, old, new int) bool {
    if *ptr == old {
        *ptr = new
        return true
    }
    return false
}

硬件支持：CPU原子指令
- x86: LOCK CMPXCHG
- ARM: LDREX/STREX
```

### atomic包实现

```go
// 加法
func AddInt32(addr *int32, delta int32) int32 {
    // 底层使用LOCK XADD指令
}

// 比较-交换
func CompareAndSwapInt32(addr *int32, old, new int32) bool {
    // 底层使用LOCK CMPXCHG指令
}

// 加载
func LoadInt32(addr *int32) int32 {
    // 保证原子读取
}

// 存储
func StoreInt32(addr *int32, val int32) {
    // 保证原子写入
}
```

### 自旋锁实现

```go
type SpinLock struct {
    state int32
}

func (l *SpinLock) Lock() {
    for !atomic.CompareAndSwapInt32(&l.state, 0, 1) {
        // 自旋等待
        runtime.Gosched() // 让出CPU
    }
}

func (l *SpinLock) Unlock() {
    atomic.StoreInt32(&l.state, 0)
}
```

---

## 并发安全容器

### sync.Map

```go
// 适用场景：读多写少
var m sync.Map

// 存储
m.Store("key", "value")

// 加载
v, ok := m.Load("key")

// 加载或存储
actual, loaded := m.LoadOrStore("key", "value")

// 删除
m.Delete("key")

// 遍历
m.Range(func(key, value interface{}) bool {
    fmt.Println(key, value)
    return true
})
```

### sync.Map原理

```
结构：
┌─────────────────────────────────────┐
│              sync.Map                │
├─────────────┬───────────────────────┤
│    read     │         dirty          │
│  (atomic)   │      (mutex保护)        │
├─────────────┼───────────────────────┤
│  key-value  │      key-value         │
│  (只读)     │      (可写)             │
└─────────────┴───────────────────────┘

读取流程：
1. 从read读取（无锁）
2. 如果miss，加锁从dirty读取
3. miss达到阈值，将dirty提升为read

写入流程：
1. 加锁
2. 写入dirty
3. 如果dirty为nil，从read复制
```

### 并发切片

```go
type ConcurrentSlice struct {
    sync.RWMutex
    items []interface{}
}

func (cs *ConcurrentSlice) Append(item interface{}) {
    cs.Lock()
    defer cs.Unlock()
    cs.items = append(cs.items, item)
}

func (cs *ConcurrentSlice) Get(index int) (interface{}, bool) {
    cs.RLock()
    defer cs.RUnlock()
    if index < 0 || index >= len(cs.items) {
        return nil, false
    }
    return cs.items[index], true
}
```

---

## 学习清单

- [ ] 掌握竞态条件检测
- [ ] 理解互斥锁原理
- [ ] 理解读写锁原理
- [ ] 理解原子操作原理
- [ ] 掌握sync.Map的使用

---

## 参考资料

- [sync包源码](https://go.dev/src/sync/)
- [Go内存模型](https://go.dev/ref/mem)
