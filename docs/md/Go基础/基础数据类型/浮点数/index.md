# 浮点数

> Go语言的浮点类型：表示、运算和精度处理
>
> **什么是浮点数？** 浮点数是带有小数部分的数字，如 3.14、0.001、-2.5。Go 有两种浮点类型：`float32`（单精度，约 6 位有效数字）和 `float64`（双精度，约 15 位有效数字）。默认应使用 `float64`，除非有特殊需求（如节省内存或与外部系统交互）。
>
> **浮点数的精度问题：** 计算机用二进制存储浮点数，有些十进制小数无法精确表示。例如 0.1 + 0.2 ≠ 0.3（而是 ≈ 0.30000000000000004）。这是所有编程语言的共性问题，源于 IEEE 754 标准。涉及金额、精确计算时，应使用整数或 `math/big` 包。

---

## 目录

- [浮点类型](#浮点类型)
- [浮点运算](#浮点运算)
- [精度问题](#精度问题)
- [特殊值](#特殊值)
- [高精度计算](#高精度计算)

---

## 浮点类型

### IEEE 754 浮点数结构图解

```
┌─────────────────────────────────────────────────────────────┐
│                    IEEE 754 浮点数结构                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   float32 (32 位)：                                         │
│   ┌──────┬──────────────┬────────────────────────────┐     │
│   │ 符号 │  指数 (8位)  │      尾数 (23位)           │     │
│   │ 1位  │   范围: ±127 │   精度: 约6位小数          │     │
│   └──────┴──────────────┴────────────────────────────┘     │
│                                                             │
│   float64 (64 位)：                                         │
│   ┌──────┬───────────────┬────────────────────────────┐    │
│   │ 符号 │  指数 (11位)  │      尾数 (52位)           │    │
│   │ 1位  │   范围: ±1023 │   精度: 约15位小数         │    │
│   └──────┴───────────────┴────────────────────────────┘    │
│                                                             │
│   示例：float64 的 3.14 如何存储？                          │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ 符号: 0 (正数)                                       │  │
│   │ 指数: 10000000000 (1024-1=1023, 偏移表示)            │  │
│   │ 尾数: 100100011110101110000101000111...             │  │
│   │                                                     │  │
│   │ 实际存储是近似值: 3.14000000000000012434...         │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   这解释了为什么 0.1 + 0.2 ≠ 0.3！                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 两种浮点类型

| 类型 | 大小 | 精度 | 范围 |
|------|------|------|------|
| `float32` | 4字节 | 约6位小数 | ±3.4×10³⁸ |
| `float64` | 8字节 | 约15位小数 | ±1.8×10³⁰⁸ |

### IEEE 754 表示

```
float32: 1位符号 + 8位指数 + 23位尾数
float64: 1位符号 + 11位指数 + 52位尾数
```

### 类型选择

```go
// 推荐：默认使用 float64
var f float64 = 3.14

// 需要节省内存时用 float32
var f32 float32 = 3.14

// 字面量
f := 3.14        // float64
f := .707        // 0.707
f := 1e10        // 10000000000
f := 6.67e-11    // 6.67 × 10⁻¹¹
```

### 十六进制浮点数

```go
// Go 1.13+ 支持十六进制浮点数
f := 0x1p2       // 4.0 (1 × 2²)
f := 0x1.Fp+0    // 约1.94
```

---

## 浮点运算

### 算术运算

```go
a, b := 3.14, 2.0

fmt.Println(a + b)   // 5.14
fmt.Println(a - b)   // 1.14
fmt.Println(a * b)   // 6.28
fmt.Println(a / b)   // 1.57
```

### math 包函数

```go
import "math"

// 常量
fmt.Println(math.Pi)   // 3.141592653589793
fmt.Println(math.E)    // 2.718281828459045

// 取整
math.Floor(3.7)   // 3  向下取整
math.Ceil(3.2)    // 4  向上取整
math.Round(3.5)   // 4  四舍五入
math.Trunc(3.7)   // 3  截断小数

// 三角函数
math.Sin(math.Pi / 2)   // 1
math.Cos(0)             // 1
math.Tan(math.Pi / 4)   // 1

// 指数对数
math.Sqrt(16)     // 4
math.Pow(2, 3)    // 8
math.Exp(1)       // 2.718...
math.Log(math.E)  // 1
math.Log10(100)   // 2

// 比较和极值
math.Abs(-3.14)   // 3.14
math.Max(1, 2)    // 2
math.Min(1, 2)    // 1

// 符号
math.Signbit(-3.14)  // true（负数）
math.Copysign(3, -1) // -3
```

### 浮点比较

```go
// 直接比较可能有精度问题
a := 0.1 + 0.2
b := 0.3
fmt.Println(a == b)  // false! 精度问题

// 正确方式：使用误差容限
func almostEqual(a, b, epsilon float64) bool {
    return math.Abs(a-b) <= epsilon
}

fmt.Println(almostEqual(0.1+0.2, 0.3, 1e-9))  // true
```

---

## 精度问题

### 二进制表示问题

```go
// 不是所有十进制小数都能精确表示
fmt.Println(0.1 + 0.2)  // 0.30000000000000004

// 精度丢失
fmt.Printf("%.20f\n", 0.1)  // 0.10000000000000000555
```

### float32 vs float64

```go
var f32 float32 = 0.123456789
var f64 float64 = 0.123456789

fmt.Printf("%.10f\n", f32)  // 0.1234567890（精度不够）
fmt.Printf("%.10f\n", f64)  // 0.1234567890（更精确）
```

### 累积误差

```go
// 累加误差
var sum float64
for i := 0; i < 10; i++ {
    sum += 0.1
}
fmt.Println(sum)  // 0.9999999999999999 而非 1.0

// 解决：使用 Kahan Summation
func kahanSum(numbers []float64) float64 {
    var sum, compensation float64
    for _, num := range numbers {
        y := num - compensation
        t := sum + y
        compensation = (t - sum) - y
        sum = t
    }
    return sum
}
```

### 格式化输出

```go
f := 3.14159265359

// 默认格式
fmt.Sprintf("%f", f)      // "3.141593"

// 指定精度
fmt.Sprintf("%.2f", f)    // "3.14"
fmt.Sprintf("%.10f", f)   // "3.1415926536"

// 科学计数法
fmt.Sprintf("%e", f)      // "3.141593e+00"

// 自动选择
fmt.Sprintf("%g", f)      // "3.14159265359"
```

---

## 特殊值

### NaN 和 Inf

```go
import "math"

// 正无穷
posInf := math.Inf(1)
fmt.Println(posInf)  // +Inf

// 负无穷
negInf := math.Inf(-1)
fmt.Println(negInf)  // -Inf

// 非数字
nan := math.NaN()
fmt.Println(nan)     // NaN

// 检查
fmt.Println(math.IsInf(posInf, 1))  // true
fmt.Println(math.IsNaN(nan))        // true
```

### 特殊值运算

```go
// 无穷大运算
fmt.Println(1.0 / 0.0)    // +Inf
fmt.Println(-1.0 / 0.0)   // -Inf
fmt.Println(math.Inf(1) + 1)  // +Inf

// NaN 运算
fmt.Println(math.NaN() == math.NaN())  // false
fmt.Println(math.NaN() != math.NaN())  // true
fmt.Println(math.NaN() + 1)            // NaN

// 检查 NaN
if math.IsNaN(x) {
    // 处理 NaN
}
```

---

## 高精度计算

### big.Float

```go
import "math/big"

// 创建高精度浮点数
f1 := big.NewFloat(3.14159)
f2 := big.NewFloat(2.71828)

// 设置精度（位数）
f1.SetPrec(256)

// 运算
result := new(big.Float)
result.Add(f1, f2)    // 加
result.Sub(f1, f2)    // 减
result.Mul(f1, f2)    // 乘
result.Quo(f1, f2)    // 除

// 从字符串创建（精确）
f, _, _ := big.ParseFloat("3.14159265358979323846", 10, 0, big.ToNearestEven)
```

### big.Rat（有理数）

```go
import "math/big"

// 精确有理数运算
r1 := big.NewRat(1, 3)  // 1/3
r2 := big.NewRat(1, 6)  // 1/6

result := new(big.Rat)
result.Add(r1, r2)       // 1/3 + 1/6 = 1/2
fmt.Println(result)      // 1/2

// 浮点表示
fmt.Println(result.Float64())  // 0.5
```

---

## 学习清单

- [ ] 理解 float32 和 float64 的区别
- [ ] 了解 IEEE 754 浮点数表示
- [ ] 掌握 math 包常用函数
- [ ] 理解浮点数精度问题
- [ ] 了解 NaN 和 Inf 特殊值
- [ ] 掌握 big.Float 高精度计算

---

## 参考资料

- 《Go语言圣经》第三章
- [math 包文档](https://pkg.go.dev/math)
- [IEEE 754 浮点数](https://zh.wikipedia.org/wiki/IEEE_754)
