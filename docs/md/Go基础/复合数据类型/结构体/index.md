# 结构体

> Go语言的结构体：聚合数据类型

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

### 定义结构体

```go
// 基本定义
type User struct {
    Name string
    Age  int
}

// 字段标签
type Person struct {
    Name string `json:"name" xml:"name"`
    Age  int    `json:"age" xml:"age"`
}

// 空结构体
type Empty struct{}
```

### 创建实例

```go
// 零值
var u User

// 字面量
u := User{Name: "Alice", Age: 30}
u := User{Name: "Alice"}  // Age = 0
u := User{"Alice", 30}    // 不推荐：依赖顺序

// 指针
u := &User{Name: "Alice"}
u := new(User)  // 零值指针

// 构造函数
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

### 匿名嵌入

```go
type Address struct {
    City    string
    Country string
}

type User struct {
    Name string
    Address  // 匿名嵌入
}

u := User{
    Name: "Alice",
    Address: Address{
        City:    "Beijing",
        Country: "China",
    },
}

// 直接访问嵌入字段
fmt.Println(u.City)     // "Beijing"
fmt.Println(u.Address.City)  // "Beijing"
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

### 值接收者

```go
type User struct {
    Name string
    Age  int
}

// 值接收者：不修改原结构体
func (u User) GetName() string {
    return u.Name
}
```

### 指针接收者

```go
// 指针接收者：可以修改原结构体
func (u *User) SetName(name string) {
    u.Name = name
}

func (u *User) SetAge(age int) {
    u.Age = age
}
```

### 接收者选择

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

### 字段对齐

```go
type A struct {
    a byte  // 1字节
    b int64 // 8字节
    c byte  // 1字节
}
// sizeof(A) = 24 (padding)

type B struct {
    b int64 // 8字节
    a byte  // 1字节
    c byte  // 1字节
}
// sizeof(B) = 16 (更紧凑)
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
