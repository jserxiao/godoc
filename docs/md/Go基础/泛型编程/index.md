# 泛型编程

> Go语言泛型：类型参数化编程（Go 1.18+）
>
> **什么是泛型编程？** 泛型编程是一种编程范式，核心思想是"类型参数化"——把类型当作参数传递给函数或类型。这样，同一段代码可以处理多种类型，无需重复编写。Go 在 1.18 版本引入泛型后，许多之前需要用 `interface{}` 和类型断言的代码，现在可以用更安全、更高效的方式实现。
>
> **泛型的应用场景：** 1) **容器类型**：栈、队列、链表等数据结构可以用泛型实现类型安全；2) **算法函数**：排序、查找、映射等算法可以作用于任意类型；3) **工具函数**：Min/Max、切片操作等常用工具可以复用。泛型不是银弹，适度使用能让代码更简洁，滥用则会让代码难以理解。
>
> **初学者提示：** 泛型是 Go 1.18（2022年3月）才引入的特性。如果你之前学过 Java 或 C++ 的泛型，会发现 Go 的泛型更简单。学习重点：1) 掌握泛型函数的声明语法 `[T any]`；2) 理解类型约束（any、comparable、Ordered）；3) 学会定义泛型类型（Stack[T]、Map[K,V]）。记住：能用 interface{} 解决的简单场景，不一定需要泛型。

---

## 泛型编程全景图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Go 泛型编程体系                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   泛型的核心：类型参数化                                                    │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                                                                     │   │
│   │   传统方式（重复代码）：                                             │   │
│   │   ┌─────────────────────────────────────────────────────────────┐   │   │
│   │   │ func MinInt(a, b int) int { ... }                          │   │   │
│   │   │ func MinFloat(a, b float64) float64 { ... }                │   │   │
│   │   │ func MinString(a, b string) string { ... }                 │   │   │
│   │   │ // 每种类型都要写一遍...                                    │   │   │
│   │   └─────────────────────────────────────────────────────────────┘   │   │
│   │                              ↓                                      │   │
│   │   泛型方式（一次编写）：                                             │   │
│   │   ┌─────────────────────────────────────────────────────────────┐   │   │
│   │   │ func Min[T constraints.Ordered](a, b T) T {                │   │   │
│   │   │     if a < b { return a }                                  │   │   │
│   │   │     return b                                               │   │   │
│   │   │ }                                                          │   │   │
│   │   │ // 支持 int, float64, string 等所有可比较类型             │   │   │
│   │   └─────────────────────────────────────────────────────────────┘   │   │
│   │                                                                     │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                     泛型语法结构                                     │   │
│   │                                                                     │   │
│   │   泛型函数：                                                        │   │
│   │   ┌─────────────────────────────────────────────────────────────┐   │   │
│   │   │  func 函数名[类型参数 约束](参数 参数类型) 返回类型 {       │   │   │
│   │   │      // 函数体                                               │   │   │
│   │   │  }                                                           │   │   │
│   │   │                                                              │   │   │
│   │   │  示例：func Min[T Ordered](a, b T) T { ... }                │   │   │
│   │   │         ↑    ↑       ↑    ↑                                 │   │   │
│   │   │         │    │       │    └── 参数类型使用 T                │   │   │
│   │   │         │    │       └── 参数列表                           │   │   │
│   │   │         │    └── 类型约束                                   │   │   │
│   │   │         └── 类型参数列表（方括号）                           │   │   │
│   │   └─────────────────────────────────────────────────────────────┘   │   │
│   │                                                                     │   │
│   │   泛型类型：                                                        │   │
│   │   ┌─────────────────────────────────────────────────────────────┐   │   │
│   │   │  type 类型名[类型参数 约束] struct/interface { ... }        │   │   │
│   │   │                                                              │   │   │
│   │   │  示例：type Stack[T any] struct { elements []T }            │   │   │
│   │   │        type Map[K comparable, V any] map[K]V                │   │   │
│   │   └─────────────────────────────────────────────────────────────┘   │   │
│   │                                                                     │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 类型约束体系

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Go 泛型类型约束                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   内置约束：                                                                │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  any          任意类型（等价于 interface{}）                        │   │
│   │  comparable   可比较类型（支持 == 和 !=）                           │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│   constraints 包约束（golang.org/x/exp/constraints）：                      │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  Ordered      有序类型（支持 < > <= >=）                            │   │
│   │               int, int64, float64, string...                       │   │
│   │  Signed       有符号整数  int, int8, int16, int32, int64           │   │
│   │  Unsigned     无符号整数  uint, uint8, uint16, uint32, uint64     │   │
│   │  Float        浮点数      float32, float64                        │   │
│   │  Integer      所有整数    Signed | Unsigned                       │   │
│   │  Complex      复数        complex64, complex128                   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│   自定义约束：                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  // 联合类型约束                                                    │   │
│   │  type Number interface {                                            │   │
│   │      int | int64 | float64 | float32                               │   │
│   │  }                                                                  │   │
│   │                                                                     │   │
│   │  // 底层类型约束（~ 表示底层类型）                                   │   │
│   │  type MyInt interface {                                             │   │
│   │      ~int  // 底层类型是 int 的所有类型                             │   │
│   │  }                                                                  │   │
│   │                                                                     │   │
│   │  // 混合约束（方法 + 类型）                                          │   │
│   │  type Stringer interface {                                          │   │
│   │      ~int | ~string                                                │   │
│   │      String() string                                               │   │
│   │  }                                                                  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 目录

