# Hello World

> Go语言第一个程序详解

---

## 目录

- [第一个程序](#第一个程序)
- [程序结构](#程序结构)
- [编译运行](#编译运行)
- [代码规范](#代码规范)

---

## 第一个程序

### 创建项目

```bash
# 创建项目目录
mkdir hello
cd hello

# 初始化模块
go mod init hello

# 创建main.go
```

### main.go

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

---

## 程序结构

### 结构图解

```
Go程序结构：
┌────────────────────────────────────────┐
│  package main                          │ ← 包声明
├────────────────────────────────────────┤
│  import "fmt"                          │ ← 导入声明
├────────────────────────────────────────┤
│  func main() {                         │ ← 主函数
│      fmt.Println("Hello, World!")      │ ← 语句
│  }                                     │
└────────────────────────────────────────┘
```

### 各部分说明

```
package main
├── 每个Go文件必须声明所属包
├── main包定义一个可执行程序
└── 程序入口在main包的main函数

import "fmt"
├── 导入fmt包（格式化I/O）
├── 标准库包直接用名称
└── 第三方包使用完整路径

func main()
├── main函数是程序入口
├── 无参数、无返回值
└── 程序从这里开始执行
```

### 语法要点

```go
// 1. 花括号不能另起一行
func main()
{                    // 编译错误！
}

// 2. 左括号必须和函数声明同行
func main() {        // 正确
}

// 3. 导入未使用的包会报错
import "fmt"         // 必须使用，否则编译错误

// 4. 无需分号
fmt.Println("Hello") // 编译器自动添加分号
```

---

## 编译运行

### go run

```bash
# 直接运行（开发时使用）
go run main.go
# 输出: Hello, World!

# 运行多个文件
go run *.go

# 运行整个包
go run .
```

### go build

```bash
# 编译生成可执行文件
go build -o hello main.go

# 运行
./hello

# 或直接使用目录名
go build
./hello

# 减小二进制大小
go build -ldflags="-s -w" -o hello main.go
```

### go install

```bash
# 安装到GOPATH/bin
go install

# 安装到指定目录
go install -o /usr/local/bin/hello
```

### 交叉编译

```bash
# Linux
GOOS=linux GOARCH=amd64 go build -o hello_linux main.go

# Windows
GOOS=windows GOARCH=amd64 go build -o hello.exe main.go

# macOS
GOOS=darwin GOARCH=amd64 go build -o hello_mac main.go

# 常见GOOS/GOARCH组合
┌──────────────┬───────────────────┐
│ GOOS         │ GOARCH            │
├──────────────┼───────────────────┤
│ linux        │ amd64, arm64      │
│ windows      │ amd64             │
│ darwin       │ amd64, arm64      │
└──────────────┴───────────────────┘
```

---

## 代码规范

### 命名规范

```go
// 包名：小写，简短，有意义
package utils

// 导出函数：大写开头
func Add(a, b int) int {
    return a + b
}

// 私有函数：小写开头
func helper() int {
    return 0
}

// 常量：驼峰命名
const (
    StatusOK    = 200
    StatusError = 500
)

// 接口：动词+er后缀
type Reader interface {
    Read() error
}
```

### 格式化

```bash
# 使用go fmt格式化代码
go fmt main.go

# 格式化整个项目
go fmt ./...

# 使用goimports（自动管理import）
go install golang.org/x/tools/cmd/goimports@latest
goimports -w main.go
```

### 代码检查

```bash
# 使用go vet静态检查
go vet main.go

# 使用staticcheck深度检查
go install honnef.co/go/tools/cmd/staticcheck@latest
staticcheck ./...
```

---

## 学习清单

- [ ] 编写第一个Go程序
- [ ] 理解程序结构
- [ ] 掌握编译运行命令
- [ ] 了解代码规范

---

## 参考资料

- [Go语言规范](https://go.dev/ref/spec)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go代码评审](https://go.dev/wiki/CodeReviewComments)
