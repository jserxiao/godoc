# 第一个Go程序

> 编写并运行你的第一个Go程序，理解程序的基本结构

---

## 目录

- [Hello World](#hello-world)
- [程序结构解析](#程序结构解析)
- [运行与编译](#运行与编译)
- [代码规范](#代码规范)
- [常见问题](#常见问题)

---

## Hello World

### 最简程序

创建 `main.go` 文件：

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

运行：

```bash
go run main.go
# 输出: Hello, World!
```

### 程序结构

```go
package main          // 包声明

import "fmt"          // 导入包

func main() {         // 主函数
    fmt.Println("Hello, World!")
}
```

---

## 程序结构解析

### 包声明（package）

```go
package main
```

- 每个Go文件必须以`package`声明开头
- `main`包是可执行程序的入口包
- 包名通常与目录名相同

### 导入声明（import）

```go
// 单行导入
import "fmt"

// 多行导入
import (
    "fmt"
    "os"
    "strings"
)

// 别名导入
import f "fmt"

// 匿名导入（仅执行init函数）
import _ "github.com/lib/pq"

// 点导入（不推荐）
import . "fmt"  // 可直接使用Println
```

#### 导入路径规则

| 类型 | 示例 | 说明 |
|------|------|------|
| 标准库 | `"fmt"`, `"net/http"` | Go官方提供 |
| 公共模块 | `"github.com/gin-gonic/gin"` | 从代理下载 |
| 私有模块 | `"github.com/myorg/mylib"` | 需配置GOPRIVATE |
| 本地模块 | `"myproject/pkg"` | 同一模块内 |

### 主函数（main）

```go
func main() {
    // 程序入口
}
```

- `main`函数是程序入口
- 无参数、无返回值
- 每个可执行程序必须有`main`包和`main`函数

### 命令行参数

```go
package main

import (
    "fmt"
    "os"
)

func main() {
    // os.Args 包含命令行参数
    fmt.Println("程序名:", os.Args[0])
    
    if len(os.Args) > 1 {
        fmt.Println("参数:", os.Args[1:])
    }
}
```

运行：

```bash
go run main.go hello world
# 程序名: /tmp/go-build.../main
# 参数: [hello world]
```

---

## 运行与编译

### go run

```bash
# 运行单个文件
go run main.go

# 运行多个文件
go run main.go utils.go

# 运行包
go run ./cmd/myapp

# 传递参数
go run main.go arg1 arg2
```

**特点**：
- 编译后立即运行
- 适合开发调试
- 不生成可执行文件

### go build

```bash
# 编译当前目录
go build

# 指定输出文件名
go build -o myapp

# 编译指定包
go build ./cmd/myapp

# 编译多个文件
go build main.go utils.go

# 减小二进制大小
go build -ldflags="-s -w" -o myapp
```

**特点**：
- 生成可执行文件
- 适合生产部署

### go install

```bash
# 安装到 $GOBIN 或 $GOPATH/bin
go install

# 安装指定包
go install ./cmd/myapp

# 安装远程包
go install github.com/myuser/mytool@latest
```

### 交叉编译

```bash
# Linux
GOOS=linux GOARCH=amd64 go build -o myapp-linux

# macOS (Intel)
GOOS=darwin GOARCH=amd64 go build -o myapp-darwin-amd64

# macOS (Apple Silicon)
GOOS=darwin GOARCH=arm64 go build -o myapp-darwin-arm64

# Windows
GOOS=windows GOARCH=amd64 go build -o myapp.exe
```

常用 GOOS/GOARCH：

| GOOS | GOARCH | 说明 |
|------|--------|------|
| linux | amd64 | Linux 64位 |
| linux | arm64 | Linux ARM64 |
| darwin | amd64 | macOS Intel |
| darwin | arm64 | macOS Apple Silicon |
| windows | amd64 | Windows 64位 |

---

## 代码规范

### gofmt - 代码格式化

```bash
# 格式化单个文件
gofmt -w main.go

# 格式化整个项目
gofmt -w .

# 查看差异（不修改文件）
gofmt -d main.go
```

**格式化规则**：
- 统一使用Tab缩进
- 大括号不换行
- 运算符两侧加空格
- 自动对齐注释

### goimports - 导入排序

```bash
# 安装
go install golang.org/x/tools/cmd/goimports@latest

# 使用
goimports -w main.go
```

**功能**：
- 格式化代码
- 自动添加缺失的导入
- 自动删除未使用的导入
- 导入分组排序

### go vet - 静态检查

```bash
# 检查单个文件
go vet main.go

# 检查整个项目
go vet ./...
```

**检测问题**：
- 格式化字符串错误
- 不可达代码
- 错误的结构体标签
- 潜在的bug

### golangci-lint - 综合检查

```bash
# 安装
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

# 运行
golangci-lint run

# 运行并修复
golangci-lint run --fix
```

### 代码风格要点

#### 命名规范

```go
// 包名：小写单词
package mypackage

// 导出：大写开头
func ExportedFunction() {}
type ExportedType struct {}

// 私有：小写开头
func privateFunction() {}
type privateType struct {}

// 接口：以 -er 结尾
type Reader interface { Read() }
type Writer interface { Write() }

// 驼峰命名
func doSomething() {}
var myVariable int
const MyConstant = 100
```

#### 注释规范

```go
// Package mypackage 提供实用工具函数。
//
// 详细说明...
package mypackage

// Add 返回两个整数的和。
// 参数 a 和 b 必须是有效的整数。
func Add(a, b int) int {
    return a + b
}

// User 表示一个用户实体。
type User struct {
    ID   int    // 用户ID
    Name string // 用户名
}
```

#### 错误处理

```go
// 不要忽略错误
result, err := someFunction()
if err != nil {
    return fmt.Errorf("操作失败: %w", err)
}

// 尽早返回
func process() error {
    data, err := loadData()
    if err != nil {
        return err  // 尽早返回
    }
    
    // 继续处理...
    return nil
}
```

---

## 常见问题

### 1. 找不到包

```
main.go:3:8: cannot find package "github.com/gin-gonic/gin"
```

**解决方案**：

```bash
# 确保在模块目录
go mod tidy

# 或手动下载
go get github.com/gin-gonic/gin
```

### 2. 未使用的变量/导入

```go
// 编译错误：declared and not used
func main() {
    x := 10  // 未使用
}

// 解决方案
func main() {
    x := 10
    _ = x  // 使用 _ 忽略
}
```

### 3. main 函数重定义

```go
// 错误：main redeclared in this block
// 多个文件都有 main 函数
```

**解决方案**：
- 确保只有一个 main.go
- 或使用 `go run` 指定文件

### 4. GOPATH 模式问题

```
go: modules disabled by GO111MODULE=off
```

**解决方案**：

```bash
# 启用 Go Modules
go env -w GO111MODULE=on
```

### 5. 代理超时

```
dial tcp: lookup proxy.golang.org: no such host
```

**解决方案**：

```bash
# 设置国内代理
go env -w GOPROXY=https://goproxy.cn,direct
```

---

## 学习清单

- [ ] 编写并运行第一个Go程序
- [ ] 理解程序的基本结构
- [ ] 掌握 go run 和 go build 命令
- [ ] 了解代码格式化和静态检查
- [ ] 熟悉代码风格规范
- [ ] 能够解决常见问题

---

## 参考资料

- [A Tour of Go](https://tour.golang.org/)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go代码审查评论](https://github.com/golang/go/wiki/CodeReviewComments)
