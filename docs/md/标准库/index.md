# 标准库

> 本章节介绍Go语言的标准库常用包

---

## 目录

- [15.1 输入输出](#151-输入输出)
- [15.2 文件操作](#152-文件操作)
- [15.3 字符串处理](#153-字符串处理)
- [15.4 数据结构](#154-数据结构)
- [15.5 编码解码](#155-编码解码)
- [15.6 网络编程](#156-网络编程)
- [15.7 时间日期](#157-时间日期)
- [15.8 数学运算](#158-数学运算)
- [15.9 加密解密](#159-加密解密)
- [15.10 压缩](#1510-压缩)
- [15.11 其他常用包](#1511-其他常用包)

---

## 15.1 输入输出

### 学习清单

- [ ] io包（Reader、Writer、Closer）
- [ ] io.Copy、io.CopyN
- [ ] io.MultiReader、MultiWriter
- [ ] io.Pipe
- [ ] io.TeeReader
- [ ] ioutil包（Go 1.16后移至io和os）
- [ ] bufio包（带缓冲I/O）
- [ ] bufio.Scanner
- [ ] fmt包（格式化I/O）
- [ ] fmt.Printf格式化动词

### io包

```go
// Reader接口
type Reader interface {
    Read(p []byte) (n int, err error)
}

// Writer接口
type Writer interface {
    Write(p []byte) (n int, err error)
}

// 使用示例
io.Copy(dst, src)           // 复制数据
io.TeeReader(r, w)          // 同时读取和写入
io.MultiReader(r1, r2)      // 合并多个Reader
io.LimitReader(r, n)        // 限制读取字节数
```

### bufio包

```go
// 带缓冲读取
r := bufio.NewReader(os.Stdin)
line, _ := r.ReadString('\n')

// Scanner
scanner := bufio.NewScanner(os.Stdin)
for scanner.Scan() {
    fmt.Println(scanner.Text())
}

// 带缓冲写入
w := bufio.NewWriter(os.Stdout)
w.WriteString("hello")
w.Flush()
```

---

## 15.2 文件操作

### 学习清单

- [ ] os包文件操作
- [ ] os.Open、os.Create
- [ ] os.Stat文件信息
- [ ] path/filepath路径处理
- [ ] filepath.Walk目录遍历
- [ ] embed包（静态资源嵌入）
- [ ] os/exec执行外部命令
- [ ] 文件锁

### 文件操作

```go
// 打开文件
f, err := os.Open("file.txt")
f, err := os.Create("file.txt")
f, err := os.OpenFile("file.txt", os.O_RDWR|os.O_CREATE, 0644)

// 读写
data, _ := os.ReadFile("file.txt")
os.WriteFile("file.txt", data, 0644)

// 文件信息
info, _ := os.Stat("file.txt")
fmt.Println(info.Size(), info.ModTime())

// 路径处理
filepath.Join("a", "b", "c.txt")  // a/b/c.txt
filepath.Base("/a/b/c.txt")        // c.txt
filepath.Dir("/a/b/c.txt")         // /a/b
filepath.Ext("file.txt")           // .txt

// 目录遍历
filepath.Walk(".", func(path string, info os.FileInfo, err error) error {
    fmt.Println(path)
    return nil
})
```

---

## 15.3 字符串处理

### 学习清单

- [ ] strings包详解
- [ ] strings.Builder高效拼接
- [ ] strings.Reader
- [ ] strconv包类型转换
- [ ] unicode包
- [ ] unicode/utf8包
- [ ] regexp正则表达式
- [ ] text/scanner词法分析

### strings包

```go
// 查找
strings.Contains("hello", "ell")    // true
strings.HasPrefix("hello", "he")    // true
strings.HasSuffix("hello", "lo")    // true
strings.Index("hello", "l")         // 2
strings.Count("hello", "l")         // 2

// 操作
strings.Split("a,b,c", ",")         // ["a", "b", "c"]
strings.Join([]string{"a", "b"}, "-")  // "a-b"
strings.Replace("hello", "l", "L", -1) // "heLLo"
strings.ToUpper("hello")            // "HELLO"
strings.ToLower("HELLO")            // "hello"
strings.TrimSpace("  hello  ")      // "hello"

// 高效拼接
var b strings.Builder
b.WriteString("hello")
b.WriteString(" world")
result := b.String()
```

### strconv包

```go
// 字符串转数字
i, _ := strconv.Atoi("42")
f, _ := strconv.ParseFloat("3.14", 64)
b, _ := strconv.ParseBool("true")

// 数字转字符串
s := strconv.Itoa(42)
s := strconv.FormatFloat(3.14, 'f', 2, 64)
```

---

## 15.4 数据结构

### 学习清单

- [ ] container/list双向链表
- [ ] container/heap堆
- [ ] container/ring环形链表
- [ ] slices包（Go 1.21+）
- [ ] maps包（Go 1.21+）

### container包

```go
// 双向链表
l := list.New()
l.PushBack(1)
l.PushFront(2)
e := l.Front()
l.Remove(e)

// 堆
h := &IntHeap{2, 1, 5}
heap.Init(h)
heap.Push(h, 3)
min := heap.Pop(h).(int)

// 环形链表
r := ring.New(5)
```

---

## 15.5 编码解码

### 学习清单

- [ ] encoding/json
- [ ] encoding/xml
- [ ] encoding/gob
- [ ] encoding/base64
- [ ] encoding/hex
- [ ] encoding/binary
- [ ] encoding/csv
- [ ] encoding/pem

### 编码示例

```go
// JSON
json.Marshal(v)
json.Unmarshal(data, &v)

// Base64
base64.StdEncoding.EncodeToString([]byte("hello"))
base64.StdEncoding.DecodeString(encoded)

// Hex
hex.EncodeToString([]byte{0x01, 0x02})
hex.DecodeString("0102")

// Binary
binary.Write(w, binary.LittleEndian, value)
binary.Read(r, binary.LittleEndian, &value)
```

---

## 15.6 网络编程

### 学习清单

- [ ] net包
- [ ] net.TCPConn、TCPListener
- [ ] net.UDPConn
- [ ] net.Dial、net.Listen
- [ ] net/http客户端
- [ ] net/http服务端
- [ ] http.Client
- [ ] http.Server
- [ ] http.Handler
- [ ] http.HandleFunc
- [ ] http中间件
- [ ] net/url包
- [ ] net/rpc包
- [ ] net/smtp邮件
- [ ] net/mail邮件解析

### HTTP客户端

```go
// GET请求
resp, err := http.Get("https://example.com")
body, _ := io.ReadAll(resp.Body)
resp.Body.Close()

// POST请求
resp, _ := http.Post("https://example.com", "application/json", body)

// 自定义Client
client := &http.Client{Timeout: 10 * time.Second}
resp, _ := client.Get("https://example.com")
```

### HTTP服务端

```go
// 简单服务器
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "Hello!")
})
http.ListenAndServe(":8080", nil)

// 自定义Server
server := &http.Server{
    Addr: ":8080",
    Handler: mux,
    ReadTimeout: 10 * time.Second,
}
server.ListenAndServe()
```

---

## 15.7 时间日期

### 学习清单

- [ ] time.Time类型
- [ ] time.Now当前时间
- [ ] 时间格式化（参考时间2006-01-02）
- [ ] time.Parse解析
- [ ] time.Format格式化
- [ ] time.Duration时间间隔
- [ ] time.Sleep休眠
- [ ] time.Timer定时器
- [ ] time.Ticker周期定时器
- [ ] time.After超时
- [ ] time.Tick周期触发
- [ ] 时区处理

### 时间操作

```go
// 获取时间
now := time.Now()

// 格式化（Go使用参考时间）
// 2006-01-02 15:04:05
formatted := now.Format("2006-01-02 15:04:05")
parsed, _ := time.Parse("2006-01-02", "2024-01-01")

// 时间运算
future := now.Add(24 * time.Hour)
duration := future.Sub(now)

// 定时器
timer := time.NewTimer(time.Second)
<-timer.C

// 周期定时器
ticker := time.NewTicker(time.Second)
for t := range ticker.C {
    fmt.Println(t)
}
```

---

## 15.8 数学运算

### 学习清单

- [ ] math包数学函数
- [ ] math/rand随机数
- [ ] math/big大数运算
- [ ] math/bits位操作
- [ ] crypto/rand加密安全随机数
- [ ] complex复数运算

### math包

```go
// 常量
math.Pi
math.E

// 函数
math.Sqrt(16)
math.Pow(2, 3)
math.Abs(-5)
math.Floor(3.7)
math.Ceil(3.2)
math.Round(3.5)
math.Max(1, 2)
math.Min(1, 2)

// 随机数
rand.Seed(time.Now().UnixNano())
n := rand.Intn(100)  // 0-99

// 加密安全随机数
b := make([]byte, 16)
crypto_rand.Read(b)
```

---

## 15.9 加密解密

### 学习清单

- [ ] crypto包概述
- [ ] crypto/md5
- [ ] crypto/sha1、sha256、sha512
- [ ] crypto/aes对称加密
- [ ] crypto/des
- [ ] crypto/rsa非对称加密
- [ ] crypto/ecdsa
- [ ] crypto/hmac
- [ ] crypto/cipher
- [ ] crypto/tls
- [ ] crypto/x509证书

### 加密示例

```go
// SHA256
h := sha256.New()
h.Write([]byte("hello"))
hash := h.Sum(nil)

// AES加密
key := []byte("32-byte-key-32-byte-key-32-byte-ke")
block, _ := aes.NewCipher(key)
gcm, _ := cipher.NewGCM(block)
ciphertext := gcm.Seal(nil, nonce, plaintext, nil)

// RSA
privKey, _ := rsa.GenerateKey(rand.Reader, 2048)
pubKey := &privKey.PublicKey
ciphertext, _ := rsa.EncryptPKCS1v15(rand.Reader, pubKey, plaintext)
plaintext, _ := rsa.DecryptPKCS1v15(rand.Reader, privKey, ciphertext)
```

---

## 15.10 压缩

### 学习清单

- [ ] compress/gzip
- [ ] compress/zlib
- [ ] compress/flate
- [ ] compress/lzw
- [ ] archive/zip
- [ ] archive/tar

### 压缩示例

```go
// Gzip
var buf bytes.Buffer
w := gzip.NewWriter(&buf)
w.Write([]byte("hello"))
w.Close()

r, _ := gzip.NewReader(&buf)
data, _ := io.ReadAll(r)

// Zip
zipW, _ := os.Create("archive.zip")
zipWriter := zip.NewWriter(zipW)
fileW, _ := zipWriter.Create("file.txt")
fileW.Write([]byte("content"))
zipWriter.Close()
```

---

## 15.11 其他常用包

### 学习清单

- [ ] log包日志
- [ ] log/slog结构化日志（Go 1.21+）
- [ ] context包上下文
- [ ] sort包排序
- [ ] slices.Sorted（Go 1.21+）
- [ ] flag包命令行参数
- [ ] os/signal信号处理
- [ ] os/user用户信息
- [ ] runtime包运行时信息
- [ ] runtime/debug调试信息
- [ ] runtime/pprof性能分析
- [ ] runtime/trace执行追踪
- [ ] sync同步原语
- [ ] sync/atomic原子操作
- [ ] syscall系统调用
- [ ] plugin插件系统
- [ ] database/sql数据库接口

### 常用包示例

```go
// log/slog（Go 1.21+）
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
logger.Info("message", "key", "value")

// sort
sort.Ints([]int{3, 1, 2})
sort.Strings([]string{"c", "a", "b"})

// flag
name := flag.String("name", "default", "description")
flag.Parse()

// signal
sigChan := make(chan os.Signal, 1)
signal.Notify(sigChan, os.Interrupt)
<-sigChan
```

---

## 参考资料

- [Go标准库文档](https://golang.org/pkg/)
- [Go by Example](https://gobyexample.com/)
