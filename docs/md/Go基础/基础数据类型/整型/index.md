# 整型

> Go语言的整数类型：有符号、无符号、运算和溢出处理
>
> **整数类型怎么选？** Go 提供了丰富的整数类型：`int` 和 `uint` 是最常用的，大小取决于平台（64位系统上是64位）；如果需要跨平台一致性，使用 `int64` 或 `int32`。处理二进制数据或网络协议时，使用固定大小的类型（如 `uint8`、`uint16`）。
>
> **整数溢出：** Go 的整数运算不会检查溢出——当值超出类型范围时，会"绕回"（wrapping）。比如 `int8` 类型的 127 加 1 变成 -128，而不是报错。这在某些场景（如哈希、加密）是有用的，但在其他场景是隐患。如果需要检测溢出，可以使用 `math/bits` 包或第三方库。

---

## 目录

- [整型类型](#整型类型)
- [整型运算](#整型运算)
- [位运算](#位运算)
- [溢出处理](#溢出处理)
- [大整数](#大整数)

---

## 整型类型

> **本节要点：** 熟悉 Go 提供的各种整数类型，理解有符号/无符号的区别，知道何时选择哪种类型。

### 有符号整型

| 类型 | 大小 | 范围 |
|------|------|------|
| `int` | 平台相关 | 32位: ±21亿, 64位: ±9.2×10¹⁸ |
| `int8` | 1字节 | -128 ~ 127 |
| `int16` | 2字节 | -32,768 ~ 32,767 |
| `int32` | 4字节 | -2,147,483,648 ~ 2,147,483,647 |
| `int64` | 8字节 | -9,223,372,036,854,775,808 ~ 9,223,372,036,854,775,807 |

### 无符号整型

| 类型 | 大小 | 范围 |
|------|------|------|
| `uint` | 平台相关 | 32位: 0~42亿, 64位: 0~1.8×10¹⁹ |
| `uint8` | 1字节 | 0 ~ 255 |
| `uint16` | 2字节 | 0 ~ 65,535 |
| `uint32` | 4字节 | 0 ~ 4,294,967,295 |
| `uint64` | 8字节 | 0 ~ 18,446,744,073,709,551,615 |
| `uintptr` | 指针大小 | 存放指针 |

### 别名类型

```go
type byte = uint8   // 字节
type rune = int32   // Unicode码点
```

### 类型选择建议

```go
// 一般整数：使用 int
var count int
var index int

// 明确大小：使用具体类型
var size int64      // 大文件大小
var hash uint32     // 哈希值

// 字节数据：使用 byte
var data []byte

// Unicode字符：使用 rune
var ch rune = '中'
```

---

## 整型运算

### 算术运算

```go
a, b := 10, 3

fmt.Println(a + b)   // 13 加
fmt.Println(a - b)   // 7  减
fmt.Println(a * b)   // 30 乘
fmt.Println(a / b)   // 3  除（整数除法）
fmt.Println(a % b)   // 1  取余
```

### 整数除法

```go
// 整数除法会截断小数
fmt.Println(7 / 3)    // 2
fmt.Println(-7 / 3)   // -2（向零截断）

// 获取精确结果
fmt.Println(float64(7) / float64(3))  // 2.333...
```

### 比较运算

```go
a, b := 10, 20

fmt.Println(a == b)  // false
fmt.Println(a != b)  // true
fmt.Println(a < b)   // true
fmt.Println(a <= b)  // true
fmt.Println(a > b)   // false
fmt.Println(a >= b)  // false
```

### 自增自减

```go
i := 10
i++  // i = 11
i--  // i = 10

// 注意：++ 和 -- 是语句，不是表达式
// j := i++  // 错误
```

---

## 位运算

> **本节要点：** 理解位运算的工作原理，掌握常见的位运算技巧。

### 位运算符

| 运算符 | 说明 | 示例 |
|--------|------|------|
| `&` | 按位与 | `0b1100 & 0b1010 = 0b1000` |
| `\|` | 按位或 | `0b1100 \| 0b1010 = 0b1110` |
| `^` | 按位异或 | `0b1100 ^ 0b1010 = 0b0110` |
| `&^` | 位清除 | `0b1100 &^ 0b1010 = 0b0100` |
| `<<` | 左移 | `0b0011 << 2 = 0b1100` |
| `>>` | 右移 | `0b1100 >> 2 = 0b0011` |

### 位运算示例

```go
a := 0b1100  // 12
b := 0b1010  // 10

fmt.Printf("%b\n", a & b)   // 1000 (8)   与
fmt.Printf("%b\n", a | b)   // 1110 (14)  或
fmt.Printf("%b\n", a ^ b)   // 0110 (6)   异或
fmt.Printf("%b\n", a &^ b)  // 0100 (4)   位清除
fmt.Printf("%b\n", a << 2)  // 110000 (48) 左移
fmt.Printf("%b\n", a >> 2)  // 11 (3)     右移
```

### 位运算应用

```go
// 1. 判断奇偶
func isEven(n int) bool {
    return n&1 == 0
}

// 2. 交换两数
func swap(a, b *int) {
    *a ^= *b
    *b ^= *a
    *a ^= *b
}

// 3. 权限标志
const (
    Read    = 1 << iota  // 1
    Write                 // 2
    Execute               // 4
)

func hasPermission(flags, perm int) bool {
    return flags&perm != 0
}

// 使用
flags := Read | Write
hasPermission(flags, Read)    // true
hasPermission(flags, Execute) // false

// 4. 快速乘除2
n := 16
n << 1  // 32 (乘2)
n >> 1  // 8 (除2)
```

### 取反运算

```go
// Go 中 ^ 是异或，单目 ^ 是取反
a := 0b1100
fmt.Printf("%b\n", ^a)  // ...11110011（按位取反）

// 获取特定位数的取反
mask := ^0b1111  // 创建高位全1的掩码
```

---

## 溢出处理

> **本节要点：** 理解整数溢出的行为（回绕），学会检测和避免溢出问题。

### 溢出行为

**整数溢出图解：**

```
┌─────────────────────────────────────────────────────────────┐
│                    整数溢出行为                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   int8 类型 (-128 ~ 127):                                  │
│                                                             │
│        ┌─────────────────────────────────────┐             │
│        │    -128 ← ← ← ← ← ← ← ← ← 127      │             │
│        │      ↑                       ↑      │             │
│        │      │   溢出后绕回            │      │             │
│        │      └───────────────────────┘      │             │
│        └─────────────────────────────────────┘             │
│                                                             │
│   示例:                                                    │
│   var i int8 = 127                                         │
│   i++  // i = -128 (回绕到最小值)                          │
│                                                             │
│   uint8 类型 (0 ~ 255):                                    │
│        ┌─────────────────────────────────────┐             │
│        │    0 ← ← ← ← ← ← ← ← ← 255         │             │
│        │    ↑                       ↑       │             │
│        │    │      溢出后绕回       │       │             │
│        │    └───────────────────────┘       │             │
│        └─────────────────────────────────────┘             │
│                                                             │
│   示例:                                                    │
│   var u uint8 = 255                                        │
│   u++  // u = 0 (回绕到0)                                  │
│                                                             │
│   ⚠️ Go 不检测溢出，需要程序员自行注意！                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```go
// 溢出会回绕
var i int8 = 127
i++  // -128（回绕到最小值）

var u uint8 = 255
u++  // 0（回绕到0）
```

### 检测溢出

```go
// 加法溢出检测
func addOverflow(a, b int64) (int64, bool) {
    if b > 0 && a > math.MaxInt64-b {
        return 0, true  // 溢出
    }
    if b < 0 && a < math.MinInt64-b {
        return 0, true  // 下溢
    }
    return a + b, false
}

// 乘法溢出检测
func mulOverflow(a, b int64) (int64, bool) {
    if a == 0 || b == 0 {
        return 0, false
    }
    result := a * b
    if result/a != b {
        return 0, true  // 溢出
    }
    return result, false
}
```

### 使用 math 包

```go
import "math"

// 类型范围
math.MaxInt8    // 127
math.MinInt8    // -128
math.MaxInt16   // 32767
math.MinInt16   // -32768
math.MaxInt32   // 2147483647
math.MinInt32   // -2147483648
math.MaxInt64   // 9223372036854775807
math.MinInt64   // -9223372036854775808

math.MaxUint8   // 255
math.MaxUint16  // 65535
math.MaxUint32  // 4294967295
math.MaxUint64  // 18446744073709551615
```

---

## 大整数

### big.Int

```go
import "math/big"

// 创建大整数
a := big.NewInt(123456789)
b := big.NewInt(987654321)

// 运算
result := new(big.Int)
result.Add(a, b)         // 加
result.Sub(a, b)         // 减
result.Mul(a, b)         // 乘
result.Div(a, b)         // 除
result.Mod(a, b)         // 取余

// 从字符串创建
big.NewInt(0).SetString("123456789012345678901234567890", 10)

// 比较
a.Cmp(b)  // -1: a<b, 0: a==b, 1: a>b
```

### big.Int 示例

```go
func factorial(n int64) *big.Int {
    result := big.NewInt(1)
    one := big.NewInt(1)
    
    for i := int64(2); i <= n; i++ {
        result.Mul(result, big.NewInt(i))
    }
    return result
}

// 计算 100!
fmt.Println(factorial(100))
```

---

## 学习清单

- [ ] 掌握各种整型类型及其范围
- [ ] 理解 int 和 uint 的平台相关性
- [ ] 掌握整型运算和位运算
- [ ] 理解溢出行为和检测方法
- [ ] 了解 big.Int 处理大整数

---

## 参考资料

- 《Go语言圣经》第三章
- [math/big 包文档](https://pkg.go.dev/math/big)
