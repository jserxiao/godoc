# 泛型类型

> Go泛型类型详解

---

## 目录

- [类型定义](#类型定义)
- [泛型结构体](#泛型结构体)
- [泛型接口](#泛型接口)
- [类型方法](#类型方法)

---

## 类型定义

### 基本语法

```go
// 泛型类型
type TypeName[T constraint] struct {
    field T
}

// 示例
type Number[T constraints.Ordered] struct {
    Value T
}
```

### 使用

```go
n := Number[int]{Value: 42}
fmt.Println(n.Value)

n2 := Number[float64]{Value: 3.14}
fmt.Println(n2.Value)
```

---

## 泛型结构体

### 单类型参数

```go
type Box[T any] struct {
    Value T
}

func (b *Box[T]) Get() T {
    return b.Value
}

func (b *Box[T]) Set(v T) {
    b.Value = v
}

// 使用
b := Box[string]{Value: "hello"}
fmt.Println(b.Get())
```

### 多类型参数

```go
type Pair[T, U any] struct {
    First  T
    Second U
}

func (p *Pair[T, U]) Swap() Pair[U, T] {
    return Pair[U, T]{
        First:  p.Second,
        Second: p.First,
    }
}

// 使用
p := Pair[string, int]{First: "age", Second: 30}
swapped := p.Swap()  // Pair[int, string]
```

### 泛型容器

```go
type List[T any] struct {
    items []T
}

func (l *List[T]) Add(v T) {
    l.items = append(l.items, v)
}

func (l *List[T]) Get(i int) (T, bool) {
    var zero T
    if i < 0 || i >= len(l.items) {
        return zero, false
    }
    return l.items[i], true
}

func (l *List[T]) All() []T {
    return l.items
}
```

---

## 泛型接口

### 基本定义

```go
type Container[T any] interface {
    Add(v T)
    Get(i int) (T, bool)
    All() []T
}

// 实现
type ArrayList[T any] struct {
    items []T
}

func (l *ArrayList[T]) Add(v T) {
    l.items = append(l.items, v)
}

func (l *ArrayList[T]) Get(i int) (T, bool) {
    var zero T
    if i < 0 || i >= len(l.items) {
        return zero, false
    }
    return l.items[i], true
}

func (l *ArrayList[T]) All() []T {
    return l.items
}

// 使用
var c Container[int] = &ArrayList[int]{}
c.Add(1)
```

### 约束接口

```go
type Comparable[T any] interface {
    CompareTo(other T) int
}

func Max[T any](items []T, less func(a, b T) bool) T {
    if len(items) == 0 {
        var zero T
        return zero
    }
    max := items[0]
    for _, v := range items[1:] {
        if less(max, v) {
            max = v
        }
    }
    return max
}
```

---

## 类型方法

### 方法签名

```go
type Set[T comparable] struct {
    items map[T]struct{}
}

func NewSet[T comparable]() *Set[T] {
    return &Set[T]{
        items: make(map[T]struct{}),
    }
}

func (s *Set[T]) Add(v T) {
    s.items[v] = struct{}{}
}

func (s *Set[T]) Contains(v T) bool {
    _, ok := s.items[v]
    return ok
}

func (s *Set[T]) Remove(v T) {
    delete(s.items, v)
}

func (s *Set[T]) Size() int {
    return len(s.items)
}
```

### 类型实例化

```go
// 类型实例化
type IntSet = Set[int]

// 或使用构造函数
s := NewSet[string]()
s.Add("hello")
```

---

## 学习清单

- [ ] 掌握泛型类型定义
- [ ] 掌握泛型结构体
- [ ] 掌握泛型接口
- [ ] 掌握类型方法

---

## 参考资料

- [Go泛型教程](https://go.dev/doc/tutorial/generics)
