# 程序结构

> 本章节介绍Go语言的程序结构，包括命名规范、声明、变量、赋值、类型、包和作用域

---

## 目录

- [2.1 命名规范](#21-命名规范)
- [2.2 声明](#22-声明)
- [2.3 变量](#23-变量)
- [2.4 赋值](#24-赋值)
- [2.5 类型](#25-类型)
- [2.6 包和文件](#26-包和文件)
- [2.7 作用域](#27-作用域)

---

## 2.1 命名规范

### 学习清单

- [ ] 标识符命名规则（字母、数字、下划线）
- [ ] 导出与非导出标识符（大小写决定可见性）
- [ ] 命名约定与最佳实践（驼峰命名、简短有意义）
- [ ] 常见命名风格（camelCase、PascalCase）

### 命名规则

1. 以字母或下划线开头
2. 后面可以跟任意数量的字母、数字或下划线
3. 区分大小写
4. 不能使用Go关键字

### 导出规则

- **大写开头**：导出（public），可被其他包访问
- **小写开头**：未导出（private），仅本包内可访问

```go
// 导出
const MaxSize = 100
var Config *Config
type User struct {}
func GetName() {}

// 未导出
const maxSize = 100
var config *Config
type user struct {}
func getName() {}
```

---

## 2.2 声明

### 学习清单

- [ ] 包声明（package）
- [ ] 变量声明（var）
- [ ] 常量声明（const）
- [ ] 类型声明（type）
- [ ] 函数声明（func）

### 声明语法

```go
// 包声明
package main

// 变量声明
var name string
var age int = 18

// 常量声明
const PI = 3.14159

// 类型声明
type MyInt int

// 函数声明
func add(a, b int) int {
    return a + b
}
```

---

## 2.3 变量

### 学习清单

- [ ] 变量声明方式（var、短声明）
- [ ] 短变量声明（:=）与限制
- [ ] 指针概念与使用
- [ ] new函数
- [ ] make函数
- [ ] 变量的生命周期
- [ ] 变量作用域
- [ ] 零值概念

### 变量声明方式

```go
// var声明
var name string
var age int = 18

// 短变量声明（只能在函数内使用）
name := "gopher"
age := 18

// 批量声明
var (
    name   string
    age    int
    active bool
)
```

### 零值

| 类型 | 零值 |
|------|------|
| int, float | 0 |
| string | "" (空字符串) |
| bool | false |
| 指针、切片、map、chan、func | nil |

---

## 2.4 赋值

### 学习清单

- [ ] 基本赋值
- [ ] 多重赋值
- [ ] 元组赋值
- [ ] 可赋值性

### 赋值示例

```go
// 基本赋值
x = 1

// 多重赋值
x, y = 1, 2

// 交换变量
x, y = y, x

// 忽略某个值
x, _ = someFunc()
```

---

## 2.5 类型

### 学习清单

- [ ] 基本类型
- [ ] 类型定义（type T int）
- [ ] 类型别名（type T = int）
- [ ] 类型转换
- [ ] 类型推断

### 类型定义 vs 类型别名

```go
// 类型定义 - 创建新类型
type MyInt int
// MyInt和int是不同类型

// 类型别名 - 同一类型的另一个名字
type MyInt = int
// MyInt和int是完全相同的类型
```

---

## 2.6 包和文件

### 学习清单

- [ ] 包的概念与组织
- [ ] 导入包（import）
- [ ] 包的初始化
- [ ] go.mod文件详解
- [ ] go.sum文件
- [ ] 包的循环依赖问题

### 包导入方式

```go
import "fmt"                    // 标准导入
import "github.com/gin-gonic/gin" // 远程导入
import f "fmt"                  // 别名导入
import . "fmt"                  // 省略包名
import _ "github.com/lib/pq"    // 仅执行init()
```

---

## 2.7 作用域

### 学习清单

- [ ] 块作用域
- [ ] 词法作用域
- [ ] 闭包与作用域
- [ ] 全局作用域
- [ ] 局部作用域

### 作用域示例

```go
// 全局变量
var global = "global"

func main() {
    // 局部变量
    local := "local"
    
    if true {
        // 块作用域
        block := "block"
        _ = block
    }
    
    // block 在这里不可见
}
```

---

## 参考资料

- 《Go语言圣经》第二章
- [Effective Go](https://golang.org/doc/effective_go)
