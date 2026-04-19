# 浮点数精度问题

> Go语言浮点数精度与处理

---

## 目录

- [IEEE 754标准](#ieee-754标准)
- [精度问题](#精度问题)
- [解决方案](#解决方案)
- [最佳实践](#最佳实践)

---

## IEEE 754标准

### 浮点数表示

```
IEEE 754浮点数表示：
┌────────────────────────────────────────┐
│  符号位 │  指数位  │    尾数位        │
├────────────────────────────────────────┤
│ float32: 1位 | 8位  |    23位          │
│ float64: 1位 | 11位 |    52位          │
└────────────────────────────────────────┘

示例：0.15625的float32表示
┌─────┬─────────────┬────────────────────────┐
│  0  │ 01111100    │ 01000000000000000000000│
│符号位│   指数=124  │       尾数            │
└─────┴─────────────┴────────────────────────┘

值 = (-1)^0 × 1.01 × 2^(124-127) = 0.15625
```

### Go浮点类型

```go
// 两种浮点类型
var f32 float32 = 3.141592653589793
var f64 float64 = 3.141592653589793

fmt.Println(f32)  // 3.1415927 (精度丢失)
fmt.Println(f64)  // 3.141592653589793

// 精度范围
// float32: 约6-7位有效数字
// float64: 约15-16位有效数字
```

---

## 精度问题

### 经典精度问题

```go
// 0.1 + 0.2 ≠ 0.3
var a float64 = 0.1
var b float64 = 0.2
fmt.Println(a + b)  // 0.30000000000000004

// 比较
fmt.Println(a+b == 0.3)  // false!

// 原因：0.1和0.2在二进制中无法精确表示
```

### 精度丢失示例

```go
// 大数吃小数
var big float64 = 1e16
var small float64 = 1
fmt.Println(big + small == big)  // true! (1被丢失)

// 累加误差
var sum float64
for i := 0; i < 10; i++ {
    sum += 0.1
}
fmt.Println(sum)  // 0.9999999999999999
fmt.Println(sum == 1.0)  // false
```

### 特殊值

```go
// 无穷大
var inf = math.Inf(1)
fmt.Println(inf)  // +Inf

// 负无穷
var negInf = math.Inf(-1)
fmt.Println(negInf)  // -Inf

// NaN (Not a Number)
var nan = math.NaN()
fmt.Println(nan)  // NaN

// NaN的特殊性质
fmt.Println(nan == nan)  // false! NaN不等于任何值
fmt.Println(nan != nan)  // true

// 检查NaN
fmt.Println(math.IsNaN(nan))  // true
```

---

## 解决方案

### 使用合适的比较方式

```go
// 错误：直接比较
if a + b == 0.3 { }

// 正确：使用epsilon
const epsilon = 1e-9
func equal(a, b float64) bool {
    return math.Abs(a-b) < epsilon
}

// 或使用更智能的比较
func almostEqual(a, b float64) bool {
    return math.Abs(a-b) <= 1e-9 * math.Max(math.Abs(a), math.Abs(b))
}
```

### 使用big包处理精确计算

```go
import "math/big"

// 精确计算
func exactAdd(a, b string) string {
    x, _ := new(big.Float).SetString(a)
    y, _ := new(big.Float).SetString(b)
    result := new(big.Float).Add(x, y)
    return result.String()
}

// 示例
fmt.Println(exactAdd("0.1", "0.2"))  // 0.3
```

### 使用整数代替浮点数

```go
// 存储金额（以分为单位）
type Money int64  // 单位：分

func (m Money) String() string {
    return fmt.Sprintf("%.2f", float64(m)/100)
}

// 使用
price := Money(1999)  // 19.99元
total := price * 3    // 5997 (59.97元)
```

### 使用shopspring/decimal

```go
import "github.com/shopspring/decimal"

// 精确计算
price, _ := decimal.NewFromString("19.99")
quantity := decimal.NewFromInt(3)
total := price.Mul(quantity)
fmt.Println(total.String())  // 59.97

// 比较
a := decimal.NewFromFloat(0.1)
b := decimal.NewFromFloat(0.2)
c := decimal.NewFromFloat(0.3)
fmt.Println(a.Add(b).Equal(c))  // true
```

---

## 最佳实践

### 1. 使用float64

```go
// 优先使用float64
var f float64 = 3.14  // 推荐

// 除非内存敏感或与外部系统交互
var f32 float32 = 3.14  // 不推荐
```

### 2. 避免直接比较

```go
// 错误
if f == 0.3 { }

// 正确
if math.Abs(f-0.3) < 1e-9 { }
```

### 3. 金额使用整数或decimal

```go
// 错误：使用float存储金额
var price float64 = 19.99

// 正确：使用整数（分）
var price int64 = 1999

// 或使用decimal
var price decimal.Decimal = decimal.NewFromFloat(19.99)
```

### 4. 注意累加误差

```go
// 问题
var sum float64
for i := 0; i < n; i++ {
    sum += 0.1
}

// 改进：使用Kahan求和
func kahanSum(values []float64) float64 {
    var sum, c float64
    for _, v := range values {
        y := v - c
        t := sum + y
        c = (t - sum) - y
        sum = t
    }
    return sum
}
```

---

## 学习清单

- [ ] 理解IEEE 754标准
- [ ] 理解精度问题原因
- [ ] 掌握解决方案
- [ ] 掌握最佳实践

---

## 参考资料

- [IEEE 754](https://en.wikipedia.org/wiki/IEEE_754)
- [math/big包](https://pkg.go.dev/math/big)
- [shopspring/decimal](https://github.com/shopspring/decimal)
