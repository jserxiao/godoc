# 项目结构

> Go语言项目标准布局和架构设计
>
> **为什么项目结构很重要？** 好的项目结构就像一个整洁的书房——找东西一目了然。当项目变大、团队成员增多时，清晰的结构能让：1) 新人快速理解项目；2) 快速定位代码位置；3) 避免循环依赖；4) 明确代码边界。
>
> **Go 社区的约定：** Go 社区形成了约定俗成的目录结构，虽然不是强制的，但遵循这些约定能让其他开发者更容易理解你的项目。核心目录有：`cmd/`（主程序入口）、`pkg/`（公共库）、`internal/`（私有代码）。

---

## 目录

- [标准项目布局](#标准项目布局)
- [清洁架构](#清洁架构)
- [DDD项目结构](#ddd项目结构)

---

## 标准项目布局

> **本节要点：** 理解 cmd/、pkg/、internal/ 三个核心目录的作用。

**标准项目结构图解：**

```
┌─────────────────────────────────────────────────────────────┐
│                    Go 标准项目结构                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   myapp/                                                    │
│   │                                                         │
│   │  ┌─────────────────────────────────────────────────┐   │
│   │  │  cmd/               主程序入口                   │   │
│   │  │  ├── api/           API 服务入口                │   │
│   │  │  │   └── main.go                               │   │
│   │  │  ├── worker/        后台任务入口                │   │
│   │  │  │   └── main.go                               │   │
│   │  │  └── cli/          命令行工具入口               │   │
│   │  │      └── main.go                               │   │
│   │  └─────────────────────────────────────────────────┘   │
│   │                                                         │
│   │  ┌─────────────────────────────────────────────────┐   │
│   │  │  internal/         私有代码（不可被外部导入）    │   │
│   │  │  ├── domain/       领域模型                    │   │
│   │  │  ├── service/      业务逻辑                    │   │
│   │  │  ├── repository/   数据访问                    │   │
│   │  │  └── handler/      HTTP 处理器                 │   │
│   │  │                                                 │   │
│   │  │  ┌─────────────────────────────────────────┐   │   │
│   │  │  │  特点: 编译器强制私有                   │   │   │
│   │  │  │  其他项目无法 import 该目录下的包       │   │   │
│   │  │  │  可以有子目录的 internal               │   │   │
│   │  │  └─────────────────────────────────────────┘   │   │
│   │  └─────────────────────────────────────────────────┘   │
│   │                                                         │
│   │  ┌─────────────────────────────────────────────────┐   │
│   │  │  pkg/              公共库（可被外部导入）        │   │
│   │  │  ├── utils/        工具函数                    │   │
│   │  │  ├── config/       配置处理                    │   │
│   │  │  └── logger/       日志组件                    │   │
│   │  └─────────────────────────────────────────────────┘   │
│   │                                                         │
│   │  api/              API 定义（proto、openapi）          │
│   │  configs/          配置文件                            │
│   │  scripts/          脚本文件                            │
│   │  deployments/      部署配置（Docker、K8s）            │
│   │  docs/             文档                                │
│   │  test/             集成测试                            │
│   │                                                         │
│   │  go.mod            模块定义                            │
│   │  go.sum            依赖校验                            │
│   │  Makefile          构建脚本                            │
│   │  README.md         项目说明                            │
│   │                                                         │
│   └─────────────────────────────────────────────────────────────┘
```

```
myapp/
├── cmd/                    # 主程序入口
│   ├── api/
│   │   └── main.go
│   └── cli/
│       └── main.go
├── internal/               # 私有代码
│   ├── domain/            # 领域模型
│   ├── service/           # 业务逻辑
│   ├── repository/        # 数据访问
│   └── handler/           # HTTP处理器
├── pkg/                    # 公共库
│   ├── utils/
│   └── config/
├── api/                    # API定义
│   └── proto/
├── configs/                # 配置文件
├── scripts/                # 脚本文件
├── deployments/            # 部署配置
│   ├── docker/
│   └── k8s/
├── docs/                   # 文档
├── test/                   # 集成测试
├── go.mod
├── go.sum
├── Makefile
└── README.md
```

### 目录说明

```go
// cmd/ - 主程序入口
// 每个子目录代表一个可执行程序
cmd/
├── api/
│   └── main.go    // API服务入口
├── worker/
│   └── main.go    // 后台任务入口
└── cli/
    └── main.go    // 命令行工具入口

// internal/ - 私有代码
// 不能被外部包导入
internal/
├── domain/        // 领域模型
├── service/       // 业务服务
├── repository/    // 数据仓库
└── handler/       // HTTP处理器

// pkg/ - 公共库
// 可以被外部包导入
pkg/
├── utils/         // 工具函数
├── config/        // 配置处理
└── logger/        // 日志组件
```

---

## 清洁架构

### 目录结构

```
myapp/
├── cmd/
│   └── api/
│       └── main.go
├── internal/
│   ├── entity/           // 实体（核心业务）
│   │   └── user.go
│   ├── usecase/          // 用例（业务逻辑）
│   │   └── user_usecase.go
│   ├── repository/       // 仓库接口
│   │   └── user_repo.go
│   ├── delivery/         // 交付层
│   │   └── http/
│   │       └── user_handler.go
│   └── infrastructure/   // 基础设施
│       └── persistence/
│           └── user_repo_impl.go
└── go.mod
```

### 依赖方向

```
delivery -> usecase -> entity
              ↓
           repository -> infrastructure
```

### 实体层

```go
// internal/entity/user.go
package entity

type User struct {
    ID    int64
    Name  string
    Email string
}

func NewUser(name, email string) (*User, error) {
    if name == "" {
        return nil, errors.New("name is required")
    }
    return &User{Name: name, Email: email}, nil
}
```

### 用例层

```go
// internal/usecase/user_usecase.go
package usecase

type UserRepository interface {
    Create(user *entity.User) error
    GetByID(id int64) (*entity.User, error)
}

type UserUseCase struct {
    repo UserRepository
}

func NewUserUseCase(repo UserRepository) *UserUseCase {
    return &UserUseCase{repo: repo}
}

func (uc *UserUseCase) CreateUser(name, email string) (*entity.User, error) {
    user, err := entity.NewUser(name, email)
    if err != nil {
        return nil, err
    }
    
    if err := uc.repo.Create(user); err != nil {
        return nil, err
    }
    
    return user, nil
}
```

### 交付层

```go
// internal/delivery/http/user_handler.go
package http

type UserHandler struct {
    usecase *usecase.UserUseCase
}

func (h *UserHandler) Create(c *gin.Context) {
    var req struct {
        Name  string `json:"name"`
        Email string `json:"email"`
    }
    
    if err := c.BindJSON(&req); err != nil {
        c.JSON(400, gin.H{"error": "invalid request"})
        return
    }
    
    user, err := h.usecase.CreateUser(req.Name, req.Email)
    if err != nil {
        c.JSON(500, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(201, user)
}
```

---

## DDD项目结构

### 目录结构

```
myapp/
├── cmd/
│   └── api/
├── internal/
│   ├── domain/              // 领域层
│   │   ├── user/
│   │   │   ├── entity.go    // 实体
│   │   │   ├── valueobject.go // 值对象
│   │   │   ├── repository.go // 仓库接口
│   │   │   └── service.go   // 领域服务
│   │   └── order/
│   ├── application/         // 应用层
│   │   ├── user/
│   │   │   ├── command.go   // 命令
│   │   │   ├── query.go     // 查询
│   │   │   └── service.go   // 应用服务
│   │   └── order/
│   ├── infrastructure/      // 基础设施层
│   │   ├── persistence/
│   │   │   ├── user_repo.go
│   │   │   └── order_repo.go
│   │   ├── messaging/
│   │   └── external/
│   └── interfaces/          // 接口层
│       ├── http/
│       │   ├── handler/
│       │   └── router.go
│       └── grpc/
└── go.mod
```

### 领域层

```go
// internal/domain/user/entity.go
package user

type User struct {
    id    UserID
    name  string
    email Email
}

func NewUser(name string, email Email) (*User, error) {
    if name == "" {
        return nil, errors.New("name cannot be empty")
    }
    return &User{
        id:    NewUserID(),
        name:  name,
        email: email,
    }, nil
}

func (u *User) ChangeName(newName string) error {
    if newName == "" {
        return errors.New("name cannot be empty")
    }
    u.name = newName
    return nil
}
```

---

## 学习清单

- [ ] 理解标准项目布局
- [ ] 掌握清洁架构
- [ ] 了解DDD项目结构
- [ ] 能够根据项目选择合适的结构

---

## 参考资料

- [Go项目布局](https://github.com/golang-standards/project-layout)
- [清洁架构](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
