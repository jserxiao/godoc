# 泛型编程

> 本章节介绍Go语言的泛型编程（Go 1.18+）

---

## 目录

- [14.1 泛型概述](#141-泛型概述)
- [14.2 泛型函数](#142-泛型函数)
- [14.3 泛型类型](#143-泛型类型)
- [14.4 类型约束](#144-类型约束)
- [14.5 泛型最佳实践](#145-泛型最佳实践)

---

## 14.1 泛型概述

### 学习清单

- [ ] 泛型概念（Go 1.18+）
- [ ] 类型参数
- [ ] 泛型的使用场景
- [ ] 泛型 vs 接口

### 泛型概念

泛型允许编写可以处理多种类型的代码，而不需要重复编写相似的代码。

```go
// 泛型函数
func Min[T constraints.Ordered](a, b T) T {
    if a < b {
        return a
    }
    return b
}

// 使用
Min(1, 2)           // int
Min(1.5, 2.5)       // float64
Min("a", "b")       // string
```

### 泛型 vs 接口

| 特性 | 泛型 | 接口 |
|------|------|------|
| 编译时类型检查 | ✅ | ❌ |
| 性能 | 更好（无运行时开销） | 有装箱开销 |
| 灵活性 | 类型级别 | 行为级别 |
| 适用场景 | 算法、数据结构 | 多态行为 |

---

## 14.2 泛型函数

### 学习清单

- [ ] 泛型函数定义
- [ ] 类型参数列表
- [ ] 类型推断
- [ ] 泛型函数调用

### 泛型函数

```go
// 类型参数列表 [T any]
func Print[T any](v T) {
    fmt.Println(v)
}

// 多个类型参数
func Pair[K any, V any](k K, v V) (K, V) {
    return k, v
}

// 使用
Print(42)              // 类型推断
Print[string]("hello") // 显式指定

p := Pair("key", 100)
```

---

## 14.3 泛型类型

### 学习清单

- [ ] 泛型结构体
- [ ] 泛型接口
- [ ] 泛型类型方法
- [ ] 泛型类型实例化

### 泛型类型

```go
// 泛型结构体
type Stack[T any] struct {
    elements []T
}

func (s *Stack[T]) Push(v T) {
    s.elements = append(s.elements, v)
}

func (s *Stack[T]) Pop() (T, bool) {
    var zero T
    if len(s.elements) == 0 {
        return zero, false
    }
    v := s.elements[len(s.elements)-1]
    s.elements = s.elements[:len(s.elements)-1]
    return v, true
}

// 使用
stack := Stack[int]{}
stack.Push(1)
v, ok := stack.Pop()

// 泛型接口
type Container[T any] interface {
    Add(T)
    Get() T
}
```

---

## 14.4 类型约束

### 学习清单

- [ ] 约束概念
- [ ] any约束
- [ ] comparable约束
- [ ] 自定义约束接口
- [ ] 约束类型近似（~）
- [ ] 约束类型联合（|）
- [ ] constraints包

### 内置约束

```go
// any - 任意类型
func Print[T any](v T) {}

// comparable - 可比较类型（支持==和!=）
func Index[T comparable](s []T, x T) int {
    for i, v := range s {
        if v == x {
            return i
        }
    }
    return -1
}
```

### 自定义约束

```go
// 约束接口
type Number interface {
    int | int32 | int64 | float32 | float64
}

func Sum[T Number](s []T) T {
    var sum T
    for _, v := range s {
        sum += v
    }
    return sum
}

// 类型近似（~）
type Signed interface {
    ~int | ~int32 | ~int64
}

// 类型联合（|）
type Ordered interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
    ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 |
    ~float32 | ~float64 | ~string
}

// 约束中包含方法
type Stringer interface {
    ~int | ~string
    String() string
}
```

---

## 14.5 泛型最佳实践

### 学习清单

- [ ] 何时使用泛型
- [ ] 泛型代码可读性
- [ ] 泛型与接口选择
- [ ] 泛型性能考量

### 使用场景

**适合使用泛型**：
- 容器数据结构（栈、队列、链表）
- 通用算法（排序、查找、过滤）
- 处理多种类型的工具函数

**不适合使用泛型**：
- 单一类型足够的情况
- 接口可以解决的问题
- 简单的数据转换

### 最佳实践

```go
// 好的例子 - 通用容器
type List[T any] struct {
    head, tail *element[T]
}

// 好的例子 - 通用算法
func Map[T, U any](s []T, f func(T) U) []U {
    result := make([]U, len(s))
    for i, v := range s {
        result[i] = f(v)
    }
    return result
}

// 避免过度使用泛型
// 不好的例子 - 简单操作不需要泛型
func Add[T int | float64](a, b T) T {
    return a + b
}
// 直接写两个函数更清晰
```

---

## 参考资料

- [Go泛型教程](https://golang.org/doc/tutorial/generics)
- [泛型提案](https://go.googlesource.com/proposal/+/refs/heads/master/design/43651-type-parameters.md)
- [constraints包](https://pkg.go.dev/golang.org/x/exp/constraints)
