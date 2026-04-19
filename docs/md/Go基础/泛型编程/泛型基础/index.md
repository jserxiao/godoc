# 泛型基础

> Go语言泛型详解：类型参数、约束和实战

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

### 什么是泛型

泛型允许编写**与类型无关**的代码，在编译时确定具体类型。

### Go泛型特点

- Go 1.18引入
- 类型参数化
- 类型约束
- 编译时实例化

### 基本语法

```go
// 泛型函数
func Function[T any](x T) T {
    return x
}

// 泛型类型
type Type[T any] struct {
    Value T
}
```

---

## 泛型函数

### 基本语法

```go
// 类型参数列表在函数名后的方括号中
func Print[T any](s []T) {
    for _, v := range s {
        fmt.Println(v)
    }
}

// 调用
Print[int]([]int{1, 2, 3})  // 显式指定类型
Print([]string{"a", "b"})   // 类型推断
```

### 多类型参数

```go
// 多个类型参数
func Pair[K, V any](key K, value V) struct{ K K; V V } {
    return struct{ K K; V V }{key, value}
}

p := Pair[string, int]("age", 18)
```

### 泛型方法

```go
type Container[T any] struct {
    Value T
}

// 方法不支持额外的类型参数
// 只能使用类型声明的类型参数
func (c Container[T]) Get() T {
    return c.Value
}

func (c *Container[T]) Set(v T) {
    c.Value = v
}
```

---

## 类型约束

### any约束

```go
// any 是 interface{} 的别名
func Print[T any](s []T) {
    for _, v := range s {
        fmt.Println(v)
    }
}
```

### 类型集约束

```go
// 只允许特定类型
type Number interface {
    int | int64 | float64
}

func Sum[T Number](s []T) T {
    var total T
    for _, v := range s {
        total += v
    }
    return total
}
```

### constraints包

```go
import "golang.org/x/exp/constraints"

// Ordered: 支持比较的类型
func Min[T constraints.Ordered](a, b T) T {
    if a < b {
        return a
    }
    return b
}

// Signed: 有符号整数
// Unsigned: 无符号整数
// Integer: 所有整数
// Float: 浮点数
// Complex: 复数
// Ordered: 可比较大小的类型
```

### 自定义约束

```go
// 约束接口
type Stringer interface {
    String() string
}

func PrintString[T Stringer](s T) {
    fmt.Println(s.String())
}

// 联合类型
type Number interface {
    int | int64 | float32 | float64
}

// 近似类型（允许底层类型匹配）
type Number interface {
    ~int | ~int64 | ~float32 | ~float64
}
```

### 约束字面量

```go
// 内联约束
func Print[T ~int | ~float64](x T) {
    fmt.Println(x)
}

// 复杂约束
func Process[T interface {
    ~int | ~float64
    String() string
}](x T) {
    fmt.Println(x.String())
}
```

---

## 泛型类型

### 泛型结构体

```go
type Stack[T any] struct {
    elements []T
}

func NewStack[T any]() *Stack[T] {
    return &Stack[T]{
        elements: make([]T, 0),
    }
}

func (s *Stack[T]) Push(v T) {
    s.elements = append(s.elements, v)
}

func (s *Stack[T]) Pop() (T, bool) {
    if len(s.elements) == 0 {
        var zero T
        return zero, false
    }
    v := s.elements[len(s.elements)-1]
    s.elements = s.elements[:len(s.elements)-1]
    return v, true
}
```

### 泛型切片

```go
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
```

### 泛型Map

```go
type Map[K comparable, V any] map[K]V

func (m Map[K, V]) Get(key K) (V, bool) {
    v, ok := m[key]
    return v, ok
}

func (m Map[K, V]) Set(key K, value V) {
    m[key] = value
}
```

### 泛型接口

```go
// 泛型接口
type Processor[T any] interface {
    Process(T) T
}

// 实现
type IntProcessor struct{}

func (p IntProcessor) Process(x int) int {
    return x * 2
}
```

---

## 类型推断

### 函数参数推断

```go
func Min[T constraints.Ordered](a, b T) T {
    if a < b {
        return a
    }
    return b
}

// 类型推断
m := Min(1, 2)        // 推断为 int
m := Min(1.0, 2.0)    // 推断为 float64
m := Min("a", "b")    // 推断为 string
```

### 约束推断

```go
func Map[T, U any](s []T, f func(T) U) []U {
    result := make([]U, len(s))
    for i, v := range s {
        result[i] = f(v)
    }
    return result
}

// U 由 f 的返回值推断
nums := Map([]string{"a", "bb"}, func(s string) int {
    return len(s)
})  // 返回 []int{1, 2}
```

### 显式指定类型

```go
// 某些情况需要显式指定
result := Min[int](1.5, 2.5)  // 显式指定 int

// 或者先转换
result := Min(int(1.5), int(2.5))
```

---

## 实战案例

### 泛型容器

```go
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

func (l *List[T]) All() iter.Seq[T] {
    return func(yield func(T) bool) {
        for e := l.head; e != nil; e = e.next {
            if !yield(e.value) {
                return
            }
        }
    }
}
```

### 泛型函数式编程

```go
// Map
func Map[T, U any](s []T, f func(T) U) []U {
    result := make([]U, len(s))
    for i, v := range s {
        result[i] = f(v)
    }
    return result
}

// Filter
func Filter[T any](s []T, pred func(T) bool) []T {
    result := make([]T, 0)
    for _, v := range s {
        if pred(v) {
            result = append(result, v)
        }
    }
    return result
}

// Reduce
func Reduce[T, U any](s []T, init U, f func(U, T) U) U {
    result := init
    for _, v := range s {
        result = f(result, v)
    }
    return result
}

// 使用
nums := []int{1, 2, 3, 4, 5}
doubled := Map(nums, func(x int) int { return x * 2 })
evens := Filter(nums, func(x int) bool { return x%2 == 0 })
sum := Reduce(nums, 0, func(acc, x int) int { return acc + x })
```

### 泛型缓存

```go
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
    c.mu.RLock()
    defer c.mu.RUnlock()
    v, ok := c.data[key]
    return v, ok
}

func (c *Cache[K, V]) Set(key K, value V) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.data[key] = value
}
```

---

## 学习清单

- [ ] 理解泛型的概念和语法
- [ ] 掌握泛型函数的编写
- [ ] 掌握类型约束的定义
- [ ] 掌握泛型类型的使用
- [ ] 了解类型推断机制
- [ ] 掌握泛型的实际应用

---

## 参考资料

- [Go泛型教程](https://go.dev/doc/tutorial/generics)
- [Go泛型提案](https://go.googlesource.com/proposal/+/refs/heads/master/design/43651-type-parameters.md)
- [constraints包](https://pkg.go.dev/golang.org/x/exp/constraints)
