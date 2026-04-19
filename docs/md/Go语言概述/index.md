# Go语言概述

> 本章节介绍Go语言的起源、特性、环境搭建以及第一个Go程序

---

## 目录

- [1.1 Go语言起源与特性](#11-go语言起源与特性)
- [1.2 环境搭建](#12-环境搭建)
- [1.3 第一个Go程序](#13-第一个go程序)
- [1.4 Go语言工具链](#14-go语言工具链)

---

## 1.1 Go语言起源与特性

### 学习清单

- [ ] Go语言的历史与设计理念（Google，2007年开始设计，2009年开源，2012年发布1.0）
- [ ] Go语言的主要特性（静态类型、编译型、并发型、垃圾回收）
- [ ] Go语言的适用场景（云原生、微服务、网络编程、DevOps工具）
- [ ] Go语言与其他语言的对比（vs Java、vs Python、vs Rust、vs C++）
- [ ] Go语言的版本演进（1.5自举、1.11 Modules、1.18泛型）

### 内容概述

#### Go语言的历史

Go语言由Google公司的Robert Griesemer、Rob Pike和Ken Thompson三位大佬于2007年开始设计，2009年11月正式对外开源，2012年发布1.0稳定版本。

#### Go语言的主要特性

| 特性 | 说明 |
|------|------|
| 静态类型 | 编译时类型检查，减少运行时错误 |
| 编译型 | 直接编译为机器码，执行效率高 |
| 并发型 | 原生支持goroutine和channel |
| 垃圾回收 | 自动内存管理，减少内存泄漏 |
| 简洁语法 | 25个关键字，学习曲线平缓 |
| 快速编译 | 编译速度极快，开发效率高 |

#### Go语言的适用场景

1. **云原生应用**：Docker、Kubernetes等都是用Go编写
2. **微服务架构**：高性能、低资源消耗
3. **网络编程**：标准库net包功能强大
4. **DevOps工具**：Terraform、Prometheus等
5. **命令行工具**：编译为单一二进制文件

---

## 1.2 环境搭建

### 学习清单

- [ ] Go安装与配置（多平台安装）
- [ ] GOROOT、GOPATH、GOBIN环境变量
- [ ] Go模块（Go Modules）详解
- [ ] GOPROXY配置与私有代理
- [ ] IDE与编辑器配置（VSCode + Go扩展、GoLand）
- [ ] Go命令行工具概览

### 环境变量说明

| 变量 | 说明 |
|------|------|
| GOROOT | Go安装目录 |
| GOPATH | 工作空间目录 |
| GOBIN | 编译后二进制文件存放目录 |
| GOPROXY | 模块代理地址 |
| GOPRIVATE | 私有模块配置 |

### GOPROXY配置

```bash
# 设置代理
go env -w GOPROXY=https://goproxy.cn,direct

# 常用代理地址
# https://goproxy.cn (七牛云)
# https://goproxy.io
# https://mirrors.aliyun.com/goproxy/ (阿里云)
```

### IDE推荐

1. **VSCode + Go扩展**：免费、轻量
2. **GoLand**：JetBrains出品，功能强大
3. **Vim/Neovim + vim-go**：终端党的选择

---

## 1.3 第一个Go程序

### 学习清单

- [ ] Hello World程序
- [ ] 程序结构解析（package、import、main函数）
- [ ] 代码格式化（gofmt、goimports）
- [ ] 代码静态检查（go vet、staticcheck）
- [ ] 代码风格规范（Effective Go）

### Hello World

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

### 程序结构说明

- `package main`：声明包名，可执行程序必须是main包
- `import "fmt"`：导入fmt包，用于格式化输出
- `func main()`：程序入口函数

### 运行方式

```bash
# 直接运行
go run main.go

# 编译生成可执行文件
go build main.go

# 编译并安装
go install
```

---

## 1.4 Go语言工具链

### 学习清单

- [ ] go build 编译
- [ ] go run 运行
- [ ] go install 安装
- [ ] go get 下载依赖
- [ ] go mod 模块管理
- [ ] go clean 清理
- [ ] go doc 文档
- [ ] go env 环境信息
- [ ] go fmt 格式化
- [ ] go vet 静态分析
- [ ] go test 测试
- [ ] go version 版本

### 常用命令速查

| 命令 | 说明 |
|------|------|
| `go build` | 编译源代码 |
| `go run` | 编译并运行 |
| `go test` | 运行测试 |
| `go fmt` | 格式化代码 |
| `go vet` | 静态分析 |
| `go mod init` | 初始化模块 |
| `go mod tidy` | 整理依赖 |
| `go get` | 下载依赖 |
| `go install` | 安装包 |

---

## 参考资料

- [Go官方文档](https://golang.org/doc/)
- [Go语言之旅](https://tour.golang.org/)
- [Effective Go](https://golang.org/doc/effective_go)
- [Go by Example](https://gobyexample.com/)
