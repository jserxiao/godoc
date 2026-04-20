# 常用标准库

> Go语言常用标准库详解
>
> **标准库是什么？** Go 自带了丰富的高质量标准库，涵盖 I/O、网络、加密、编码等常见功能。这些库经过严格测试，API 稳定，是 Go 开发的核心优势之一。掌握了标准库，你就能用最少的代码实现最完整的功能。
>
> **为什么先学标准库？** 在使用第三方库之前，先看看标准库有没有现成的解决方案。很多情况下，标准库已经足够好用。而且标准库的代码风格是学习 Go 的最佳范本。

---

## 目录

- [fmt包](#fmt包)
- [os包](#os包)
- [io包](#io包)
- [strings包](#strings包)
- [strconv包](#strconv包)
- [time包](#time包)
- [encoding/json](#encodingjson)
- [net/http包](#nethttp包)
- [context包](#context包)

---

## fmt包

> **本节要点：** 掌握格式化输入输出，熟悉常用格式化动词。

### 格式化打印

```go
// 打印到标准输出
fmt.Print("hello")        // 无换行
fmt.Println("hello")      // 有换行
fmt.Printf("%d %s", 42, "test")  // 格式化

// 格式化字符串
s := fmt.Sprintf("%.2f", 3.14159)  // "3.14"
```

### 格式化动词

```go
// 通用
%v  // 默认格式
%+v // 包含字段名
%#v // Go语法格式
%T  // 类型

// 布尔
%t  // true/false

// 整数
%d  // 十进制
%b  // 二进制
%o  // 八进制
%x  // 十六进制（小写）
%X  // 十六进制（大写）

// 浮点数
%f  // 小数
%e  // 科学计数法
%g  // 自动选择

// 字符串
%s  // 字符串
%q  // 带引号

// 指针
%p  // 十六进制地址
```

### 输出到Writer

```go
fmt.Fprint(os.Stdout, "hello")
fmt.Fprintf(file, "value: %d\n", 42)
```

### 扫描输入

```go
var name string
var age int
fmt.Scan(&name, &age)
fmt.Scanf("%s %d", &name, &age)
fmt.Sscan("hello 42", &name, &age)
```

---

## os包

### 文件操作

```go
// 打开文件
file, err := os.Open("file.txt")
defer file.Close()

// 创建文件
file, err := os.Create("new.txt")

// 打开或创建
file, err := os.OpenFile("file.txt", os.O_RDWR|os.O_CREATE, 0644)

// 读取文件
data, err := os.ReadFile("file.txt")

// 写入文件
err := os.WriteFile("out.txt", []byte("hello"), 0644)

// 删除文件
err := os.Remove("file.txt")
```

### 目录操作

```go
// 创建目录
os.Mkdir("dir", 0755)
os.MkdirAll("a/b/c", 0755)

// 删除目录
os.Remove("dir")
os.RemoveAll("dir")

// 列出目录
entries, _ := os.ReadDir(".")
for _, entry := range entries {
    fmt.Println(entry.Name())
}
```

### 环境变量

```go
// 获取
home := os.Getenv("HOME")
path, ok := os.LookupEnv("PATH")

// 设置
os.Setenv("MY_VAR", "value")

// 列出所有
for _, env := range os.Environ() {
    fmt.Println(env)
}
```

### 命令行参数

```go
// os.Args[0] 是程序名
args := os.Args[1:]

// 获取
fmt.Println(args)
```

### 标准输入输出

```go
os.Stdin   // 标准输入
os.Stdout  // 标准输出
os.Stderr  // 标准错误

fmt.Fprintln(os.Stderr, "error message")
```

---

## io包

### 接口

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type Closer interface {
    Close() error
}

type ReadWriter interface {
    Reader
    Writer
}
```

### 工具函数

```go
// 复制
n, err := io.Copy(dst, src)

// 复制N字节
n, err := io.CopyN(dst, src, 1024)

// 读取全部
data, err := io.ReadAll(r)

// 写入字符串
n, err := io.WriteString(w, "hello")

// 限制读取
lr := io.LimitReader(r, 1024)

// TeeReader（同时写入）
tee := io.TeeReader(r, w)
```

### io/ioutil

```go
// Go 1.16 开始，推荐使用 os 和 io 的函数
// io/ioutil 已废弃

// 旧写法
data, _ := ioutil.ReadFile("file.txt")

// 新写法
data, _ := os.ReadFile("file.txt")
```

---

## strings包

### 基本操作

```go
// 判断
strings.HasPrefix("hello", "he")   // true
strings.HasSuffix("hello", "lo")   // true
strings.Contains("hello", "ell")   // true
strings.ContainsAny("hello", "aeiou")  // true

// 查找
strings.Index("hello", "ll")       // 2
strings.LastIndex("hello", "l")    // 3
strings.Count("hello", "l")        // 2

// 比较
strings.EqualFold("Hello", "hello")  // true（忽略大小写）
strings.Compare("a", "b")           // -1
```

### 转换操作

```go
// 大小写
strings.ToUpper("hello")        // "HELLO"
strings.ToLower("HELLO")        // "hello"
strings.Title("hello world")    // "Hello World"

// 去除
strings.TrimSpace("  hello  ")  // "hello"
strings.Trim("xxhelloxx", "x")  // "hello"
strings.TrimPrefix("hello", "he")  // "llo"
strings.TrimSuffix("hello", "lo")  // "hel"
```

### 分割与连接

```go
// 分割
parts := strings.Split("a,b,c", ",")   // ["a", "b", "c"]
parts := strings.SplitN("a,b,c", ",", 2)  // ["a", "b,c"]

// 分割空白
words := strings.Fields("hello world")  // ["hello", "world"]

// 连接
s := strings.Join([]string{"a", "b", "c"}, ",")  // "a,b,c"

// 重复
s := strings.Repeat("ab", 3)  // "ababab"

// 替换
s := strings.Replace("hello", "l", "L", -1)  // "heLLo"
s := strings.ReplaceAll("hello", "l", "L")   // "heLLo"
```

### Builder

```go
var b strings.Builder
b.WriteString("hello")
b.WriteString(" ")
b.WriteString("world")
s := b.String()  // "hello world"

// 预分配
b.Grow(100)
```

### Reader

```go
r := strings.NewReader("hello")
buf := make([]byte, 5)
n, _ := r.Read(buf)  // n=5, buf="hello"
```

---

## strconv包

### 字符串转换

```go
// 整数 -> 字符串
s := strconv.Itoa(42)        // "42"
s := strconv.FormatInt(42, 10)  // "42"

// 字符串 -> 整数
i, err := strconv.Atoi("42")        // 42
i, err := strconv.ParseInt("42", 10, 64)  // 42

// 浮点数
s := strconv.FormatFloat(3.14, 'f', 2, 64)  // "3.14"
f, err := strconv.ParseFloat("3.14", 64)    // 3.14

// 布尔值
s := strconv.FormatBool(true)   // "true"
b, err := strconv.ParseBool("true")  // true
```

### 引号处理

```go
// 添加引号
s := strconv.Quote("hello")     // "\"hello\""
s := strconv.QuoteToASCII("hello")  // 转义非ASCII

// 去除引号
s, err := strconv.Unquote("\"hello\"")  // "hello"
```

---

## time包

### 时间获取

```go
now := time.Now()

// 时间分量
year := now.Year()
month := now.Month()
day := now.Day()
hour := now.Hour()
minute := now.Minute()
second := now.Second()

// 星期
weekday := now.Weekday()
```

### 时间格式化

```go
// Go的时间格式化使用示例时间
// 2006-01-02 15:04:05

// 格式化
s := now.Format("2006-01-02 15:04:05")
s := now.Format("01/02/2006")

// 解析
t, err := time.Parse("2006-01-02", "2024-01-15")
t, err := time.ParseInLocation("2006-01-02", "2024-01-15", time.Local)
```

### 时间计算

```go
// 加减
tomorrow := now.Add(24 * time.Hour)
yesterday := now.Add(-24 * time.Hour)

// 时间差
duration := t2.Sub(t1)

// 比较
before := t1.Before(t2)
after := t1.After(t2)
equal := t1.Equal(t2)
```

### Duration

```go
// Duration类型
var d time.Duration
d = 5 * time.Second
d = 10 * time.Minute
d = 100 * time.Millisecond

// 解析
d, _ = time.ParseDuration("1h30m")

// 转换
fmt.Println(d.Hours())
fmt.Println(d.Minutes())
fmt.Println(d.Seconds())
```

### Timer和Ticker

```go
// Timer（一次性）
timer := time.NewTimer(time.Second)
<-timer.C

// 或
<-time.After(time.Second)

// Ticker（周期性）
ticker := time.NewTicker(time.Second)
for t := range ticker.C {
    fmt.Println(t)
}

// 停止
timer.Stop()
ticker.Stop()
```

---

## encoding/json

### 编码

```go
type User struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}

// 结构体 -> JSON
user := User{Name: "Alice", Age: 30}
data, _ := json.Marshal(user)
// {"name":"Alice","age":30}

// 格式化输出
data, _ := json.MarshalIndent(user, "", "  ")
```

### 解码

```go
// JSON -> 结构体
var user User
json.Unmarshal([]byte(`{"name":"Alice","age":30}`), &user)

// JSON -> map
var m map[string]interface{}
json.Unmarshal(data, &m)

// JSON -> 切片
var nums []int
json.Unmarshal([]byte(`[1,2,3]`), &nums)
```

### 流式处理

```go
// 编码到Writer
json.NewEncoder(w).Encode(user)

// 从Reader解码
var user User
json.NewDecoder(r).Decode(&user)
```

---

## net/http包

### HTTP客户端

```go
// GET请求
resp, err := http.Get("https://example.com")
defer resp.Body.Close()
body, _ := io.ReadAll(resp.Body)

// 自定义请求
req, _ := http.NewRequest("GET", "https://example.com", nil)
req.Header.Set("Authorization", "Bearer token")
resp, _ := http.DefaultClient.Do(req)

// POST请求
resp, _ := http.Post("https://example.com", 
    "application/json", bytes.NewReader(data))
```

### HTTP服务器

```go
// 简单服务器
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "Hello, %s!", r.URL.Path)
})

http.ListenAndServe(":8080", nil)

// 使用ServeMux
mux := http.NewServeMux()
mux.HandleFunc("/", homeHandler)
mux.HandleFunc("/api", apiHandler)
http.ListenAndServe(":8080", mux)
```

### 请求处理

```go
func handler(w http.ResponseWriter, r *http.Request) {
    // 请求方法
    method := r.Method
    
    // URL
    path := r.URL.Path
    query := r.URL.Query()
    
    // Header
    contentType := r.Header.Get("Content-Type")
    
    // Body
    body, _ := io.ReadAll(r.Body)
    
    // 响应
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusOK)
    w.Write([]byte(`{"status":"ok"}`))
}
```

---

## context包

### 创建Context

```go
// 背景Context
ctx := context.Background()

// TODO Context
ctx := context.TODO()

// 带取消
ctx, cancel := context.WithCancel(parent)
cancel()  // 取消

// 带超时
ctx, cancel := context.WithTimeout(parent, time.Second)
defer cancel()

// 带截止时间
ctx, cancel := context.WithDeadline(parent, time.Now().Add(time.Second))
defer cancel()

// 带值
ctx := context.WithValue(parent, key, value)
```

### 使用Context

```go
func doWork(ctx context.Context) error {
    select {
    case <-ctx.Done():
        return ctx.Err()  // context canceled
    default:
        // 工作
    }
    return nil
}

// HTTP请求
req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)

// 数据库查询
rows, _ := db.QueryContext(ctx, "SELECT * FROM users")
```

---

## 学习清单

- [ ] 掌握fmt包的格式化功能
- [ ] 掌握os包的文件操作
- [ ] 掌握io包的接口和工具
- [ ] 掌握strings包的字符串操作
- [ ] 掌握strconv包的类型转换
- [ ] 掌握time包的时间处理
- [ ] 掌握encoding/json的编码解码
- [ ] 掌握net/http的客户端和服务端
- [ ] 掌握context包的使用

---

## 参考资料

- [Go标准库文档](https://pkg.go.dev/std)
- [Go by Example](https://gobyexample.com/)
