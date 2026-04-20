# 泛型函数

> Go泛型函数详解
>
> **什么是泛型函数？** 泛型函数是带有类型参数的函数。类型参数写在函数名后面的方括号中，如 `func Min[T any](a, b T) T`。调用时可以显式指定类型 `Min[int](1, 2)`，也可以让编译器自动推断 `Min(1, 2)`。
>
> **初学者提示：** 泛型函数是最常用的泛型特性。语法要点：`[T constraint]` 放在函数名后面、参数列表前面。最简单的约束是 `any`（允许任何类型），常用约束还有 `comparable`（支持 == 比较）和 `constraints.Ordered`（支持 < > 比较）。

---

## 目录

- [函数语法](#函数语法)
- [类型推断](#类型推断)
- [多类型参数](#多类型参数)
- [实际应用](#实际应用)

---

## 函数语法

### 基本语法

```go
// 泛型函数
func FuncName[T constraint](param T) T {
    // ...
}

// 示例
func Print[T any](v T) {
    fmt.Println(v)
}

// 调用
Print[int](42)
Print("hello")  // 类型推断
```

### 类型参数列表

```go
// 在函数名后用方括号声明类型参数
func Map[T, U any](s []T, f func(T) U) []U {
    result := make([]U, len(s))
    for i, v := range s {
        result[i] = f(v)
    }
    return result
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

// 显式指定类型
Min[int](1, 2)

// 类型推断
Min(1, 2)  // 推断T为int
Min(1.5, 2.5)  // 推断T为float64
```

### 约束推断

```go
func Index[T comparable](s []T, x T) int {
    for i, v := range s {
        if v == x {
            return i
        }
    }
    return -1
}

// 自动推断T为string
Index([]string{"a", "b", "c"}, "b")
```

---

## 多类型参数

### 多个类型参数

```go
func Pair[T, U any](a T, b U) Pair[T, U] {
    return Pair[T, U]{First: a, Second: b}
}

type Pair[T, U any] struct {
    First  T
    Second U
}

// 使用
p := Pair[string, int]("age", 30)
```

### 类型参数约束

```go
// 类型参数之间的关系
func Convert[T, U any](v T, conv func(T) U) U {
    return conv(v)
}

// 使用
s := Convert(42, strconv.Itoa)  // int -> string
```

---

## 实际应用

### 切片操作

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
    var result []T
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

doubled := Map(nums, func(n int) int { return n * 2 })
evens := Filter(nums, func(n int) bool { return n%2 == 0 })
sum := Reduce(nums, 0, func(acc, n int) int { return acc + n })
```

### 数据结构

```go
// 泛型栈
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
    n := len(s.elements) - 1
    v := s.elements[n]
    s.elements = s.elements[:n]
    return v, true
}

// 使用
stack := Stack[int]{}
stack.Push(1)
v, ok := stack.Pop()
```

---

## 学习清单

- [ ] 掌握泛型函数语法
- [ ] 理解类型推断
- [ ] 掌握多类型参数
- [ ] 掌握实际应用

---

## 参考资料

- [Go泛型教程](https://go.dev/doc/tutorial/generics)
