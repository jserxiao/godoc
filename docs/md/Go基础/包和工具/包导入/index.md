# 包导入

> Go语言的包导入机制和规则
>
> **导入的本质是什么？** 导入（import）就是告诉编译器："我要使用别的包的代码"。编译器会根据导入路径找到对应的包，然后把导出的函数、类型等引入到当前文件的作用域。
>
> **初学者常见困惑：**
> - 为什么 `import "fmt"` 后用 `fmt.Println`？因为 `fmt` 是包名，`Println` 是导出的函数
> - 为什么有些包要用 `_` 导入？为了执行包的 `init()` 函数（如数据库驱动注册）
> - 包路径和包名不一样怎么办？用别名 `import myname "github.com/user/pkg"`

---

## 目录

- [包声明](#包声明)
- [包导入](#包导入)
- [包可见性](#包可见性)
- [内部包](#内部包)
- [init函数](#init函数)

---

## 包声明

> **本节要点：** 每个源文件必须声明所属的包，`main` 包是可执行程序的入口。

### 包声明语法

```go
package main
package mypackage
package models
```

### 包命名规范

> **初学者提示：** 包名应该简短、小写、有意义。好的包名让代码读起来像句子。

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
package util         // 太泛泛，不知道包含什么
package common       // 同上
```

### 包命名原则

```
┌─────────────────────────────────────────────────────────────────┐
│                    包命名最佳实践                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 简短但有意义                                                 │
│     ✅ http, json, template, url                               │
│     ❌ helper, util, common, stuff                             │
│                                                                 │
│  2. 小写单单词                                                   │
│     ✅ user, auth, cache                                       │
│     ❌ userModel, authService, cacheManager                    │
│                                                                 │
│  3. 避免与标准库重名                                             │
│     ❌ http, json, fmt (如果自己实现的，用前缀如 myhttp)         │
│                                                                 │
│  4. 包名体现功能，而非内容                                        │
│     ✅ jpeg (JPEG 图片处理)                                    │
│     ❌ images (太泛泛)                                         │
│                                                                 │
│  5. 使用复数形式表示同类功能                                      │
│     ✅ strings, bytes, bufio                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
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

> **本节要点：** 掌握四种导入方式，理解导入路径和包名的关系。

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

### 四种导入方式对比

```
┌─────────────────────────────────────────────────────────────────┐
│                    四种导入方式                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 标准导入                                                     │
│     import "fmt"                                                │
│     使用：fmt.Println("hello")                                  │
│     场景：最常用的方式                                            │
│                                                                 │
│  2. 别名导入                                                     │
│     import f "fmt"                                              │
│     使用：f.Println("hello")                                    │
│     场景：包名冲突或简化长包名                                     │
│                                                                 │
│  3. 匿名导入                                                     │
│     import _ "github.com/lib/pq"                                │
│     使用：无，只执行包的 init() 函数                              │
│     场景：注册数据库驱动、插件加载                                 │
│                                                                 │
│  4. 点导入（不推荐）                                              │
│     import . "fmt"                                              │
│     使用：Println("hello")  // 不需要包名前缀                    │
│     场景：测试时覆盖标准库，生产代码避免使用                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 导入路径详解

> **初学者提示：** 导入路径是找到包的"地址"，包名是使用时的"名字"。大多数情况下，导入路径的最后一段就是包名。

```
导入路径 vs 包名：

import "fmt"                    → 包名：fmt
import "net/http"               → 包名：http
import "github.com/gin-gonic/gin" → 包名：gin

特殊情况（路径和包名不同）：
import "golang.org/x/net/context" → 包名：context

此时可以用别名保持一致：
import context "golang.org/x/net/context"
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

> **本节要点：** Go 通过首字母大小写控制可见性，大写导出，小写私有。这是 Go 最简洁的设计之一。

### 导出规则

> **初学者提示：** "导出"就是"公开"，"未导出"就是"私有"。记住一个规则：首字母大写 = 外部可用，首字母小写 = 内部使用。

```go
package mypackage

// 导出（大写开头）—— 其他包可以使用
const MaxSize = 100
var Config = &config{}
type User struct { ... }
func NewUser() *User { ... }

// 未导出（小写开头）—— 只能在本包内使用
const maxSize = 100
var config = &config{}
type user struct { ... }
func newUser() *user { ... }
```

### 可见性规则图解

```
┌─────────────────────────────────────────────────────────────────┐
│                    Go 可见性规则                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  package mypackage                                              │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  导出的（大写开头）                                        │  │
│  │                                                          │  │
│  │  func Hello() { }     ← 其他包可以调用 mypackage.Hello() │  │
│  │  type User struct { } ← 其他包可以使用 mypackage.User   │  │
│  │  const MaxSize = 100  ← 其他包可以读取 mypackage.MaxSize│  │
│  │  var Version string   ← 其他包可以读取和修改             │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  未导出的（小写开头）                                      │  │
│  │                                                          │  │
│  │  func helper() { }    ← 只能在 mypackage 内调用          │  │
│  │  type cache struct {} ← 只能在 mypackage 内使用          │  │
│  │  const defaultSize = 10 ← 只能在 mypackage 内访问        │  │
│  │  var counter int      ← 只能在 mypackage 内访问          │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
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

> **本节要点：** `internal` 目录下的包只能被父目录下的包导入，用于隐藏实现细节。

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

### internal 包的作用

```
┌─────────────────────────────────────────────────────────────────┐
│                    internal 包的访问边界                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  myproject/                                                     │
│  ├── cmd/app/main.go          ✅ 可以导入 internal/auth         │
│  ├── internal/                                                  │
│  │   ├── auth/auth.go         ✅ 可以导入 internal/config       │
│  │   └── config/config.go                                       │
│  └── pkg/utils/utils.go       ✅ 可以导入 internal/auth         │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│  otherproject/                                                  │
│  └── main.go                  ❌ 不能导入 myproject/internal/*  │
│                                                                 │
│  编译器会阻止 otherproject 导入 myproject/internal 下的包        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

> **初学者提示：** 
> - `internal` 放不想暴露给外部的代码，比如业务逻辑、内部工具
> - `pkg` 放可以公开给外部使用的工具库
> - `cmd` 放可执行程序的入口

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

> **本节要点：** `init()` 函数在包被导入时自动执行，用于初始化工作。每个包可以有多个 init 函数，执行顺序有严格规则。

### init函数特点

> **初学者提示：** `init()` 是特殊函数，自动调用，不需要手动执行。常用于初始化配置、注册插件、连接数据库等"启动时必须做的事"。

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

> **重要概念：** Go 程序启动时，按依赖关系依次初始化所有包，最后执行 main 函数。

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

### 初始化顺序图解

```
┌─────────────────────────────────────────────────────────────────┐
│                    Go 程序初始化流程                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  程序启动                                                        │
│      │                                                          │
│      ▼                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 1. 解析 import 依赖关系                                  │   │
│  │    main → pkgA → pkgB → pkgC                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│      │                                                          │
│      ▼                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 2. 按依赖顺序初始化每个包                                 │   │
│  │    pkgC → pkgB → pkgA → main                            │   │
│  │    每个包内：包级变量 → init函数（多个按声明顺序）         │   │
│  └─────────────────────────────────────────────────────────┘   │
│      │                                                          │
│      ▼                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 3. 执行 main.main()                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

示例：

main.go:
  import "pkgA"
  
pkgA/a.go:
  import "pkgB"
  var A = initA()
  func init() { fmt.Println("init A") }

pkgB/b.go:
  var B = initB()
  func init() { fmt.Println("init B") }

执行顺序：
  1. pkgB: initB() → init B
  2. pkgA: initA() → init A
  3. main: main()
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
