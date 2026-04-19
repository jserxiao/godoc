# 包和工具

> 本章节介绍Go语言的包管理和工具链

---

## 目录

- [10.1 包简介](#101-包简介)
- [10.2 导入路径](#102-导入路径)
- [10.3 包声明](#103-包声明)
- [10.4 导入声明](#104-导入声明)
- [10.5 包初始化](#105-包初始化)
- [10.6 Go工具链详解](#106-go工具链详解)

---

## 10.1 包简介

### 学习清单

- [ ] 包的概念
- [ ] 包的组织
- [ ] 包命名规范
- [ ] 包的职责划分

### 包的概念

包是Go语言组织代码的基本单元。每个Go源文件都属于一个包。

**包命名规范**：
- 小写单词
- 简短、有意义
- 使用单数形式
- 不要使用下划线

```go
// 好的包名
package json
package http
package template

// 不好的包名
package json_util
package HttpPackage
```

---

## 10.2 导入路径

### 学习清单

- [ ] 导入路径格式
- [ ] 远程导入
- [ ] 相对导入（不推荐）
- [ ] vendor目录

### 导入路径

```go
// 标准库
import "fmt"
import "net/http"

// 远程模块
import "github.com/gin-gonic/gin"
import "go.uber.org/zap"

// 不推荐相对导入
import "./mypackage"  // 不推荐
```

---

## 10.3 包声明

### 学习清单

- [ ] package子句
- [ ] 包名与目录名
- [ ] main包

### 包声明

```go
// 包名通常与目录名相同
package mypackage

// main包是可执行程序的入口
package main

// 包名可以与目录名不同（不推荐）
// 目录：mypkg，文件中：package anothername
```

---

## 10.4 导入声明

### 学习清单

- [ ] import语句
- [ ] 别名导入
- [ ] 匿名导入（_）
- [ ] 点导入（.）
- [ ] 多行导入

### 导入方式

```go
// 单行导入
import "fmt"

// 多行导入
import (
    "fmt"
    "os"
)

// 别名导入
import f "fmt"

// 匿名导入（仅执行init函数）
import _ "github.com/lib/pq"

// 点导入（省略包名，不推荐）
import . "fmt"

// 组合使用
import (
    "fmt"
    f "fmt"           // 别名
    _ "github.com/lib/pq"  // 匿名
)
```

---

## 10.5 包初始化

### 学习清单

- [ ] init函数
- [ ] 初始化顺序
- [ ] 单初始化

### init函数

```go
// init函数在包初始化时自动执行
func init() {
    // 初始化代码
}

// 初始化顺序
// 1. 包级别变量初始化
// 2. init函数执行（按声明顺序）
// 3. main函数执行（main包）
```

### 单初始化

```go
var once sync.Once

func init() {
    once.Do(func() {
        // 只执行一次的初始化
    })
}
```

---

## 10.6 Go工具链详解

### 学习清单

- [ ] go build 构建模式
- [ ] go run 临时运行
- [ ] go install 安装到GOPATH/bin
- [ ] go get 下载依赖
- [ ] go mod init 创建模块
- [ ] go mod tidy 整理依赖
- [ ] go mod graph 依赖图
- [ ] go mod verify 验证依赖
- [ ] go clean 清理
- [ ] go doc 文档查看
- [ ] go env 环境变量
- [ ] go fmt 格式化
- [ ] go vet 静态检查
- [ ] go test 测试
- [ ] go list 列出包
- [ ] go version 版本信息
- [ ] go tool 工具集

### 常用命令

```bash
# 编译
go build
go build -o myapp

# 运行
go run main.go

# 测试
go test
go test -v
go test -cover

# 模块管理
go mod init mymodule
go mod tidy
go mod download
go mod verify

# 依赖管理
go get github.com/gin-gonic/gin@latest
go get github.com/gin-gonic/gin@v1.8.0

# 其他
go fmt ./...
go vet ./...
go doc fmt.Println
go env
go version
```

### 构建标志

```bash
# 减小二进制大小
go build -ldflags="-s -w"

# 注入版本信息
go build -ldflags="-X main.Version=1.0.0"

# 交叉编译
GOOS=linux GOARCH=amd64 go build
GOOS=windows GOARCH=amd64 go build
GOOS=darwin GOARCH=arm64 go build

# 条件编译
//go:build linux
// +build linux
```

---

## 参考资料

- 《Go语言圣经》第十章
- [Go Modules官方文档](https://golang.org/ref/mod)
