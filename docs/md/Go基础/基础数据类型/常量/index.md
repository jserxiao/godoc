# 常量

> Go语言的常量：声明、iota 和无类型常量
>
> **什么是常量？** 常量是程序运行期间值不会改变的量。与变量不同，常量在编译时就确定了值，因此不能被修改、不能取地址、不会分配内存。常量用于定义程序中固定不变的值，如数学常数 π、配置参数、枚举值等。
>
> **Go 常量的特点：** 1) **编译时确定**：值必须在编译时就能计算出来；2) **无类型常量**：常量可以没有明确类型，赋值时自动转换；3) **iota 生成器**：在 const 块中自动递增，简化枚举定义。

---

## 目录

- [常量声明](#常量声明)
- [iota常量生成器](#iota常量生成器)
- [无类型常量](#无类型常量)
- [常量表达式](#常量表达式)
- [枚举模式](#枚举模式)

---

## 常量声明

### 常量与变量对比图解

```
┌─────────────────────────────────────────────────────────────┐
│                    常量 vs 变量                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   变量：                          常量：                    │
│   var x = 10                     const PI = 3.14159        │
│   ┌───────────────┐              ┌───────────────┐         │
│   │ 编译时：       │              │ 编译时：       │         │
│   │ 检查类型      │              │ 直接替换值    │         │
│   │ 分配内存地址   │              │ 无内存分配    │         │
│   └───────────────┘              └───────────────┘         │
│   ┌───────────────┐              ┌───────────────┐         │
│   │ 运行时：       │              │ 运行时：       │         │
│   │ 可修改值      │              │ 值固定不变    │         │
│   │ 可取地址      │              │ 不能取地址    │         │
│   │ 占用内存      │              │ 内联到代码中   │         │
│   └───────────────┘              └───────────────┘         │
│                                                             │
│   使用场景：                                                │
│   变量：计数器、用户输入、计算结果                         │
│   常量：数学常数、配置参数、枚举值                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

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
    PI       = 3.14159
    E        = 2.71828
    StatusOK = 200
)

// 类型指定
const MaxSize int = 1024
const Timeout time.Duration = 30 * time.Second
```

### 常量 vs 变量

| 特性 | 常量 (const) | 变量 (var) |
|------|--------------|------------|
| 值可变 | ❌ | ✅ |
| 编译时确定 | ✅ | ❌ |
| 内存分配 | 不分配 | 分配 |
| 取地址 | ❌ | ✅ |
| 类型指定 | 可选 | 可选 |

### 限制

```go
const x = 10

// 常量不能修改
// x = 20  // 错误

// 常量不能取地址
// fmt.Println(&x)  // 错误

// 常量表达式必须可编译时计算
// const y = getValue()  // 错误（如果不是常量表达式）
const y = len("hello")   // OK（内置函数）
```

---

## iota常量生成器

> **要点说明**：`iota` 是 Go 的常量计数器，只能在 const 块中使用。每遇到一个新的 const 块，iota 重置为 0；在同一个 const 块中，每新增一行常量声明，iota 加 1。iota 常用于定义枚举、位标志、存储单位等。

### iota 工作原理图解

```
┌─────────────────────────────────────────────────────────────┐
│                    iota 工作原理                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   const (                    iota 值    实际值              │
│       a = iota      //      0          0                   │
│       b             //      1          1                   │
│       c             //      2          2                   │
│   )                                                         │
│                                                             │
│   const (           // 新 const 块，iota 重置              │
│       d = iota      //      0          0                   │
│       e             //      1          1                   │
│   )                                                         │
│                                                             │
│   常见 iota 模式：                                          │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ // 1. 枚举                                           │  │
│   │ const (Sunday = iota; Monday; Tuesday)              │  │
│   │                                                     │  │
│   │ // 2. 位标志                                         │  │
│   │ const (Read = 1 << iota; Write; Execute)            │  │
│   │ // Read=1, Write=2, Execute=4                       │  │
│   │                                                     │  │
│   │ // 3. 存储单位                                       │  │
│   │ const (KB = 1 << (10 * iota); MB; GB)               │  │
│   │ // KB=1024, MB=1048576, GB=1073741824               │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 基本用法

`iota` 是常量声明中的计数器，从 0 开始：

```go
const (
    a = iota  // 0
    b         // 1
    c         // 2
)
```

### 遇到新 const 块重置

```go
const (
    a = iota  // 0
    b         // 1
)

const (
    c = iota  // 0（重置）
    d         // 1
)
```

### 常见模式

#### 枚举

```go
const (
    Sunday = iota
    Monday
    Tuesday
    Wednesday
    Thursday
    Friday
    Saturday
)

const (
    StatusPending = iota
    StatusRunning
    StatusCompleted
    StatusFailed
)
```

#### 位标志

```go
const (
    Read    = 1 << iota  // 1 (0b0001)
    Write                 // 2 (0b0010)
    Execute               // 4 (0b0100)
)

// 使用
perm := Read | Write
if perm&Read != 0 {
    fmt.Println("有读权限")
}
```

#### 存储单位

```go
const (
    _  = iota  // 忽略第一个值
    KB = 1 << (10 * iota)  // 1 << 10 = 1024
    MB                     // 1 << 20
    GB                     // 1 << 30
    TB                     // 1 << 40
)
```

#### 自定义表达式

```go
const (
    a = iota * 10  // 0
    b              // 10
    c              // 20
)

const (
    _ = iota
    a = 1 << iota  // 2
    b              // 4
    c              // 8
)
```

#### 复杂示例

```go
type Size int

const (
    _ Size = iota
    Small
    Medium
    Large
    ExtraLarge
)

const (
    maxSize = 1 << iota
    maxSize2
    maxSize4
)
```

---

## 无类型常量

### 概念

Go常量可以**没有固定类型**，称为无类型常量：

```go
const (
    a = 1           // 无类型整数
    b = 3.14        // 无类型浮点数
    c = "hello"     // 无类型字符串
    d = true        // 无类型布尔值
)
```

### 精度

无类型常量有**更高精度**：

```go
// 无类型常量可以表示任意精度的数
const (
    Big   = 1 << 100
    Small = Big >> 99
)

// 赋值时才确定类型
var x int = Small  // int 类型
var y float64 = Big >> 50  // 转为 float64 可能丢失精度
```

### 隐式转换

无类型常量可以赋给**兼容类型**：

```go
const a = 1

var i int = a       // OK
var f float64 = a   // OK
var u uint = a      // OK

const b = 3.14

var f32 float32 = b  // OK
var f64 float64 = b  // OK

// 不能赋给不兼容类型
// var s string = a  // 错误
```

### 类型推断规则

```go
const a = 1         // 无类型整数
const b = 3.14      // 无类型浮点数
const c = 1 + 3.14  // 无类型浮点数（混合运算）

// 赋值时确定类型
var x int = a           // int
var f float64 = b       // float64
var f2 float64 = a      // float64（隐式转换）
```

### 显式类型常量

```go
// 指定类型后，类型固定
const PI float64 = 3.14159

var f float64 = PI  // OK
// var f32 float32 = PI  // 错误：类型不匹配
```

---

## 常量表达式

### 编译时计算

```go
const (
    a     = 1 + 2           // 3
    b     = a * 2           // 6
    c     = len("hello")    // 5
    d     = unsafe.Sizeof(0) // 8
)

// 常量表达式可以使用内置函数
const (
    maxInt = ^uint64(0)
    minInt = -maxInt - 1
)
```

### 允许的运算

```go
// 算术运算
const a = 1 + 2 * 3   // 7

// 位运算
const b = 1 << 10     // 1024

// 比较运算（结果是布尔常量）
const c = 1 < 2       // true

// 类型转换
const d = int64(10)

// len, cap, real, imag, complex
const e = len("hello")
const f = complex(1, 2)
```

### 不允许的操作

```go
// 函数调用（除了内置函数）
// const a = getValue()  // 错误

// 运行时操作
// const b = time.Now()  // 错误

// 类型断言
// const c = interface{}(1).(int)  // 错误
```

---

## 枚举模式

### 基本枚举

```go
type Weekday int

const (
    Sunday Weekday = iota
    Monday
    Tuesday
    Wednesday
    Thursday
    Friday
    Saturday
)

func (w Weekday) String() string {
    return [...]string{"Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"}[w]
}
```

### 跳过值

```go
const (
    _ = iota             // 跳过 0
    KB = 1 << (10 * iota) // 1024
    MB                    // 1048576
)
```

### 自定义值

```go
const (
    StatusOK      = 200
    StatusCreated = 201
    StatusBadRequest = 400
    StatusNotFound = 404
    StatusError   = 500
)
```

### 枚举与 stringer

```go
//go:generate stringer -type=Status

type Status int

const (
    StatusUnknown Status = iota
    StatusPending
    StatusRunning
    StatusCompleted
    StatusFailed
)

// 运行 go generate 会生成 String() 方法
```

### 位标志枚举

```go
type Permission int

const (
    Read Permission = 1 << iota
    Write
    Execute
)

func (p Permission) Has(perm Permission) bool {
    return p&perm != 0
}

func (p Permission) Add(perm Permission) Permission {
    return p | perm
}

func (p Permission) Remove(perm Permission) Permission {
    return p &^ perm
}

// 使用
perm := Read | Write
fmt.Println(perm.Has(Read))    // true
fmt.Println(perm.Has(Execute)) // false
```

---

## 学习清单

- [ ] 掌握常量的声明方式
- [ ] 理解 iota 的工作原理
- [ ] 掌握 iota 的常见模式
- [ ] 理解无类型常量
- [ ] 掌握枚举模式的实现

---

## 参考资料

- 《Go语言圣经》第三章
- [Go语言规范 - Constants](https://go.dev/ref/spec#Constants)
