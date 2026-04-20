# Map高级操作

> Go语言Map高级技巧和原理
>
> **本节要点：** 深入理解 Map 的哈希表实现，掌握扩容机制、并发安全方案（sync.Map vs RWMutex）、性能优化技巧。这是写出高效、安全的键值存储代码的关键。
>
> **初学者提示：** Map 是 Go 中最重要的数据结构之一。关键点：1）Map 是无序的，遍历顺序随机；2）Map 不是并发安全的，多协程同时读写会 panic；3）键类型必须可比较（支持 ==）；4）预分配容量可提升性能。

---

## 目录

- [Map原理](#map原理)
- [并发安全](#并发安全)
- [性能优化](#性能优化)

---

## Map原理

### 数据结构

```go
// runtime/map.go
type hmap struct {
    count     int              // 元素数量
    flags     uint8
    B         uint8            // 桶数量 = 2^B
    noverflow uint16           // 溢出桶数量
    hash0     uint32           // 哈希种子
    
    buckets    unsafe.Pointer  // 桶数组
    oldbuckets unsafe.Pointer  // 扩容时的旧桶
    nevacuate  uintptr         // 迁移进度
    
    extra *mapextra            // 溢出桶
}

type bmap struct {
    tophash [bucketCnt]uint8  // 每个桶8个元素
    // 后面紧跟keys和values
}
```

### 结构图解

```
hmap:
┌─────────────────────────────────┐
│ count=5, B=2                    │
│ buckets ─────────────────────┐  │
└──────────────────────────────│──┘
                               ▼
        ┌──────────┬──────────┬──────────┬──────────┐
buckets │  bucket  │  bucket  │  bucket  │  bucket  │
        │  (0-7)   │  (8-15)  │  (16-23) │  (24-31) │
        └────┬─────┴──────────┴──────────┴──────────┘
             │
             ▼ overflow
        ┌──────────┐
        │  bucket  │
        └──────────┘

每个bucket:
┌─────────────────────────────┐
│ tophash[8] │ keys[8] │ values[8] │
└─────────────────────────────┘
```

### 扩容机制

```
扩容条件：
1. 负载因子 > 6.5（元素数/桶数）
2. 溢出桶过多

扩容过程：
1. 等量扩容：桶数不变，整理溢出桶
2. 增量扩容：桶数翻倍，渐进迁移

迁移：
┌───────────┐      ┌───────────┐
│ oldbuckets│      │  buckets  │
└─────┬─────┘      └─────┬─────┘
      │                  │
      └──── 迁移 ────────┘
          (渐进式)
```

---

## 并发安全

### 问题：并发读写

```go
// 危险：并发写panic
m := make(map[int]int)

go func() {
    m[1] = 1  // panic: concurrent map writes
}()

go func() {
    m[2] = 2
}()
```

### 解决方案1：互斥锁

```go
type SafeMap struct {
    mu sync.RWMutex
    m  map[string]int
}

func (sm *SafeMap) Get(key string) (int, bool) {
    sm.mu.RLock()
    defer sm.mu.RUnlock()
    v, ok := sm.m[key]
    return v, ok
}

func (sm *SafeMap) Set(key string, value int) {
    sm.mu.Lock()
    defer sm.mu.Unlock()
    sm.m[key] = value
}
```

### 解决方案2：sync.Map

```go
var m sync.Map

// 存储
m.Store("key", "value")

// 读取
v, ok := m.Load("key")

// 删除
m.Delete("key")

// 遍历
m.Range(func(key, value interface{}) bool {
    fmt.Println(key, value)
    return true
})

// 加载或存储
actual, loaded := m.LoadOrStore("key", "value")
```

### sync.Map原理

```
sync.Map结构：
┌─────────────────────────────────┐
│           sync.Map              │
├─────────────────┬───────────────┤
│     read        │     dirty     │
│   (atomic)      │   (mutex)     │
├─────────────────┼───────────────┤
│ key → *entry    │ key → *entry  │
└─────────────────┴───────────────┘

读取流程：
1. 从read读取（无锁）
2. miss则加锁从dirty读取
3. miss达到阈值，dirty→read

写入流程：
1. 加锁
2. 写入dirty
3. read存在则更新entry
```

---

## 性能优化

### 预分配容量

```go
// 慢：多次扩容
m := make(map[int]int)
for i := 0; i < 10000; i++ {
    m[i] = i
}

// 快：预分配
m := make(map[int]int, 10000)
for i := 0; i < 10000; i++ {
    m[i] = i
}
```

### 选择合适的Key类型

```go
// 快：小整数、短字符串
m := make(map[int]int)
m := make(map[string]int)

// 慢：大结构体、长字符串
type BigKey struct {
    Data [100]byte
}
m := make(map[BigKey]int)
```

### 避免值类型过大

```go
// 慢：大值复制
type BigValue struct {
    Data [1024]byte
}
m := make(map[int]BigValue)

// 快：使用指针
m := make(map[int]*BigValue)
```

---

## 学习清单

- [ ] 理解Map底层结构
- [ ] 理解扩容机制
- [ ] 掌握并发安全方案
- [ ] 掌握性能优化技巧

---

## 参考资料

- [runtime/map.go](https://go.dev/src/runtime/map.go)
- [sync.Map](https://pkg.go.dev/sync#Map)
