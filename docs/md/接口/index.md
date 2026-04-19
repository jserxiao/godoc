# 接口

> 本章节介绍Go语言的接口，包括接口定义、实现、类型断言和最佳实践

---

## 目录

- [7.1 接口约定](#71-接口约定)
- [7.2 接口类型](#72-接口类型)
- [7.3 实现接口](#73-实现接口)
- [7.4 接口值](#74-接口值)
- [7.5 标准库接口](#75-标准库接口)
- [7.6 类型断言](#76-类型断言)
- [7.7 接口最佳实践](#77-接口最佳实践)

---

## 7.1 接口约定

### 学习清单

- [ ] 接口概念
- [ ] 接口定义
- [ ] 接口的意义（多态、解耦）
- [ ] 鸭子类型

### 接口概念

接口是一种抽象类型，它只描述行为，不描述数据。Go语言的接口是**隐式实现**的，不需要显式声明"implements"。

```go
// 定义接口
type Writer interface {
    Write([]byte) (int, error)
}

// 隐式实现
type FileLogger struct{}

func (f FileLogger) Write(data []byte) (int, error) {
    // 实现Write方法
    return len(data), nil
}

// FileLogger 自动实现了 Writer 接口
```

---

## 7.2 接口类型

### 学习清单

- [ ] 接口声明
- [ ] 接口组合
- [ ] 空接口（interface{} / any）
- [ ] 接口嵌入

### 接口声明

```go
// 基本接口
type Reader interface {
    Read([]byte) (int, error)
}

// 接口组合
type ReadWriter interface {
    Reader
    Writer
}

// 空接口（Go 1.18+ 可用 any）
var anything interface{} = "hello"
var anything2 any = 123  // any 是 interface{} 的别名
```

---

## 7.3 实现接口

### 学习清单

- [ ] 隐式实现
- [ ] 接口实现条件
- [ ] 接口检查（编译时断言）
- [ ] 接口完整性检查

### 接口实现

```go
type Speaker interface {
    Speak() string
}

type Dog struct{}

func (d Dog) Speak() string {
    return "Woof!"
}

// 编译时检查接口实现
var _ Speaker = Dog{}      // 值类型
var _ Speaker = (*Dog)(nil) // 指针类型
```

---

## 7.4 接口值

### 学习清单

- [ ] 接口值结构（类型+值）
- [ ] 接口值比较
- [ ] 接口值与nil（nil接口vs空接口值）
- [ ] 接口值的动态类型
- [ ] 接口值的动态值

### 接口值内部结构

```go
// 接口值 = (type, value)
var r io.Reader
r = os.Stdin  // (type=*os.File, value=文件描述符)

// nil接口 vs 空接口值
var r1 io.Reader      // nil接口：type=nil, value=nil
var r2 io.Reader = (*os.File)(nil)  // 非nil接口：type=*os.File, value=nil

// r1 == nil 为 true
// r2 == nil 为 false
```

---

## 7.5 标准库接口

### 学习清单

- [ ] fmt.Stringer接口
- [ ] io.Reader接口
- [ ] io.Writer接口
- [ ] io.Closer接口
- [ ] io.ReadWriter接口
- [ ] sort.Interface接口
- [ ] http.Handler接口
- [ ] error接口
- [ ] context.Context接口

### 常用标准接口

```go
// fmt.Stringer - 类似Java的toString()
type Stringer interface {
    String() string
}

// io.Reader
type Reader interface {
    Read(p []byte) (n int, err error)
}

// io.Writer
type Writer interface {
    Write(p []byte) (n int, err error)
}

// http.Handler
type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}

// error
type error interface {
    Error() string
}
```

---

## 7.6 类型断言

### 学习清单

- [ ] 类型断言语法
- [ ] 类型断言与错误
- [ ] 类型开关（type switch）
- [ ] 类型断言最佳实践

### 类型断言示例

```go
var i interface{} = "hello"

// 类型断言
s := i.(string)    // 如果不是string会panic

// 带ok的类型断言
s, ok := i.(string)
if ok {
    fmt.Println(s)
}

// 类型开关
switch v := i.(type) {
case string:
    fmt.Printf("string: %s\n", v)
case int:
    fmt.Printf("int: %d\n", v)
default:
    fmt.Printf("unknown type: %T\n", v)
}
```

---

## 7.7 接口最佳实践

### 学习清单

- [ ] 接口设计原则
- [ ] 小接口优先
- [ ] 接口与实现分离
- [ ] 接口污染问题
- [ ] Accept interfaces, return structs

### 设计原则

1. **小接口优先**
```go
// 好的设计 - 小接口
type Reader interface {
    Read([]byte) (int, error)
}

// 不好的设计 - 大接口
type FileManager interface {
    Read([]byte) (int, error)
    Write([]byte) (int, error)
    Close() error
    Open(string) error
    // ... 太多方法
}
```

2. **Accept interfaces, return structs**
```go
// 好的设计
func Process(r io.Reader) *MyResult { ... }

// 不好的设计
func Process(r *MyReader) *MyResult { ... }
```

3. **接口在使用方定义，不在提供方定义**
```go
// 使用方定义自己需要的接口
type UserGetter interface {
    GetUser(id int) (*User, error)
}

// 提供方只需实现方法
type UserService struct {}
func (s *UserService) GetUser(id int) (*User, error) { ... }
```

---

## 参考资料

- 《Go语言圣经》第七章
- [Effective Go - Interfaces](https://golang.org/doc/effective_go#interfaces)
- [Go Data Structures: Interfaces](https://research.swtch.com/interfaces)
