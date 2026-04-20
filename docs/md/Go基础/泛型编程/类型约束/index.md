# 类型约束

> Go泛型类型约束详解
>
> **什么是类型约束？** 类型约束定义了泛型参数可以接受哪些类型。想象一个"接待名单"：泛型类型参数 T 就像一位客人，约束就是入场条件——只有符合条件的客人才能进入。`any` 约束允许任何类型，`comparable` 约束只允许支持 `==` 的类型，自定义约束可以更精细地控制。
>
> **为什么需要约束？** `any` 约束太宽松——你不能对 `any` 类型做加法、比较大小、调用方法。约束告诉编译器："这个类型参数 T 至少支持这些操作"。这样编译器才能安全地生成代码。例如 `constraints.Ordered` 约束保证类型支持 `<` `>` 操作，所以可以比较大小。
>
> **初学者提示：** 类型约束是泛型中最容易混淆的部分。记住三个最常用的约束：1) `any` - 任意类型，用于打印、存储等场景；2) `comparable` - 支持 == 的类型，用于 Map 键、查找等场景；3) `constraints.Ordered` - 支持排序的类型，用于比较、排序等场景。自定义约束是进阶内容，初学时可以先用内置约束。

---

## 目录

- [约束基础](#约束基础)
- [类型集合](#类型集合)
- [约束语法](#约束语法)
- [常用约束](#常用约束)

---

## 约束基础

### 类型约束概念图解

```
┌─────────────────────────────────────────────────────────────┐
│                    类型约束的作用                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   无约束（any）：                                           │
│   func Add[T any](a, b T) T {                              │
│       return a + b  // 编译错误！any 不保证支持 +           │
│   }                                                         │
│                                                             │
│   有约束：                                                  │
│   func Add[T constraints.Ordered](a, b T) T {              │
│       return a + b  // OK！Ordered 保证支持算术运算         │
│   }                                                         │
│                                                             │
│   约束类型集合：                                            │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ any         = {所有类型}                             │  │
│   │ comparable  = {支持 == 和 != 的类型}                 │  │
│   │ Ordered     = {int, float, string, ...}             │  │
│   │ Integer     = {int, int8, int16, int32, int64, ...} │  │
│   │ Float       = {float32, float64}                    │  │
│   │ String      = {string}                              │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   类型参数 T 必须属于约束的类型集合                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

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

> **要点说明**：约束语法有两种形式：1) **类型列表**：用 `|` 组合多个类型，如 `int | float64`；2) **近似类型**：用 `~` 表示底层类型，如 `~int` 匹配所有底层是 int 的类型（包括自定义类型 `type MyInt int`）。约束还可以嵌入其他约束，形成更复杂的条件。

### 约束语法图解

```
┌─────────────────────────────────────────────────────────────┐
│                    约束语法详解                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   类型列表（| 组合）：                                      │
│   type Number interface {                                  │
│       int | int32 | int64 | float32 | float64             │
│   }                                                         │
│   含义：T 只能是这些类型之一                                │
│                                                             │
│   近似类型（~ 底层类型）：                                  │
│   type Signed interface {                                  │
│       ~int | ~int32 | ~int64                               │
│   }                                                         │
│   含义：T 的底层类型必须是 int/int32/int64                 │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ type MyInt int    // 底层类型是 int                  │  │
│   │ var x MyInt = 42                                     │  │
│   │                                                     │  │
│   │ int     → 匹配 int       → 匹配 ~int               │  │
│   │ MyInt   → 不匹配 int    → 匹配 ~int ✓             │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   约束组合：                                                │
│   type StringerNumber interface {                          │
│       Number      // 嵌入 Number 约束                      │
│       String() string  // 还必须实现 String() 方法         │
│   }                                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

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
