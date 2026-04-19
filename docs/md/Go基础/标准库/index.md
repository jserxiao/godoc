# 标准库

> Go语言标准库详解

---

## 目录

- [15.1 常用标准库](./常用标准库/index.md)

---

## 模块概览

Go语言拥有丰富的标准库，涵盖了网络、I/O、文本处理、加密等各个方面。

### 核心标准库

```
标准库
├── 核心包
│   ├── fmt
│   ├── os
│   ├── io
│   ├── strings
│   └── strconv
├── 网络包
│   ├── net
│   ├── net/http
│   └── net/url
├── 编码包
│   ├── encoding/json
│   ├── encoding/xml
│   └── encoding/binary
├── 加密包
│   ├── crypto/md5
│   ├── crypto/sha256
│   └── crypto/aes
└── 其他
    ├── time
    ├── math
    ├── regexp
    └── context
```

### 学习目标

- 熟悉常用标准库的使用
- 掌握核心包的功能
- 了解网络编程包
- 了解加密和安全包

---

## 快速参考

### fmt包

```go
fmt.Println("hello")
fmt.Printf("%d %s", 42, "test")
s := fmt.Sprintf("%.2f", 3.14159)
```

### os包

```go
file, _ := os.Open("file.txt")
defer file.Close()
data, _ := os.ReadFile("file.txt")
os.WriteFile("out.txt", data, 0644)
```

### io包

```go
n, err := io.Copy(dst, src)
data, err := io.ReadAll(r)
```

---

## 参考资料

- 《Go语言圣经》相关章节
- [Go标准库文档](https://pkg.go.dev/std)