- [14.1 泛型基础](./泛型基础/index.md)
- [14.2 泛型函数](./泛型函数/index.md)
- [14.3 泛型类型](./泛型类型/index.md)
- [14.4 类型约束](./类型约束/index.md)

---

## 模块概览

Go 1.18引入了泛型，支持类型参数化编程，使得代码更加灵活和可复用。

### 核心概念

```
泛型编程
├── 泛型基础
│   ├── 类型参数概念
│   ├── 类型实例化
│   └── 类型推断
├── 泛型函数
│   ├── 泛型函数声明
│   ├── 泛型函数调用
│   └── 函数类型推断
├── 泛型类型
│   ├── 泛型结构体
│   ├── 泛型接口
│   ├── 泛型切片
│   └── 泛型map
└── 类型约束
    ├── any约束
    ├── 接口约束
    ├── 类型集合
    ├── 联合类型 (~)
    └── 约束类型参数
```

### 学习目标

- 理解泛型的概念和设计理念
- 掌握泛型函数的声明和调用
- 掌握泛型类型的定义
- 熟练使用类型约束
- 了解泛型的最佳实践和限制

---

## 快速参考

### 泛型函数

```go
// 基本泛型函数
func Min[T constraints.Ordered](a, b T) T {
    if a < b {
        return a
    }
    return b
}

// 调用
min := Min[int](1, 2)     // 显式指定类型
min := Min(1, 2)          // 类型推断

// 多类型参数
func Pair[K comparable, V any](key K, value V) Pair[K, V] {
    return Pair[K, V]{Key: key, Value: value}
}
```

### 泛型类型

```go
// 泛型结构体
type Stack[T any] struct {
    elements []T
}

func (s *Stack[T]) Push(v T) {
    s.elements = append(s.elements, v)
}

func (s *Stack[T]) Pop() T {
    n := len(s.elements) - 1
    v := s.elements[n]
    s.elements = s.elements[:n]
    return v
}

// 泛型接口
type Container[T any] interface {
    Add(T)
    Get() T
}

// 泛型切片
type Vector[T any] []T
```

### 类型约束

```go
// any约束（任意类型）
func Print[T any](v T) {
    fmt.Println(v)
}

// comparable约束（可比较）
func Index[T comparable](s []T, x T) int {
    for i, v := range s {
        if v == x {
            return i
        }
    }
    return -1
}

// 自定义约束
type Number interface {
    int | int64 | float64
}

func Sum[T Number](s []T) T {
    var sum T
    for _, v := range s {
        sum += v
    }
    return sum
}

// 约束带方法
type Stringer interface {
    ~int | ~string  // 底层类型
    String() string
}
```

### 内置约束

```go
// golang.org/x/exp/constraints
package constraints

// Ordered 可排序类型
type Ordered interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
    ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 | ~uintptr |
    ~float32 | ~float64 |
    ~string
}

// Signed 有符号整数
type Signed interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64
}

// Unsigned 无符号整数
type Unsigned interface {
    ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 | ~uintptr
}

// Float 浮点数
type Float interface {
    ~float32 | ~float64
}

// Integer 整数
type Integer interface {
    Signed | Unsigned
}

// Complex 复数
type Complex interface {
    ~complex64 | ~complex128
}
```

---

## 泛型常见使用场景

### 容器类型

```go
// 泛型队列
type Queue[T any] struct {
    items []T
}

func (q *Queue[T]) Enqueue(v T) {
    q.items = append(q.items, v)
}

func (q *Queue[T]) Dequeue() (T, bool) {
    if len(q.items) == 0 {
        var zero T
        return zero, false
    }
    v := q.items[0]
    q.items = q.items[1:]
    return v, true
}

// 泛型双向链表
type List[T any] struct {
    head, tail *Node[T]
}

type Node[T any] struct {
    Value T
    Next  *Node[T]
    Prev  *Node[T]
}
```

### 算法实现

```go
// 泛型排序
func Sort[T constraints.Ordered](s []T) {
    sort.Slice(s, func(i, j int) bool {
        return s[i] < s[j]
    })
}

// 泛型二分查找
func BinarySearch[T constraints.Ordered](s []T, x T) int {
    lo, hi := 0, len(s)-1
    for lo <= hi {
        mid := (lo + hi) / 2
        if s[mid] == x {
            return mid
        }
        if s[mid] < x {
            lo = mid + 1
        } else {
            hi = mid - 1
        }
    }
    return -1
}

// 泛型Map函数
func Map[T, U any](s []T, f func(T) U) []U {
    result := make([]U, len(s))
    for i, v := range s {
        result[i] = f(v)
    }
    return result
}

// 泛型Filter函数
func Filter[T any](s []T, f func(T) bool) []T {
    result := make([]T, 0)
    for _, v := range s {
        if f(v) {
            result = append(result, v)
        }
    }
    return result
}
```

---

## 参考资料

- 《Go语言圣经》相关章节
- [Go泛型教程](https://go.dev/doc/tutorial/generics)
- [泛型提案](https://go.googlesource.com/proposal/+/refs/heads/master/design/43651-type-parameters.md)
- [golang.org/x/exp/constraints](https://pkg.go.dev/golang.org/x/exp/constraints)
- [golang.org/x/exp/slices](https://pkg.go.dev/golang.org/x/exp/slices)
- [golang.org/x/exp/maps](https://pkg.go.dev/golang.org/x/exp/maps)
