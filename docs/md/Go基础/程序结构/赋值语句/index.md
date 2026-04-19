# 赋值语句

> Go语言赋值语句详解

---

## 目录

- [基本赋值](#基本赋值)
- [多重赋值](#多重赋值)
- [赋值表达式](#赋值表达式)
- [自增自减](#自增自减)

---

## 基本赋值

### 赋值操作符

```go
// 标准赋值
var x int
x = 10

// 短变量声明（推荐）
x := 10

// 赋值表达式
x = 1 + 2
x = getValue()

// 指针赋值
var p *int = &x
*p = 20  // 通过指针赋值
```

### 变量声明方式

```go
// 方式1：var声明 + 赋值
var x int = 10

// 方式2：var声明，后赋值
var x int
x = 10

// 方式3：短变量声明（函数内）
x := 10

// 方式4：var组
var (
    x = 10
    y = 20
    z = 30
)
```

---

## 多重赋值

### 基本用法

```go
// 交换变量
a, b := 1, 2
a, b = b, a  // a=2, b=1

// 多变量声明
x, y, z := 1, 2, 3

// 多变量赋值
x, y, z = 10, 20, 30
```

### 函数返回多个值

```go
func divmod(a, b int) (int, int) {
    return a / b, a % b
}

// 接收多个返回值
quotient, remainder := divmod(10, 3)

// 忽略某个返回值
quotient, _ := divmod(10, 3)
```

### map查找

```go
m := map[string]int{"a": 1, "b": 2}

// ok表示key是否存在
value, ok := m["a"]
if ok {
    fmt.Println(value)
}

// 忽略存在性检查
value := m["a"]  // 如果key不存在，value为零值
```

### 类型断言

```go
var i interface{} = "hello"

// 安全断言
s, ok := i.(string)
if ok {
    fmt.Println(s)
}
```

---

## 赋值表达式

### 可赋值性

```go
// 类型必须匹配
var x int
x = 10       // 正确
x = 10.0     // 正确（无类型常量）
x = 10.5     // 错误（不能赋值）

// 无类型常量可以赋值
var f float64
f = 42       // 正确：无类型整数赋给float64

// nil只能赋给指针、接口、slice等
var p *int = nil
var s []int = nil
var m map[string]int = nil
```

### 隐式转换

```go
// 数字类型转换
var i int = 42
var f float64 = float64(i)  // 显式转换
var u uint = uint(i)        // 显式转换

// 字符串转换
s := string(42)    // "*" (ASCII码42的字符)
s := strconv.Itoa(42)  // "42"

// 切片转换
b := []byte("hello")
s := string(b)
```

---

## 自增自减

### 自增自减操作符

```go
var x int = 10

// 自增
x++  // x = 11

// 自减
x--  // x = 10

// 注意：Go中++和--是语句，不是表达式
// 不能用于赋值或比较
y := x++  // 编译错误！
if x++ > 10 { }  // 编译错误！
```

### 与其他语言的区别

```
Go自增自减特点：
┌─────────────────────────────────────────┐
│  1. 只有后缀：x++、x--                  │
│  2. 没有前缀：++x、--x 不存在           │
│  3. 是语句，不是表达式                  │
│  4. 不能作为其他表达式的一部分          │
└─────────────────────────────────────────┘
```

### 复合赋值操作符

```go
var x int = 10

x += 5   // x = x + 5  -> 15
x -= 3   // x = x - 3  -> 12
x *= 2   // x = x * 2  -> 24
x /= 4   // x = x / 4  -> 6
x %= 4   // x = x % 4  -> 2

// 位运算
x &= 0xFF  // 按位与
x |= 0xFF  // 按位或
x ^= 0xFF  // 按位异或
x <<= 2    // 左移
x >>= 2    // 右移
```

---

## 学习清单

- [ ] 理解基本赋值
- [ ] 掌握多重赋值
- [ ] 理解可赋值性
- [ ] 理解自增自减特点

---

## 参考资料

- [Go语言规范 - 赋值语句](https://go.dev/ref/spec#Assignment_statements)
