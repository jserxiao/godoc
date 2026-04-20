# 字符串

> Go语言的字符串类型：不可变字节序列、Unicode和UTF-8编码
>
> **什么是字符串？** Go 中的字符串是**不可变的字节序列**。不同于 Python 或 Java，Go 字符串不一定是 Unicode 字符序列——它可以是任意字节，包括二进制数据。字符串内部是一个指针（指向字节数组）和一个长度，赋值时只复制这两个字段，不复制底层数据。
>
> **UTF-8 与 Unicode：** Unicode 是字符集（给每个字符分配一个数字），UTF-8 是编码方式（如何用字节表示这些数字）。Go 源代码必须是 UTF-8 编码，字符串字面量也会自动编码为 UTF-8。但 Go 字符串可以包含任意字节——理解这一点对处理二进制数据很重要。

---

## 目录

- [字符串基础](#字符串基础)
- [字符串操作](#字符串操作)
- [Unicode与UTF-8](#unicode与utf-8)
- [字符串转换](#字符串转换)
- [性能优化](#性能优化)

---

## 字符串基础

> **本节要点：** 理解字符串的本质——不可变字节序列，区别于其他语言的字符串。

### 字符串本质

Go字符串是**不可变的字节序列**。

**核心特点：**
- **不可变**：一旦创建，内容不能修改
- **字节序列**：不一定是字符序列，可以是任意字节
- **轻量复制**：赋值只复制指针和长度，不复制底层数据

```
┌─────────────────────────────────────────────────────────────┐
│                    字符串内存结构                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   s := "hello"                                             │
│                                                             │
│   字符串结构体 (16字节):                                    │
│   ┌───────────────────────────────────────┐                │
│   │  ptr (8字节)  │  len (8字节) = 5      │                │
│   └───────────────┴───────────────────────┘                │
│         │                                                   │
│         ▼                                                   │
│   底层数组 (只读):                                         │
│   ┌────┬────┬────┬────┬────┐                               │
│   │'h' │'e' │'l' │'l' │'o' │                               │
│   │104 │101 │108 │108 │111 │  ASCII 码                     │
│   └────┴────┴────┴────┴────┘                               │
│                                                             │
│   字符串 s = 指针 + 长度                                    │
│   赋值时: s2 := s  // 只复制指针和长度，共享底层数组        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```go
// 字符串本质
type stringStruct struct {
    str unsafe.Pointer  // 底层数组指针
    len int             // 长度（字节数，不是字符数！）
}
```

### 字符串声明

> **两种方式：** 双引号（解释字符串）和反引号（原始字符串）

```go
// 双引号字符串（解释字符串）
// 转义字符会被解析
s1 := "hello\nworld"  // 包含换行符
s2 := "he says \"hi\""  // 包含引号

// 反引号字符串（原始字符串）
// 所有字符原样输出，不支持转义
s3 := `hello\nworld`     // \n 是两个字符，不是换行
s4 := `
多行
字符串
`  // 可以直接换行

// 字节长度（不是字符数！）
fmt.Println(len("hello"))   // 5 字节
fmt.Println(len("你好"))     // 6 字节（中文 UTF-8 编码，每个字 3 字节）
fmt.Println(len("😀"))      // 4 字节（emoji 需要 4 字节）
```

### 转义字符

| 转义 | 说明 |
|------|------|
| `\n` | 换行 |
| `\r` | 回车 |
| `\t` | 制表符 |
| `\\` | 反斜杠 |
| `\"` | 双引号 |
| `\x41` | 十六进制字节 |
| `\u4e2d` | Unicode码点 |
| `\U00004e2d` | 完整Unicode码点 |

### 不可变性

> **重要：** Go 字符串是只读的，不能修改其中的字节。

```go
s := "hello"
// s[0] = 'H'  // ❌ 编译错误：字符串不可修改

// 如果需要修改，必须转换为字节切片
b := []byte(s)  // 创建一个新的字节切片
b[0] = 'H'      // 修改切片
s = string(b)   // 转回字符串
fmt.Println(s)  // "Hello"
```

**为什么字符串要不可变？**

```
┌─────────────────────────────────────────────────────────────┐
│                 字符串不可变的好处                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1. 安全共享                                               │
│   s := "hello"                                             │
│   s2 := s  // 共享底层数组，不用担心被修改                 │
│                                                             │
│   2. 并发安全                                               │
│   多个 goroutine 可以同时读取，无需加锁                    │
│                                                             │
│   3. 作为 map 的键                                          │
│   字符串的 hash 值不变，可以安全用作 map key                │
│                                                             │
│   4. 编译器优化                                             │
│   相同字符串字面量只存储一份                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 字符串操作

> **本节要点：** 掌握字符串的索引、切片、拼接等常用操作。

### 索引和切片

> **重要：** 索引和切片是按**字节**操作，不是按字符！

```go
s := "hello world"

// 索引访问（返回的是字节，不是字符！）
fmt.Println(s[0])   // 104 ('h' 的 ASCII 码)
fmt.Printf("%c\n", s[0])  // 'h' (转成字符显示)

// 切片（返回子字符串）
fmt.Println(s[0:5]) // "hello"
fmt.Println(s[:5])  // "hello" (省略起始)
fmt.Println(s[6:])  // "world" (省略结束)

// 中文字符要小心！
s2 := "你好世界"
fmt.Println(s2[0:3])  // "你" ✅ (中文占3字节)
fmt.Println(s2[0:2])  // "你"的前2字节 → 乱码！❌
fmt.Println(len(s2))  // 12 (4个中文字 = 12字节)
```

**字节 vs 字符图解：**

```
┌─────────────────────────────────────────────────────────────┐
│                 字符串索引 vs 字符位置                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   s := "hello世界"                                         │
│                                                             │
│   字节索引:                                                 │
│   0   1   2   3   4   5   6   7   8   9  10                 │
│   ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐           │
│   │ h │ e │ l │ l │ o │世 1│世 2│世 3│界 1│界 2│界 3│           │
│   └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘           │
│                         └───世───┘   └───界───┘             │
│                                                             │
│   字符位置 (rune):                                         │
│   0   1   2   3   4      5          6                       │
│   ┌───┬───┬───┬───┬───┬────────┬────────┐                  │
│   │ h │ e │ l │ l │ o │   世   │   界   │                  │
│   └───┴───┴───┴───┴───┴────────┴────────┘                  │
│                                                             │
│   s[0]  → 'h' (字节)                                       │
│   s[5]  → 228 (世的第一字节)                               │
│   s[5:8] → "世" (正确)                                    │
│   s[5:6] → 乱码 (截断了字符)                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 字符串拼接

```go
// + 拼接
s := "hello" + " " + "world"

// fmt.Sprintf
s := fmt.Sprintf("%s %s", "hello", "world")

// strings.Join
parts := []string{"hello", "world"}
s := strings.Join(parts, " ")

// strings.Builder（高效）
var b strings.Builder
b.WriteString("hello")
b.WriteString(" ")
b.WriteString("world")
s := b.String()
```

### strings 包

```go
import "strings"

s := "hello, world"

// 查找
strings.Contains(s, "world")     // true
strings.ContainsAny(s, "aeiou")  // true
strings.HasPrefix(s, "hello")    // true
strings.HasSuffix(s, "world")    // true
strings.Index(s, "world")        // 7
strings.LastIndex(s, "o")        // 8
strings.Count(s, "o")            // 2

// 分割
strings.Split(s, ", ")           // ["hello", "world"]
strings.Split("a,b,c", ",")      // ["a", "b", "c"]
strings.Fields("a  b  c")        // ["a", "b", "c"]

// 连接
strings.Join([]string{"a", "b"}, "-")  // "a-b"

// 替换
strings.Replace(s, "o", "O", -1) // "hellO, wOrld"
strings.ReplaceAll(s, "o", "O")  // "hellO, wOrld"
strings.Map(func(r rune) rune {
    return r + 1
}, "abc")                        // "bcd"

// 大小写
strings.ToUpper(s)               // "HELLO, WORLD"
strings.ToLower(s)               // "hello, world"
strings.Title(s)                 // "Hello, World"（已废弃，用 cases）
strings.ToTitle(s)               // "HELLO, WORLD"

// 修剪
strings.Trim(s, "hd")            // "ello, worl"
strings.TrimLeft(s, "h")         // "ello, world"
strings.TrimRight(s, "d")        // "hello, worl"
strings.TrimSpace("  hello  ")   // "hello"
strings.TrimPrefix(s, "hello")   // ", world"
strings.TrimSuffix(s, "world")   // "hello, "

// 重复
strings.Repeat("ab", 3)          // "ababab"

// 比较
strings.Compare("a", "b")        // -1
strings.EqualFold("Go", "go")    // true（忽略大小写）
```

---

## Unicode与UTF-8

> **本节要点：** 理解 Unicode 和 UTF-8 的区别，掌握 rune 类型和字符遍历。

### Unicode 码点

> **rune = Unicode 码点 = int32**

```go
// rune 是 int32 的别名，表示一个 Unicode 码点
type rune = int32

// 字符字面量
var ch rune = '中'          // 单引号表示 rune
fmt.Println(ch)           // 20013（码点值）
fmt.Printf("%c\n", ch)    // 中（字符）
fmt.Printf("%U\n", ch)    // U+4E2D（Unicode 表示）

// 字符串中的字符
s := "hello"
fmt.Println('h')          // 104 (rune 值)
fmt.Println('中')         // 20013 (rune 值)
```

**Unicode vs UTF-8 关系：**

```
┌─────────────────────────────────────────────────────────────┐
│                 Unicode vs UTF-8                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Unicode: 字符集（给每个字符分配一个数字）                │
│   ─────────────────────────────────────────────────────    │
│   'A'  → 65 (U+0041)                                       │
│   '中' → 20013 (U+4E2D)                                    │
│   '😀' → 128512 (U+1F600)                                  │
│                                                             │
│   UTF-8: 编码方式（如何用字节存储 Unicode 码点）            │
│   ─────────────────────────────────────────────────────    │
│   码点范围         UTF-8 编码规则           字节数          │
│   0x0000-0x007F    0xxxxxxx                 1 字节         │
│   0x0080-0x07FF    110xxxxx 10xxxxxx        2 字节         │
│   0x0800-0xFFFF    1110xxxx 10xxxxxx        3 字节         │
│                    10xxxxxx                                │
│   0x10000+         11110xxx 10xxxxxx        4 字节         │
│                    10xxxxxx 10xxxxxx                       │
│                                                             │
│   示例:                                                     │
│   'A'  (65)     → 01000001                 → 1 字节       │
│   '中' (20013)  → 11100100 10111010 10101101 → 3 字节      │
│   '😀' (128512) → 4 字节                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### UTF-8 编码

Go字符串使用 **UTF-8** 编码：

| 码点范围 | UTF-8字节序列 |
|----------|---------------|
| 0x0000-0x007F | 1字节 (0xxxxxxx) |
| 0x0080-0x07FF | 2字节 (110xxxxx 10xxxxxx) |
| 0x0800-0xFFFF | 3字节 (1110xxxx 10xxxxxx 10xxxxxx) |
| 0x10000-0x10FFFF | 4字节 |

```go
// 字节长度
fmt.Println(len("A"))     // 1
fmt.Println(len("中"))    // 3
fmt.Println(len("😀"))    // 4
```

### 遍历字符串

> **两种方式：** 按字节遍历 vs 按 rune（字符）遍历

```go
s := "hello世界"

// 方式1: 按字节遍历（不推荐用于多字节字符）
for i := 0; i < len(s); i++ {
    fmt.Printf("%d: %d\n", i, s[i])  // s[i] 是字节值
}
// 输出: 0:104, 1:101, 2:108, 3:108, 4:111, 5:228, ...

// 方式2: 按 rune 遍历（推荐！）
for i, r := range s {
    fmt.Printf("%d: %c\n", i, r)  // i 是字节位置，r 是 rune
}
// 输出: 0:h, 1:e, 2:l, 3:l, 4:o, 5:世, 8:界
// 注意: 5 和 8 之间跳过了 2 个字节（世占 3 字节）

// 方式3: 转换为 rune 切片后遍历
runes := []rune(s)
for i, r := range runes {
    fmt.Printf("%d: %c\n", i, r)  // i 是字符位置
}
// 输出: 0:h, 1:e, 2:l, 3:l, 4:o, 5:世, 6:界
```

### unicode 包

```go
import "unicode"

// 判断字符类型
unicode.IsLetter('a')      // true
unicode.IsDigit('1')       // true
unicode.IsSpace(' ')       // true
unicode.IsUpper('A')       // true
unicode.IsLower('a')       // true
unicode.IsPunct(',')       // true

// 转换
unicode.ToUpper('a')       // 'A'
unicode.ToLower('A')       // 'a'
unicode.ToTitle('a')       // 'A'
```

### utf8 包

```go
import "unicode/utf8"

s := "你好世界"

// 字符数（不是字节数）
fmt.Println(utf8.RuneCountInString(s))  // 4

// 解码第一个字符
r, size := utf8.DecodeRuneInString(s)
fmt.Printf("%c, %d bytes\n", r, size)  // 你, 3 bytes

// 编码
buf := make([]byte, 4)
n := utf8.EncodeRune(buf, '中')
fmt.Println(buf[:n])  // [228 184 173]

// 有效检查
utf8.ValidString("hello")       // true
utf8.ValidString("\xff\xfe\xfd") // false（无效UTF-8）
```

---

## 字符串转换

### strconv 包

```go
import "strconv"

// 整数 <-> 字符串
s := strconv.Itoa(42)           // "42"
n, _ := strconv.Atoi("42")      // 42

// 整数 <-> 字符串（不同进制）
s := strconv.FormatInt(42, 16)  // "2a"
n, _ := strconv.ParseInt("2a", 16, 64)  // 42

// 浮点数 <-> 字符串
s := strconv.FormatFloat(3.14, 'f', 2, 64)  // "3.14"
f, _ := strconv.ParseFloat("3.14", 64)      // 3.14

// 布尔 <-> 字符串
s := strconv.FormatBool(true)   // "true"
b, _ := strconv.ParseBool("true")  // true

// Quote（转义字符串）
s := strconv.Quote("hello\nworld")  // "\"hello\\nworld\""
s := strconv.QuoteToASCII("你好")    // "\"\\u4f60\\u597d\""
```

### bytes 包

```go
import "bytes"

// 字符串 <-> 字节切片
b := []byte("hello")
s := string(b)

// bytes 包操作（类似 strings）
bytes.Contains(b, []byte("ell"))
bytes.Split(b, []byte(","))
bytes.Join([][]byte{[]byte("a"), []byte("b")}, []byte("-"))

// Buffer（高效）
var buf bytes.Buffer
buf.WriteString("hello")
buf.WriteByte(' ')
buf.WriteRune('中')
s := buf.String()
```

---

## 性能优化

### strings.Builder

```go
// 不高效
func concat(parts []string) string {
    var result string
    for _, p := range parts {
        result += p  // 每次都创建新字符串
    }
    return result
}

// 高效
func concatEfficient(parts []string) string {
    var b strings.Builder
    b.Grow(100)  // 预分配容量
    for _, p := range parts {
        b.WriteString(p)
    }
    return b.String()
}
```

### 避免不必要的转换

```go
// 频繁转换有性能开销
s := "hello"
b := []byte(s)   // 分配内存
s2 := string(b)  // 再次分配

// 使用 bytes.Reader 或 strings.Reader
r := strings.NewReader("hello")
```

### 字符串比较

```go
// 相等比较
s1 == s2           // 直接比较

// 排序比较
strings.Compare(s1, s2)  // 较慢，用于排序

// 忽略大小写
strings.EqualFold(s1, s2)
```

---

## 学习清单

- [ ] 理解字符串是不可变字节序列
- [ ] 掌握 strings 包常用函数
- [ ] 理解 Unicode 和 UTF-8 编码
- [ ] 掌握 rune 类型和字符遍历
- [ ] 掌握字符串和数值的转换
- [ ] 了解字符串拼接的性能优化

---

## 参考资料

- 《Go语言圣经》第三章
- [strings 包文档](https://pkg.go.dev/strings)
- [unicode/utf8 包文档](https://pkg.go.dev/unicode/utf8)
