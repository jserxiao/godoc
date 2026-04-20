# 方法声明

> Go语言方法的声明语法和基本概念
>
> **什么是方法声明？** 方法声明就是在普通函数的前面加上一个"接收者"。接收者是方法所属的类型，方法可以访问接收者的字段。
>
> **初学者提示：** 方法声明的关键是在 `func` 关键字后面、方法名前面加上 `(接收者名 类型)`。例如 `func (u User) GetName()` 中的 `(u User)` 就是接收者。注意区分值接收者 `func (u User)` 和指针接收者 `func (u *User)`，这是 Go 方法最重要的概念。

---

## 目录

- [方法语法](#方法语法)
- [值接收者](#值接收者)
- [方法与函数的区别](#方法与函数的区别)
- [方法调用](#方法调用)

---

## 方法语法

### 基本语法

```go
func (接收者) 方法名(参数) 返回值 {
    // 方法体
}
```

### 声明示例

```go
type User struct {
    Name string
    Age  int
}

// 方法声明
func (u User) GetName() string {
    return u.Name
}

func (u User) GetAge() int {
    return u.Age
}

// 调用
u := User{Name: "Alice", Age: 30}
fmt.Println(u.GetName())  // Alice
fmt.Println(u.GetAge())   // 30
```

---

## 值接收者

### 基本特点

```go
type Counter struct {
    value int
}

// 值接收者：方法内操作的是副本
func (c Counter) Increment() Counter {
    c.value++  // 不影响原结构体
    return c
}

func (c Counter) Value() int {
    return c.value
}

func main() {
    c := Counter{value: 0}
    c.Increment()
    fmt.Println(c.Value())  // 0（未改变）
    
    // 需要接收返回值
    c = c.Increment()
    fmt.Println(c.Value())  // 1
}
```

### 适用场景

```go
// 适合值接收者：
// 1. 不需要修改接收者
// 2. 结构体较小
// 3. 需要不可变性

type Point struct {
    X, Y float64
}

func (p Point) Distance() float64 {
    return math.Sqrt(p.X*p.X + p.Y*p.Y)
}
```

---

## 方法与函数的区别

### 语法对比

```go
type User struct {
    Name string
}

// 方法
func (u User) GetName() string {
    return u.Name
}

// 函数
func GetName(u User) string {
    return u.Name
}

// 调用
u := User{Name: "Alice"}
fmt.Println(u.GetName())   // 方法调用
fmt.Println(GetName(u))    // 函数调用
```

### 选择标准

```go
// 使用方法：
// 1. 需要为类型添加行为
// 2. 实现接口
// 3. 面向对象风格

// 使用函数：
// 1. 不需要与特定类型绑定
// 2. 纯函数操作
// 3. 工具函数
```

---

## 方法调用

### 值调用

```go
type User struct {
    Name string
}

func (u User) GetName() string {
    return u.Name
}

u := User{Name: "Alice"}
fmt.Println(u.GetName())  // 值调用
```

### 指针调用

```go
func (u *User) SetName(name string) {
    u.Name = name
}

u := User{Name: "Alice"}
p := &u
p.SetName("Bob")    // 指针调用
u.SetName("Bob")    // 自动取地址调用
```

### 方法集

```go
type User struct {
    Name string
}

func (u User) ValueMethod() {}
func (u *User) PointerMethod() {}

func main() {
    var u User
    var p *User = &u
    
    // 值类型变量
    u.ValueMethod()   // OK
    u.PointerMethod() // OK（自动取地址）
    
    // 指针类型变量
    p.ValueMethod()   // OK（自动解引用）
    p.PointerMethod() // OK
}
```

---

## 学习清单

- [ ] 掌握方法的声明语法
- [ ] 理解值接收者的特点
- [ ] 理解方法与函数的区别
- [ ] 掌握方法调用方式

---

## 参考资料

- 《Go语言圣经》第六章
