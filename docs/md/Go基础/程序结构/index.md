# 程序结构

> Go语言程序的基本构成要素：命名、声明、变量、类型和作用域

---

## 目录

- [2.1 命名规范](./命名规范/index.md)
- [2.2 声明](./声明/index.md)
- [2.3 变量](./变量/index.md)
- [2.4 类型](./类型/index.md)
- [2.5 作用域](./作用域/index.md)

---

## 模块概览

程序结构是Go语言的基础，理解程序结构对于编写清晰、可维护的代码至关重要。

### 核心概念

1. **命名规范**：标识符规则、导出规则
2. **声明**：变量、常量、类型、函数声明
3. **变量**：声明方式、零值、生命周期
4. **类型**：基本类型、类型定义与别名
5. **作用域**：变量可见性规则

### 学习目标

- 掌握Go语言的命名规范
- 理解各种声明语法
- 掌握变量的声明和使用
- 理解类型系统和类型转换
- 理解作用域规则

---

## 快速参考

### 四种声明

```go
var   name type       // 变量
const name = value    // 常量
type  name definition // 类型
func  name() {}       // 函数
```

### 变量声明

```go
var x int
var x int = 10
var x = 10
x := 10  // 短声明
```

### 导出规则

```go
// 大写开头 = 导出（public）
func ExportedFunction() {}
type ExportedType struct {}

// 小写开头 = 未导出（private）
func privateFunction() {}
type privateType struct {}
```

---

## 参考资料

- 《Go语言圣经》第二章
- [Effective Go - Names](https://go.dev/doc/effective_go#names)
