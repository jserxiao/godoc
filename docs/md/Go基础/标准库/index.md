# 标准库

> Go语言标准库详解：全面掌握Go官方提供的强大标准库
>
> **什么是标准库？** 标准库是随 Go 语言一起发布的官方代码库，包含了日常开发最常用的功能，如输入输出、字符串处理、网络通信、加密解密等。Go 的标准库设计精良、文档完善、性能优异，是学习 Go 最佳实践的绝佳范例。
>
> **为什么 Go 标准库如此重要？** 与其他语言不同，Go 社区推崇"标准库优先"的理念。在引入第三方库之前，应该先检查标准库是否已经提供所需功能。这带来的好处是：1) 减少依赖，项目更轻量；2) 标准库经过严格测试和长期维护，质量有保障；3) 学习成本低，文档统一。很多 Go 项目仅依赖标准库就能完成大部分功能。

---

## 目录

- [15.1 IO操作](./IO操作/index.md)
- [15.2 字符串处理](./字符串处理/index.md)
- [15.3 时间日期](./时间日期/index.md)
- [15.4 数据编码](./数据编码/index.md)
- [15.5 网络编程](./网络编程/index.md)
- [15.6 加密安全](./加密安全/index.md)
- [15.7 常用标准库速查](./常用标准库/index.md)

---

## 模块概览

Go语言拥有丰富的标准库，涵盖了网络、I/O、文本处理、加密等各个方面，是Go语言强大生产力的重要来源。

### 核心标准库分类

```
标准库
├── 核心包
│   ├── fmt        - 格式化I/O
│   ├── os         - 操作系统功能
│   ├── io         - 基本I/O接口
│   ├── bufio      - 缓冲I/O
│   └── filepath   - 文件路径操作
├── 字符串处理
│   ├── strings    - 字符串操作
│   ├── strconv    - 类型转换
│   ├── text/template - 模板引擎
│   └── regexp     - 正则表达式
├── 时间日期
│   ├── time       - 时间处理
│   └── duration   - 时间间隔
├── 数据编码
│   ├── encoding/json  - JSON编解码
│   ├── encoding/xml   - XML编解码
│   ├── encoding/binary - 二进制编解码
│   └── encoding/gob   - Go二进制编解码
├── 网络编程
│   ├── net            - 网络I/O
│   ├── net/http       - HTTP客户端/服务端
│   ├── net/url        - URL解析
│   └── net/rpc        - RPC
├── 加密安全
│   ├── crypto/md5     - MD5哈希
│   ├── crypto/sha256  - SHA256哈希
│   ├── crypto/aes     - AES加密
│   └── crypto/rsa     - RSA加密
└── 其他常用
    ├── context    - 上下文管理
    ├── sync       - 同步原语
    ├── math       - 数学函数
    ├── sort       - 排序
    ├── log        - 日志
    └── errors     - 错误处理
```

### 标准库设计哲学

1. **简洁一致**：API设计遵循Go的简洁风格
2. **组合优先**：通过小接口组合实现复杂功能
3. **高效实用**：性能优化，开箱即用
4. **跨平台**：统一的跨平台抽象

---

## 学习目标

- 熟悉常用标准库的使用
- 掌握核心包的功能和最佳实践
- 了解网络编程和安全加密
- 理解标准库的设计模式

---

## 快速参考

### fmt 包

```go
// 打印
fmt.Println("hello")
fmt.Printf("%d %s", 42, "test")

// 格式化字符串
s := fmt.Sprintf("%.2f", 3.14159)

// 写入Writer
fmt.Fprintf(w, "value: %d", 42)
```

### os 包

```go
// 文件操作
data, _ := os.ReadFile("file.txt")
os.WriteFile("out.txt", data, 0644)

// 环境变量
home := os.Getenv("HOME")

// 命令行参数
args := os.Args[1:]
```

### io 包

```go
// 复制
n, err := io.Copy(dst, src)

// 读取全部
data, err := io.ReadAll(r)

// 多读者合并
mr := io.MultiReader(r1, r2)
```

### strings 包

```go
// 查找
strings.Contains("hello", "ell")
strings.HasPrefix("hello", "he")

// 分割与连接
parts := strings.Split("a,b,c", ",")
s := strings.Join(parts, "-")
```

### time 包

```go
// 当前时间
now := time.Now()

// 格式化
s := now.Format("2006-01-02 15:04:05")

// 解析
t, _ := time.Parse("2006-01-02", "2024-01-15")

// 计算
tomorrow := now.Add(24 * time.Hour)
```

### encoding/json

```go
// 编码
data, _ := json.Marshal(obj)
data, _ := json.MarshalIndent(obj, "", "  ")

// 解码
var obj MyType
json.Unmarshal(data, &obj)

// 流式
json.NewEncoder(w).Encode(obj)
json.NewDecoder(r).Decode(&obj)
```

### net/http

```go
// 客户端
resp, _ := http.Get("https://example.com")

// 服务端
http.HandleFunc("/", handler)
http.ListenAndServe(":8080", nil)
```

---

## 学习清单

- [ ] 掌握fmt包的格式化功能
- [ ] 掌握os包的文件和环境操作
- [ ] 掌握io包的接口和工具函数
- [ ] 掌握strings包的字符串操作
- [ ] 掌握time包的时间处理
- [ ] 掌握encoding/json的编解码
- [ ] 掌握net/http的客户端和服务端
- [ ] 掌握context包的使用
- [ ] 了解crypto包的常用功能

---

## 参考资料

- 《Go语言圣经》相关章节
- [Go标准库文档](https://pkg.go.dev/std)
- [Go by Example](https://gobyexample.com/)
- [Effective Go](https://go.dev/doc/effective_go)
