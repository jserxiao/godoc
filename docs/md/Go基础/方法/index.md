# 方法

> Go语言的方法：定义、接收者、组合和接口实现

---

## 目录

- [6.1 方法声明](./方法声明/index.md)
- [6.2 指针接收者](./指针接收者/index.md)
- [6.3 方法组合](./方法组合/index.md)
- [6.4 方法值与表达式](./方法值与表达式/index.md)

---

## 模块概览

方法是带有**接收者**的函数，Go通过方法实现面向对象编程。

### 核心概念

```
方法
├── 方法声明
│   ├── 值接收者
│   └── 指针接收者
├── 方法调用
│   ├── 值调用
│   └── 指针调用
├── 方法组合
│   ├── 结构体嵌入
│   └── 方法提升
└── 接口实现
    ├── 隐式实现
    └── 接口满足
```

### 学习目标

- 掌握方法的声明语法
- 理解值接收者和指针接收者的区别
- 掌握方法组合和嵌入
- 理解方法值和方法表达式

---

## 快速参考

### 方法声明

```go
type User struct {
    Name string
    Age  int
}

// 值接收者
func (u User) GetName() string {
    return u.Name
}

// 指针接收者
func (u *User) SetName(name string) {
    u.Name = name
}
```

### 方法调用

```go
u := User{Name: "Alice", Age: 30}
fmt.Println(u.GetName())  // 值调用

p := &u
p.SetName("Bob")          // 指针调用
u.SetName("Bob")          // 自动取地址
```

---

## 参考资料

- 《Go语言圣经》第六章
- [Go语言规范 - Method declarations](https://go.dev/ref/spec#Method_declarations)
