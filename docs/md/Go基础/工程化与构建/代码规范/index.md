# 代码规范

> Go语言代码规范和工具

---

## 目录

- [命名规范](#命名规范)
- [注释规范](#注释规范)
- [代码格式化](#代码格式化)
- [静态分析](#静态分析)
- [代码审查](#代码审查)

---

## 命名规范

> **本节要点：** 命名是编程中最难的事情之一。好的名字让代码"自解释"，减少注释需求。

**命名规范速查表：**

```
┌─────────────────────────────────────────────────────────────┐
│                    Go 命名规范速查表                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   类型        规则              示例                        │
│   ────────────────────────────────────────────────────────│
│   包名        小写单词          http, json, user           │
│   变量        驼峰              userName, userID           │
│   常量        驼峰/全大写       StatusOK, MAX_SIZE         │
│   函数        驼峰（动词开头）  getUser, calculateTotal    │
│   接口        驼峰 + -er后缀    Reader, Writer             │
│   结构体      驼峰（名词）      User, Request              │
│   ────────────────────────────────────────────────────────│
│                                                             │
│   可见性规则:                                               │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ 首字母大写 = 导出     首字母小写 = 私有           │  │
│   │ GetUser    → 公开    getUser   → 私有             │  │
│   │ User       → 公开    user      → 私有             │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   命名长度原则:                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ 作用域小 → 名字短     for i := 0; ...              │  │
│   │ 作用域大 → 名字长     var defaultConnectionTimeout │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 包命名

```go
// 推荐：简短、小写、有意义
package http
package json
package user

// 不推荐
package HttpPackage  // 大写
package user_repo    // 下划线
package theuser      // 冠词
```

### 变量命名

```go
// 驼峰命名
var userName string
var userID int

// 缩写保持一致
var httpRequest *http.Request  // URL -> URL
var urlPath string

// 布尔值以is/has/can等开头
var isValid bool
var hasPermission bool
var canEdit bool
```

### 接口命名

```go
// 单方法接口以-er结尾
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

// 多方法接口使用名词
type UserRepository interface {
    Create(user *User) error
    FindByID(id int) (*User, error)
}
```

### 常量命名

```go
// 导出常量
const (
    StatusOK    = 200
    StatusError = 500
)

// 枚举常量
type Status int

const (
    StatusPending Status = iota
    StatusActive
    StatusInactive
)
```

---

## 注释规范

### 包注释

```go
// Package user provides user management functionality.
// It handles user creation, authentication, and profile management.
package user
```

### 函数注释

```go
// CreateUser creates a new user with the given name and email.
// It returns an error if the name is empty or email is invalid.
//
// Example:
//   user, err := CreateUser("Alice", "alice@example.com")
func CreateUser(name, email string) (*User, error) {
    // ...
}
```

### 类型注释

```go
// User represents a user in the system.
// It contains the user's basic information and preferences.
type User struct {
    ID    int64  // Unique identifier
    Name  string // User's display name
    Email string // User's email address
}
```

### 注释约定

```go
// TODO(username): description
// FIXME: description
// NOTE: description
// DEPRECATED: use NewFunction instead

// TODO(john): add validation
// FIXME: handle error case
// NOTE: this function is not thread-safe
```

---

## 代码格式化

### gofmt

```bash
# 格式化当前目录
gofmt -w .

# 检查格式
gofmt -d .
```

### goimports

```bash
# 安装
go install golang.org/x/tools/cmd/goimports@latest

# 使用
goimports -w .
```

### EditorConfig

```ini
# .editorconfig
root = true

[*.go]
indent_style = tab
indent_size = 4
insert_final_newline = true
charset = utf-8
```

---

## 静态分析

### go vet

```bash
# 检查当前包
go vet

# 检查所有包
go vet ./...

# 检查特定问题
go vet -composites=false ./...
```

### golangci-lint

```bash
# 安装
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

# 运行
golangci-lint run

# 配置文件 .golangci.yml
linters:
  enable:
    - gofmt
    - goimports
    - govet
    - errcheck
    - staticcheck
    - ineffassign
    - typecheck
```

### staticcheck

```bash
# 安装
go install honnef.co/go/tools/cmd/staticcheck@latest

# 运行
staticcheck ./...
```

---

## 代码审查

### 审查清单

- [ ] 代码是否遵循命名规范
- [ ] 是否有足够的注释
- [ ] 错误处理是否完善
- [ ] 是否有单元测试
- [ ] 是否有性能问题
- [ ] 是否有安全问题

### 使用goreview

```bash
# 安装
go install github.com/mgechev/goreview@latest

# 运行
goreview ./...
```

### PR模板

```markdown
## Description
<!-- 描述变更内容 -->

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests added
- [ ] Integration tests added

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex code
- [ ] Documentation updated
```

---

## 学习清单

- [ ] 掌握命名规范
- [ ] 掌握注释规范
- [ ] 掌握代码格式化工具
- [ ] 掌握静态分析工具
- [ ] 理解代码审查流程

---

## 参考资料

- [Effective Go](https://go.dev/doc/effective_go)
- [Go代码审查建议](https://github.com/golang/go/wiki/CodeReviewComments)
- [golangci-lint](https://golangci-lint.run/)
