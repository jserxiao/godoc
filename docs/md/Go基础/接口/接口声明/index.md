# 接口声明

> Go语言接口的声明语法和规则
>
> **如何声明接口？** 使用 `type` 关键字和 `interface{}` 来声明接口。接口内列出方法签名（方法名、参数、返回值），不需要方法体。任何拥有这些方法的类型就自动实现了该接口。这叫做"隐式实现"——Go 没有 `implements` 关键字。
>
> **接口设计原则：** Go 社区推崇"小接口"原则——接口应该只包含必要的方法。标准库中很多接口只有 1-2 个方法，如 `io.Reader` 只有 `Read` 一个方法。小接口更容易复用，因为满足它们的门槛低。记住：接口应该由使用者定义，而非实现者。

---

## 目录

- [接口语法](#接口语法)
- [方法签名](#方法签名)
- [接口组合](#接口组合)
- [空接口](#空接口)
- [接口设计原则](#接口设计原则)

---

## 接口语法

> **本节要点：** 掌握接口声明的基本语法，理解接口只定义行为规范。

### 基本语法

```go
type InterfaceName interface {
    Method1(参数) 返回值
    Method2(参数) 返回值
}
```

### 声明示例

```go
// 单方法接口
type Reader interface {
    Read(p []byte) (n int, err error)
}

// 多方法接口
type ReadWriter interface {
    Read(p []byte) (n int, err error)
    Write(p []byte) (n int, err error)
}

// 无方法接口
type Any interface{}
```

---

## 方法签名

### 方法签名格式

```go
type Calculator interface {
    Add(a, b int) int
    Subtract(a, b int) int
    Multiply(a, b int) int
}

type Stringer interface {
    String() string
}
```

### 方法签名规则

```go
type Example interface {
    // 无参数无返回值
    DoSomething()
    
    // 有参数无返回值
    Process(data []byte)
    
    // 无参数有返回值
    GetValue() int
    
    // 多返回值
    Divide(a, b int) (int, error)
    
    // 可变参数
    Sum(nums ...int) int
}
```

---

## 接口组合

### 接口嵌入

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

// 组合接口
type ReadWriter interface {
    Reader
    Writer
}

type ReadWriteCloser interface {
    Reader
    Writer
    Closer
}
```

### 组合示例

```go
func UseReader(r Reader) {
    // 只使用 Read 方法
}

func UseWriter(w Writer) {
    // 只使用 Write 方法
}

func UseReadWriter(rw ReadWriter) {
    // 同时使用 Read 和 Write
}
```

---

## 空接口

### any 类型

```go
// Go 1.18+ 的 any 类型
type any = interface{}

// 任何类型都实现了空接口
var i interface{}

i = 42
i = "hello"
i = []int{1, 2, 3}
i = struct{ Name string }{"Alice"}
```

### 使用场景

```go
// 1. 通用容器
var data []interface{}
data = append(data, 1, "hello", true)

// 2. 函数参数
func Print(v interface{}) {
    fmt.Println(v)
}

// 3. map 值
var m map[string]interface{}

// 4. JSON处理
func Unmarshal(data []byte, v interface{}) error
```

### 类型断言

```go
var i interface{} = "hello"

// 类型断言
s := i.(string)     // 不安全：失败会 panic

// 安全断言
s, ok := i.(string)
if ok {
    fmt.Println(s)
}

// type switch
switch v := i.(type) {
case string:
    fmt.Println("string:", v)
case int:
    fmt.Println("int:", v)
default:
    fmt.Printf("unknown: %T\n", v)
}
```

---

## 接口设计原则

### 接口越小越好

```go
// 好：小接口
type Reader interface {
    Read(p []byte) (n int, err error)
}

// 不好：大接口
type Service interface {
    DoA() error
    DoB() error
    DoC() error
    DoD() error
    DoE() error
}
```

### 接口命名

```go
// 单方法接口以 -er 结尾
type Reader interface { Read(...) }
type Writer interface { Write(...) }
type Closer interface { Close() error }
type Stringer interface { String() string }

// 多方法接口使用描述性名称
type ReadWriteCloser interface { ... }
type HTTPHandler interface { ... }
```

### 接口在消费者处定义

```go
// 不推荐：在实现处定义接口
package storage

type Storage interface {
    Save(data []byte) error
    Load() ([]byte, error)
}

type FileStorage struct{}
func (f *FileStorage) Save(data []byte) error { ... }
func (f *FileStorage) Load() ([]byte, error) { ... }

// 推荐：在使用处定义接口
package service

// 只需要 Save 方法
type Saver interface {
    Save(data []byte) error
}

func Process(s Saver) {
    // ...
}
```

---

## 学习清单

- [ ] 掌握接口声明语法
- [ ] 理解方法签名的格式
- [ ] 掌握接口组合
- [ ] 理解空接口和 any 类型
- [ ] 掌握接口设计原则

---

## 参考资料

- 《Go语言圣经》第七章
- [Go语言规范 - Interface types](https://go.dev/ref/spec#Interface_types)
