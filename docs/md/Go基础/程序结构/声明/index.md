# 声明

> Go语言的四种声明：var、const、type、func

---

## 目录

- [声明概述](#声明概述)
- [变量声明（var）](#变量声明var)
- [常量声明（const）](#常量声明const)
- [类型声明（type）](#类型声明type)
- [函数声明（func）](#函数声明func)

---

## 声明概述

Go语言有**四种声明**：

| 关键字 | 说明 | 示例 |
|--------|------|------|
| `var` | 变量声明 | `var x int` |
| `const` | 常量声明 | `const PI = 3.14` |
| `type` | 类型声明 | `type User struct{}` |
| `func` | 函数声明 | `func add(a, b int) int` |

### 声明位置

```go
package main  // 包声明

import "fmt"  // 导入声明

// 包级别声明
var globalVar = "global"
const PI = 3.14
type User struct{}
func init() {}

func main() {
    // 函数内声明
    var localVar = "local"
    const localConst = 100
    type localType int
    func() {}()  // 匿名函数
}
```

---

## 变量声明（var）

### 基本语法

```go
var name type
var name type = expression
var name = expression
name := expression  // 短声明（仅函数内）
```

### 声明方式

#### 1. 完整声明

```go
var x int           // 零值初始化
var x int = 10      // 显式初始化
var x = 10          // 类型推断
```

#### 2. 批量声明

```go
var (
    name    string
    age     int
    active  bool
)

var (
    name   string = "Alice"
    age    int    = 30
    active bool   = true
)
```

#### 3. 并行声明

```go
var x, y int              // 两个int变量
var x, y = 1, 2           // 类型推断
var x, y = 1, "hello"     // 不同类型
```

#### 4. 短变量声明

```go
// 仅在函数内使用
func main() {
    x := 10
    name := "Alice"
    
    // 多变量
    x, y := 1, 2
    
    // 不同类型
    name, age := "Alice", 30
}
```

### 短声明 vs var

```go
// 短声明：简洁，适合局部变量
x := 10
err := someFunc()

// var：适合零值初始化或包级别
var buf [1024]byte        // 零值数组
var config = loadConfig() // 包级别变量
```

### 短声明的限制

```go
// 1. 仅在函数内使用
// x := 10  // 错误：函数外不能用

// 2. 不能声明后再用 :=
var x int
x := 10  // 错误：no new variables

// 3. 至少有一个新变量
x, y := 1, 2  // OK：y是新变量
x, y := 3, 4  // 错误：没有新变量

// 4. 可用于部分重声明
x, z := 10, 20  // OK：z是新变量，x是重赋值
```

### 零值

未显式初始化的变量会被赋予**零值**：

```go
var (
    i    int       // 0
    f    float64   // 0.0
    s    string    // "" (空字符串)
    b    bool      // false
    p    *int      // nil
    sl   []int     // nil
    m    map[string]int  // nil
    ch   chan int  // nil
    fn   func()    // nil
    err  error     // nil
)
```

---

## 常量声明（const）

### 基本语法

```go
const name = value
const name type = value
```

### 声明方式

```go
// 单个常量
const PI = 3.14159
const StatusOK = 200

// 批量声明
const (
    StatusOK    = 200
    StatusError = 500
)

// 类型指定
const MaxSize int = 1024
```

### iota 常量生成器

`iota` 是常量声明中的计数器：

```go
const (
    Sunday = iota    // 0
    Monday           // 1
    Tuesday          // 2
    Wednesday        // 3
    Thursday         // 4
    Friday           // 5
    Saturday         // 6
)

// 位运算
const (
    Read = 1 << iota    // 1 (0b0001)
    Write               // 2 (0b0010)
    Execute             // 4 (0b0100)
)

// 复杂表达式
const (
    KB = 1 << (10 * iota)  // 1 << 10 = 1024
    MB                      // 1 << 20
    GB                      // 1 << 30
    TB                      // 1 << 40
)

// 跳过值
const (
    _ = iota  // 跳过0
    KB = 1 << (10 * iota)  // 1 << 10
    MB
    GB
)
```

### 无类型常量

```go
// 无类型常量可以赋给任何兼容类型
const (
    a = 1        // 无类型整数
    b = 2.0      // 无类型浮点数
    c = "hello"  // 无类型字符串
)

var i int = a          // OK
var f float64 = a      // OK
var f2 float64 = b     // OK
var s string = c       // OK
```

### 常量 vs 变量

| 特性 | 常量 | 变量 |
|------|------|------|
| 声明关键字 | `const` | `var` |
| 运行时修改 | ❌ | ✅ |
| 类型指定 | 可选 | 可选 |
| 内存分配 | 不分配 | 分配 |
| 编译时计算 | ✅ | ❌ |

---

## 类型声明（type）

### 类型定义

创建**新类型**：

```go
type MyInt int           // 定义新类型
type User struct { ... } // 定义结构体
type Handler func(...)   // 定义函数类型
type Reader interface { ... } // 定义接口
```

### 类型别名

创建**别名**（Go 1.9+）：

```go
type MyInt = int  // MyInt 和 int 是同一类型

// 常见用途
type rune = int32
type byte = uint8
```

### 类型定义 vs 类型别名

```go
// 类型定义：创建新类型
type MyInt int
var m MyInt = 1
var i int = 1
// i = m  // 错误：类型不匹配
i = int(m)  // 需要显式转换

// 类型别名：同一类型
type MyInt2 = int
var m2 MyInt2 = 1
var i2 int = 1
i2 = m2  // OK：完全相同
```

### 结构体类型

```go
type User struct {
    Name string
    Age  int
}

// 嵌入
type Admin struct {
    User      // 匿名嵌入
    Role string
}

// 标签
type Person struct {
    Name string `json:"name" xml:"name"`
    Age  int    `json:"age" xml:"age"`
}
```

### 接口类型

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

// 组合
type ReadWriter interface {
    Reader
    Writer
}
```

### 函数类型

```go
type Handler func(http.ResponseWriter, *http.Request)
type CompareFunc func(a, b int) int

// 使用
func sort(items []int, compare CompareFunc) {
    // ...
}
```

---

## 函数声明（func）

### 基本语法

```go
func name(parameters) (results) {
    // 函数体
}
```

### 参数声明

```go
// 省略相同类型
func add(a, b int) int {
    return a + b
}

// 不同类型
func print(name string, age int) {
    // ...
}

// 可变参数
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}
```

### 返回值

```go
// 无返回值
func log(msg string) {
    fmt.Println(msg)
}

// 单返回值
func add(a, b int) int {
    return a + b
}

// 多返回值
func div(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// 命名返回值
func rectangle(width, height int) (area, perimeter int) {
    area = width * height
    perimeter = 2 * (width + height)
    return  // 裸返回
}
```

### 方法声明

```go
type User struct {
    Name string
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

---

## 学习清单

- [ ] 掌握四种声明的语法
- [ ] 理解变量声明和零值
- [ ] 掌握常量和 iota 的使用
- [ ] 理解类型定义和类型别名的区别
- [ ] 掌握函数声明的各种形式

---

## 参考资料

- 《Go语言圣经》第二章
- [Go语言规范 - Declarations](https://go.dev/ref/spec#Declarations_and_scope)
