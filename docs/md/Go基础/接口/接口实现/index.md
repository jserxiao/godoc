# 接口实现

> Go语言的隐式接口实现机制

---

## 目录

- [隐式实现](#隐式实现)
- [实现规则](#实现规则)
- [方法集与接口](#方法集与接口)
- [接口满足检查](#接口满足检查)

---

## 隐式实现

### 基本概念

Go语言采用**隐式实现**：类型只需实现接口的所有方法，无需显式声明。

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type File struct {
    // ...
}

// File 实现了 Reader 接口（隐式）
func (f *File) Read(p []byte) (n int, err error) {
    // 实现
}

// 无需声明 "implements Reader"
var r Reader = &File{}  // OK
```

### 多接口实现

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type Closer interface {
    Close() error
}

type File struct{}

func (f *File) Read(p []byte) (n int, err error) { return 0, nil }
func (f *File) Write(p []byte) (n int, err error) { return 0, nil }
func (f *File) Close() error { return nil }

// *File 同时实现了 Reader, Writer, Closer
var r Reader = &File{}
var w Writer = &File{}
var c Closer = &File{}
```

---

## 实现规则

### 方法签名匹配

```go
type Processor interface {
    Process(data string) error
}

type MyProcessor struct{}

// 方法签名必须完全匹配
func (p *MyProcessor) Process(data string) error {
    return nil
}

// 以下不会实现接口
// func (p *MyProcessor) Process(data []byte) error { }  // 参数类型不同
// func (p *MyProcessor) process(data string) error { }  // 小写，未导出
```

### 接收者类型

```go
type Incrementer interface {
    Increment()
}

type Counter struct {
    value int
}

// 值接收者
func (c Counter) Increment() {
    c.value++  // 不影响原值
}

// 指针接收者
func (c *Counter) IncrementPointer() {
    c.value++  // 影响原值
}

func main() {
    var c Counter
    
    // 值类型可以实现接口
    var i Incrementer = c
    i.Increment()
    
    // 指针类型也可以
    i = &c
    i.Increment()
}
```

---

## 方法集与接口

### 方法集规则

| 类型 | 值接收者方法 | 指针接收者方法 |
|------|--------------|----------------|
| `T` | ✅ 可调用 | ❌ 不可调用（自动取地址） |
| `*T` | ✅ 可调用 | ✅ 可调用 |

### 接口实现规则

```go
type Setter interface {
    SetValue(int)
}

type Value struct {
    x int
}

// 指针接收者方法
func (v *Value) SetValue(x int) {
    v.x = x
}

func main() {
    var v Value
    
    // 值类型未实现 Setter
    // var s Setter = v  // 错误
    
    // 指针类型实现了 Setter
    var s Setter = &v  // OK
    s.SetValue(10)
}
```

### 设计建议

```go
// 如果方法需要修改接收者，使用指针接收者
// 此时应该使用指针类型实现接口

type Counter interface {
    Increment()
    Value() int
}

type MyCounter struct {
    value int
}

func (c *MyCounter) Increment() {
    c.value++
}

func (c *MyCounter) Value() int {
    return c.value
}

// 使用指针类型
func NewCounter() Counter {
    return &MyCounter{}
}
```

---

## 接口满足检查

### 编译时检查

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type File struct{}

func (f *File) Read(p []byte) (n int, err error) {
    return 0, nil
}

// 编译时检查
var _ Reader = (*File)(nil)  // 如果未实现，编译报错
```

### 运行时检查

```go
import "reflect"

func implementsInterface(v interface{}, t reflect.Type) bool {
    return reflect.TypeOf(v).Implements(t)
}

// 检查是否实现 io.Reader
readerType := reflect.TypeOf((*io.Reader)(nil)).Elem()
fmt.Println(implementsInterface(&File{}, readerType))  // true
```

### 接口断言

```go
func assertInterface(r interface{}) {
    if _, ok := r.(io.Reader); ok {
        fmt.Println("实现了 io.Reader")
    }
}
```

---

## 学习清单

- [ ] 理解隐式实现的概念
- [ ] 掌握方法签名匹配规则
- [ ] 理解方法集与接口的关系
- [ ] 掌握接口满足检查方法

---

## 参考资料

- 《Go语言圣经》第七章
- [Go语言规范 - Method sets](https://go.dev/ref/spec#Method_sets)
