# 工程化与构建

> 本章节介绍Go语言的工程化和构建相关内容

---

## 目录

- [20.1 项目结构](#201-项目结构)
- [20.2 依赖管理](#202-依赖管理)
- [20.3 代码质量](#203-代码质量)
- [20.4 构建与发布](#204-构建与发布)
- [20.5 CI/CD](#205-cicd)
- [20.6 Monorepo](#206-monorepo)
- [20.7 代码生成](#207-代码生成)
- [20.8 调试](#208-调试)
- [20.9 文档](#209-文档)

---

## 20.1 项目结构

### 学习清单

- [ ] 标准项目布局（Standard Go Project Layout）
- [ ] /cmd 应用入口
- [ ] /internal 私有代码
- [ ] /pkg 公共代码
- [ ] /api API定义
- [ ] /configs 配置文件
- [ ] /scripts 脚本
- [ ] 领域驱动设计目录结构
- [ ] 清洁架构目录结构
- [ ] 六边形架构

### 标准项目布局

```
myapp/
├── cmd/                    # 应用入口
│   ├── api/
│   │   └── main.go
│   └── cli/
│       └── main.go
├── internal/               # 私有代码
│   ├── domain/
│   ├── service/
│   └── repository/
├── pkg/                    # 公共代码
│   └── utils/
├── api/                    # API定义
│   └── proto/
├── configs/                # 配置文件
├── scripts/                # 脚本
├── test/                   # 测试
├── docs/                   # 文档
├── go.mod
└── go.sum
```

---

## 20.2 依赖管理

### 学习清单

- [ ] go.mod详解
- [ ] go.sum校验
- [ ] 语义化版本（SemVer）
- [ ] 版本选择算法
- [ ] replace指令
- [ ] exclude指令
- [ ] 私有模块配置
- [ ] GOPRIVATE配置
- [ ] 依赖版本更新
- [ ] 依赖安全审计

### go.mod

```go
module github.com/myorg/myapp

go 1.21

require (
    github.com/gin-gonic/gin v1.9.0
    go.uber.org/zap v1.24.0
)

require (
    // 间接依赖
    github.com/mattn/go-isatty v0.0.17 // indirect
)

replace github.com/old/module => github.com/new/module v1.0.0

exclude github.com/bad/module v1.0.0
```

### 依赖管理命令

```bash
# 初始化模块
go mod init github.com/myorg/myapp

# 整理依赖
go mod tidy

# 下载依赖
go mod download

# 查看依赖图
go mod graph

# 验证依赖
go mod verify

# 查看为什么需要某个依赖
go mod why github.com/gin-gonic/gin

# 更新依赖
go get -u github.com/gin-gonic/gin
go get github.com/gin-gonic/gin@v1.10.0

# 私有模块配置
go env -w GOPRIVATE=github.com/myorg/*
```

---

## 20.3 代码质量

### 学习清单

- [ ] gofmt格式化
- [ ] goimports导入排序
- [ ] go vet静态检查
- [ ] staticcheck
- [ ] golangci-lint
- [ ] 自定义lint规则
- [ ] 代码复杂度分析
- [ ] 代码重复检测

### golangci-lint

```yaml
# .golangci.yml
linters:
  enable:
    - gofmt
    - goimports
    - govet
    - staticcheck
    - errcheck
    - ineffassign
    - typecheck
    - gosimple
    - goconst
    - gocyclo
    - dupl

linters-settings:
  gocyclo:
    min-complexity: 15
  goconst:
    min-len: 3
    min-occurrences: 3

run:
  timeout: 5m
  skip-dirs:
    - vendor
```

### 代码质量命令

```bash
# 格式化
gofmt -w .
goimports -w .

# 静态检查
go vet ./...
staticcheck ./...

# golangci-lint
golangci-lint run
golangci-lint run --fix
```

---

## 20.4 构建与发布

### 学习清单

- [ ] 交叉编译（GOOS、GOARCH）
- [ ] 构建标签（Build Tags）
- [ ] 条件编译
- [ ] 版本信息注入（-ldflags）
- [ ] 二进制文件优化
- [ ] UPX压缩
- [ ] 多平台发布
- [ ] Homebrew发布

### 构建命令

```bash
# 基本构建
go build -o myapp

# 交叉编译
GOOS=linux GOARCH=amd64 go build -o myapp-linux
GOOS=darwin GOARCH=arm64 go build -o myapp-darwin
GOOS=windows GOARCH=amd64 go build -o myapp.exe

# 版本信息注入
VERSION=$(git describe --tags)
COMMIT=$(git rev-parse --short HEAD)
go build -ldflags="-X main.Version=$VERSION -X main.Commit=$COMMIT"

# 优化二进制大小
go build -ldflags="-s -w" -o myapp

# UPX压缩
upx --best myapp
```

### 构建标签

```go
//go:build linux

package mypkg

// 这个文件只在Linux上编译

//go:build !windows

// 这个文件在非Windows上编译
```

---

## 20.5 CI/CD

### 学习清单

- [ ] GitHub Actions
- [ ] GitLab CI/CD
- [ ] Jenkins
- [ ] CircleCI
- [ ] Travis CI
- [ ] 自动化测试集成
- [ ] 自动化部署
- [ ] 蓝绿部署
- [ ] 金丝雀发布

### GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Go
      uses: actions/setup-go@v4
      with:
        go-version: '1.21'
    
    - name: Build
      run: go build -v ./...
    
    - name: Test
      run: go test -v -race -coverprofile=coverage.out ./...
    
    - name: Lint
      uses: golangci/golangci-lint-action@v3
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
```

---

## 20.6 Monorepo

### 学习清单

- [ ] Monorepo概念
- [ ] Go Workspace（go.work）
- [ ] 多模块管理
- [ ] 目录结构组织
- [ ] 共享代码管理

### Go Workspace

```bash
# 初始化workspace
go work init

# 添加模块
go work use ./module1
go work use ./module2

# go.work文件
go 1.21

use (
    ./module1
    ./module2
)
```

---

## 20.7 代码生成

### 学习清单

- [ ] go generate
- [ ] stringer枚举生成
- [ ] mockery接口Mock
- [ ] protoc代码生成
- [ ] Wire依赖注入
- [ ] 代码模板

### go generate

```go
//go:generate stringer -type=Status

type Status int

const (
    StatusUnknown Status = iota
    StatusActive
    StatusInactive
)

//go:generate mockery --name=Repository --output=mocks
type Repository interface {
    Get(id int) (*User, error)
}
```

```bash
# 运行代码生成
go generate ./...
```

### Wire依赖注入

```go
// wire.go
//go:build wireinject

package main

import "github.com/google/wire"

func InitializeApp() (*App, error) {
    wire.Build(
        NewDB,
        NewRepository,
        NewService,
        NewApp,
    )
    return nil, nil
}
```

---

## 20.8 调试

### 学习清单

- [ ] Delve调试器
- [ ] dlv命令
- [ ] IDE调试配置
- [ ] 日志调试
- [ ] 条件断点
- [ ] 变量监视

### Delve调试

```bash
# 安装
go install github.com/go-delve/delve/cmd/dlv@latest

# 调试
dlv debug ./cmd/main.go

# 常用命令
# break main.main    - 设置断点
# continue           - 继续执行
# next               - 单步执行
# step               - 进入函数
# print var          - 打印变量
# locals             - 显示局部变量
# goroutines         - 显示goroutine
# stack              - 显示调用栈
```

---

## 20.9 文档

### 学习清单

- [ ] 包文档注释
- [ ] godoc工具
- [ ] pkg.go.dev
- [ ] 示例文档

### 文档注释

```go
// Package mypkg 提供实用的工具函数。
//
// 详细说明...
package mypkg

// Add 返回两个整数的和。
//
// 示例:
//
//	result := Add(1, 2)  // result == 3
func Add(a, b int) int {
    return a + b
}

// 示例文档
func ExampleAdd() {
    fmt.Println(Add(1, 2))
    // Output: 3
}
```

### godoc命令

```bash
# 查看包文档
go doc fmt.Println

# 启动本地文档服务
godoc -http=:6060

# 在pkg.go.dev上发布
# 推送到GitHub后自动发布
```

---

## 参考资料

- [Standard Go Project Layout](https://github.com/golang-standards/project-layout)
- [Go Modules文档](https://golang.org/ref/mod)
- [golangci-lint文档](https://golangci-lint.run/)
- [GitHub Actions for Go](https://github.com/actions/setup-go)
