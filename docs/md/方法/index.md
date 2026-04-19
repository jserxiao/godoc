# 方法

> 本章节介绍Go语言的方法，包括方法声明、指针接收者、结构体嵌入和方法值

---

## 目录

- [6.1 方法声明](#61-方法声明)
- [6.2 基于指针对象的方法](#62-基于指针对象的方法)
- [6.3 结构体嵌入](#63-结构体嵌入)
- [6.4 方法值与方法表达式](#64-方法值与方法表达式)
- [6.5 封装](#65-封装)

---

## 6.1 方法声明

### 学习清单

- [ ] 方法定义（接收者）
- [ ] 接收者类型
- [ ] 方法调用
- [ ] 方法与函数的区别

### 方法定义

```go
type Person struct {
    Name string
    Age  int
}

// 值接收者方法
func (p Person) GetName() string {
    return p.Name
}

// 方法调用
p := Person{Name: "Alice", Age: 30}
fmt.Println(p.GetName())
```

### 方法与函数的区别

| 特性 | 函数 | 方法 |
|------|------|------|
| 定义 | func name(params) | func (receiver) name(params) |
| 调用 | name(args) | receiver.name(args) |
| 绑定 | 无 | 绑定到类型 |

---

## 6.2 基于指针对象的方法

### 学习清单

- [ ] 指针接收者
- [ ] 值接收者与指针接收者选择
- [ ] 方法集规则
- [ ] 自动引用与自动解引用

### 指针接收者

```go
type Counter struct {
    value int
}

// 指针接收者 - 可以修改接收者
func (c *Counter) Increment() {
    c.value++
}

// 值接收者 - 不能修改接收者
func (c Counter) GetValue() int {
    return c.value
}

// 使用
c := Counter{value: 0}
c.Increment()  // 自动取地址 (&c).Increment()
fmt.Println(c.GetValue())
```

### 接收者选择原则

| 场景 | 推荐接收者类型 |
|------|----------------|
| 需要修改接收者 | 指针接收者 |
| 接收者是大对象 | 指针接收者 |
| 一致性（某些方法需要指针） | 指针接收者 |
| 只读小对象 | 值接收者 |

---

## 6.3 结构体嵌入

### 学习清单

- [ ] 结构体嵌入（组合）
- [ ] 方法继承
- [ ] 方法重写
- [ ] 内嵌字段访问

### 结构体嵌入示例

```go
type Animal struct {
    Name string
}

func (a Animal) Speak() string {
    return "Some sound"
}

type Dog struct {
    Animal  // 嵌入
    Breed string
}

// 方法重写
func (d Dog) Speak() string {
    return "Woof!"
}

// 使用
dog := Dog{
    Animal: Animal{Name: "Max"},
    Breed:  "Golden Retriever",
}
fmt.Println(dog.Name)      // Max (继承的字段)
fmt.Println(dog.Speak())   // Woof! (重写的方法)
fmt.Println(dog.Animal.Speak())  // Some sound (调用原方法)
```

---

## 6.4 方法值与方法表达式

### 学习清单

- [ ] 方法值（绑定接收者）
- [ ] 方法表达式
- [ ] 方法值与闭包

### 方法值与方法表达式

```go
type Person struct {
    Name string
}

func (p Person) SayHello(greeting string) string {
    return greeting + ", " + p.Name
}

// 方法值 - 绑定接收者
p := Person{Name: "Alice"}
sayHello := p.SayHello
fmt.Println(sayHello("Hi"))  // Hi, Alice

// 方法表达式 - 未绑定接收者
sayHelloFunc := Person.SayHello
fmt.Println(sayHelloFunc(p, "Hi"))  // Hi, Alice
```

---

## 6.5 封装

### 学习清单

- [ ] 封装原则
- [ ] setter/getter方法
- [ ] 包级别封装

### 封装示例

```go
type BankAccount struct {
    owner   string  // 小写，未导出
    balance float64 // 小写，未导出
}

// 构造函数
func NewBankAccount(owner string) *BankAccount {
    return &BankAccount{
        owner:   owner,
        balance: 0,
    }
}

// Getter
func (a *BankAccount) Balance() float64 {
    return a.balance
}

// Setter（带验证）
func (a *BankAccount) Deposit(amount float64) error {
    if amount <= 0 {
        return errors.New("amount must be positive")
    }
    a.balance += amount
    return nil
}

func (a *BankAccount) Withdraw(amount float64) error {
    if amount <= 0 {
        return errors.New("amount must be positive")
    }
    if amount > a.balance {
        return errors.New("insufficient funds")
    }
    a.balance -= amount
    return nil
}
```

---

## 参考资料

- 《Go语言圣经》第六章
- [Effective Go - Methods](https://golang.org/doc/effective_go#methods)
