# 泛型基础

> Go语言泛型详解：类型参数、约束和实战
>
> **什么是泛型？** 泛型（Generics）是一种编程范式，允许你编写可以处理多种类型的代码，而不需要为每种类型都写一遍相同的逻辑。想象一下，你写了一个排序函数，如果不使用泛型，你可能需要为 `int`、`float64`、`string` 分别写三个函数；而使用泛型，只需要写一个函数就能处理所有类型。
>
> Go 语言在 1.18 版本（2022年3月）才正式引入泛型，这是因为 Go 团队经过多年思考，希望在不牺牲简洁性的前提下实现泛型。Go 的泛型设计借鉴了其他语言的经验，但保持了 Go 特有的风格——通过类型参数和类型约束来实现，而不是像 C++ 那样的模板元编程。

---

## 目录

- [泛型概述](#泛型概述)
- [泛型函数](#泛型函数)
- [类型约束](#类型约束)
- [泛型类型](#泛型类型)
- [类型推断](#类型推断)
- [实战案例](#实战案例)

---

## 泛型概述

> **本节要点：** 理解泛型的核心思想——把类型当作参数传递。这将帮助你理解为什么需要泛型，以及泛型解决了什么问题。

### 什么是泛型

泛型允许编写**与类型无关**的代码，在编译时确定具体类型。

**通俗理解：** 假设你有一个"盒子"，你希望这个盒子能装任何东西——苹果、书本、手机。如果没有泛型，你需要为每种东西设计一种盒子：苹果盒、书本盒、手机盒。有了泛型，你只需要设计一个"通用盒子"，告诉它你要装什么就行。

```
没有泛型时：                        有泛型时：

┌─────────────┐                    ┌─────────────┐
│ AppleBox    │                    │ Box[T]      │
├─────────────┤                    ├─────────────┤
│ - apple     │                    │ - item T    │
│ + GetApple()│                    │ + Get() T   │
└─────────────┘                    └─────────────┘
┌─────────────┐                          │
│ BookBox     │                          ▼
├─────────────┤           ┌──────────┬──────────┬──────────┐
│ - book      │           │Box[int]  │Box[string]│Box[User]│
│ + GetBook() │           │装整数     │装字符串   │装用户    │
└─────────────┘           └──────────┴──────────┴──────────┘
┌─────────────┐
│ PhoneBox    │           一个泛型类型，多种具体类型
├─────────────┤
│ - phone     │
│ + GetPhone()│
└─────────────┘

需要写 N 个盒子              只需要写 1 个盒子
```

### Go泛型特点

| 特点 | 说明 | 对初学者的意义 |
|------|------|----------------|
| **Go 1.18引入** | 2022年3月发布 | 使用泛型前请确保 Go 版本 ≥ 1.18 |
| **类型参数化** | 类型可以像函数参数一样传递 | 减少重复代码，提高代码复用性 |
| **类型约束** | 限制类型参数的范围 | 在编译时发现类型错误，而非运行时 |
| **编译时实例化** | 具体类型在编译时确定 | 泛型代码性能接近手写的特定类型代码 |

### 基本语法

```go
// 泛型函数：[T any] 是类型参数列表
// T 是类型参数名，any 是约束（表示任意类型）
func Function[T any](x T) T {
    return x
}

// 泛型类型：类型参数跟在类型名后面
type Container[T any] struct {
    Value T
}

// 使用时指定具体类型
result := Function[int](42)        // 显式指定 T 为 int
container := Container[string]{    // 显式指定 T 为 string
    Value: "hello",
}
```

**语法要点：**
- `[T any]` 放在函数名后面、参数列表前面
- `T` 是类型参数的名称，可以任意取名（习惯用 T、K、V 等）
- `any` 是约束，表示 T 可以是任何类型（`any` 是 `interface{}` 的别名）

---

## 泛型函数

> **本节要点：** 学会编写和调用泛型函数，理解类型参数如何工作。

### 基本语法

```go
// 类型参数列表在函数名后的方括号中
// [T any] 表示 T 可以是任意类型
func Print[T any](s []T) {
    for _, v := range s {
        fmt.Println(v)
    }
}

func main() {
    // 方式1：显式指定类型（更清晰）
    Print[int]([]int{1, 2, 3})
    
    // 方式2：类型推断（更简洁，推荐）
    Print([]string{"a", "b"})  // 编译器自动推断 T 为 string
}
```

**调用方式对比：**

```
显式指定类型：                    类型推断：
Print[int]([]int{1, 2, 3})        Print([]int{1, 2, 3})
     ↓                                  ↓
告诉编译器 T 是 int              编译器根据参数推断 T 是 int
```

### 多类型参数

```go
// 可以有多个类型参数，用逗号分隔
// K 用于键，V 用于值
func Pair[K, V any](key K, value V) map[K]V {
    return map[K]V{key: value}
}

func main() {
    // 创建一个 string -> int 的键值对
    m := Pair[string, int]("age", 18)
    fmt.Println(m)  // map[age:18]
    
    // 创建一个 int -> string 的键值对
    m2 := Pair[int, string](1, "one")
    fmt.Println(m2)  // map[1:one]
}
```

**常见多类型参数命名约定：**

| 命名 | 含义 | 示例 |
|------|------|------|
| `T` | 通用类型参数 | `func Print[T any](s []T)` |
| `K, V` | 键和值 | `type Map[K comparable, V any]` |
| `T1, T2` | 多个通用类型 | `func Convert[T1, T2 any](x T1) T2` |
| `E` | 元素类型 | `func Contains[E comparable](s []E, e E) bool` |

### 泛型方法

> **注意：** 方法不支持额外的类型参数，只能使用类型声明时定义的类型参数。

```go
// 泛型类型定义
type Container[T any] struct {
    Value T
}

// 方法使用类型声明的类型参数 T
// 这是允许的：方法的接收者使用了 T
func (c Container[T]) Get() T {
    return c.Value
}

func (c *Container[T]) Set(v T) {
    c.Value = v
}

// ❌ 错误示例：方法不能有自己的类型参数
// func (c Container[T]) Map[U any](f func(T) U) Container[U] { ... }
// 这在 Go 中是不允许的

func main() {
    // 创建一个存储 int 的容器
    c := Container[int]{Value: 42}
    fmt.Println(c.Get())  // 42
    
    c.Set(100)
    fmt.Println(c.Get())  // 100
}
```

---

## 类型约束

> **本节要点：** 理解类型约束的作用——限制类型参数的范围，让编译器知道 T 能做什么操作。

### 为什么需要约束？

```go
// ❌ 这段代码会编译错误！
func Min[T any](a, b T) T {
    if a < b {  // 错误：any 类型不支持 < 操作
        return a
    }
    return b
}
```

**问题分析：** `any` 约束表示 T 可以是任何类型，但不是所有类型都支持 `<` 比较。比如 `struct{}` 就不能比较大小。编译器不知道 T 能做什么，所以拒绝编译。

### any约束

```go
// any 是 interface{} 的别名，表示任意类型
// 使用 any 约束时，只能做任何类型都能做的操作
func Print[T any](s []T) {
    for _, v := range s {
        // 只能做以下操作：
        // 1. 赋值
        // 2. 作为参数传递
        // 3. 取地址
        // 4. 转换为 interface{}
        fmt.Println(v)  // fmt.Println 接受 interface{}
    }
}
```

**any 能做什么？**
- ✅ 赋值、传参
- ✅ 转换为 `interface{}`
- ✅ 取地址
- ❌ 比较（除了 `==` 和 `!=`）
- ❌ 算术运算
- ❌ 索引访问

### 类型集约束

```go
// 使用 | (或) 组合多个类型
// Number 约束表示 T 只能是 int、int64 或 float64
type Number interface {
    int | int64 | float64
}

// 现在 Sum 函数可以正常工作了
// 因为 int、int64、float64 都支持 + 和 += 操作
func Sum[T Number](s []T) T {
    var total T
    for _, v := range s {
        total += v  // ✅ 编译通过：Number 类型支持 +
    }
    return total
}

func main() {
    fmt.Println(Sum([]int{1, 2, 3}))           // 6
    fmt.Println(Sum([]float64{1.5, 2.5}))      // 4
    // Sum([]string{"a", "b"})  // ❌ 编译错误：string 不在 Number 约束中
}
```

### constraints包

Go 官方提供了 `golang.org/x/exp/constraints` 包，包含常用约束：

```go
import "golang.org/x/exp/constraints"

// Ordered: 支持 < > <= >= 比较的类型
// 包括: int, int8, int16, int32, int64, uint, uint8, uint16, uint32, uint64, float32, float64, string
func Min[T constraints.Ordered](a, b T) T {
    if a < b {
        return a
    }
    return b
}

// Signed: 有符号整数 (int, int8, int16, int32, int64)
// Unsigned: 无符号整数 (uint, uint8, uint16, uint32, uint64)
// Integer: 所有整数 = Signed | Unsigned
// Float: 浮点数 (float32, float64)
// Complex: 复数 (complex64, complex128)
```

**常用约束速查表：**

| 约束 | 包含类型 | 典型用途 |
|------|----------|----------|
| `any` | 所有类型 | 通用容器、打印函数 |
| `comparable` | 支持 `==` `!=` 的类型 | Map 的键 |
| `constraints.Ordered` | 支持 `<` `>` 的类型 | 排序、求最值 |
| `constraints.Integer` | 所有整数类型 | 数值计算 |
| `constraints.Float` | 浮点数类型 | 科学计算 |

### 自定义约束

```go
// 方式1：方法约束（类似普通接口）
// 要求 T 必须有 String() 方法
type Stringer interface {
    String() string
}

func PrintString[T Stringer](s T) {
    fmt.Println(s.String())
}

// 方式2：联合类型（多个类型的集合）
type Number interface {
    int | int64 | float32 | float64
}

// 方式3：近似类型（~ 表示底层类型匹配）
// ~int 表示"底层类型是 int 的所有类型"
type SignedInteger interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64
}

// 这有什么用？看下面的例子：
type MyInt int  // MyInt 的底层类型是 int

func Double[T ~int](x T) T {
    return x + x
}

func main() {
    var i int = 5
    var mi MyInt = 5
    
    fmt.Println(Double(i))   // ✅ 可以：int 满足 ~int
    fmt.Println(Double(mi))  // ✅ 可以：MyInt 底层是 int，满足 ~int
    
    // 如果约束是 int 而非 ~int：
    // Double(mi) 会编译错误，因为 MyInt ≠ int
}
```

**约束组合示例：**

```go
// 组合多个约束
// 要求 T 既要是整数，又要有 String() 方法
type PrintableInteger interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64
    String() string
}

// 也可以内嵌其他约束
type Signed interface {
    ~int | ~int32 | ~int64
}

type Unsigned interface {
    ~uint | ~uint32 | ~uint64
}

type Integer interface {
    Signed | Unsigned
}
```

### 约束字面量

```go
// 可以在函数中直接写约束，不用单独定义
func Print[T ~int | ~float64](x T) {
    fmt.Println(x)
}

// 复杂约束的内联写法
func Process[T interface {
    ~int | ~float64    // 类型约束
    String() string    // 方法约束
}](x T) {
    fmt.Println(x.String())
}
```

---

## 泛型类型

> **本节要点：** 学会定义泛型结构体、切片、Map 和接口，理解它们与普通类型的区别。

### 泛型结构体

```go
// 泛型栈：后进先出（LIFO）的数据结构
type Stack[T any] struct {
    elements []T
}

// 构造函数也需要是泛型的
func NewStack[T any]() *Stack[T] {
    return &Stack[T]{
        elements: make([]T, 0),
    }
}

// 方法使用类型参数 T
func (s *Stack[T]) Push(v T) {
    s.elements = append(s.elements, v)
}

func (s *Stack[T]) Pop() (T, bool) {
    if len(s.elements) == 0 {
        var zero T      // T 的零值
        return zero, false
    }
    v := s.elements[len(s.elements)-1]
    s.elements = s.elements[:len(s.elements)-1]
    return v, true
}

func (s *Stack[T]) Len() int {
    return len(s.elements)
}

func main() {
    // 创建一个存储 int 的栈
    intStack := NewStack[int]()
    intStack.Push(1)
    intStack.Push(2)
    v, _ := intStack.Pop()
    fmt.Println(v)  // 2
    
    // 创建一个存储 string 的栈
    strStack := NewStack[string]()
    strStack.Push("hello")
    strStack.Push("world")
    s, _ := strStack.Pop()
    fmt.Println(s)  // world
}
```

**零值技巧：**
```go
var zero T  // 获取 T 类型的零值
// int 的零值是 0
// string 的零值是 ""
// 指针的零值是 nil
// 结构体的零值是所有字段为零值的结构体
```

### 泛型切片

```go
// 给切片类型添加方法
type Vector[T any] []T

func (v Vector[T]) Len() int {
    return len(v)
}

func (v Vector[T]) Get(i int) (T, bool) {
    if i < 0 || i >= len(v) {
        var zero T
        return zero, false
    }
    return v[i], true
}

func (v *Vector[T]) Append(items ...T) {
    *v = append(*v, items...)
}

func main() {
    v := Vector[int]{1, 2, 3}
    v.Append(4, 5)
    fmt.Println(v)  // [1 2 3 4 5]
    
    if val, ok := v.Get(2); ok {
        fmt.Println(val)  // 3
    }
}
```

### 泛型Map

```go
// K 必须是 comparable（支持 == 和 !=），因为 Map 的键需要比较
type Map[K comparable, V any] map[K]V

func (m Map[K, V]) Get(key K) (V, bool) {
    v, ok := m[key]
    return v, ok
}

func (m Map[K, V]) Set(key K, value V) {
    m[key] = value
}

func (m Map[K, V]) Delete(key K) {
    delete(m, key)
}

func main() {
    m := make(Map[string, int])
    m.Set("one", 1)
    m.Set("two", 2)
    
    if v, ok := m.Get("one"); ok {
        fmt.Println(v)  // 1
    }
}
```

### 泛型接口

```go
// 泛型接口定义
type Processor[T any] interface {
    Process(T) T
}

// 实现 Processor[int]
type Doubler struct{}

func (d Doubler) Process(x int) int {
    return x * 2
}

// 实现 Processor[string]
type UpperCaser struct{}

func (u UpperCaser) Process(s string) string {
    return strings.ToUpper(s)
}

// 使用泛型接口作为参数
func Apply[T any](p Processor[T], v T) T {
    return p.Process(v)
}

func main() {
    d := Doubler{}
    fmt.Println(Apply(d, 5))  // 10
    
    u := UpperCaser{}
    fmt.Println(Apply(u, "hello"))  // HELLO
}
```

---

## 类型推断

> **本节要点：** Go 编译器可以自动推断类型参数，让你写更简洁的代码。

### 函数参数推断

```go
func Min[T constraints.Ordered](a, b T) T {
    if a < b {
        return a
    }
    return b
}

func main() {
    // 编译器根据参数推断 T 的类型
    m1 := Min(1, 2)        // 推断 T = int
    m2 := Min(1.0, 2.0)    // 推断 T = float64
    m3 := Min("a", "b")    // 推断 T = string
    
    // 等价于显式指定：
    // m1 := Min[int](1, 2)
    // m2 := Min[float64](1.0, 2.0)
    // m3 := Min[string]("a", "b")
}
```

**推断规则：**
```
Min(1, 2) 的推断过程：
1. 参数 1 是 int 类型
2. 参数 2 是 int 类型
3. T 约束是 Ordered，int 满足 Ordered
4. 推断 T = int ✅

Min(1, 2.0) 会怎样？
1. 参数 1 是 int 类型
2. 参数 2 是 float64 类型
3. int ≠ float64，无法统一推断
4. 编译错误！需要显式指定 Min[float64](1, 2.0)
```

### 约束推断

```go
// Map 函数：将 []T 转换为 []U
func Map[T, U any](s []T, f func(T) U) []U {
    result := make([]U, len(s))
    for i, v := range s {
        result[i] = f(v)
    }
    return result
}

func main() {
    // 编译器如何推断 U？
    nums := Map([]string{"a", "bb", "ccc"}, func(s string) int {
        return len(s)
    })
    
    // 推断过程：
    // 1. 参数 []string{"a", "bb", "ccc"} → T = string
    // 2. 函数参数 func(s string) int → 返回值是 int
    // 3. f 的返回值类型决定 U = int
    // 4. 结果类型是 []int
    
    fmt.Println(nums)  // [1 2 3]
}
```

### 显式指定类型

某些情况下必须显式指定类型：

```go
// 情况1：参数类型不匹配
result := Min(1, 2.5)          // ❌ 编译错误：int 和 float64 不匹配
result := Min[float64](1, 2.5) // ✅ 显式指定：int 自动转为 float64

// 情况2：没有参数或参数类型对推断无帮助
func New[T any]() T {
    var zero T
    return zero
}

v := New()        // ❌ 编译错误：无法推断 T
v := New[int]()   // ✅ 显式指定

// 情况3：想要不同的类型
func Identity[T any](x T) T { return x }

i := Identity(42)         // 返回 int
i := Identity[int64](42)  // 返回 int64，42 自动转为 int64
```

---

## 实战案例

> **本节要点：** 通过实际案例理解泛型的应用场景。

### 泛型容器

```go
// 泛型链表
type List[T any] struct {
    head, tail *element[T]
}

type element[T any] struct {
    value T
    next  *element[T]
}

func (l *List[T]) Push(v T) {
    e := &element[T]{value: v}
    if l.tail == nil {
        l.head = e
        l.tail = e
    } else {
        l.tail.next = e
        l.tail = e
    }
}

func (l *List[T]) All() []T {
    var result []T
    for e := l.head; e != nil; e = e.next {
        result = append(result, e.value)
    }
    return result
}

func main() {
    list := &List[int]{}
    list.Push(1)
    list.Push(2)
    list.Push(3)
    fmt.Println(list.All())  // [1 2 3]
}
```

### 泛型函数式编程

```go
// Map：对每个元素应用函数
func Map[T, U any](s []T, f func(T) U) []U {
    result := make([]U, len(s))
    for i, v := range s {
        result[i] = f(v)
    }
    return result
}

// Filter：筛选满足条件的元素
func Filter[T any](s []T, pred func(T) bool) []T {
    result := make([]T, 0)
    for _, v := range s {
        if pred(v) {
            result = append(result, v)
        }
    }
    return result
}

// Reduce：将切片归约为单个值
func Reduce[T, U any](s []T, init U, f func(U, T) U) U {
    result := init
    for _, v := range s {
        result = f(result, v)
    }
    return result
}

func main() {
    nums := []int{1, 2, 3, 4, 5}
    
    // Map：每个元素翻倍
    doubled := Map(nums, func(x int) int { return x * 2 })
    fmt.Println(doubled)  // [2 4 6 8 10]
    
    // Filter：筛选偶数
    evens := Filter(nums, func(x int) bool { return x%2 == 0 })
    fmt.Println(evens)  // [2 4]
    
    // Reduce：求和
    sum := Reduce(nums, 0, func(acc, x int) int { return acc + x })
    fmt.Println(sum)  // 15
    
    // 链式调用：筛选偶数 → 翻倍 → 求和
    result := Reduce(
        Map(
            Filter(nums, func(x int) bool { return x%2 == 0 }),
            func(x int) int { return x * 2 },
        ),
        0,
        func(acc, x int) int { return acc + x },
    )
    fmt.Println(result)  // (2 + 4) * 2 = 12
}
```

### 泛型缓存

```go
// 线程安全的泛型缓存
type Cache[K comparable, V any] struct {
    data map[K]V
    mu   sync.RWMutex
}

func NewCache[K comparable, V any]() *Cache[K, V] {
    return &Cache[K, V]{
        data: make(map[K]V),
    }
}

func (c *Cache[K, V]) Get(key K) (V, bool) {
    c.mu.RLock()         // 读锁
    defer c.mu.RUnlock()
    v, ok := c.data[key]
    return v, ok
}

func (c *Cache[K, V]) Set(key K, value V) {
    c.mu.Lock()          // 写锁
    defer c.mu.Unlock()
    c.data[key] = value
}

func (c *Cache[K, V]) Delete(key K) {
    c.mu.Lock()
    defer c.mu.Unlock()
    delete(c.data, key)
}

func main() {
    // 用户缓存：string -> User
    userCache := NewCache[string, User]()
    userCache.Set("user1", User{Name: "Alice", Age: 30})
    
    // 计数器缓存：string -> int
    counterCache := NewCache[string, int]()
    counterCache.Set("visits", 100)
    
    if count, ok := counterCache.Get("visits"); ok {
        fmt.Println("Visits:", count)  // Visits: 100
    }
}
```

---

## 泛型 vs interface{}：如何选择？

> **初学者常见疑问：** 既然有 `interface{}`，为什么还需要泛型？

```go
// 使用 interface{}（泛型之前的方式）
func PrintAllinterface{}(s []interface{}) {
    for _, v := range s {
        fmt.Println(v)
    }
}

// 使用泛型
func PrintAll[T any](s []T) {
    for _, v := range s {
        fmt.Println(v)
    }
}

func main() {
    nums := []int{1, 2, 3}
    
    // 使用 interface{}：需要手动转换每个元素
    // PrintAllinterface{}(nums)  // ❌ 编译错误
    PrintAllinterface{}([]interface{}{1, 2, 3})  // 麻烦！
    
    // 使用泛型：直接传入
    PrintAll(nums)  // ✅ 简洁！
}
```

**对比总结：**

| 特性 | `interface{}` | 泛型 |
|------|---------------|------|
| 类型安全 | ❌ 运行时检查 | ✅ 编译时检查 |
| 性能 | 有装箱/拆箱开销 | 无额外开销 |
| 代码清晰度 | 需要类型断言 | 直接使用 |
| 使用场景 | 动态类型、JSON 等 | 类型安全的容器、算法 |

---

## 学习清单

> **自测：** 完成以下任务，检验你对泛型的掌握程度。

- [ ] **理解泛型的概念和语法** —— 能解释什么是类型参数化
- [ ] **掌握泛型函数的编写** —— 能写出 `Min`、`Max`、`Contains` 等泛型函数
- [ ] **掌握类型约束的定义** —— 能使用 `any`、`comparable`、`constraints.Ordered` 等约束
- [ ] **掌握泛型类型的使用** —— 能实现泛型栈、队列等数据结构
- [ ] **了解类型推断机制** —— 知道什么时候可以省略类型参数
- [ ] **掌握泛型的实际应用** —— 能在项目中识别泛型的使用场景

---

## 参考资料

- [Go泛型教程](https://go.dev/doc/tutorial/generics) - 官方入门教程
- [Go泛型提案](https://go.googlesource.com/proposal/+/refs/heads/master/design/43651-type-parameters.md) - 设计文档
- [constraints包](https://pkg.go.dev/golang.org/x/exp/constraints) - 官方约束库
- [Go by Example: Generics](https://gobyexample.com/generics) - 代码示例
