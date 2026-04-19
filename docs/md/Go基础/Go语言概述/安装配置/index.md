# 安装配置

> Go语言安装与环境配置详解

---

## 目录

- [下载安装](#下载安装)
- [环境变量](#环境变量)
- [多版本管理](#多版本管理)
- [验证安装](#验证安装)

---

## 下载安装

### 官方下载

```
Go官方下载地址：
https://go.dev/dl/

版本选择：
├── 稳定版 (推荐)
│   └── go1.22.x
├── 旧版本
│   └── go1.21.x
└── 开发版
    └── go1.23rc
```

### 各平台安装

#### macOS

```bash
# 方式1：官方安装包
# 下载 .pkg 文件，双击安装

# 方式2：Homebrew
brew install go

# 方式3：官方压缩包
curl -LO https://go.dev/dl/go1.22.0.darwin-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.22.0.darwin-amd64.tar.gz
```

#### Linux

```bash
# 下载并解压
wget https://go.dev/dl/go1.22.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.22.0.linux-amd64.tar.gz

# 添加到PATH
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
```

#### Windows

```powershell
# 方式1：下载 .msi 安装包
# https://go.dev/dl/go1.22.0.windows-amd64.msi

# 方式2：Chocolatey
choco install golang

# 方式3：Scoop
scoop install go
```

---

## 环境变量

### 核心环境变量

```
Go环境变量结构：
┌─────────────────────────────────────────┐
│           Go 环境变量                    │
├─────────────────────────────────────────┤
│ GOROOT     Go安装目录                   │
│ GOPATH     工作空间目录                  │
│ GOPROXY    模块代理                     │
│ GOMODCACHE 模块缓存目录                 │
│ GOCACHE    构建缓存目录                 │
│ GOOS       目标操作系统                 │
│ GOARCH     目标架构                     │
└─────────────────────────────────────────┘
```

### GOPATH模式 vs Go Modules

```
GOPATH模式（旧）：
GOPATH/
├── src/          # 源代码
├── pkg/          # 编译后的包文件
└── bin/          # 可执行文件

Go Modules模式（推荐）：
任意目录/
├── go.mod        # 模块定义
├── go.sum        # 依赖校验
└── main.go       # 源代码
```

### 配置代理

```bash
# 国内推荐代理
go env -w GOPROXY=https://goproxy.cn,direct

# 或使用阿里云代理
go env -w GOPROXY=https://mirrors.aliyun.com/goproxy/,direct

# 查看当前配置
go env GOPROXY
```

### 常用配置

```bash
# 设置私有仓库（不走代理）
go env -w GOPRIVATE=github.com/myorg/*

# 设置模块模式
go env -w GO111MODULE=on

# 查看所有配置
go env

# 查看特定配置
go env GOPATH
```

---

## 多版本管理

### 官方多版本工具

```bash
# 安装gotip获取最新版本
go install golang.org/dl/gotip@latest
gotip download

# 安装特定版本
go install golang.org/dl/go1.22.0@latest
go1.22.0 download

# 使用特定版本
go1.22.0 version
```

### GVM (Go Version Manager)

```bash
# 安装GVM
bash < <(curl -s -S -L https://raw.githubusercontent.com/moovweb/gvm/master/binscripts/gvm-installer)

# 安装特定版本
gvm install go1.22.0
gvm use go1.22.0

# 设置默认版本
gvm use go1.22.0 --default
```

---

## 验证安装

### 检查版本

```bash
go version
# 输出: go version go1.22.0 darwin/amd64
```

### 检查环境

```bash
go env
```

### 测试安装

```bash
# 创建测试程序
mkdir hello && cd hello
go mod init hello

# 创建main.go
cat > main.go << 'EOF'
package main

import "fmt"

func main() {
    fmt.Println("Hello, Go!")
}
EOF

# 运行
go run main.go
# 输出: Hello, Go!
```

---

## 学习清单

- [ ] 完成Go语言安装
- [ ] 配置GOPROXY代理
- [ ] 理解GOROOT和GOPATH
- [ ] 掌握多版本管理

---

## 参考资料

- [Go官方下载](https://go.dev/dl/)
- [Go安装教程](https://go.dev/doc/install)
- [Go环境变量](https://go.dev/cmd/go/#hdr-Environment_variables)
