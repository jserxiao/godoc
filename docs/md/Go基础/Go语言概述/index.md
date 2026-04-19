# Go语言概述

> 本章节介绍Go语言的起源、特性、环境搭建以及第一个Go程序

---

## 目录

- [1.1 Go语言起源与特性](./起源与特性/index.md)
- [1.2 环境搭建](./环境搭建/index.md)
- [1.3 第一个Go程序](./第一个Go程序/index.md)
- [1.4 Go语言工具链](./工具链/index.md)

---

## 模块概览

本章节是Go语言学习的起点，帮助你了解Go语言的来龙去脉，搭建开发环境，编写第一个程序。

### 学习目标

1. 了解Go语言的设计理念和发展历史
2. 掌握Go语言的特性和适用场景
3. 完成开发环境搭建和配置
4. 编写并运行第一个Go程序
5. 熟悉Go命令行工具的使用

---

## 快速入门

### 5分钟了解Go

Go语言是一门**静态类型、编译型、并发型**的编程语言，由Google开发。

**核心特点**：
- 🚀 编译快速，执行高效
- 🔄 原生并发支持（Goroutine & Channel）
- 🗑️ 自动垃圾回收
- 📦 编译为单一二进制文件
- 🎯 语法简洁，只有25个关键字

**主要应用**：
- 云原生应用（Docker、Kubernetes）
- 微服务架构
- 网络编程
- 命令行工具

### Hello World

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
```

---

## 学习建议

1. **动手实践**：边学边写代码，不要只看不练
2. **阅读源码**：Go标准库代码质量很高，值得学习
3. **关注社区**：参与Go社区讨论，了解最新动态
4. **循序渐进**：按照模块顺序学习，打好基础

---

## 参考资料

- [Go官方文档](https://golang.org/doc/)
- [Go语言之旅](https://tour.golang.org/)
- [Effective Go](https://golang.org/doc/effective_go)
- [Go by Example](https://gobyexample.com/)
