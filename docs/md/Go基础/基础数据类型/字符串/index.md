# 字符串

> Go语言的字符串类型：不可变字节序列、Unicode和UTF-8编码

---

## 目录

- [字符串基础](#字符串基础)
- [字符串操作](#字符串操作)
- [Unicode与UTF-8](#unicode与utf-8)
- [字符串转换](#字符串转换)
- [性能优化](#性能优化)

---

## 字符串基础

### 字符串本质

Go字符串是**不可变的字节序列**：

```go
// 字符串本质
type stringStruct struct {
    str unsafe.Pointer  // 底层数组指针
    len int             // 长度（字节数）
}
```

### 字符串声明

```go
// 双引号字符串（解释字符串）
s1 := "hello\nworld"  // 转义字符生效

// 反引号字符串（原始字符串）
s2 := `hello\nworld`  // 原样输出，不支持转义
s3 := `
多行
字符串
`

// 字节长度
fmt.Println(len("hello"))      // 5
fmt.Println(len("你好"))        // 6（UTF-8编码）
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

```go
s := "hello"
// s[0] = 'H'  // 错误：字符串不可修改

// 需要修改时转成字节切片
b := []byte(s)
b[0] = 'H'
s = string(b)  // "Hello"
```

---

## 字符串操作

### 索引和切片

```go
s := "hello world"

// 索引访问（返回字节）
fmt.Println(s[0])   // 104 ('h' 的ASCII码)

// 切片（字节切片）
fmt.Println(s[0:5]) // "hello"
fmt.Println(s[:5])  // "hello"
fmt.Println(s[6:])  // "world"

// 注意：中文字符切片可能破坏字符
s2 := "你好世界"
fmt.Println(s2[0:3])  // "你"（3字节）
// fmt.Println(s2[0:2])  // 乱码（截断了字符）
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

### Unicode 码点

```go
// rune 是 int32 的别名，表示 Unicode 码点
type rune = int32

// 字符字面量
var ch rune = '中'
fmt.Println(ch)          // 20013（Unicode码点）
fmt.Printf("%c\n", ch)   // 中（字符）
fmt.Printf("%U\n", ch)   // U+4E2D（Unicode表示）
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

```go
s := "hello世界"

// 按字节遍历
for i := 0; i < len(s); i++ {
    fmt.Printf("%d: %d\n", i, s[i])
}

// 按 rune 遍历（推荐）
for i, r := range s {
    fmt.Printf("%d: %c\n", i, r)
}
// 输出：
// 0: h
// 1: e
// 2: l
// 3: l
// 4: o
// 5: 世
// 8: 界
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
