# Go语言工具链

> 熟练使用Go命令行工具，提升开发效率

---

## 目录

- [go build](#go-build)
- [go run](#go-run)
- [go test](#go-test)
- [go mod](#go-mod)
- [go get](#go-get)
- [go install](#go-install)
- [其他命令](#其他命令)
- [构建技巧](#构建技巧)

---

## go build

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
# 显示编译的包名
go build -v

# 减小二进制大小
go build -ldflags="-s -w"

# 静态链接
go build -ldflags="-extldflags '-static'"

# 禁用优化（调试用）
go build -gcflags="-N -l"

# 显示详细信息
go build -x
```

### ldflags 常用参数

```bash
# -s: 省略符号表
# -w: 省略 DWARF 符号表
go build -ldflags="-s -w"

# 注入版本信息
go build -ldflags="-X main.Version=1.0.0 -X main.BuildTime=2024-01-01"

# 减小体积约 30%
```

### 示例：注入版本信息

```go
// main.go
package main

var (
    Version   = "dev"
    BuildTime = "unknown"
)

func main() {
    fmt.Printf("Version: %s\n", Version)
    fmt.Printf("Build Time: %s\n", BuildTime)
}
```

```bash
# 编译时注入
VERSION=$(git describe --tags)
BUILD_TIME=$(date +%Y-%m-%d_%H:%M:%S)

go build -ldflags="-X main.Version=$VERSION -X main.BuildTime=$BUILD_TIME" -o myapp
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

# 显示编译的包
go run -v main.go

# 禁用优化（方便调试）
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

### go.mod 操作

```bash
# 查看当前模块
go list -m

# 查看所有依赖
go list -m all

# 查看依赖更新
go list -m -u all

# 编辑 go.mod
go mod edit -require=github.com/pkg/errors@v0.9.1
go mod edit -droprequire=github.com/pkg/errors
```

### vendor 模式

```bash
# 创建 vendor 目录
go mod vendor

# 使用 vendor 依赖
go build -mod=vendor
```

---

## go get

### 基本用法

```bash
# 添加依赖（最新版）
go get github.com/gin-gonic/gin

# 添加指定版本
go get github.com/gin-gonic/gin@v1.9.0

# 添加最新版本
go get github.com/gin-gonic/gin@latest

# 添加特定分支/commit
go get github.com/gin-gonic/gin@main
go get github.com/gin-gonic/gin@abc123
```

### 更新依赖

```bash
# 更新到最新小版本
go get github.com/gin-gonic/gin

# 更新所有依赖
go get -u

# 仅更新 patch 版本
go get -u=patch

# 更新到最新大版本
go get github.com/gin-gonic/gin@latest
```

### 移除依赖

```bash
# 移除依赖
go mod edit -droprequire=github.com/pkg/errors

# 整理（移除未使用的依赖）
go mod tidy
```

---

## go install

### 基本用法

```bash
# 安装当前模块到 $GOBIN
go install

# 安装指定包
go install ./cmd/myapp

# 安装远程工具
go install github.com/go-delve/delve/cmd/dlv@latest
go install golang.org/x/tools/gopls@latest
```

### 常用工具安装

```bash
# 代码检查
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

# 格式化导入
go install golang.org/x/tools/cmd/goimports@latest

# 调试器
go install github.com/go-delve/delve/cmd/dlv@latest

# 字符串生成器
go install golang.org/x/tools/cmd/stringer@latest

# Mock生成
go install github.com/vektra/mockery/v2@latest
```

---

## 其他命令

### go fmt

```bash
# 格式化当前目录
go fmt

# 格式化所有文件
go fmt ./...
```

### go vet

```bash
# 检查当前包
go vet

# 检查所有包
go vet ./...
```

### go doc

```bash
# 查看包文档
go doc fmt

# 查看函数文档
go doc fmt.Println

# 查看源码
go doc -src fmt.Println

# 启动文档服务器
go doc -http=:6060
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

# 取消设置
go env -u GOPROXY
```

### go list

```bash
# 列出当前模块
go list -m

# 列出所有依赖
go list -m all

# 列出包
go list ./...

# JSON格式
go list -json ./...

# 查看可更新依赖
go list -m -u all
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

### go version

```bash
# 查看版本
go version

# 查看详细信息
go version -m myapp
```

---

## 构建技巧

### 条件编译

#### 构建标签

```go
//go:build linux

package mypkg

// 此文件只在 Linux 上编译
```

```go
//go:build !windows

// 此文件在非 Windows 上编译
```

```go
//go:build linux && amd64

// 此文件只在 Linux amd64 上编译
```

#### 文件命名

```
mypkg/
├── file.go           # 所有平台
├── file_linux.go     # 仅 Linux
├── file_windows.go   # 仅 Windows
└── file_darwin.go    # 仅 macOS
```

### 交叉编译

```bash
# 查看支持的平台
go tool dist list

# 编译 Linux
GOOS=linux GOARCH=amd64 go build -o myapp-linux

# 编译 Windows
GOOS=windows GOARCH=amd64 go build -o myapp.exe

# 编译 macOS
GOOS=darwin GOARCH=arm64 go build -o myapp-darwin

# 批量编译
for GOOS in linux darwin windows; do
    for GOARCH in amd64 arm64; do
        GOOS=$GOOS GOARCH=$GOARCH go build -o myapp-$GOOS-$GOARCH
    done
done
```

### 优化二进制大小

```bash
# 基本优化
go build -ldflags="-s -w"

# UPX 压缩
upx --best myapp

# 对比
-rwxr-xr-x  10M  myapp (原始)
-rwxr-xr-x  6.5M myapp (ldflags优化)
-rwxr-xr-x  2.5M myapp (UPX压缩)
```

### Makefile 示例

```makefile
APP_NAME := myapp
VERSION := $(shell git describe --tags --always)
BUILD_TIME := $(shell date +%Y-%m-%d_%H:%M:%S)
LDFLAGS := -ldflags="-s -w -X main.Version=$(VERSION) -X main.BuildTime=$(BUILD_TIME)"

.PHONY: all build run test clean

all: build

build:
	go build $(LDFLAGS) -o bin/$(APP_NAME) ./cmd/app

run:
	go run ./cmd/app

test:
	go test -v -race -cover ./...

clean:
	rm -rf bin/
	go clean

build-all:
	GOOS=linux GOARCH=amd64 go build $(LDFLAGS) -o bin/$(APP_NAME)-linux-amd64 ./cmd/app
	GOOS=darwin GOARCH=arm64 go build $(LDFLAGS) -o bin/$(APP_NAME)-darwin-arm64 ./cmd/app
	GOOS=windows GOARCH=amd64 go build $(LDFLAGS) -o bin/$(APP_NAME)-windows-amd64.exe ./cmd/app
```

---

## 命令速查表

| 命令 | 说明 | 示例 |
|------|------|------|
| `go build` | 编译 | `go build -o app` |
| `go run` | 运行 | `go run main.go` |
| `go test` | 测试 | `go test -v ./...` |
| `go mod init` | 初始化模块 | `go mod init myapp` |
| `go mod tidy` | 整理依赖 | `go mod tidy` |
| `go get` | 添加依赖 | `go get pkg@v1.0` |
| `go install` | 安装 | `go install ./cmd/app` |
| `go fmt` | 格式化 | `go fmt ./...` |
| `go vet` | 静态检查 | `go vet ./...` |
| `go doc` | 文档 | `go doc fmt.Println` |
| `go env` | 环境变量 | `go env GOPATH` |
| `go list` | 列出包 | `go list -m all` |
| `go clean` | 清理 | `go clean -cache` |
| `go version` | 版本 | `go version` |

---

## 学习清单

- [ ] 掌握 go build 编译命令
- [ ] 掌握 go run 运行命令
- [ ] 掌握 go test 测试命令
- [ ] 掌握 go mod 模块管理
- [ ] 掌握 go get 依赖管理
- [ ] 了解其他常用命令
- [ ] 学会交叉编译
- [ ] 学会优化二进制大小

---

## 参考资料

- [Go命令文档](https://pkg.go.dev/cmd/go)
- [Go Modules参考](https://go.dev/ref/mod)
- [构建模式](https://pkg.go.dev/go/build)
