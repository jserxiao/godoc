# 结构体

> Go语言的结构体：聚合数据类型
>
> **什么是结构体？** 结构体是将多个不同类型的字段组合在一起的复合数据类型。你可以把结构体想象成一个"容器"或"表格的一行"——比如描述一个人，需要姓名（string）、年龄（int）、是否在职（bool）等多个字段，结构体把它们打包在一起。
>
> **Go 的面向对象：** Go 没有类，结构体是 Go 实现面向对象编程的基础。通过结构体（封装数据）+ 方法（封装行为）+ 接口（多态），可以实现传统 OOP 的核心功能。Go 使用组合（嵌入其他结构体）而非继承来复用代码，更灵活也更简单。

---

## 目录

- [结构体基础](#结构体基础)
- [结构体嵌入](#结构体嵌入)
- [方法与结构体](#方法与结构体)
- [结构体标签](#结构体标签)
- [内存布局](#内存布局)
- [比较与深拷贝](#比较与深拷贝)

---

## 结构体基础

> **本节要点：** 理解结构体的核心概念——将相关数据组合在一起，是 Go 面向对象编程的基础。

### 定义结构体

> **结构体定义：** 使用 type 和 struct 关键字定义，字段名在类型前面。

```go
// 基本定义
type User struct {
    Name string  // 字段名 类型
    Age  int
}

// 字段标签（用于序列化等）
type Person struct {
    Name string `json:"name" xml:"name"`  // JSON和XML标签
    Age  int    `json:"age" xml:"age"`
}

// 空结构体：不占用内存
// 常用于 channel 信号、实现集合(set)
type Empty struct{}
var s struct{}  // size = 0
```

**结构体内存布局：**

```
┌─────────────────────────────────────────────────────────────┐
│                   结构体内存布局                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   type User struct {                                        │
│       Name string  // 16字节 (指针+长度)                    │
│       Age  int     // 8字节                                 │
│   }                                                         │
│                                                             │
│   内存布局:                                                 │
│   ┌────────────────────────────────────────┐               │
│   │ Name (string header)                   │               │
│   │ ┌──────────┬──────────┐               │               │
│   │ │ ptr (8B) │ len (8B) │               │               │
│   │ └──────────┴──────────┘               │               │
│   ├────────────────────────────────────────┤               │
│   │ Age (int)                              │               │
│   │ ┌──────────┐                           │               │
│   │ │  8 bytes │                           │               │
│   │ └──────────┘                           │               │
│   └────────────────────────────────────────┘               │
│   Total: 24 bytes                                           │
│                                                             │
│   空结构体 struct{} 不占用任何内存!                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 创建实例

> **多种创建方式：** 零值、字面量、指针、构造函数

```go
// 1. 零值声明
var u User  // Name = ""，Age = 0

// 2. 字面量（推荐使用字段名）
u := User{Name: "Alice", Age: 30}  // 清晰
u := User{Name: "Alice"}          // Age = 0（省略的字段为零值）
u := User{"Alice", 30}            // 不推荐：依赖顺序，容易出错

// 3. 指针创建
u := &User{Name: "Alice"}  // 返回 *User
u := new(User)             // 返回 *User，所有字段为零值

// 4. 构造函数（工厂模式）
func NewUser(name string, age int) *User {
    return &User{Name: name, Age: age}
}
u := NewUser("Alice", 30)
```

### 访问字段

```go
u := User{Name: "Alice", Age: 30}

// 值访问
fmt.Println(u.Name)  // "Alice"
u.Age = 31

// 指针访问（自动解引用）
p := &u
fmt.Println(p.Name)  // "Alice"
p.Age = 32
```

---

## 结构体嵌入

> **本节要点：** 理解 Go 的组合思想——通过嵌入实现代码复用，而非继承。

### 匿名嵌入

> **嵌入 vs 组合：** 嵌入的字段和方法可以被直接访问，像继承一样。

```go
type Address struct {
    City    string
    Country string
}

type User struct {
    Name string
    Address  // 匿名嵌入（没有字段名）
}

u := User{
    Name: "Alice",
    Address: Address{
        City:    "Beijing",
        Country: "China",
    },
}

// 嵌入字段的访问方式
fmt.Println(u.City)        // "Beijing" - 直接访问（提升）
fmt.Println(u.Address.City) // "Beijing" - 通过字段名访问
```

**嵌入与继承的区别：**

```
┌─────────────────────────────────────────────────────────────┐
│                 Go 嵌入 vs 传统继承                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   传统继承 (Java):                                          │
│   class User extends Person { }                             │
│   - User IS-A Person（是）                                 │
│   - 父类子类强耦合                                          │
│   - 单继承限制                                              │
│                                                             │
│   Go 嵌入:                                                  │
│   type User struct { Address }                              │
│   - User HAS-A Address（拥有）                             │
│   - 松耦合                                                  │
│   - 可以嵌入多个类型                                        │
│                                                             │
│   嵌入的效果:                                               │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ User struct {                                       │  │
│   │     Name string                                     │  │
│   │     Address struct {  ← 嵌入                        │  │
│   │         City string    ← 可直接访问: u.City        │  │
│   │         Country string  ← 可直接访问: u.Country    │  │
│   │     }                                               │  │
│   │ }                                                   │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   本质是语法糖，简化访问路径                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 嵌入类型方法

```go
type Logger struct{}

func (l *Logger) Log(msg string) {
    fmt.Println(msg)
}

type Service struct {
    Logger  // 嵌入Logger
}

func main() {
    s := Service{}
    s.Log("hello")  // 可以直接调用
    s.Logger.Log("hello")  // 也可以通过字段调用
}
```

### 字段冲突

```go
type A struct {
    Name string
}

type B struct {
    Name string
}

type C struct {
    A
    B
}

c := C{}
// c.Name = "test"  // 错误：歧义
c.A.Name = "test"   // 明确指定
c.B.Name = "test2"
```

### 组合模式

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type ReadWriter struct {
    *os.File  // 嵌入，自动实现Reader和Writer
}

func NewReadWriter(f *os.File) *ReadWriter {
    return &ReadWriter{f}
}
```

---

## 方法与结构体

> **本节要点：** 理解方法的接收者——值接收者复制结构体，指针接收者直接操作原结构体。

### 值接收者

> **值接收者：** 方法操作的是结构体的副本，不影响原结构体。

```go
type User struct {
    Name string
    Age  int
}

// 值接收者：u 是副本
func (u User) GetName() string {
    return u.Name  // 读取副本的值
}

// 值接收者修改副本，不影响原结构体
func (u User) SetNameBad(name string) {
    u.Name = name  // 修改的是副本，原结构体不变
}

u := User{Name: "Alice"}
u.SetNameBad("Bob")
fmt.Println(u.Name)  // "Alice" - 没有变化!
```

### 指针接收者

> **指针接收者：** 方法操作的是结构体的指针，可以修改原结构体。

```go
// 指针接收者：u 是指针
func (u *User) SetName(name string) {
    u.Name = name  // 修改原结构体
}

func (u *User) SetAge(age int) {
    u.Age = age
}

u := User{Name: "Alice"}
u.SetName("Bob")  // 自动取地址 &u
fmt.Println(u.Name)  // "Bob" - 修改成功!
```

### 接收者选择

> **如何选择：** 遵循一致性原则，优先使用指针接收者。

```
┌─────────────────────────────────────────────────────────────┐
│                  接收者选择原则                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   使用指针接收者的情况:                                     │
│   ✅ 需要修改结构体字段                                    │
│   ✅ 结构体较大，避免复制开销                              │
│   ✅ 一致性：如果某个方法用指针，其他也用指针              │
│   ✅ 包含 sync.Mutex 等不可复制的字段                      │
│                                                             │
│   使用值接收者的情况:                                       │
│   ✅ 结构体很小（基本类型、小结构体）                      │
│   ✅ 不需要修改，且想保证不可变性                          │
│   ✅ 简单的数据传输对象 (DTO)                               │
│                                                             │
│   经验法则:                                                 │
│   - 不确定时，用指针接收者                                 │
│   - 同一类型的所有方法保持一致                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```go
// 使用指针接收者：
// 1. 需要修改结构体
// 2. 结构体较大，避免复制
// 3. 一致性：如果某方法用指针，其他也用

// 使用值接收者：
// 1. 结构体很小
// 2. 不需要修改
// 3. 想要不可变性
```

### 方法值与方法表达式

```go
u := &User{Name: "Alice"}

// 方法值
getName := u.GetName
fmt.Println(getName())

// 方法表达式
setName := (*User).SetName
setName(u, "Bob")
```

---

## 结构体标签

### 常用标签

```go
type User struct {
    ID     int    `json:"id" xml:"id" db:"user_id"`
    Name   string `json:"name" xml:"name"`
    Age    int    `json:"age,omitempty"`
    Email  string `json:"email,omitempty"`
    Pass   string `json:"-"`  // 忽略
}
```

### 读取标签

```go
import "reflect"

t := reflect.TypeOf(User{})
field, _ := t.FieldByName("Name")
fmt.Println(field.Tag.Get("json"))  // "name"
```

### 常见标签用途

| 标签 | 用途 | 示例 |
|------|------|------|
| `json` | JSON序列化 | `json:"name,omitempty"` |
| `xml` | XML序列化 | `xml:"name"` |
| `yaml` | YAML序列化 | `yaml:"name"` |
| `db` | 数据库映射 | `db:"user_id"` |
| `form` | 表单绑定 | `form:"username"` |
| `validate` | 验证规则 | `validate:"required,email"` |

---

## 内存布局

> **本节要点：** 理解内存对齐——字段顺序影响结构体大小，合理排列可优化内存。

### 字段对齐

> **内存对齐：** CPU 读取对齐的内存更高效，编译器会插入填充字节。

```go
// 未优化的结构体
type A struct {
    a byte  // 1字节 + 7字节填充
    b int64 // 8字节
    c byte  // 1字节 + 7字节填充
}
// sizeof(A) = 24 字节

// 优化后的结构体
type B struct {
    b int64 // 8字节
    a byte  // 1字节
    c byte  // 1字节 + 6字节填充
}
// sizeof(B) = 16 字节
```

**内存对齐示意图：**

```
┌─────────────────────────────────────────────────────────────┐
│                    内存对齐原理                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   type A struct {        内存布局:                          │
│       a byte              ┌───┬─────────────────┬───┬─────┐│
│       b int64   →         │ a │ padding (7字节) │ b │ ... ││
│       c byte              └───┴─────────────────┴───┴─────┘│
│   }                         ↑    ↑                          │
│                            1B   7B填充                       │
│   为什么需要填充?          int64 需要 8 字节对齐             │
│   CPU 按块读取内存，对齐更高效                              │
│                                                             │
│   type B struct {        内存布局:                          │
│       b int64              ┌─────────────────┬───┬───┬─────┐│
│       a byte   →           │       b         │ a │ c │ pad  ││
│       c byte              └─────────────────┴───┴───┴─────┘│
│   }                         ↑                               │
│                            8B                               │
│   字段按大小降序排列，减少填充                              │
│                                                             │
│   优化原则: 大字段在前，小字段在后                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 查看大小

```go
import "unsafe"

type User struct {
    Name string  // 16字节
    Age  int     // 8字节
}

fmt.Println(unsafe.Sizeof(User{}))     // 24
fmt.Println(unsafe.Offsetof(User{}.Age))  // 16
```

### 内存对齐优化

```go
// 优化前
type Bad struct {
    a byte   // 1 + 7 padding
    b int64  // 8
    c byte   // 1 + 7 padding
    d int64  // 8
}
// total: 32 bytes

// 优化后
type Good struct {
    b int64  // 8
    d int64  // 8
    a byte   // 1
    c byte   // 1 + 6 padding
}
// total: 24 bytes
```

---

## 比较与深拷贝

### 可比较性

```go
// 字段都可比较，结构体可比较
type User struct {
    Name string
    Age  int
}

u1 := User{"Alice", 30}
u2 := User{"Alice", 30}
fmt.Println(u1 == u2)  // true

// 包含不可比较字段
type Data struct {
    Values []int  // 切片不可比较
}

var d1, d2 Data
// d1 == d2  // 错误
```

### 深拷贝

```go
import "encoding/json"

// JSON序列化实现深拷贝
func deepCopy(src, dst interface{}) error {
    data, err := json.Marshal(src)
    if err != nil {
        return err
    }
    return json.Unmarshal(data, dst)
}

// gob序列化
import "encoding/gob"

func deepCopyGob(src, dst interface{}) error {
    var buf bytes.Buffer
    enc := gob.NewEncoder(&buf)
    dec := gob.NewDecoder(&buf)
    
    if err := enc.Encode(src); err != nil {
        return err
    }
    return dec.Decode(dst)
}
```

### 浅拷贝

```go
type User struct {
    Name   string
    Scores []int
}

u1 := User{Name: "Alice", Scores: []int{1, 2, 3}}
u2 := u1  // 浅拷贝

u2.Name = "Bob"     // 不影响u1.Name
u2.Scores[0] = 100  // 影响u1.Scores（共享底层数组）

fmt.Println(u1.Scores)  // [100 2 3]
```

---

## 学习清单

- [ ] 掌握结构体的定义和创建
- [ ] 理解结构体嵌入和组合
- [ ] 掌握方法的值接收者和指针接收者
- [ ] 理解结构体标签的使用
- [ ] 了解结构体的内存布局
- [ ] 掌握结构体的比较和深拷贝

---

## 参考资料

- 《Go语言圣经》第四章
- [Go语言规范 - Struct types](https://go.dev/ref/spec#Struct_types)
