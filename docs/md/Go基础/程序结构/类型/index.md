# 类型

> Go语言的类型系统：基本类型、类型定义、类型别名和类型转换

---

## 目录

- [基本类型](#基本类型)
- [类型定义](#类型定义)
- [类型别名](#类型别名)
- [类型转换](#类型转换)
- [类型推断](#类型推断)

---

## 基本类型

### 数值类型

#### 整型

| 类型 | 大小 | 范围 |
|------|------|------|
| `int` | 平台相关 | 32或64位 |
| `int8` | 1字节 | -128 ~ 127 |
| `int16` | 2字节 | -32768 ~ 32767 |
| `int32` | 4字节 | -2147483648 ~ 2147483647 |
| `int64` | 8字节 | -9223372036854775808 ~ 9223372036854775807 |
| `uint` | 平台相关 | 32或64位 |
| `uint8` | 1字节 | 0 ~ 255 |
| `uint16` | 2字节 | 0 ~ 65535 |
| `uint32` | 4字节 | 0 ~ 4294967295 |
| `uint64` | 8字节 | 0 ~ 18446744073709551615 |
| `uintptr` | 指针大小 | 存放指针 |

#### 别名类型

```go
type byte = uint8   // 字节
type rune = int32   // Unicode码点
```

#### 浮点型

| 类型 | 大小 | 精度 |
|------|------|------|
| `float32` | 4字节 | 约6位小数 |
| `float64` | 8字节 | 约15位小数 |

#### 复数

| 类型 | 说明 |
|------|------|
| `complex64` | float32实部和虚部 |
| `complex128` | float64实部和虚部 |

```go
var c1 complex64 = 1 + 2i
var c2 complex128 = complex(3, 4)

real(c1)  // 1.0 实部
imag(c1)  // 2.0 虚部
```

### 布尔类型

```go
var b bool = true
var b2 bool = false
```

### 字符串类型

```go
var s string = "hello"
var raw string = `raw string\n`  // 原始字符串
```

### 类型大小

```go
import "unsafe"

fmt.Println(unsafe.Sizeof(int(0)))      // 8 (64位系统)
fmt.Println(unsafe.Sizeof(int32(0)))    // 4
fmt.Println(unsafe.Sizeof(float64(0)))  // 8
fmt.Println(unsafe.Sizeof(""))          // 16 (字符串头)
fmt.Println(unsafe.Sizeof(true))        // 1
```

---

## 类型定义

### 语法

```go
type NewType ExistingType
```

### 基本类型定义

```go
type MyInt int
type Age int
type Name string

// 使用
var age Age = 30
var name Name = "Alice"

// 类型检查
age = 30       // OK
// age = 30.5  // 错误
```

### 定义新类型的特性

```go
type MyInt int

var m MyInt = 10
var i int = 10

// 不同类型，不能直接赋值
// i = m  // 错误

// 需要显式转换
i = int(m)  // OK
m = MyInt(i)  // OK
```

### 结构体类型定义

```go
type User struct {
    Name string
    Age  int
}

type Config struct {
    Timeout time.Duration
    Retry   int
}
```

### 接口类型定义

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}
```

### 函数类型定义

```go
type Handler func(w http.ResponseWriter, r *http.Request)
type CompareFunc func(a, b int) int

// 使用
func sort(items []int, cmp CompareFunc) {
    // ...
}
```

### 方法

定义的类型可以添加方法：

```go
type MyInt int

func (m MyInt) Double() MyInt {
    return m * 2
}

func (m *MyInt) Increment() {
    *m++
}

// 使用
var x MyInt = 10
fmt.Println(x.Double())  // 20
x.Increment()
fmt.Println(x)  // 11
```

---

## 类型别名

### 语法

```go
type Alias = ExistingType
```

### 示例

```go
type MyInt = int      // MyInt 就是 int
type StringAlias = string

var m MyInt = 10
var i int = 10

i = m  // OK：完全相同的类型
```

### 内置别名

```go
type byte = uint8
type rune = int32
type any = interface{}  // Go 1.18+
```

### 类型定义 vs 类型别名

```go
// 类型定义：创建新类型
type MyInt int
var m MyInt = 1
var i int = 1
// i = m      // 错误：类型不匹配
i = int(m)    // 需要转换

// 类型别名：同一类型
type IntAlias = int
var a IntAlias = 1
var i2 int = 1
i2 = a        // OK：相同类型
```

### 使用场景

```go
// 类型定义：创建语义化的类型
type Age int
type UserID int64
type Currency float64

// 类型别名：代码重构迁移
type OldName = NewName  // 兼容旧代码
```

---

## 类型转换

### 基本语法

```go
TargetType(Expression)
```

### 数值转换

```go
var i int = 42
var f float64 = float64(i)
var u uint = uint(i)

// 小心精度丢失
var f float64 = 3.14
var i int = int(f)  // 3，丢失小数部分

// 大数转小数
var big int64 = 1<<40
var small int32 = int32(big)  // 可能溢出
```

### 字符串转换

```go
import "strconv"

// 数值 -> 字符串
s := strconv.Itoa(42)           // "42"
s := strconv.FormatFloat(3.14, 'f', 2, 64)  // "3.14"
s := fmt.Sprintf("%d", 42)      // "42"

// 字符串 -> 数值
i, _ := strconv.Atoi("42")              // 42
f, _ := strconv.ParseFloat("3.14", 64)  // 3.14

// 字节切片 <-> 字符串
b := []byte("hello")
s := string(b)

// rune -> 字符串
r := 'A'
s := string(r)  // "A"
```

### 接口类型断言

```go
var i interface{} = "hello"

// 类型断言
s := i.(string)     // 不安全：失败会 panic

// 安全断言
s, ok := i.(string)
if ok {
    fmt.Println(s)
}

// type switch
switch v := i.(type) {
case string:
    fmt.Println("string:", v)
case int:
    fmt.Println("int:", v)
default:
    fmt.Printf("unknown: %T\n", v)
}
```

### 指针转换

```go
// 不支持直接转换不同类型指针
var i int = 42
var f *float64

// 错误：不能直接转换
// f = (*float64)(&i)

// 使用 unsafe（不推荐）
import "unsafe"
f = (*float64)(unsafe.Pointer(&i))
```

---

## 类型推断

### 变量声明推断

```go
// var 声明
var x = 42          // int
var s = "hello"     // string
var f = 3.14        // float64
var b = true        // bool

// 短声明
x := 42             // int
s := "hello"        // string
f := 3.14           // float64
```

### 整数字面量

```go
// 无类型常量根据上下文推断
var i int = 42       // int
var f float64 = 42   // float64
var u uint = 42      // uint

// 大数推断
big := 1 << 40       // int (64位系统)
```

### 浮点字面量

```go
// 默认 float64
f := 3.14            // float64

// 显式指定
var f32 float32 = 3.14  // float32
```

### 复合字面量

```go
// 切片
s := []int{1, 2, 3}          // []int
s2 := []float64{1, 2, 3}     // []float64

// map
m := map[string]int{"a": 1}  // map[string]int

// 结构体
u := User{Name: "Alice"}     // User
```

### 函数返回值

```go
func getValue() interface{} {
    return 42
}

// 返回值类型推断
v := getValue()  // interface{}

// 需要类型断言
n, ok := v.(int)
```

---

## 学习清单

- [ ] 掌握Go的基本数据类型
- [ ] 理解类型定义和类型别名的区别
- [ ] 掌握类型转换语法
- [ ] 理解类型推断规则
- [ ] 了解数值精度问题

---

## 参考资料

- 《Go语言圣经》第三章
- [Go语言规范 - Types](https://go.dev/ref/spec#Types)
