# 字符串处理

> Go语言的字符串处理：strings、strconv、regexp等包详解

---

## 目录

- [strings包](#strings包)
- [strconv包](#strconv包)
- [正则表达式](#正则表达式)
- [unicode包](#unicode包)
- [bytes包](#bytes包)
- [实战案例](#实战案例)

---

## strings包

### 查找与判断

```go
import "strings"

s := "hello world"

// 前缀后缀判断
strings.HasPrefix(s, "hello")    // true
strings.HasSuffix(s, "world")    // true

// 包含判断
strings.Contains(s, "world")          // true
strings.ContainsAny(s, "aeiou")       // true（包含任意一个）
strings.ContainsRune(s, 'w')          // true
strings.ContainsFunc(s, func(r rune) bool {
    return r == 'w'
})                                     // true

// 查找位置
strings.Index(s, "world")        // 6
strings.IndexAny(s, "aeiou")     // 1（任意字符位置）
strings.IndexRune(s, 'w')        // 6
strings.IndexFunc(s, func(r rune) bool {
    return r == 'w'
})                                 // 6
strings.LastIndex(s, "o")        // 7
strings.LastIndexAny(s, "aeiou") // 7

// 计数
strings.Count(s, "o")            // 2
strings.Count("aaaa", "aa")      // 2（重叠不计）
```

### 大小写转换

```go
s := "Hello World"

strings.ToUpper(s)              // "HELLO WORLD"
strings.ToLower(s)              // "hello world"
strings.ToTitle(s)              // "HELLO WORLD"

// 首字母大小写
strings.Title("hello world")    // "Hello World"（已废弃）
strings.ToTitle("hello")        // "HELLO"

// 条件转换
strings.Map(func(r rune) rune {
    if r >= 'a' && r <= 'z' {
        return r - 32
    }
    return r
}, s)
```

### 分割与连接

```go
// 分割
parts := strings.Split("a,b,c", ",")      // ["a", "b", "c"]
parts := strings.Split("a,b,c", ",", 2)   // ["a", "b,c"]（最多N个）

// 分割空白
words := strings.Fields("hello world")    // ["hello", "world"]

// 自定义分割
fields := strings.FieldsFunc("a;b;c", func(r rune) bool {
    return r == ';'
})                                         // ["a", "b", "c"]

// 连接
s := strings.Join([]string{"a", "b", "c"}, ",")  // "a,b,c"

// 重复
s := strings.Repeat("ab", 3)              // "ababab"
```

### 替换

```go
s := "hello world"

// 替换N个
strings.Replace(s, "l", "L", 2)      // "heLLo world"
strings.Replace(s, "l", "L", -1)     // "heLLo worLd"（全部）

// 全部替换
strings.ReplaceAll(s, "l", "L")      // "heLLo worLd"

// 自定义替换
strings.Map(func(r rune) rune {
    if r == 'l' {
        return 'L'
    }
    return r
}, s)
```

### 修剪

```go
s := "  hello world  "

// 修剪空白
strings.TrimSpace(s)                    // "hello world"

// 修剪指定字符
strings.Trim(s, " hd")                  // "ello worl"
strings.TrimLeft(s, " h")               // "ello world  "
strings.TrimRight(s, " d")              // "  hello worl"

// 修剪前缀后缀
strings.TrimPrefix("hello world", "hello ")  // "world"
strings.TrimSuffix("hello world", " world")  // "hello"

// 自定义修剪
strings.TrimFunc(s, func(r rune) bool {
    return r == ' ' || r == 'h'
})
```

### 比较

```go
// 比较（用于排序）
strings.Compare("a", "b")    // -1
strings.Compare("b", "a")    // 1
strings.Compare("a", "a")    // 0

// 忽略大小写比较
strings.EqualFold("Hello", "hello")  // true
```

### Builder高效构建

```go
// 高效字符串构建
var b strings.Builder
b.WriteString("hello")
b.WriteString(" ")
b.WriteString("world")
s := b.String()  // "hello world"

// 预分配容量
b.Grow(100)

// 其他方法
b.WriteByte('!')
b.WriteRune('中')
b.Write([]byte("test"))

// 获取长度
b.Len()
b.Cap()
```

### Reader

```go
// 创建Reader
r := strings.NewReader("hello world")

// 读取
buf := make([]byte, 5)
n, _ := r.Read(buf)      // n=5, buf="hello"

// 定位
r.Seek(6, io.SeekStart)  // 移动到位置6
r.Read(buf)              // buf="world"

// 其他方法
r.Len()    // 剩余字节数
r.Size()   // 总大小
```

---

## strconv包

### 整数转换

```go
import "strconv"

// 整数 -> 字符串
s := strconv.Itoa(42)              // "42"
s := strconv.FormatInt(42, 10)     // "42"（十进制）
s := strconv.FormatInt(42, 16)     // "2a"（十六进制）
s := strconv.FormatInt(42, 2)      // "101010"（二进制）

// 字符串 -> 整数
i, err := strconv.Atoi("42")       // 42
i, err := strconv.Atoi("error")    // err != nil

i, err := strconv.ParseInt("42", 10, 64)   // 42（十进制，int64）
i, err := strconv.ParseInt("2a", 16, 64)   // 42（十六进制）
i, err := strconv.ParseInt("1010", 2, 64)  // 10（二进制）

// 无符号
s := strconv.FormatUint(42, 10)
u, err := strconv.ParseUint("42", 10, 64)
```

### 浮点数转换

```go
// 浮点数 -> 字符串
s := strconv.FormatFloat(3.14159, 'f', 2, 64)
// "3.14"
// 'f'格式: -ddd.dddd
// 'e'格式: -d.dddde±dd
// 'E'格式: -d.ddddE±dd
// 'g'格式: 自动选择e或f
// 'G'格式: 自动选择E或f

// 字符串 -> 浮点数
f, err := strconv.ParseFloat("3.14", 64)
f, err := strconv.ParseFloat("1.5e10", 64)
```

### 布尔值转换

```go
// 布尔 -> 字符串
s := strconv.FormatBool(true)   // "true"
s := strconv.FormatBool(false)  // "false"

// 字符串 -> 布尔
b, err := strconv.ParseBool("true")   // true
b, err := strconv.ParseBool("1")      // true
b, err := strconv.ParseBool("false")  // false
b, err := strconv.ParseBool("0")      // false
```

### 引号处理

```go
// 添加引号
s := strconv.Quote("hello")           // "\"hello\""
s := strconv.QuoteToASCII("你好")      // "\"\\u4f60\\u597d\""
s := strconv.QuoteRune('中')           // "'中'"
s := strconv.QuoteRuneToASCII('中')    // "'\\u4e2d'"

// 去除引号
s, err := strconv.Unquote("\"hello\"")  // "hello"
s, err := strconv.Unquote("'中'")        // "中"
s, err := strconv.Unquote("`hello`")     // "hello"

// 去除引号字符
s, _ := strconv.UnquoteChar(`\"hello\"`, 0)
```

### Append系列

```go
// 追加到切片（高效）
buf := make([]byte, 0, 100)

buf = strconv.AppendInt(buf, 42, 10)
buf = strconv.AppendFloat(buf, 3.14, 'f', 2, 64)
buf = strconv.AppendBool(buf, true)
buf = strconv.AppendQuote(buf, "hello")

fmt.Println(string(buf))  // 423.14true"hello"
```

---

## 正则表达式

### 基本用法

```go
import "regexp"

// 编译正则（推荐，可复用）
re := regexp.MustCompile(`\d+`)

// 查找
matches := re.FindAllString("abc 123 def 456", -1)
// ["123", "456"]

// 匹配
matched := re.MatchString("abc 123")  // true

// 查找第一个
match := re.FindString("abc 123 def")  // "123"

// 查找位置
loc := re.FindStringIndex("abc 123")   // [4, 7]

// 查找所有位置
locs := re.FindAllStringIndex("abc 123 def 456", -1)
// [[4, 7], [12, 15]]
```

### 分组捕获

```go
// 分组
re := regexp.MustCompile(`(\w+)@(\w+)\.(\w+)`)

// 查找分组
matches := re.FindStringSubmatch("email: test@example.com")
// ["test@example.com", "test", "example", "com"]

// 分组名称
re := regexp.MustCompile(`(?P<user>\w+)@(?P<domain>\w+\.\w+)`)
matches := re.FindStringSubmatch("test@example.com")

for i, name := range re.SubexpNames() {
    if i > 0 {
        fmt.Printf("%s: %s\n", name, matches[i])
    }
}
// user: test
// domain: example.com
```

### 替换

```go
re := regexp.MustCompile(`\d+`)

// 替换
result := re.ReplaceAllString("abc 123 def 456", "NUM")
// "abc NUM def NUM"

// 使用函数替换
result := re.ReplaceAllStringFunc("abc 123 def 456", func(s string) string {
    n, _ := strconv.Atoi(s)
    return fmt.Sprintf("[%d]", n*2)
})
// "abc [246] def [912]"

// 使用分组替换
re := regexp.MustCompile(`(\w+)@(\w+\.\w+)`)
result := re.ReplaceAllString("test@example.com", "${1} [at] ${2}")
// "test [at] example.com"
```

### 分割

```go
re := regexp.MustCompile(`\s+`)
parts := re.Split("hello   world\ttest", -1)
// ["hello", "world", "test"]
```

### 常用正则模式

```go
// 邮箱
email := regexp.MustCompile(`^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`)

// 手机号（中国）
phone := regexp.MustCompile(`^1[3-9]\d{9}$`)

// IP地址
ip := regexp.MustCompile(`^(\d{1,3}\.){3}\d{1,3}$`)

// URL
url := regexp.MustCompile(`^https?://[\w\-]+(\.[\w\-]+)+[/#?]?.*$`)

// 日期
date := regexp.MustCompile(`^\d{4}-\d{2}-\d{2}$`)

// 中文
chinese := regexp.MustCompile(`[\p{Han}]+`)

// 数字
number := regexp.MustCompile(`^-?\d+(\.\d+)?$`)

// 身份证号
idCard := regexp.MustCompile(`^\d{17}[\dXx]$`)
```

---

## unicode包

### 字符判断

```go
import "unicode"

// 字符类型判断
unicode.IsLetter('a')       // true
unicode.IsDigit('1')        // true
unicode.IsNumber('①')       // true
unicode.IsSpace(' ')        // true
unicode.IsPunct(',')        // true
unicode.IsSymbol('+')       // true
unicode.IsMark('̀')          // true

// 大小写
unicode.IsUpper('A')        // true
unicode.IsLower('a')        // true
unicode.IsTitle('ǅ')        // true

// 字母表
unicode.Is(unicode.Han, '中')     // true（汉字）
unicode.Is(unicode.Latin, 'a')    // true（拉丁字母）

// 分类
unicode.In('中', unicode.Han, unicode.Latin)  // true
```

### 大小写转换

```go
// 转换
unicode.ToUpper('a')        // 'A'
unicode.ToLower('A')        // 'a'
unicode.ToTitle('a')        // 'A'

// 映射
unicode.SimpleFold('A')     // 'a'
unicode.SimpleFold('a')     // 'A'
```

---

## bytes包

### 基本操作

```go
import "bytes"

// 类似strings包的操作
b := []byte("hello world")

bytes.Contains(b, []byte("world"))      // true
bytes.HasPrefix(b, []byte("hello"))     // true
bytes.Index(b, []byte("world"))         // 6
bytes.Count(b, []byte("o"))             // 2

// 分割
parts := bytes.Split(b, []byte(" "))
// [["hello"], ["world"]]

// 连接
result := bytes.Join([][]byte{[]byte("a"), []byte("b")}, []byte("-"))
// "a-b"

// 替换
result := bytes.ReplaceAll(b, []byte("o"), []byte("O"))
```

### Buffer

```go
// Buffer高效缓冲区
var buf bytes.Buffer

// 写入
buf.Write([]byte("hello"))
buf.WriteString(" world")
buf.WriteByte('!')
buf.WriteRune('中')

// 读取
data := buf.Bytes()      // []byte
s := buf.String()        // string
b, _ := buf.ReadByte()
r, _, _ := buf.ReadRune()

// 重置
buf.Reset()

// 从Buffer读取
buf.ReadFrom(r)
buf.WriteTo(w)
```

### Reader

```go
// Reader
r := bytes.NewReader([]byte("hello world"))

buf := make([]byte, 5)
n, _ := r.Read(buf)

r.Seek(6, io.SeekStart)
r.Read(buf)  // "world"
```

### 比较器

```go
// 比较
bytes.Compare([]byte("a"), []byte("b"))  // -1
bytes.Equal([]byte("a"), []byte("a"))    // true
bytes.EqualFold([]byte("A"), []byte("a")) // true

// 包含任意字节
bytes.ContainsAny([]byte("hello"), "aeiou")  // true

// 字节切割
fields := bytes.Fields([]byte("hello world"))  // [["hello"], ["world"]]
```

---

## 实战案例

### 模板字符串替换

```go
func replaceTemplate(template string, vars map[string]string) string {
    re := regexp.MustCompile(`\{\{(\w+)\}\}`)
    
    return re.ReplaceAllStringFunc(template, func(match string) string {
        key := match[2 : len(match)-2]
        if value, ok := vars[key]; ok {
            return value
        }
        return match
    })
}

// 使用
result := replaceTemplate("Hello {{name}}, welcome to {{place}}!", map[string]string{
    "name": "Alice",
    "place": "Beijing",
})
// "Hello Alice, welcome to Beijing!"
```

### 文本处理管道

```go
func processText(text string) []string {
    // 1. 转小写
    text = strings.ToLower(text)
    
    // 2. 去除标点
    re := regexp.MustCompile(`[^\w\s]`)
    text = re.ReplaceAllString(text, "")
    
    // 3. 分词
    words := strings.Fields(text)
    
    // 4. 过滤短词
    var result []string
    for _, word := range words {
        if len(word) > 2 {
            result = append(result, word)
        }
    }
    
    // 5. 去重
    seen := make(map[string]bool)
    unique := result[:0]
    for _, word := range result {
        if !seen[word] {
            seen[word] = true
            unique = append(unique, word)
        }
    }
    
    return unique
}
```

### 命令行参数解析

```go
func parseArgs(args []string) map[string]string {
    result := make(map[string]string)
    
    for i := 0; i < len(args); i++ {
        arg := args[i]
        
        // 长选项 --key=value
        if strings.HasPrefix(arg, "--") {
            if parts := strings.SplitN(arg[2:], "=", 2); len(parts) == 2 {
                result[parts[0]] = parts[1]
            }
            continue
        }
        
        // 短选项 -k value 或 -k=value
        if strings.HasPrefix(arg, "-") && len(arg) > 1 {
            key := arg[1:]
            if i+1 < len(args) && !strings.HasPrefix(args[i+1], "-") {
                result[key] = args[i+1]
                i++
            } else if parts := strings.SplitN(key, "=", 2); len(parts) == 2 {
                result[parts[0]] = parts[1]
            }
        }
    }
    
    return result
}
```

---

## 学习清单

- [ ] 掌握strings包的常用函数
- [ ] 掌握strconv包的类型转换
- [ ] 掌握正则表达式的基本用法
- [ ] 理解unicode包的字符判断
- [ ] 掌握bytes包的Buffer使用
- [ ] 能够处理复杂文本

---

## 参考资料

- [strings包文档](https://pkg.go.dev/strings)
- [strconv包文档](https://pkg.go.dev/strconv)
- [regexp包文档](https://pkg.go.dev/regexp)
- [unicode包文档](https://pkg.go.dev/unicode)
- [bytes包文档](https://pkg.go.dev/bytes)
