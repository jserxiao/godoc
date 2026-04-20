# IO操作

> Go语言的I/O操作：io、os、bufio等包详解

---

## 什么是 I/O？

**I/O（Input/Output）** 是程序与外部世界交互的基础，包括读写文件、网络通信、控制台输入输出等。Go 语言的 I/O 设计以接口为核心，遵循"组合优于继承"的设计哲学。

### Go I/O 架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                    Go 语言 I/O 架构总览                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                      应用层                              │  │
│   │   fmt.Fprint, json.Encoder, template.Execute            │  │
│   └───────────────────────────┬─────────────────────────────┘  │
│                               │                                 │
│   ┌───────────────────────────▼─────────────────────────────┐  │
│   │                     接口层 (io 包)                       │  │
│   │   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  │  │
│   │   │  Reader  │ │  Writer  │ │  Closer  │ │  Seeker  │  │  │
│   │   └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘  │  │
│   │        │            │            │            │         │  │
│   │        └────────────┴────────────┴────────────┘         │  │
│   │                     组合接口                             │  │
│   │   ReadWriter, ReadWriteCloser, ReadWriteSeeker          │  │
│   └───────────────────────────┬─────────────────────────────┘  │
│                               │                                 │
│   ┌───────────────────────────▼─────────────────────────────┐  │
│   │                     实现层                               │  │
│   │   ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐  │  │
│   │   │   os    │ │  bufio  │ │ strings │ │    bytes    │  │  │
│   │   │ File    │ │ Reader  │ │ Reader  │ │   Buffer    │  │  │
│   │   └─────────┘ └─────────┘ └─────────┘ └─────────────┘  │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### io.Reader 读取流程

```
┌─────────────────────────────────────────────────────────────────┐
│                    io.Reader 工作原理                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Reader 接口:                                                  │
│   type Reader interface {                                       │
│       Read(p []byte) (n int, err error)                        │
│   }                                                             │
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                    数据源                                │  │
│   │   ┌─────────────────────────────────────────────────┐   │  │
│   │   │  File / Network / Buffer / String / ...         │   │  │
│   │   └───────────────────────────┬─────────────────────┘   │  │
│   └───────────────────────────────┼─────────────────────────┘  │
│                                   │ Read(p)                    │
│                                   ▼                             │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                    缓冲区 p                              │  │
│   │   ┌────┬────┬────┬────┬────┬────┬────┬────┬────┬────┐  │  │
│   │   │ H  │ e  │ l  │ l  │ o  │    │ W  │ o  │ r  │ l  │  │  │
│   │   └────┴────┴────┴────┴────┴────┴────┴────┴────┴────┘  │  │
│   │                     返回: n=10, err=nil                  │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│   读取规则：                                                    │
│   • n = len(p) 时：缓冲区已满                                   │
│   • n < len(p) 且 err = nil：数据不够，下次继续读               │
│   • err = io.EOF：数据读取完毕                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### io.Writer 写入流程

```
┌─────────────────────────────────────────────────────────────────┐
│                    io.Writer 工作原理                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Writer 接口:                                                  │
│   type Writer interface {                                       │
│       Write(p []byte) (n int, err error)                       │
│   }                                                             │
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                    待写入数据                            │  │
│   │   ┌────┬────┬────┬────┬────┐                            │  │
│   │   │ H  │ e  │ l  │ l  │ o  │                            │  │
│   │   └────┴────┴────┴────┴────┘                            │  │
│   └───────────────────────┬─────────────────────────────────┘  │
│                           │ Write(p)                           │
│                           ▼                                     │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                    目标 Writer                           │  │
│   │   ┌─────────────────────────────────────────────────┐   │  │
│   │   │  File / Network / Buffer / stdout / ...         │   │  │
│   │   │                                                   │   │  │
│   │   │  内容: ... + "Hello"                              │   │  │
│   │   └─────────────────────────────────────────────────┘   │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│   写入规则：                                                    │
│   • n = len(p) 且 err = nil：全部写入成功                       │
│   • n < len(p)：部分写入，需要继续写入剩余部分                   │
│   • err != nil：写入失败                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 目录

