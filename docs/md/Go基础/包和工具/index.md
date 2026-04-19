# 包和工具

> Go语言的包管理和工具链

---

## 目录

- [10.1 包导入](./包导入/index.md)
- [10.2 go工具](./go工具/index.md)

---

## 模块概览

Go语言的包管理和工具链是开发的重要组成部分。

### 核心概念

```
包和工具
├── 包结构
│   ├── 包声明
│   ├── 包导入
│   ├── 包可见性
│   └── 内部包
├── Go Modules
│   ├── go.mod
│   ├── go.sum
│   ├── 版本管理
│   └── 代理配置
└── 工具链
    ├── go build
    ├── go test
    ├── go vet
    ├── go fmt
    └── 其他工具
```

### 学习目标

- 理解Go的包组织方式
- 掌握Go Modules的使用
- 熟悉常用工具命令

---

## 快速参考

### 包声明

```go
package main
package mypackage
```

### 导入

```go
import "fmt"
import "github.com/gin-gonic/gin"

import (
    "fmt"
    "net/http"
)
```

### Go Modules

```bash
go mod init github.com/myuser/myproject
go mod tidy
go get package@version
```

---

## 参考资料

- 《Go语言圣经》第十章
- [Go Modules官方文档](https://go.dev/ref/mod)
