# 开发环境

> Go语言开发环境配置与工具

---

## 目录

- [IDE选择](#ide选择)
- [VS Code配置](#vs-code配置)
- [GoLand配置](#goland配置)
- [常用插件](#常用插件)

---

## IDE选择

### 主流IDE对比

```
Go开发IDE对比：
┌─────────────────┬───────────────────┬───────────────────┐
│     IDE         │      优点          │       缺点        │
├─────────────────┼───────────────────┼───────────────────┤
│ VS Code        │ 免费、轻量、插件多  │ 需配置、功能分散 │
│ GoLand         │ 专业、开箱即用     │ 收费、资源占用大 │
│ Vim/Neovim    │ 高效、可定制       │ 学习曲线陡峭     │
│ Sublime Text   │ 轻量、快速         │ 插件生态一般     │
└─────────────────┴───────────────────┴───────────────────┘
```

---

## VS Code配置

### 安装Go扩展

```
必装扩展：
1. Go (golang.go) - 官方扩展
2. Code Runner - 代码运行
```

### 安装Go工具链

```bash
# VS Code会提示安装，或手动执行
go install golang.org/x/tools/gopls@latest
go install github.com/go-delve/delve/cmd/dlv@latest
go install golang.org/x/tools/cmd/goimports@latest

# 使用VS Code命令面板
# Ctrl+Shift+P -> Go: Install/Update Tools
# 选择全部工具安装
```

### settings.json配置

```json
{
    "go.useLanguageServer": true,
    "go.lintTool": "staticcheck",
    "go.lintOnSave": "package",
    "go.formatTool": "goimports",
    "editor.formatOnSave": true,
    "[go]": {
        "editor.codeActionsOnSave": {
            "source.organizeImports": true
        }
    },
    "gopls": {
        "build.experimentalWorkspaceModule": true,
        "ui.semanticTokens": true,
        "ui.completion.usePlaceholders": true
    }
}
```

### launch.json调试配置

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launch Package",
            "type": "go",
            "request": "launch",
            "mode": "auto",
            "program": "${fileDirname}"
        },
        {
            "name": "Launch File",
            "type": "go",
            "request": "launch",
            "mode": "auto",
            "program": "${file}"
        },
        {
            "name": "Attach to Process",
            "type": "go",
            "request": "attach",
            "mode": "local",
            "processId": 0
        }
    ]
}
```

---

## GoLand配置

### 基本设置

```
GoLand配置路径：
Preferences (Settings)
├── Go
│   ├── GOROOT - 设置Go安装路径
│   ├── Go Modules - 启用模块支持
│   └── GOPATH - 设置工作空间
├── Editor
│   ├── Code Style -> Go - 代码风格
│   ├── Inspections -> Go - 代码检查
│   └── Live Templates - 代码模板
└── Tools
    └── File Watchers - 文件监听
```

### 代码模板

```
// main函数模板
func main() {
    $END$
}

// 测试函数模板
func Test$NAME$(t *testing.T) {
    $END$
}

// 错误处理模板
if err != nil {
    return $END$
}
```

---

## 常用插件

### 必装工具

```bash
# 代码检查
go install honnef.co/go/tools/cmd/staticcheck@latest

# 代码格式化
go install mvdan.cc/gofumpt@latest

# 导入排序
go install golang.org/x/tools/cmd/goimports@latest

# 代码生成
go install github.com/fatih/gomodifytags@latest
go install github.com/cweill/gotests/...@latest

# 调试器
go install github.com/go-delve/delve/cmd/dlv@latest

# 语言服务器
go install golang.org/x/tools/gopls@latest
```

### 开发辅助工具

```bash
# 字符串转换
go install github.com/alvaroloes/enumer@latest

# 结构体标签生成
go install github.com/fatih/gomodifytags@latest

# 接口实现检查
go install github.com/bradleyfalzon/revgrep/cmd/revgrep@latest

# 依赖分析
go install golang.org/x/tools/cmd/godepgraph@latest
```

---

## 学习清单

- [ ] 配置开发环境
- [ ] 安装Go扩展和工具链
- [ ] 掌握调试配置
- [ ] 熟悉常用工具

---

## 参考资料

- [VS Code Go扩展](https://marketplace.visualstudio.com/items?itemName=golang.go)
- [GoLand官方文档](https://www.jetbrains.com/help/go/)
- [Go工具链](https://pkg.go.dev/golang.org/x/tools)
