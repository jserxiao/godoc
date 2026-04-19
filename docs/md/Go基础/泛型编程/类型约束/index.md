# 类型约束

> Go泛型类型约束详解

---

## 目录

- [约束基础](#约束基础)
- [类型集合](#类型集合)
- [约束语法](#约束语法)
- [常用约束](#常用约束)

---

## 约束基础

### 为什么需要约束

```go
// 问题：无法对所有类型执行加法
func Add[T any](a, b T) T {
    return a + b  // 编译错误：invalid operation
}

// 解决：使用约束限制类型范围
func Add[T constraints.Ordered](a, b T) T {
    return a + b  // 只接受支持<、>的类型
}
```

### 内置约束

```go
// any：任意类型
func Print[T any](v T) {
    fmt.Println(v)
}

// comparable：支持==和!=
func Index[T comparable](s []T, x T) int {
    for i, v := range s {
        if v == x {
            return i
        }
    }
    return -1
}

// constraints.Ordered：支持<、>、<=、>=
func Max[T constraints.Ordered](a, b T) T {
    if a > b {
        return a
    }
    return b
}
```

---

## 类型集合

### 概念

```
类型约束定义了一个类型集合，类型参数必须属于该集合。

例如：
- int的类型集合 = {int}
- comparable的类型集合 = {所有支持==的类型}
- any的类型集合 = {所有类型}
```

### 接口类型集合

```go
// 空接口：所有类型
interface{}

// 单方法接口：实现了该方法的类型
type Stringer interface {
    String() string
}

// 类型集合 = {实现了String()方法的类型}
```

---

## 约束语法

### 类型列表

```go
// 使用 | 组合类型
type Number interface {
    int | int32 | int64 | float32 | float64
}

func Sum[T Number](nums []T) T {
    var total T
    for _, n := range nums {
        total += n
    }
    return total
}
```

### 近似类型

```go
// ~ 表示底层类型
type Signed interface {
    ~int | ~int32 | ~int64
}

// 这样自定义类型也可以使用
type MyInt int

var nums []MyInt
Sum(nums)  // 如果只用int则不行，用~int则可以
```

### 约束组合

```go
// 嵌入其他约束
type Float interface {
    ~float32 | ~float64
}

type Integer interface {
    ~int | ~int32 | ~int64
}

type Number interface {
    Float | Integer
}

// 组合方法约束
type StringerNumber interface {
    Number
    String() string
}
```

---

## 常用约束

### Ordered

```go
// golang.org/x/exp/constraints
type Ordered interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
    ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 | ~uintptr |
    ~float32 | ~float64 |
    ~string
}
```

### Signed

```go
type Signed interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64
}
```

### Unsigned

```go
type Unsigned interface {
    ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 | ~uintptr
}
```

### Integer

```go
type Integer interface {
    Signed | Unsigned
}
```

### Float

```go
type Float interface {
    ~float32 | ~float64
}
```

### Complex

```go
type Complex interface {
    ~complex64 | ~complex128
}
```

---

## 学习清单

- [ ] 理解类型约束概念
- [ ] 理解类型集合
- [ ] 掌握约束语法
- [ ] 掌握常用约束

---

## 参考资料

- [Go泛型教程](https://go.dev/doc/tutorial/generics)
- [constraints包](https://pkg.go.dev/golang.org/x/exp/constraints)
