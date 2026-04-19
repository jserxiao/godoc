# 包导入

> Go语言的包导入机制和规则

---

## 目录

- [包声明](#包声明)
- [包导入](#包导入)
- [包可见性](#包可见性)
- [内部包](#内部包)
- [init函数](#init函数)

---

## 包声明

### 包声明语法

```go
package main
package mypackage
package models
```

### 包命名规范

```go
// 推荐：简短、小写、有意义
package http
package json
package user
package userrepo

// 不推荐
package HttpPackage  // 大写
package user_repo    // 下划线
package theuser      // 冠词
```

### 可执行程序

```go
// main包是可执行程序的入口
package main

func main() {
    // 程序入口
}
```

---

## 包导入

### 导入语法

```go
// 单行导入
import "fmt"
import "os"

// 多行导入（推荐）
import (
    "fmt"
    "os"
    "net/http"
)

// 别名导入
import f "fmt"
import str "strings"

// 匿名导入（仅执行init）
import _ "github.com/lib/pq"

// 点导入（不推荐）
import . "fmt"  // 可直接使用Println
```

### 导入路径

```go
// 标准库
import "fmt"
import "net/http"
import "encoding/json"

// 公共模块
import "github.com/gin-gonic/gin"
import "golang.org/x/crypto/bcrypt"

// 私有模块
import "github.com/myorg/mylib"

// 本地模块（同一项目）
import "myproject/pkg/utils"
```

### 导入顺序

推荐按以下顺序组织导入：

```go
import (
    // 标准库
    "fmt"
    "net/http"
    "os"
    
    // 第三方库
    "github.com/gin-gonic/gin"
    "go.uber.org/zap"
    
    // 项目内部包
    "myproject/pkg/config"
    "myproject/pkg/utils"
)
```

---

## 包可见性

### 导出规则

```go
package mypackage

// 导出（大写开头）
const MaxSize = 100
var Config = &config{}
type User struct { ... }
func NewUser() *User { ... }

// 未导出（小写开头）
const maxSize = 100
var config = &config{}
type user struct { ... }
func newUser() *user { ... }
```

### 结构体字段可见性

```go
package models

type User struct {
    Name    string  // 导出
    Age     int     // 导出
    email   string  // 未导出
    address string  // 未导出
}

// 访问未导出字段
func (u *User) SetEmail(email string) {
    u.email = email
}

func (u *User) GetEmail() string {
    return u.email
}
```

### 内部实现

```go
package buffer

type Buffer struct {
    data []byte  // 导出
    pos  int     // 未导出（内部实现）
}

func (b *Buffer) Read() []byte {
    // 可以访问未导出字段
    return b.data[b.pos:]
}
```

---

## 内部包

### internal目录

`internal`目录下的包只能被父目录导入。

```
myproject/
├── cmd/
│   └── app/
│       └── main.go
├── internal/
│   ├── auth/        # 只能被 myproject 内部导入
│   │   └── auth.go
│   └── config/      # 只能被 myproject 内部导入
│       └── config.go
└── pkg/
    └── utils/       # 可以被外部导入
        └── utils.go
```

### 导入限制

```go
// myproject/cmd/app/main.go
package main

import (
    "myproject/internal/auth"    // OK
    "myproject/internal/config"  // OK
)

// otherproject/main.go
package main

import "myproject/internal/auth"  // 错误：不能导入internal包
```

### 使用场景

```go
// internal 适合存放：
// 1. 业务逻辑代码
// 2. 内部实现细节
// 3. 不希望外部使用的代码

// pkg 适合存放：
// 1. 可复用的工具代码
// 2. 希望外部使用的公共代码
```

---

## init函数

### init函数特点

```go
package mypackage

import "fmt"

// init函数在包初始化时自动执行
func init() {
    fmt.Println("Initializing mypackage")
}

// 可以有多个init函数
func init() {
    fmt.Println("Second init")
}
```

### 初始化顺序

```go
// 1. 导入的包先初始化
// 2. 包级变量初始化
// 3. init函数执行

package main

import "fmt"

var x = initVariable()

func initVariable() int {
    fmt.Println("Variable init")
    return 42
}

func init() {
    fmt.Println("Init function")
}

func main() {
    fmt.Println("Main function")
}

// 输出顺序:
// Variable init
// Init function
// Main function
```

### 匿名导入

```go
// 匿名导入：仅执行init函数
import _ "github.com/lib/pq"

// 常见用途：
// 1. 注册数据库驱动
// 2. 加载配置
// 3. 初始化资源
```

### 数据库驱动示例

```go
// postgres.go
package postgres

import "database/sql"

func init() {
    sql.Register("postgres", &PostgresDriver{})
}

// main.go
package main

import (
    "database/sql"
    _ "github.com/lib/pq"  // 注册驱动
)

func main() {
    db, _ := sql.Open("postgres", "...")
}
```

---

## 学习清单

- [ ] 掌握包声明语法
- [ ] 掌握包导入方式
- [ ] 理解包可见性规则
- [ ] 理解internal包的作用
- [ ] 理解init函数的执行时机

---

## 参考资料

- 《Go语言圣经》第十章
- [Go语言规范 - Import declarations](https://go.dev/ref/spec#Import_declarations)
