# go工具

> Go语言工具链详解
>
> **Go 工具链是什么？** Go 自带了一套强大的命令行工具，涵盖编译、测试、依赖管理、代码格式化等。这些工具是你日常开发的核心武器。掌握它们能极大提高开发效率。
>
> **为什么 Go 工具链好用？** 相比其他语言需要安装各种构建工具、包管理器、测试框架，Go 把这些都内置了。一条命令安装依赖（`go mod tidy`），一条命令运行测试（`go test`），一条命令编译部署（`go build`）——简单、统一、无配置。

---

## 目录

- [go build](#go-build)
- [go run](#go-run)
- [go test](#go-test)
- [go mod](#go-mod)
- [其他命令](#其他命令)
- [性能分析工具](#性能分析工具)

---

## go build

> **本节要点：** 掌握 Go 编译命令，理解交叉编译和编译优化。

### 基本用法

```bash
# 编译当前目录
go build

# 编译指定文件
go build main.go

# 指定输出文件名
go build -o myapp

# 编译指定包
go build ./cmd/myapp

# 编译所有包
go build ./...
```

### 编译选项

```bash
# 显示详细信息
go build -v

# 减小二进制大小
go build -ldflags="-s -w"

# 禁用优化（调试用）
go build -gcflags="-N -l"

# 显示执行的命令
go build -x

# 静态链接
CGO_ENABLED=0 go build
```

### 条件编译

```bash
# Linux
GOOS=linux GOARCH=amd64 go build

# Windows
GOOS=windows GOARCH=amd64 go build

# macOS
GOOS=darwin GOARCH=arm64 go build
```

---

## go run

### 基本用法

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

### 调试选项

```bash
# 显示执行的命令
go run -x main.go

# 禁用优化
go run -gcflags="-N -l" main.go
```

---

## go test

### 基本用法

```bash
# 运行当前包的测试
go test

# 显示详细输出
go test -v

# 运行指定测试
go test -run TestFunctionName

# 运行所有包的测试
go test ./...

# 运行匹配正则的测试
go test -run "TestAdd|TestSub"
```

### 测试覆盖率

```bash
# 查看覆盖率
go test -cover

# 生成覆盖率报告
go test -coverprofile=coverage.out

# 查看覆盖率详情
go tool cover -func=coverage.out

# 生成HTML报告
go tool cover -html=coverage.out
```

### 基准测试

```bash
# 运行基准测试
go test -bench=.

# 指定运行时间
go test -bench=. -benchtime=5s

# 显示内存分配
go test -bench=. -benchmem

# 运行次数
go test -bench=. -count=5
```

### 竞争检测

```bash
# 检测数据竞争
go test -race

# 或构建时检测
go build -race
```

---

## go mod

> **本节要点：** 掌握 Go 模块管理，理解 go.mod 文件结构和版本管理。

### 初始化与管理

```bash
# 初始化模块
go mod init github.com/myuser/myproject

# 整理依赖
go mod tidy

# 下载依赖
go mod download

# 验证依赖
go mod verify

# 查看依赖图
go mod graph

# 查看为什么需要某个依赖
go mod why github.com/gin-gonic/gin
```

### 依赖管理

```bash
# 添加依赖（最新版）
go get github.com/gin-gonic/gin

# 添加指定版本
go get github.com/gin-gonic/gin@v1.9.0

# 更新依赖
go get -u github.com/gin-gonic/gin

# 更新所有依赖
go get -u

# 移除依赖
go mod edit -droprequire=github.com/pkg/errors
go mod tidy
```

### go.mod文件

```
module github.com/myuser/myproject

go 1.22

require (
    github.com/gin-gonic/gin v1.9.0
    golang.org/x/text v0.14.0
)

require (
    // 间接依赖
    github.com/mattn/go-isatty v0.0.17 // indirect
)

replace github.com/old/module => github.com/new/module v1.0.0

exclude github.com/bad/module v1.0.0

retract v1.0.0
```

---

## 其他命令

### go fmt

```bash
# 格式化当前目录
go fmt

# 格式化所有文件
go fmt ./...

# 检查但不修改
gofmt -d .
```

### go vet

```bash
# 检查当前包
go vet

# 检查所有包
go vet ./...

# 使用特定检查器
go vet -composites=false ./...
```

### go doc

```bash
# 查看包文档
go doc fmt

# 查看函数文档
go doc fmt.Println

# 启动文档服务器
go doc -http=:6060
```

### go list

```bash
# 列出当前模块
go list -m

# 列出所有依赖
go list -m all

# JSON格式
go list -json ./...

# 查看可更新依赖
go list -m -u all
```

### go env

```bash
# 查看所有环境变量
go env

# 查看特定变量
go env GOPATH
go env GOPROXY

# 设置环境变量
go env -w GOPROXY=https://goproxy.cn,direct
```

### go clean

```bash
# 清理构建缓存
go clean

# 清理测试缓存
go clean -testcache

# 清理模块缓存
go clean -modcache

# 清理所有
go clean -cache -testcache -modcache
```

---

## 性能分析工具

### pprof

```go
import (
    "net/http"
    _ "net/http/pprof"
)

func main() {
    go func() {
        http.ListenAndServe(":6060", nil)
    }()
    // ...
}
```

```bash
# 访问pprof
go tool pprof http://localhost:6060/debug/pprof/profile

# CPU分析
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# 堆分析
go tool pprof http://localhost:6060/debug/pprof/heap

# goroutine分析
go tool pprof http://localhost:6060/debug/pprof/goroutine
```

### trace

```go
import (
    "os"
    "runtime/trace"
)

func main() {
    f, _ := os.Create("trace.out")
    defer f.Close()
    trace.Start(f)
    defer trace.Stop()
    
    // ...
}
```

```bash
# 查看trace
go tool trace trace.out
```

### benchmark

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(1, 2)
    }
}
```

```bash
# 运行基准测试
go test -bench=. -benchmem

# 生成CPU profile
go test -bench=. -cpuprofile=cpu.out

# 分析
go tool pprof cpu.out
```

---

## 学习清单

- [ ] 掌握go build命令
- [ ] 掌握go run命令
- [ ] 掌握go test命令
- [ ] 掌握go mod命令
- [ ] 了解其他常用命令
- [ ] 掌握性能分析工具

---

## 参考资料

- 《Go语言圣经》第十章
- [Go命令文档](https://pkg.go.dev/cmd/go)