- [io包核心接口](#io包核心接口)
- [os包文件操作](#os包文件操作)
- [bufio缓冲I/O](#bufio缓冲io)
- [io工具函数](#io工具函数)
- [filepath路径操作](#filepath路径操作)
- [实战案例](#实战案例)

---

## io包核心接口

### 基本接口

```go
// Reader接口
type Reader interface {
    Read(p []byte) (n int, err error)
}

// Writer接口
type Writer interface {
    Write(p []byte) (n int, err error)
}

// Closer接口
type Closer interface {
    Close() error
}

// Seeker接口
type Seeker interface {
    Seek(offset int64, whence int) (int64, error)
}
```

### 组合接口

```go
// 读写接口
type ReadWriter interface {
    Reader
    Writer
}

// 读写关闭接口
type ReadWriteCloser interface {
    Reader
    Writer
    Closer
}

// 读写定位接口
type ReadWriteSeeker interface {
    Reader
    Writer
    Seeker
}
```

### 接口实现示例

```go
// 自定义Reader
type StringReader struct {
    s string
    i int
}

func (r *StringReader) Read(p []byte) (n int, err error) {
    if r.i >= len(r.s) {
        return 0, io.EOF
    }
    n = copy(p, r.s[r.i:])
    r.i += n
    return n, nil
}

// 使用
reader := &StringReader{s: "hello world"}
data, _ := io.ReadAll(reader)
fmt.Println(string(data))  // hello world
```

---

## os包文件操作

### 打开与创建

```go
// 打开文件（只读）
file, err := os.Open("file.txt")
if err != nil {
    log.Fatal(err)
}
defer file.Close()

// 创建文件（覆盖已有）
file, err := os.Create("new.txt")

// 打开或创建
file, err := os.OpenFile("file.txt", os.O_RDWR|os.O_CREATE|os.O_APPEND, 0644)

// 打开模式
const (
    O_RDONLY int = os.O_RDONLY // 只读
    O_WRONLY int = os.O_WRONLY // 只写
    O_RDWR   int = os.O_RDWR   // 读写
    O_CREATE int = os.O_CREATE // 创建
    O_TRUNC  int = os.O_TRUNC  // 截断
    O_APPEND int = os.O_APPEND // 追加
)
```

### 读写操作

```go
// 读取文件（一次性）
data, err := os.ReadFile("file.txt")

// 写入文件（一次性）
err := os.WriteFile("out.txt", []byte("hello"), 0644)

// 文件读取
buf := make([]byte, 1024)
n, err := file.Read(buf)

// 文件写入
n, err := file.Write([]byte("hello"))

// 写入字符串
n, err := file.WriteString("hello world")

// 按位置读写
file.Seek(0, io.SeekStart)
n, err := file.ReadAt(buf, 100)
n, err := file.WriteAt([]byte("hello"), 100)
```

### 文件信息

```go
// 获取文件信息
info, err := os.Stat("file.txt")
if err != nil {
    if os.IsNotExist(err) {
        fmt.Println("文件不存在")
    }
    return
}

fmt.Println("名称:", info.Name())
fmt.Println("大小:", info.Size())
fmt.Println("模式:", info.Mode())
fmt.Println("修改时间:", info.ModTime())
fmt.Println("是否目录:", info.IsDir())

// 检查文件是否存在
func fileExists(path string) bool {
    _, err := os.Stat(path)
    return !os.IsNotExist(err)
}
```

### 目录操作

```go
// 创建目录
os.Mkdir("dir", 0755)           // 创建单个目录
os.MkdirAll("a/b/c", 0755)      // 创建多级目录

// 删除
os.Remove("file.txt")           // 删除文件
os.RemoveAll("dir")             // 删除目录及内容

// 列出目录
entries, err := os.ReadDir(".")
for _, entry := range entries {
    fmt.Println(entry.Name(), entry.IsDir())
}

// 遍历目录
filepath.Walk(".", func(path string, info os.FileInfo, err error) error {
    fmt.Println(path)
    return nil
})

// 临时目录
os.TempDir()                    // 获取临时目录
os.CreateTemp("", "prefix")     // 创建临时文件
os.MkdirTemp("", "prefix")      // 创建临时目录
```

### 标准输入输出

```go
// 标准文件
os.Stdin   // 标准输入
os.Stdout  // 标准输出
os.Stderr  // 标准错误

// 从标准输入读取
scanner := bufio.NewScanner(os.Stdin)
for scanner.Scan() {
    fmt.Println(scanner.Text())
}

// 写入标准错误
fmt.Fprintln(os.Stderr, "error message")
```

---

## bufio缓冲I/O

### bufio.Reader

```go
// 创建Reader
reader := bufio.NewReader(file)
reader := bufio.NewReaderSize(file, 4096)  // 自定义缓冲区大小

// 读取方法
b, err := reader.ReadByte()        // 读取一个字节
b, err := reader.Peek(1)           // 预览但不消费
line, err := reader.ReadString('\n')  // 读取直到分隔符
line, err := reader.ReadBytes('\n')
line, isPrefix, err := reader.ReadLine()

// 读取整行
func readLines(filename string) ([]string, error) {
    file, err := os.Open(filename)
    if err != nil {
        return nil, err
    }
    defer file.Close()
    
    var lines []string
    scanner := bufio.NewScanner(file)
    for scanner.Scan() {
        lines = append(lines, scanner.Text())
    }
    return lines, scanner.Err()
}
```

### bufio.Writer

```go
// 创建Writer
writer := bufio.NewWriter(file)
writer := bufio.NewWriterSize(file, 4096)

// 写入方法
n, err := writer.Write([]byte("hello"))
n, err := writer.WriteString("hello world")
err := writer.WriteByte('a')
err := writer.WriteRune('中')

// 刷新缓冲区
err := writer.Flush()  // 必须调用才能确保写入

// 示例：高效写入
func writeFile(filename string, lines []string) error {
    file, err := os.Create(filename)
    if err != nil {
        return err
    }
    defer file.Close()
    
    writer := bufio.NewWriter(file)
    for _, line := range lines {
        writer.WriteString(line)
        writer.WriteByte('\n')
    }
    return writer.Flush()
}
```

### bufio.Scanner

```go
// Scanner更易用
scanner := bufio.NewScanner(file)

// 按行扫描
for scanner.Scan() {
    fmt.Println(scanner.Text())
}
if err := scanner.Err(); err != nil {
    log.Fatal(err)
}

// 按单词扫描
scanner.Split(bufio.ScanWords)

// 按字节扫描
scanner.Split(bufio.ScanBytes)

// 自定义分割函数
scanner.Split(func(data []byte, atEOF bool) (advance int, token []byte, err error) {
    // 自定义逻辑
    return
})
```

---

## io工具函数

### 复制操作

```go
// Copy - 复制所有
n, err := io.Copy(dst, src)

// CopyN - 复制N字节
n, err := io.CopyN(dst, src, 1024)

// CopyBuffer - 使用自定义缓冲区
buf := make([]byte, 32*1024)
n, err := io.CopyBuffer(dst, src, buf)

// 示例：文件复制
func copyFile(src, dst string) error {
    srcFile, err := os.Open(src)
    if err != nil {
        return err
    }
    defer srcFile.Close()
    
    dstFile, err := os.Create(dst)
    if err != nil {
        return err
    }
    defer dstFile.Close()
    
    _, err = io.Copy(dstFile, srcFile)
    return err
}
```

### 读取操作

```go
// ReadAll - 读取全部
data, err := io.ReadAll(reader)

// ReadFull - 读满缓冲区
buf := make([]byte, 100)
n, err := io.ReadFull(reader, buf)

// ReadAtLeast - 至少读取N字节
n, err := io.ReadAtLeast(reader, buf, 10)

// LimitReader - 限制读取
lr := io.LimitReader(reader, 1024)
data, _ := io.ReadAll(lr)  // 最多读取1024字节
```

### 多路读写

```go
// MultiReader - 多读者合并
mr := io.MultiReader(r1, r2, r3)
data, _ := io.ReadAll(mr)

// MultiWriter - 多写者
mw := io.MultiWriter(w1, w2, w3)
mw.Write([]byte("hello"))  // 同时写入w1, w2, w3

// TeeReader - 分流读取
var buf bytes.Buffer
tee := io.TeeReader(reader, &buf)
data, _ := io.ReadAll(tee)
// data和buf内容相同

// 示例：同时输出到文件和屏幕
file, _ := os.Create("log.txt")
mw := io.MultiWriter(os.Stdout, file)
fmt.Fprintln(mw, "hello world")
```

### SectionReader

```go
// SectionReader - 读取部分内容
section := io.NewSectionReader(file, 100, 1000)
// 从偏移100开始，最多读取1000字节

buf := make([]byte, 100)
section.Read(buf)
```

### Pipe

```go
// Pipe - 内存管道
r, w := io.Pipe()

// 写入端
go func() {
    defer w.Close()
    w.Write([]byte("hello"))
}()

// 读取端
data, _ := io.ReadAll(r)
fmt.Println(string(data))
```

---

## filepath路径操作

### 路径处理

```go
import "path/filepath"

// 路径拼接
path := filepath.Join("dir", "subdir", "file.txt")

// 路径分解
dir := filepath.Dir("dir/subdir/file.txt")  // dir/subdir
base := filepath.Base("dir/subdir/file.txt") // file.txt
ext := filepath.Ext("file.txt")              // .txt

// 清理路径
clean := filepath.Clean("dir/../dir/./file.txt") // dir/file.txt

// 绝对路径
abs, _ := filepath.Abs("file.txt")

// 相对路径
rel, _ := filepath.Rel("/a/b", "/a/b/c/d")  // c/d

// 路径分割
dir, file := filepath.Split("dir/subdir/file.txt")
```

### 路径匹配

```go
// 通配符匹配
matches, _ := filepath.Glob("*.go")
matches, _ := filepath.Glob("dir/**/*.go")

// 模式匹配
matched, _ := filepath.Match("*.go", "main.go")

// Walk遍历
filepath.Walk(".", func(path string, info os.FileInfo, err error) error {
    if err != nil {
        return err
    }
    fmt.Println(path)
    return nil
})

// WalkDir（Go 1.16+，更高效）
filepath.WalkDir(".", func(path string, d fs.DirEntry, err error) error {
    if err != nil {
        return err
    }
    fmt.Println(path, d.IsDir())
    return nil
})
```

### 路径分离

```go
// 分离卷和路径（Windows）
vol, path := filepath.SplitVolume("C:\\dir\\file.txt")

// 分离扩展名
name := strings.TrimSuffix("file.txt", filepath.Ext("file.txt")) // file

// 获取文件名（不含扩展名）
func baseName(filename string) string {
    return strings.TrimSuffix(filepath.Base(filename), filepath.Ext(filename))
}
```

---

## 实战案例

### 大文件处理

```go
// 逐行处理大文件
func processLargeFile(filename string) error {
    file, err := os.Open(filename)
    if err != nil {
        return err
    }
    defer file.Close()
    
    scanner := bufio.NewScanner(file)
    // 增大缓冲区（默认64KB可能不够）
    buf := make([]byte, 1024*1024) // 1MB
    scanner.Buffer(buf, 10*1024*1024) // 最大10MB行
    
    lineNum := 0
    for scanner.Scan() {
        line := scanner.Text()
        // 处理每一行
        processLine(lineNum, line)
        lineNum++
    }
    return scanner.Err()
}
```

### 文件监控

```go
// 简单文件变更检测
func watchFile(filename string, callback func()) {
    lastMod := time.Time{}
    
    for {
        info, err := os.Stat(filename)
        if err != nil {
            time.Sleep(time.Second)
            continue
        }
        
        if info.ModTime().After(lastMod) {
            if !lastMod.IsZero() {
                callback()
            }
            lastMod = info.ModTime()
        }
        
        time.Sleep(time.Second)
    }
}
```

### 日志轮转

```go
type RotatingFile struct {
    file      *os.File
    path      string
    maxSize   int64
    current   int64
}

func NewRotatingFile(path string, maxSize int64) (*RotatingFile, error) {
    f, err := os.OpenFile(path, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0644)
    if err != nil {
        return nil, err
    }
    
    info, _ := f.Stat()
    return &RotatingFile{
        file:    f,
        path:    path,
        maxSize: maxSize,
        current: info.Size(),
    }, nil
}

func (r *RotatingFile) Write(data []byte) (int, error) {
    if r.current+int64(len(data)) > r.maxSize {
        r.rotate()
    }
    
    n, err := r.file.Write(data)
    r.current += int64(n)
    return n, err
}

func (r *RotatingFile) rotate() {
    r.file.Close()
    
    // 重命名旧文件
    timestamp := time.Now().Format("20060102-150405")
    os.Rename(r.path, r.path+"."+timestamp)
    
    // 创建新文件
    r.file, _ = os.OpenFile(r.path, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0644)
    r.current = 0
}
```

---

## 学习清单

- [ ] 理解io包的核心接口
- [ ] 掌握os包的文件操作
- [ ] 掌握bufio的缓冲读写
- [ ] 掌握io工具函数的使用
- [ ] 掌握filepath的路径操作
- [ ] 能够处理大文件和日志轮转

---

## 参考资料

- 《Go语言圣经》第七章
- [io包文档](https://pkg.go.dev/io)
- [os包文档](https://pkg.go.dev/os)
- [bufio包文档](https://pkg.go.dev/bufio)
