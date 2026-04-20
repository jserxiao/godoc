# 类型转换

> Go语言类型转换与类型断言
>
> **什么是类型转换？** 类型转换是把一种类型的值转换为另一种类型。Go 是强类型语言，不同类型之间不能直接赋值或运算，必须显式转换。例如 `int` 和 `float64` 是不同的类型，即使数值相同也不能直接比较，需要用 `int(x)` 或 `float64(x)` 转换。
>
> **类型转换 vs 类型断言：** 类型转换（`T(x)`）用于兼容类型之间，如数值类型、字符串和字节切片；类型断言（`x.(T)`）用于接口值到具体类型。类型转换可能丢失精度（如 float 转 int），类型断言可能失败（类型不匹配时 panic）。

---

## 目录

- [基本类型转换](#基本类型转换)
- [类型断言](#类型断言)
- [类型切换](#类型切换)
- [自定义类型转换](#自定义类型转换)

---

## 基本类型转换

### 类型转换规则图解

```
┌─────────────────────────────────────────────────────────────┐
│                    类型转换规则                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   数值类型转换：                                            │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ int ↔ int8, int16, int32, int64                    │  │
│   │ uint ↔ uint8, uint16, uint32, uint64               │  │
│   │ int ↔ float32, float64                             │  │
│   │ float32 ↔ float64                                  │  │
│   │                                                     │  │
│   │ 注意：大范围→小范围 可能溢出                        │  │
│   │       float→int 会丢失小数部分                      │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   字符串转换：                                              │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ string ↔ []byte     // UTF-8 字节序列               │  │
│   │ string ↔ []rune     // Unicode 码点                 │  │
│   │ string ↔ 数值        // 使用 strconv 包              │  │
│   │                                                     │  │
│   │ "hello" → []byte{'h','e','l','l','o'}              │  │
│   │ "你好" → []rune{20320, 22909}                      │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   不能直接转换的类型：                                      │
│   ❌ bool ↔ int                                       │
│   ❌ string ↔ int (需要 strconv)                       │
│   ❌ struct ↔ map                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 数值类型转换

```go
// 显式转换
var i int = 42
var f float64 = float64(i)
var u uint = uint(f)

// 精度丢失
f = 3.14159
i = int(f)  // 3，小数部分丢失

// 溢出
var big int64 = 1 << 60
var small int8 = int8(big)  // 溢出，结果不确定
```

### 字符串转换

```go
import "strconv"

// 数值 -> 字符串
s := strconv.Itoa(42)           // "42"
s := strconv.FormatInt(42, 10)  // "42"
s := strconv.FormatFloat(3.14, 'f', 2, 64)  // "3.14"

// 字符串 -> 数值
i, err := strconv.Atoi("42")           // 42
i, err := strconv.ParseInt("42", 10, 64)
f, err := strconv.ParseFloat("3.14", 64)

// 字符串 <-> []byte
b := []byte("hello")
s := string(b)

// 字符串 <-> []rune
r := []rune("你好")
s := string(r)
```

### 常见转换

```go
// bool -> string
func BoolToString(b bool) string {
    return strconv.FormatBool(b)
}

// interface{} -> 具体类型
// 使用类型断言
```

---

## 类型断言

### 基本语法

```go
var i interface{} = "hello"

// 断言
s := i.(string)  // 成功: s = "hello"
fmt.Println(s)

// 安全断言
s, ok := i.(string)
if ok {
    fmt.Println(s)
}

// 断言失败
n := i.(int)  // panic: interface conversion
```

### 类型断言原理

```
接口值结构：
┌─────────────────────┐
│  interface value    │
├──────────┬──────────┤
│  type    │  value   │
│ (类型信息)│ (实际值)  │
└──────────┴──────────┘

断言过程：
1. 检查type是否匹配目标类型
2. 匹配：返回value
3. 不匹配：panic或返回false
```

### 断言与指针

```go
var i interface{} = &User{Name: "Alice"}

// 必须匹配指针类型
u, ok := i.(*User)   // ok = true
u, ok := i.(User)    // ok = false
```

---

## 类型切换

### 基本语法

```go
var i interface{}

switch v := i.(type) {
case int:
    fmt.Printf("int: %d\n", v)
case string:
    fmt.Printf("string: %s\n", v)
case bool:
    fmt.Printf("bool: %t\n", v)
default:
    fmt.Printf("unknown: %T\n", v)
}
```

### 处理多种类型

```go
func process(i interface{}) {
    switch v := i.(type) {
    case nil:
        fmt.Println("nil")
    case int, int32, int64:
        fmt.Printf("integer: %v\n", v)
    case float32, float64:
        fmt.Printf("float: %v\n", v)
    case string:
        fmt.Printf("string: %s\n", v)
    case []interface{}:
        fmt.Printf("slice, length: %d\n", len(v))
    case map[string]interface{}:
        fmt.Printf("map, keys: %v\n", v)
    default:
        fmt.Printf("unknown type: %T\n", v)
    }
}
```

---

## 自定义类型转换

### 定义方法

```go
type Celsius float64
type Fahrenheit float64

// 转换方法
func (c Celsius) ToFahrenheit() Fahrenheit {
    return Fahrenheit(c*9/5 + 32)
}

func (f Fahrenheit) ToCelsius() Celsius {
    return Celsius((f - 32) * 5 / 9)
}

// 使用
c := Celsius(0)
f := c.ToFahrenheit()  // 32°F
```

### 实现Stringer

```go
type Point struct {
    X, Y int
}

func (p Point) String() string {
    return fmt.Sprintf("(%d, %d)", p.X, p.Y)
}

p := Point{X: 1, Y: 2}
fmt.Println(p)  // (1, 2)
```

### 实现Marshaler

```go
type User struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}

// 自定义JSON编码
func (u User) MarshalJSON() ([]byte, error) {
    type Alias User
    return json.Marshal(&struct {
        Alias
        Age string `json:"age"`
    }{
        Alias: Alias(u),
        Age:   fmt.Sprintf("%d岁", u.Age),
    })
}
```

---

## 学习清单

- [ ] 掌握基本类型转换
- [ ] 掌握类型断言
- [ ] 掌握类型切换
- [ ] 掌握自定义类型转换

---

## 参考资料

- [Go语言规范 - 类型转换](https://go.dev/ref/spec#Conversions)
- [strconv包](https://pkg.go.dev/strconv)
