# 环境搭建

> 详细介绍Go语言开发环境的搭建与配置

---

## 目录

- [安装Go](#安装go)
- [环境变量](#环境变量)
- [Go Modules](#go-modules)
- [IDE配置](#ide配置)
- [项目结构](#项目结构)

---

## 安装Go

### 各平台安装方式

#### macOS

```bash
# 方式1：Homebrew（推荐）
brew install go

# 方式2：下载安装包
# 访问 https://go.dev/dl/ 下载 macOS 安装包
```

#### Linux

```bash
# 下载并安装
wget https://go.dev/dl/go1.22.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.22.0.linux-amd64.tar.gz

# 添加到PATH
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
```

#### Windows

```bash
# 方式1：下载安装包
# 访问 https://go.dev/dl/ 下载 Windows 安装包

# 方式2：Chocolatey
choco install golang
```

### 验证安装

```bash
# 查看版本
go version
# 输出: go version go1.22.0 darwin/amd64

# 查看环境信息
go env
```

---

## 环境变量

### 核心环境变量

| 变量 | 说明 | 示例值 |
|------|------|--------|
| `GOROOT` | Go安装目录 | `/usr/local/go` |
| `GOPATH` | 工作空间目录 | `~/go` |
| `GOBIN` | 二进制输出目录 | `~/go/bin` |
| `GOPROXY` | 模块代理 | `https://goproxy.cn,direct` |
| `GOPRIVATE` | 私有模块 | `github.com/myorg/*` |
| `GOSUMDB` | 校验和数据库 | `sum.golang.org` |
| `GOMODCACHE` | 模块缓存目录 | `~/go/pkg/mod` |

### 配置环境变量

#### macOS/Linux

```bash
# 编辑 ~/.bashrc 或 ~/.zshrc

# 设置GOROOT（通常自动设置）
export GOROOT=/usr/local/go

# 设置GOPATH
export GOPATH=$HOME/go

# 添加到PATH
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin

# 设置代理（中国大陆）
go env -w GOPROXY=https://goproxy.cn,direct

# 设置私有模块
go env -w GOPRIVATE=github.com/myorg/*
```

#### Windows

```powershell
# 系统环境变量设置
# 或使用go env -w

setx GOPROXY "https://goproxy.cn,direct"
```

### go env 命令

```bash
# 查看所有环境变量
go env

# 查看特定变量
go env GOPATH
go env GOPROXY

# 设置环境变量（推荐）
go env -w GOPROXY=https://goproxy.cn,direct

# 取消设置
go env -u GOPROXY
```

---

## Go Modules

### 什么是 Go Modules

Go Modules 是 Go 1.11 引入的**官方依赖管理方案**，解决了传统 GOPATH 模式的问题。

### 初始化模块

```bash
# 创建项目目录
mkdir myproject
cd myproject

# 初始化模块
go mod init github.com/myuser/myproject
```

生成 `go.mod` 文件：

```
module github.com/myuser/myproject

go 1.22
```

### 常用命令

```bash
# 初始化模块
go mod init <module-path>

# 整理依赖（添加缺失的，移除未使用的）
go mod tidy

# 下载依赖到本地缓存
go mod download

# 查看依赖
go list -m all

# 查看依赖图
go mod graph

# 验证依赖
go mod verify

# 为什么需要某个依赖
go mod why <package>
```

### go.mod 文件详解

```
module github.com/myuser/myproject  // 模块路径

go 1.22  // Go版本要求

require (
    github.com/gin-gonic/gin v1.9.0    // 直接依赖
    golang.org/x/text v0.14.0          // 直接依赖
)

require (
    // 间接依赖
    github.com/mattn/go-isatty v0.0.17 // indirect
)

replace github.com/old/module => github.com/new/module v1.0.0

exclude github.com/bad/module v1.0.0

retract v1.0.0  // 撤回有问题的版本
```

### go.sum 文件

```
github.com/gin-gonic/gin v1.9.0 h1:abc123...
github.com/gin-gonic/gin v1.9.0/go.mod h1:def456...
```

- 记录依赖的**校验和**
- 确保依赖**未被篡改**
- 需要**提交到版本控制**

### 版本选择

Go 使用**最小版本选择**算法：

```
模块A 需要 模块B >= v1.2.0
模块C 需要 模块B >= v1.3.0
最终选择: 模块B v1.3.0（最小满足版本）
```

### 版本号规则

遵循**语义化版本**（SemVer）：

```
vMAJOR.MINOR.PATCH

v1.0.0 → v1.0.1  // PATCH: Bug修复
v1.0.0 → v1.1.0  // MINOR: 新功能，向后兼容
v1.0.0 → v2.0.0  // MAJOR: 破坏性变更
```

**伪版本**（无tag时）：

```
v0.0.0-20240101120000-abcdef123456
     │    │           │
     │    │           └── commit hash
     │    └── 时间戳
     └── 版本前缀
```

### 代理配置

#### 公共代理

| 代理地址 | 提供方 |
|---------|--------|
| https://goproxy.cn | 七牛云 |
| https://goproxy.io | 社区 |
| https://mirrors.aliyun.com/goproxy/ | 阿里云 |
| https://proxy.golang.org | Google（默认） |

#### 配置代理

```bash
# 设置代理
go env -w GOPROXY=https://goproxy.cn,direct

# 多代理配置（依次尝试）
go env -w GOPROXY=https://goproxy.cn,https://proxy.golang.org,direct

# direct 表示直接从源站下载
```

#### 私有模块

```bash
# 配置私有模块（不走代理）
go env -w GOPRIVATE=github.com/myorg/*

# 配置多个
go env -w GOPRIVATE=github.com/myorg/*,gitlab.mycompany.com/*
```

---

## IDE配置

### VSCode（推荐）

#### 安装扩展

1. 安装 **Go** 扩展（Google官方）
2. 安装 Go 工具：
   ```bash
   # VSCode 会提示安装，或手动执行
   go install golang.org/x/tools/gopls@latest
   go install github.com/go-delve/delve/cmd/dlv@latest
   ```

#### settings.json 配置

```json
{
    "go.useLanguageServer": true,
    "gopls": {
        "ui.semanticTokens": true,
        "ui.completion.usePlaceholders": true
    },
    "go.lintTool": "golangci-lint",
    "go.lintOnSave": "package",
    "go.formatTool": "goimports",
    "editor.formatOnSave": true
}
```

### GoLand

#### 特点
- JetBrains 出品
- 功能强大，开箱即用
- 付费软件（有社区版 IntelliJ + Go插件）

#### 配置
1. 设置 GOROOT
2. 配置 Go Modules
3. 启用代码检查

### Vim/Neovim

#### vim-go 插件

```vim
" 安装 vim-go
Plug 'fatih/vim-go', { 'do': ':GoInstallBinaries' }

" 常用命令
:GoBuild
:GoRun
:GoTest
:GoDoc
```

#### LSP 配置（Neovim）

```lua
-- 使用 nvim-lspconfig
require('lspconfig').gopls.setup{}
```

---

## 项目结构

### 标准项目布局

```
myproject/
├── cmd/                    # 应用入口
│   └── myapp/
│       └── main.go
├── internal/               # 私有代码（不可被外部导入）
│   ├── service/
│   └── repository/
├── pkg/                    # 公共代码（可被外部导入）
│   └── utils/
├── api/                    # API定义
│   └── proto/
├── configs/                # 配置文件
├── scripts/                # 脚本
├── test/                   # 测试
├── docs/                   # 文档
├── go.mod
├── go.sum
└── README.md
```

### 简单项目结构

```
myproject/
├── main.go
├── handler.go
├── service.go
├── repository.go
├── go.mod
└── go.sum
```

---

## 学习清单

- [ ] 完成Go语言的安装
- [ ] 理解并配置环境变量
- [ ] 掌握Go Modules的使用
- [ ] 配置开发环境（IDE）
- [ ] 了解项目目录结构

---

## 参考资料

- [Go安装指南](https://go.dev/doc/install)
- [Go Modules官方文档](https://go.dev/ref/mod)
- [VSCode Go扩展](https://marketplace.visualstudio.com/items?itemName=golang.Go)
