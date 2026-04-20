# Map

> Go语言的Map：键值对的无序集合
>
> **什么是 Map？** Map 是键值对（key-value）的无序集合，也叫字典、哈希表、关联数组。每个键唯一对应一个值，通过键可以快速查找值。你可以把 Map 想象成一个电话簿——姓名（键）对应电话号码（值），通过姓名快速找到电话。
>
> **Map 的特点：** 1) 键必须可比较（支持 `==` 操作），所以切片、Map、函数不能作为键；2) Map 是无序的，每次遍历顺序可能不同；3) Map 不是并发安全的，多个 Goroutine 同时读写会 panic。Map 的零值是 nil，必须用 `make()` 初始化后才能使用。

---

## 目录

- [Map基础](#map基础)
- [Map操作](#map操作)
- [Map遍历](#map遍历)
- [Map与并发](#map与并发)
- [实现原理](#实现原理)
- [性能优化](#性能优化)

---

## Map基础

### 声明与创建

```go
// 声明（nil map，不能直接使用）
var m map[string]int

// make 创建
m := make(map[string]int)
m := make(map[string]int, 100)  // 预分配容量

// 字面量
m := map[string]int{
    "a": 1,
    "b": 2,
    "c": 3,
}

// 空map
m := map[string]int{}
```

### Map类型

```go
// 键类型必须是可比较的
map[string]int           // string -> int
map[int]string           // int -> string
map[string]struct{}      // 集合
map[string][]int         // string -> 切片
map[string]map[string]int // 嵌套map
```

### 键类型限制

```go
// 有效键类型
map[string]int           // OK
map[int]string           // OK
map[[3]int]string        // OK（数组可比较）

// 无效键类型
// map[[]int]string      // 错误：切片不可比较
// map[func()]string     // 错误：函数不可比较
// map[map[string]int]string  // 错误：map不可比较
```

---

## Map操作

### 增删改查

```go
m := make(map[string]int)

// 添加/修改
m["a"] = 1
m["b"] = 2
m["a"] = 10  // 修改

// 查询
v := m["a"]    // 10
v := m["x"]    // 0（不存在的键返回零值）

// 安全查询
v, ok := m["a"]
if ok {
    fmt.Println("存在:", v)
}

v, ok := m["x"]
if !ok {
    fmt.Println("不存在")
}

// 删除
delete(m, "a")
delete(m, "x")  // 不存在的键不报错

// 长度
fmt.Println(len(m))
```

### 零值问题

```go
m := map[string]int{}

v := m["x"]  // 0（零值）
// 无法区分"不存在"和"值为零"

// 使用 ok 判断
if v, ok := m["x"]; ok {
    // 存在
} else {
    // 不存在
}

// 指针值
m := map[string]*int{}
if p, ok := m["x"]; ok && p != nil {
    fmt.Println(*p)
}
```

### 批量操作

```go
// 批量添加
m := map[string]int{
    "a": 1,
    "b": 2,
}

// 清空
for k := range m {
    delete(m, k)
}

// 或重新创建
m = make(map[string]int)
```

---

## Map遍历

### range遍历

```go
m := map[string]int{
    "a": 1,
    "b": 2,
    "c": 3,
}

// 遍历键值
for k, v := range m {
    fmt.Println(k, v)
}

// 仅遍历键
for k := range m {
    fmt.Println(k)
}

// 仅遍历值
for _, v := range m {
    fmt.Println(v)
}
```

### 遍历顺序

```go
// Map遍历顺序是随机的！
m := map[string]int{"a": 1, "b": 2, "c": 3}

for k := range m {
    fmt.Println(k)  // 顺序随机
}

// 有序遍历
keys := make([]string, 0, len(m))
for k := range m {
    keys = append(keys, k)
}
sort.Strings(keys)
for _, k := range keys {
    fmt.Println(k, m[k])
}
```

### 遍历时修改

```go
// 遍历过程中可以删除
for k := range m {
    if k == "a" {
        delete(m, k)
    }
}

// 遍历过程中添加可能导致不可预测结果
for k, v := range m {
    m["new"] = 100  // 不推荐
}
```

---

## Map与并发

### 并发问题

```go
// 并发读写会 panic
var m = make(map[int]int)

go func() {
    m[1] = 1  // 写
}()

go func() {
    _ = m[1]  // 读
}()

// fatal error: concurrent map read and map write
```

### sync.RWMutex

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

func (sm *SafeMap) Delete(key string) {
    sm.mu.Lock()
    defer sm.mu.Unlock()
    delete(sm.m, key)
}
```

### sync.Map

```go
var m sync.Map

// 存储
m.Store("a", 1)
m.Store("b", 2)

// 读取
v, ok := m.Load("a")
if ok {
    fmt.Println(v.(int))
}

// 删除
m.Delete("a")

// 遍历
m.Range(func(key, value interface{}) bool {
    fmt.Println(key, value)
    return true  // 继续遍历
})

// LoadOrStore：存在则返回，不存在则存储
actual, loaded := m.LoadOrStore("c", 3)
```

### sync.Map vs RWMutex

| 特性 | sync.RWMutex | sync.Map |
|------|--------------|----------|
| 类型安全 | 编译时检查 | 运行时断言 |
| 适用场景 | 读写都频繁 | 读多写少 |
| 内存开销 | 低 | 较高 |
| 性能 | 写多时更好 | 读多时更好 |

---

## 实现原理

### 底层结构

```go
// 简化的结构
type hmap struct {
    count     int           // 元素数量
    flags     uint8
    B         uint8         // 桶数量 = 2^B
    hash0     uint32        // 哈希种子
    buckets   unsafe.Pointer // 桶数组
    oldbuckets unsafe.Pointer // 扩容时的旧桶
    nevacuate uintptr        // 扩容进度
}
```

### 哈希冲突

```go
// 每个桶存储8个键值对
type bmap struct {
    tophash [8]uint8  // 高8位哈希值
    // 后面跟随键值对
    // 溢出桶指针
}
```

### 扩容机制

```go
// 扩容条件：
// 1. 负载因子 > 6.5
// 2. 溢出桶过多

// 等量扩容：整理溢出桶
// 增量扩容：桶数量翻倍

// 扩容是渐进式的，在每次操作时迁移部分桶
```

---

## 性能优化

### 预分配容量

```go
// 不推荐
m := make(map[int]int)
for i := 0; i < 10000; i++ {
    m[i] = i
}

// 推荐
m := make(map[int]int, 10000)
```

### 键类型选择

```go
// 小类型键更快
map[int]int        // 快
map[string]int     // 较慢（字符串比较）

// 使用 int 比 string 快
// 但选择合适的语义更重要的
```

### 避免大Value

```go
// 大Value复制开销大
type BigStruct struct {
    data [1000]int
}

m := map[int]BigStruct{}  // 复制开销大

// 使用指针
m := map[int]*BigStruct{}  // 推荐
```

### 使用指针Value

```go
// 需要修改Value时
m := map[int]*Data{}

if p, ok := m[id]; ok {
    p.Field = newValue  // 直接修改
}

// 而不是
m := map[int]Data{}
if d, ok := m[id]; ok {
    d.Field = newValue
    m[id] = d  // 需要重新赋值
}
```

---

## 学习清单

- [ ] 掌握Map的创建和操作
- [ ] 理解零值和安全查询
- [ ] 理解Map遍历的随机性
- [ ] 掌握并发安全的Map实现
- [ ] 了解Map的底层实现
- [ ] 掌握Map的性能优化

---

## 参考资料

- 《Go语言圣经》第四章
- [Go map实现原理](https://sourcegraph.com/github.com/golang/go/-/blob/src/runtime/map.go)
