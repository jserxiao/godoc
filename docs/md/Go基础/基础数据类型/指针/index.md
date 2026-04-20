# 指针

> Go语言指针详解
>
> **什么是指针？** 指针是存储另一个变量内存地址的变量。通过指针，你可以间接访问和修改那个变量。你可以把指针想象成一个"遥控器"——它本身不是电视，但通过它可以控制电视。指针用 `*T` 表示，`&x` 取变量 x 的地址，`*p` 解引用获取指针指向的值。
>
> **Go 指针的安全设计：** 与 C/C++ 不同，Go 的指针是安全的：1) 没有指针运算（不能 p+1）；2) 自动垃圾回收，不会内存泄漏；3) 空指针解引用会 panic 而不是产生未定义行为。Go 让你拥有指针的威力，同时避免了指针的危险。

---

## 目录

- [指针基础](#指针基础)
- [指针与函数](#指针与函数)
- [指针与结构体](#指针与结构体)
- [指针与切片](#指针与切片)
- [指针安全](#指针安全)

---

## 指针基础

> **本节要点：** 理解指针的本质——存储内存地址的变量，掌握取地址和解引用操作。

### 什么是指针

**指针**是存储变量内存地址的变量。

**形象比喻：** 变量是一个盒子，里面装着数据；指针是一张纸条，上面写着盒子的位置。通过纸条（指针），你可以找到盒子（变量），进而查看或修改里面的内容。

```
┌─────────────────────────────────────────────────────────────┐
│                    指针的内存模型                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   变量 x:                                                   │
│   ┌───────────────────┐                                    │
│   │  值: 42           │  内存地址: 0x100                   │
│   │  类型: int        │                                    │
│   └───────────────────┘                                    │
│           ▲                                                 │
│           │                                                 │
│   指针 p: │                                                │
│   ┌───────────────────┐                                    │
│   │  值: 0x100        │  存储 x 的地址                     │
│   │  类型: *int       │  "指向 int 的指针"               │
│   └───────────────────┘                                    │
│                                                             │
│   关键操作:                                                 │
│   &x  → 获取 x 的地址 (0x100)                              │
│   *p  → 获取 p 指向的值 (42)                               │
│   *p = 100 → 修改 p 指向的值 (x 变成 100)                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```
指针：存储变量内存地址的变量

变量:
┌─────────┐
│  x = 42 │ 内存地址: 0x100
└─────────┘

指针:
┌─────────┐
│ p = 0x100│ ────▶ 指向x的地址
└─────────┘
```

### 指针操作

> **核心语法：** `&` 取地址，`*` 解引用

```go
// 取地址 &
x := 42
p := &x  // p 是指向 x 的指针，类型是 *int

fmt.Println(p)   // 0xc0000b2008 (x 的内存地址)
fmt.Println(*p)  // 42 (解引用：获取指针指向的值)

// 通过指针修改 *p
*p = 100         // 通过指针修改 x 的值
fmt.Println(x)  // 100 (x 确实被修改了)
```

**操作对照表：**

| 操作 | 含义 | 示例 |
|------|------|------|
| `&x` | 取变量 x 的地址 | `p := &x` |
| `*p` | 解引用，获取 p 指向的值 | `v := *p` |
| `*p = v` | 通过指针修改值 | `*p = 100` |
| `*T` | 指针类型声明 | `var p *int` |

### 指针类型

```go
var p *int           // *int类型
var pp **int         // 指向指针的指针
var arr *[5]int      // 指向数组的指针
var sl *[]int        // 指向切片的指针
var f *func()        // 指向函数的指针
```

### 零值

```go
var p *int
fmt.Println(p)  // nil

// 检查nil
if p == nil {
    fmt.Println("pointer is nil")
}
```

---

## 指针与函数

> **本节要点：** 理解值传递和指针传递的区别，掌握指针在函数参数和返回值中的使用。

### 指针参数

> **关键区别：** 值传递复制值，指针传递复制地址（可以修改原值）

```go
// 值传递：函数内修改不影响原值
func incrementValue(x int) {
    x++  // 修改的是副本
}

// 指针传递：函数内修改影响原值
func incrementPointer(x *int) {
    *x++  // 通过地址修改原值
}

func main() {
    a := 10
    
    incrementValue(a)
    fmt.Println(a)  // 10 (没有改变)
    
    incrementPointer(&a)
    fmt.Println(a)  // 11 (被修改了！)
}
```

**内存变化图：**

```
┌─────────────────────────────────────────────────────────────┐
│                   值传递 vs 指针传递                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   值传递:                                                   │
│   main函数              incrementValue函数                  │
│   ┌─────────┐          ┌─────────┐                        │
│   │ a = 10  │    复制   │ x = 10  │ (副本)                 │
│   └─────────┘  ──────▶ └─────────┘                        │
│       │                      │                             │
│       │ 不变                 │ x++ 变成 11                  │
│       ▼                      ▼                             │
│   ┌─────────┐          ┌─────────┐                        │
│   │ a = 10  │          │ x = 11  │ 函数结束被销毁          │
│   └─────────┘          └─────────┘                        │
│                                                             │
│   指针传递:                                                 │
│   main函数              incrementPointer函数               │
│   ┌─────────┐          ┌─────────┐                        │
│   │ a = 10  │    复制   │ p = 0x100│ (地址)                │
│   │ @0x100  │  ──────▶ └─────────┘                        │
│   └─────────┘              │                               │
│       │                    │ *p++ 通过地址修改            │
│       │ 被修改!            ▼                               │
│       ▼               ┌─────────┐                         │
│   ┌─────────┐         │ a = 11  │ 同一个内存位置           │
│   │ a = 11  │ ◀───────│ @0x100  │                         │
│   └─────────┘         └─────────┘                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 指针返回

```go
// 返回局部变量指针（安全）
func newInt() *int {
    x := 42
    return &x  // Go会将其分配到堆上
}

// 使用new
func newInt2() *int {
    return new(int)
}
```

### 方法接收者

```go
type Counter struct {
    value int
}

// 值接收者：不修改原对象
func (c Counter) IncrementValue() {
    c.value++
}

// 指针接收者：修改原对象
func (c *Counter) IncrementPointer() {
    c.value++
}

func main() {
    c := Counter{value: 0}
    
    c.IncrementValue()
    fmt.Println(c.value)  // 0
    
    c.IncrementPointer()
    fmt.Println(c.value)  // 1
}
```

---

## 指针与结构体

### 结构体指针

```go
type User struct {
    Name string
    Age  int
}

// 创建结构体指针
user := &User{Name: "Alice", Age: 30}

// 或使用new
user := new(User)
user.Name = "Alice"
user.Age = 30

// 访问字段（自动解引用）
fmt.Println(user.Name)  // Alice
fmt.Println((*user).Name)  // Alice (显式解引用)
```

### 链式调用

```go
type Builder struct {
    name string
    age  int
}

func (b *Builder) Name(name string) *Builder {
    b.name = name
    return b
}

func (b *Builder) Age(age int) *Builder {
    b.age = age
    return b
}

// 链式调用
b := &Builder{}
b.Name("Alice").Age(30)
```

### 结构体嵌入

```go
type Base struct {
    ID int
}

type User struct {
    Base    // 嵌入
    Name string
}

user := &User{}
user.ID = 1        // 直接访问嵌入字段
user.Base.ID = 1   // 或通过字段名
```

---

## 指针与切片

### 切片元素指针

```go
slice := []int{1, 2, 3}

// 获取元素指针
p := &slice[0]
*p = 100
fmt.Println(slice)  // [100, 2, 3]
```

### 切片指针

```go
// 修改切片本身（长度、容量）
func appendSlice(s *[]int, v int) {
    *s = append(*s, v)
}

slice := []int{1, 2, 3}
appendSlice(&slice, 4)
fmt.Println(slice)  // [1, 2, 3, 4]
```

### 指针切片

```go
// 切片存储指针
users := []*User{
    {Name: "Alice"},
    {Name: "Bob"},
}

for _, u := range users {
    fmt.Println(u.Name)
}
```

---

## 指针安全

### nil检查

```go
func processUser(u *User) error {
    if u == nil {
        return errors.New("user is nil")
    }
    // 处理...
    return nil
}
```

### 避免悬垂指针

```go
// Go不会出现悬垂指针
// 垃圾回收器会确保指针有效

func dangling() *int {
    x := 42
    return &x  // 安全：x会逃逸到堆
}
```

### 指针与并发

```go
// 危险：多个goroutine共享指针
var counter int
p := &counter

go func() { *p++ }()
go func() { *p++ }()  // 竞态条件

// 安全：使用互斥锁
var mu sync.Mutex
mu.Lock()
*p++
mu.Unlock()
```

---

## 学习清单

- [ ] 理解指针的概念
- [ ] 掌握指针的操作
- [ ] 掌握指针与函数
- [ ] 掌握指针与结构体
- [ ] 理解指针安全

---

## 参考资料

- [Go指针](https://go.dev/tour/moretypes/1)
- [Effective Go - Pointers vs Values](https://go.dev/doc/effective_go#pointers_vs_values)
