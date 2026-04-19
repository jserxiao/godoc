# 常量深入

> Go语言常量深入理解

---

## 目录

- [常量基础](#常量基础)
- [iota枚举](#iota枚举)
- [无类型常量](#无类型常量)
- [最佳实践](#最佳实践)

---

## 常量基础

### 常量声明

```go
// 单个常量
const Pi = 3.14159

// 类型指定
const Pi float64 = 3.14159

// 常量组
const (
    StatusOK    = 200
    StatusError = 500
)

// 常量组中类型省略
const (
    a = 1
    b     // b = 1（继承上一个表达式）
    c     // c = 1
)
```

### 常量特点

```
Go常量特点：
┌─────────────────────────────────────────┐
│  1. 编译时确定值                        │
│  2. 必须是基本类型：数字、字符串、布尔  │
│  3. 不能取地址                         │
│  4. 不能修改                           │
│  5. 可以是无类型的                     │
└─────────────────────────────────────────┘
```

---

## iota枚举

### 基本用法

```go
const (
    Sunday = iota  // 0
    Monday         // 1
    Tuesday        // 2
    Wednesday      // 3
    Thursday       // 4
    Friday         // 5
    Saturday       // 6
)
```

### iota原理图解

```
iota在常量组中的行为：

const (
    a = iota    // iota = 0, a = 0
    b = iota    // iota = 1, b = 1
    c = iota    // iota = 2, c = 2
)

const (
    _  = iota   // iota = 0, 忽略
    KB = 1 << (10 * iota)  // iota = 1, KB = 1024
    MB = 1 << (10 * iota)  // iota = 2, MB = 1048576
    GB = 1 << (10 * iota)  // iota = 3, GB = 1073741824
)
```

### 高级用法

```go
// 跳过值
const (
    a = iota  // 0
    _         // 1 (跳过)
    c         // 2
)

// 位运算
const (
    Read   = 1 << iota  // 1 (0001)
    Write               // 2 (0010)
    Execute             // 4 (0100)
)

// 组合表达式
const (
    _ = iota
    _ int = iota * 10
)

// 复杂表达式
type Color int
const (
    Black Color = iota
    Red
    Green
    Blue
    Yellow = Red | Green
    Cyan   = Green | Blue
    Magenta= Red | Blue
    White  = Red | Green | Blue
)
```

---

## 无类型常量

### 什么是无类型常量

```
无类型常量：
┌─────────────────────────────────────────┐
│  1. 字面量没有固定类型                  │
│  2. 可以赋值给兼容类型的变量            │
│  3. 精度更高（至少256位）               │
│  4. 使用时才确定类型                    │
└─────────────────────────────────────────┘
```

### 无类型常量的优势

```go
const Pi = 3.14159265358979323846  // 无类型

var f32 float32 = Pi  // 隐式转换
var f64 float64 = Pi  // 隐式转换

fmt.Printf("%T\n", f32)  // float32
fmt.Printf("%T\n", f64)  // float64

// 如果声明为float64
const Pi64 float64 = 3.14159265358979323846

var f32 float32 = Pi64  // 编译错误！需要显式转换
```

### 默认类型

```go
const (
    a = 42        // 无类型整数，默认int
    b = 3.14      // 无类型浮点，默认float64
    c = "hello"   // 无类型字符串，默认string
    d = true      // 无类型布尔，默认bool
)

// 使用时确定类型
var i int = a        // a变为int
var f float64 = b    // b变为float64
var s string = c     // c变为string
```

---

## 最佳实践

### 使用常量代替魔法数字

```go
// 错误：魔法数字
if status == 200 {
    // ...
}

// 正确：使用常量
const StatusOK = 200
if status == StatusOK {
    // ...
}
```

### 枚举类型

```go
// 定义枚举类型
type StatusCode int

const (
    StatusOK StatusCode = iota
    StatusCreated
    StatusBadRequest
    StatusNotFound
    StatusInternalError
)

// 添加String方法
func (s StatusCode) String() string {
    switch s {
    case StatusOK:
        return "OK"
    case StatusCreated:
        return "Created"
    // ...
    default:
        return "Unknown"
    }
}
```

### 常量组

```go
// 相关常量放在一起
const (
    DefaultPort     = 8080
    DefaultTimeout  = 30 * time.Second
    MaxConnections  = 1000
)

// 使用iota定义一组相关值
const (
    _ = 1 << (10 * iota)
    KiB  // 1024
    MiB  // 1048576
    GiB  // 1073741824
    TiB  // 1099511627776
)
```

---

## 学习清单

- [ ] 理解常量基础
- [ ] 掌握iota用法
- [ ] 理解无类型常量
- [ ] 掌握最佳实践

---

## 参考资料

- [Go语言规范 - 常量](https://go.dev/ref/spec#Constants)
- [Effective Go - 常量](https://go.dev/doc/effective_go#constants)
