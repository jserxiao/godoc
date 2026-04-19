# 代码组织

> Go语言项目代码组织结构

---

## 目录

- [Go Modules](#go-modules)
- [包结构](#包结构)
- [导入路径](#导入路径)
- [项目结构规范](#项目结构规范)

---

## Go Modules

### 初始化模块

```bash
# 创建新模块
mkdir myproject && cd myproject
go mod init github.com/myuser/myproject

# 生成的go.mod文件
module github.com/myuser/myproject

go 1.22
```

### go.mod文件结构

```
go.mod文件结构：
┌────────────────────────────────────────┐
│ module github.com/myuser/myproject     │ ← 模块路径
├────────────────────────────────────────┤
│ go 1.22                                │ ← Go版本
├────────────────────────────────────────┤
│ require (                              │ ← 直接依赖
│     github.com/gin-gonic/gin v1.9.1    │
│     golang.org/x/text v0.14.0          │
│ )                                      │
├────────────────────────────────────────┤
│ require (                              │ ← 间接依赖
│     github.com/some/indirect v1.0.0    │
│ )                                      │
├────────────────────────────────────────┤
│ replace github.com/old => ../new       │ ← 替换
├────────────────────────────────────────┤
│ exclude github.com/bad v1.0.0          │ ← 排除
└────────────────────────────────────────┘
```

### 常用命令

```bash
# 初始化模块
go mod init <module-path>

# 下载依赖
go mod download

# 整理依赖
go mod tidy

# 查看依赖
go mod verify

# 查看依赖图
go mod graph

# 查看为什么需要某个依赖
go mod why github.com/gin-gonic/gin

# 编辑go.mod
go mod edit -require=github.com/pkg/errors@v0.9.1
```

---

## 包结构

### 包的组织原则

```
包组织原则：
1. 按功能划分，不是按类型
2. 包名应简短、清晰、有意义
3. 避免循环依赖
4. 内部包使用internal目录
```

### 示例项目结构

```
myproject/
├── cmd/                    # 可执行程序
│   └── myapp/
│       └── main.go
├── internal/               # 私有代码（不可被外部导入）
│   ├── service/
│   │   └── user.go
│   └── repository/
│       └── db.go
├── pkg/                    # 公开代码（可被外部导入）
│   └── utils/
│       └── strings.go
├── api/                    # API定义
│   └── openapi.yaml
├── configs/                # 配置文件
├── scripts/                # 脚本文件
├── go.mod
├── go.sum
└── README.md
```

### internal包

```go
// internal包内的代码只能被父目录导入
// 目录结构：
// myproject/
// ├── internal/
// │   └── secrets/
// │       └── token.go    ← 只能被myproject及其子包导入
// └── cmd/
//     └── main.go         ← 可以导入internal

// main.go
import "myproject/internal/secrets"  // 正确

// 其他项目
import "otherproject/internal/secrets"  // 编译错误！
```

---

## 导入路径

### 标准库

```go
import (
    "fmt"           // 标准库
    "net/http"      // 标准库
    "encoding/json" // 标准库
)
```

### 第三方库

```go
import (
    "github.com/gin-gonic/gin"              // GitHub
    "golang.org/x/text"                     // x/text
    "go.uber.org/zap"                       // Uber
)
```

### 自定义包

```go
// 项目结构：
// myproject/
// ├── go.mod  (module github.com/myuser/myproject)
// └── utils/
//     └── strings.go

import (
    "github.com/myuser/myproject/utils"  // 使用模块路径
)
```

### 别名导入

```go
import (
    "fmt"
    myfmt "myproject/fmt"    // 别名
    _ "github.com/lib/pq"    // 匿名导入（只执行init）
    . "github.com/stretchr/testify/assert" // 点导入（不推荐）
)
```

---

## 项目结构规范

### 标准项目布局

```
Standard Go Project Layout:
├── cmd/                    # 主程序
│   ├── app1/
│   │   └── main.go
│   └── app2/
│       └── main.go
├── internal/               # 私有应用代码
│   ├── app/
│   ├── controller/
│   ├── service/
│   └── repository/
├── pkg/                    # 公开库代码
│   └── httputil/
├── api/                    # API协议定义
├── web/                    # Web资源
├── configs/                # 配置模板
├── scripts/                # 构建、安装脚本
├── build/                  # 打包和持续集成
├── deployments/            # IaaS/PaaS配置
├── test/                   # 额外测试
├── docs/                   # 文档
├── examples/               # 示例
├── go.mod
├── go.sum
├── Makefile
└── README.md
```

### 简单项目布局

```
Simple Go Project Layout:
├── main.go                 # 主程序
├── handlers.go             # HTTP处理器
├── models.go               # 数据模型
├── repository.go           # 数据访问
├── service.go              # 业务逻辑
├── go.mod
├── go.sum
└── README.md
```

---

## 学习清单

- [ ] 理解Go Modules
- [ ] 掌握go.mod文件结构
- [ ] 理解包组织原则
- [ ] 掌握项目结构规范

---

## 参考资料

- [Go Modules教程](https://go.dev/blog/using-go-modules)
- [Go项目标准布局](https://github.com/golang-standards/project-layout)
- [Go模块参考](https://go.dev/ref/mod)
