# 基础数据类型

> Go语言的基础数据类型：整型、浮点数、字符串、布尔型和常量

---

## 目录

- [3.1 整型](./整型/index.md)
- [3.2 浮点数](./浮点数/index.md)
- [3.3 字符串](./字符串/index.md)
- [3.4 常量](./常量/index.md)

---

## 模块概览

Go语言的基础数据类型包括数值类型、布尔类型和字符串类型。

### 类型分类

```
基础类型
├── 数值类型
│   ├── 整型
│   │   ├── 有符号: int, int8, int16, int32, int64
│   │   └── 无符号: uint, uint8, uint16, uint32, uint64, uintptr
│   ├── 浮点型: float32, float64
│   └── 复数: complex64, complex128
├── 布尔类型: bool
└── 字符串类型: string
```

### 别名类型

```go
type byte = uint8   // 字节类型
type rune = int32   // Unicode码点
type any = interface{}  // 任意类型（Go 1.18+）
```

---

## 快速参考

### 零值

```go
var i int       // 0
var f float64   // 0.0
var s string    // ""
var b bool      // false
```

### 类型大小

```go
import "unsafe"

unsafe.Sizeof(int(0))       // 8 (64位系统)
unsafe.Sizeof(float64(0))   // 8
unsafe.Sizeof(string(""))   // 16
unsafe.Sizeof(true)         // 1
```

### 类型转换

```go
// 显式转换
var i int = 42
var f float64 = float64(i)
var u uint = uint(i)

// 字符串转换
s := strconv.Itoa(42)       // int -> string
i, _ := strconv.Atoi("42")  // string -> int
```

---

## 参考资料

- 《Go语言圣经》第三章
- [Go语言规范 - Types](https://go.dev/ref/spec#Types)
