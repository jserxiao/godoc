# 方法值与表达式

> Go语言的方法值和方法表达式
>
> **什么是方法值？** 方法值是将方法绑定到特定接收者后得到的函数。例如 `u.GetName` 就是一个方法值，它绑定了接收者 `u`，可以直接调用 `getName()` 而不需要再传接收者。
>
> **什么是方法表达式？** 方法表达式是 `类型.方法名` 的形式，如 `User.GetName`。它没有绑定接收者，调用时需要传入接收者作为第一个参数。
>
> **初学者提示：** 这是一个进阶主题，初学时可以先了解基本概念。方法值最常见的用途是作为回调函数传递。例如 `sort.Slice(items, s.Less)` 中，`s.Less` 就是一个方法值。方法表达式则在泛型编程和测试中更有用。

---

## 目录

- [方法值](#方法值)
- [方法表达式](#方法表达式)
- [应用场景](#应用场景)
- [与接口的关系](#与接口的关系)

---

## 方法值

### 基本概念

方法值是**绑定接收者**的方法，可以像普通函数一样调用。

```go
type User struct {
    Name string
}

func (u User) GetName() string {
    return u.Name
}

func main() {
    u := User{Name: "Alice"}
    
    // 方法值：绑定接收者 u
    f := u.GetName
    
    // 像函数一样调用
    fmt.Println(f())  // Alice
}
```

### 方法值保存接收者

```go
type Counter struct {
    value int
}

func (c *Counter) Increment() int {
    c.value++
    return c.value
}

func main() {
    c := Counter{value: 0}
    
    // 方法值保存了 c 的引用
    f := c.Increment
    
    fmt.Println(f())  // 1
    fmt.Println(f())  // 2
    fmt.Println(f())  // 3
}
```

### 作为参数传递

```go
type Processor struct{}

func (p *Processor) Process(data string) string {
    return "processed: " + data
}

func processData(data []string, fn func(string) string) []string {
    result := make([]string, len(data))
    for i, d := range data {
        result[i] = fn(d)
    }
    return result
}

func main() {
    p := &Processor{}
    
    // 方法值作为参数
    result := processData([]string{"a", "b"}, p.Process)
    fmt.Println(result)  // [processed: a processed: b]
}
```

---

## 方法表达式

### 基本概念

方法表达式是**未绑定接收者**的方法，调用时需要传入接收者。

```go
type User struct {
    Name string
}

func (u User) GetName() string {
    return u.Name
}

func main() {
    u := User{Name: "Alice"}
    
    // 方法表达式：Type.MethodName
    f := User.GetName
    
    // 调用时传入接收者
    fmt.Println(f(u))  // Alice
}
```

### 指针接收者

```go
type Counter struct {
    value int
}

func (c *Counter) Increment() int {
    c.value++
    return c.value
}

func main() {
    c := Counter{value: 0}
    
    // 方法表达式
    f := (*Counter).Increment
    
    // 传入指针接收者
    fmt.Println(f(&c))  // 1
}
```

### 与函数类型

```go
type User struct {
    Name string
}

func (u User) GetName() string {
    return u.Name
}

// 方法表达式的类型
var f func(User) string = User.GetName

fmt.Println(f(User{Name: "Alice"}))  // Alice
```

---

## 应用场景

### 回调函数

```go
type Handler struct {
    Name string
}

func (h *Handler) Handle(event string) {
    fmt.Printf("%s handling: %s\n", h.Name, event)
}

func registerHandler(handler func(string)) {
    handler("event1")
}

func main() {
    h := &Handler{Name: "MyHandler"}
    
    // 方法值作为回调
    registerHandler(h.Handle)
}
```

### 排序

```go
type ByLength []string

func (s ByLength) Len() int           { return len(s) }
func (s ByLength) Less(i, j int) bool { return len(s[i]) < len(s[j]) }
func (s ByLength) Swap(i, j int)      { s[i], s[j] = s[j], s[i] }

func main() {
    fruits := ByLength{"peach", "banana", "kiwi"}
    
    // 方法值排序
    sort.Sort(fruits)
    fmt.Println(fruits)  // [kiwi peach banana]
}
```

### 函数适配

```go
type Converter struct{}

func (c *Converter) ToUpper(s string) string {
    return strings.ToUpper(s)
}

func mapStrings(items []string, fn func(string) string) []string {
    result := make([]string, len(items))
    for i, item := range items {
        result[i] = fn(item)
    }
    return result
}

func main() {
    c := &Converter{}
    
    // 方法值适配
    result := mapStrings([]string{"hello", "world"}, c.ToUpper)
    fmt.Println(result)  // [HELLO WORLD]
}
```

---

## 与接口的关系

### 接口方法值

```go
type Printer interface {
    Print(string)
}

type ConsolePrinter struct{}

func (c ConsolePrinter) Print(msg string) {
    fmt.Println(msg)
}

func main() {
    var p Printer = ConsolePrinter{}
    
    // 接口方法值
    f := p.Print
    f("hello")
}
```

### 接口方法表达式

```go
type Getter interface {
    Get() string
}

type User struct {
    Name string
}

func (u User) Get() string {
    return u.Name
}

func main() {
    var g Getter = User{Name: "Alice"}
    
    // 类型断言后使用方法表达式
    f := User.Get
    fmt.Println(f(g.(User)))  // Alice
}
```

---

## 学习清单

- [ ] 理解方法值的概念
- [ ] 理解方法表达式的概念
- [ ] 掌握方法值的应用场景
- [ ] 理解方法与接口的关系

---

## 参考资料

- 《Go语言圣经》第六章
