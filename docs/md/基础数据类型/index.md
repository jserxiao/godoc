# 基础数据类型

> 本章节介绍Go语言的基础数据类型，包括整型、浮点数、复数、布尔型、字符串和常量

---

## 目录

- [3.1 整型](#31-整型)
- [3.2 浮点数](#32-浮点数)
- [3.3 复数](#33-复数)
- [3.4 布尔型](#34-布尔型)
- [3.5 字符串](#35-字符串)
- [3.6 常量](#36-常量)

---

## 3.1 整型

### 学习清单

- [ ] int、int8、int16、int32、int64
- [ ] uint、uint8、uint16、uint32、uint64
- [ ] rune（int32别名，Unicode码点）
- [ ] byte（uint8别名）
- [ ] uintptr（指针大小）
- [ ] 整型运算（+、-、*、/、%）
- [ ] 位运算（&、|、^、&^、<<、>>）
- [ ] 整型溢出处理
- [ ] big.Int大整数

### 整型类型

| 类型 | 说明 | 范围 |
|------|------|------|
| int8 | 有符号8位 | -128 到 127 |
| int16 | 有符号16位 | -32768 到 32767 |
| int32 | 有符号32位 | -2147483648 到 2147483647 |
| int64 | 有符号64位 | -9223372036854775808 到 9223372036854775807 |
| uint8 | 无符号8位 | 0 到 255 |
| uint16 | 无符号16位 | 0 到 65535 |
| uint32 | 无符号32位 | 0 到 4294967295 |
| uint64 | 无符号64位 | 0 到 18446744073709551615 |

### 位运算

```go
&   // 按位与
|   // 按位或
^   // 按位异或
&^  // 位清除
<<  // 左移
>>  // 右移
```

---

## 3.2 浮点数

### 学习清单

- [ ] float32、float64
- [ ] 浮点数表示（IEEE 754）
- [ ] 浮点数运算
- [ ] 精度问题与解决方案
- [ ] 特殊值（NaN、Inf）
- [ ] math包常用函数
- [ ] big.Float高精度

### 浮点数示例

```go
var f1 float32 = 3.14
var f2 float64 = 3.14159265358979

// math包常用函数
math.Floor(3.7)   // 3
math.Ceil(3.2)    // 4
math.Round(3.5)   // 4
math.Sqrt(16)     // 4
math.Pow(2, 3)    // 8
```

---

## 3.3 复数

### 学习清单

- [ ] complex64、complex128
- [ ] 复数创建（complex函数）
- [ ] 复数运算
- [ ] real()、imag()函数
- [ ] cmath包

### 复数示例

```go
var c1 complex64 = 1 + 2i
var c2 complex128 = complex(3, 4)

// 获取实部和虚部
real(c1)  // 1
imag(c1)  // 2
```

---

## 3.4 布尔型

### 学习清单

- [ ] bool类型（true、false）
- [ ] 布尔运算（&&、||、!）
- [ ] 短路求值

### 布尔运算

```go
true && true   // true
true && false  // false
true || false  // true
!true          // false

// 短路求值
false && someFunc()  // someFunc()不会执行
true || someFunc()   // someFunc()不会执行
```

---

## 3.5 字符串

### 学习清单

- [ ] 字符串本质（不可变字节序列）
- [ ] 字符串字面量（原始字符串、解释字符串）
- [ ] Unicode与UTF-8编码
- [ ] rune类型与字符遍历
- [ ] 字符串操作（拼接、分割、查找）
- [ ] strings包详解
- [ ] strconv包（类型转换）
- [ ] bytes包
- [ ] strings.Builder高效拼接
- [ ] 字符串底层实现

### 字符串示例

```go
// 普通字符串
s1 := "hello\nworld"

// 原始字符串（不转义）
s2 := `hello\nworld`

// 字符串遍历
for i, r := range "你好" {
    fmt.Printf("%d: %c\n", i, r)
}

// strings包常用函数
strings.Contains("hello", "ell")  // true
strings.Split("a,b,c", ",")       // ["a", "b", "c"]
strings.Join([]string{"a", "b"}, "-")  // "a-b"
strings.Replace("hello", "l", "L", -1) // "heLLo"
```

---

## 3.6 常量

### 学习清单

- [ ] 常量声明（const）
- [ ] iota常量生成器
- [ ] 无类型常量
- [ ] 常量表达式
- [ ] 枚举常量

### iota示例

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

// 位运算示例
const (
    FlagA = 1 << iota  // 1
    FlagB              // 2
    FlagC              // 4
    FlagD              // 8
)
```

---

## 参考资料

- 《Go语言圣经》第三章
- [Go by Example - Strings](https://gobyexample.com/strings)
