# 作用域

> Go语言的作用域规则：变量、常量、类型的可见范围
>
> **什么是作用域？** 作用域是标识符（变量、常量、类型、函数）在程序中可见的范围。就像一个"通行证"：你在哪里声明，就能在哪里使用。Go 使用**词法作用域**（也叫静态作用域），作用域由代码位置决定，而不是运行时的调用关系。
>
> **作用域的重要性：** 理解作用域能帮助你避免命名冲突、控制数据访问、写出更安全的代码。常见问题如"变量遮蔽"、"循环变量陷阱"都与作用域有关。

---

## 目录

- [作用域概念](#作用域概念)
- [块作用域](#块作用域)
- [词法作用域](#词法作用域)
- [闭包与作用域](#闭包与作用域)
- [常见陷阱](#常见陷阱)

---

## 作用域概念

### 四种作用域图解

```
┌─────────────────────────────────────────────────────────────┐
│                    Go 四种作用域                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ 宇宙作用域：内置类型、常量、函数                      │  │
│   │ 如：int, string, true, false, nil, len(), make()    │  │
│   │ 所有地方都可见                                        │  │
│   └─────────────────────────────────────────────────────┘  │
│                          ▼                                 │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ 包作用域：包级别声明的变量、常量、类型、函数          │  │
│   │ 大写开头 → 其他包可见                                │  │
│   │ 小写开头 → 仅本包可见                                │  │
│   └─────────────────────────────────────────────────────┘  │
│                          ▼                                 │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ 文件作用域：import 导入的包别名                       │  │
│   │ 仅当前文件可见                                        │  │
│   └─────────────────────────────────────────────────────┘  │
│                          ▼                                 │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ 块作用域：函数、控制结构内的变量                      │  │
│   │ 仅当前块（{}内）可见                                  │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   记忆：宇宙 > 包 > 文件 > 块                               │
│   外层作用域对内层可见，内层对外层不可见                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 定义

**作用域**是标识符（变量、常量、类型、函数）的可见范围。

### 四种作用域

| 作用域 | 说明 | 示例 |
|--------|------|------|
| **全局** | 整个程序可见 | 包导出的标识符 |
| **包级** | 当前包内可见 | 包级别声明的未导出标识符 |
| **文件级** | 当前文件可见 | import 别名 |
| **局部** | 当前块内可见 | 函数/块内声明的标识符 |

### 作用域示例

```go
package main

import "fmt"

// 包级作用域
var globalVar = "package level"
const PI = 3.14

func main() {
    // 局部作用域
    localVar := "local"
    
    if true {
        // 块作用域
        blockVar := "block"
        fmt.Println(blockVar)  // OK
    }
    
    // fmt.Println(blockVar)  // 错误：未定义
    
    fmt.Println(globalVar)  // OK
    fmt.Println(localVar)   // OK
}
```

---

## 块作用域

### 什么是块

块是由花括号 `{}` 包围的代码区域：

```go
// 函数块
func foo() {
    // ...
}

// 控制结构块
if condition {
    // if 块
}

for i := 0; i < 10; i++ {
    // for 块
}

// 显式块
{
    // 普通块
}
```

### 块内声明

```go
func main() {
    x := 1
    {
        y := 2
        fmt.Println(x, y)  // 1 2
    }
    fmt.Println(x)  // 1
    // fmt.Println(y)  // 错误：y 未定义
}
```

### 控制结构作用域

#### if 语句

```go
func main() {
    if x := getValue(); x > 0 {
        fmt.Println(x)  // x 在 if 块内可见
    } else {
        fmt.Println(x)  // x 在 else 块内也可见
    }
    // fmt.Println(x)  // 错误：x 未定义
}
```

#### for 语句

```go
func main() {
    for i := 0; i < 10; i++ {
        fmt.Println(i)  // i 在 for 块内可见
    }
    // fmt.Println(i)  // 错误：i 未定义
    
    // for-range
    for i, v := range []int{1, 2, 3} {
        fmt.Println(i, v)  // i, v 在 for 块内可见
    }
    // fmt.Println(i, v)  // 错误
}
```

#### switch 语句

```go
func main() {
    switch x := getValue(); x {
    case 1:
        fmt.Println(x)  // x 可见
    case 2:
        fmt.Println(x)  // x 可见
    }
    // fmt.Println(x)  // 错误：x 未定义
}
```

---

## 词法作用域

### 静态作用域

Go使用**词法作用域**（静态作用域）：变量的作用域由代码位置决定，而非运行时调用栈。

### 嵌套作用域规则

1. 内部块可以访问外部块的变量
2. 内部块可以声明同名变量（遮蔽）
3. 外部块不能访问内部块的变量

```go
func main() {
    x := "outer"
    
    {
        fmt.Println(x)  // "outer" - 访问外部变量
        
        x := "inner"    // 遮蔽外部变量
        fmt.Println(x)  // "inner"
    }
    
    fmt.Println(x)  // "outer" - 未被修改
}
```

### 变量遮蔽

```go
func main() {
    x := 1
    fmt.Println(x)  // 1
    
    if true {
        x := 2      // 遮蔽外部 x
        fmt.Println(x)  // 2
    }
    
    fmt.Println(x)  // 1
}

// 另一个例子
var x = 10  // 包级变量

func foo() {
    x := 20      // 遮蔽包级变量
    fmt.Println(x)  // 20
}
```

### 避免遮蔽的工具

```bash
# 使用 go vet 检测
go vet -shadow ./...

# 使用 shadow 工具
go install golang.org/x/tools/go/analysis/passes/shadow/cmd/shadow@latest
shadow ./...
```

---

## 闭包与作用域

### 闭包概念

闭包是**引用了外部变量的函数**，它可以"捕获"外部变量。

### 基本闭包

```go
func counter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}

func main() {
    c := counter()
    fmt.Println(c())  // 1
    fmt.Println(c())  // 2
    fmt.Println(c())  // 3
}
```

### 循环变量陷阱

```go
// 错误示例：所有 goroutine 共享同一个 i
for i := 0; i < 3; i++ {
    go func() {
        fmt.Println(i)  // 可能输出 3, 3, 3
    }()
}

// 正确做法1：传参
for i := 0; i < 3; i++ {
    go func(n int) {
        fmt.Println(n)  // 0, 1, 2
    }(i)
}

// 正确做法2：局部变量
for i := 0; i < 3; i++ {
    i := i  // 创建新变量
    go func() {
        fmt.Println(i)  // 0, 1, 2
    }()
}
```

### 闭包捕获的是变量本身

```go
func main() {
    x := 10
    f := func() {
        fmt.Println(x)
    }
    
    x = 20
    f()  // 20 - 捕获的是变量，不是值
    
    x = 30
    f()  // 30
}
```

### 闭包应用

```go
// 工厂函数
func makeAdder(x int) func(int) int {
    return func(y int) int {
        return x + y
    }
}

add5 := makeAdder(5)
fmt.Println(add5(10))  // 15

// 延迟执行
func debounce(duration time.Duration, f func()) func() {
    var timer *time.Timer
    return func() {
        if timer != nil {
            timer.Stop()
        }
        timer = time.AfterFunc(duration, f)
    }
}
```

---

## 常见陷阱

### 1. if 语句中的变量作用域

```go
// 错误
if err := doSomething(); err != nil {
    return err
}
// err 在这里不可见

// 正确
err := doSomething()
if err != nil {
    return err
}
// err 在这里可见
```

### 2. for 循环变量复用

```go
// 问题：循环变量在每次迭代中被复用
var funcs []func()
for i := 0; i < 3; i++ {
    funcs = append(funcs, func() {
        fmt.Println(i)
    })
}
for _, f := range funcs {
    f()  // 输出 3, 3, 3
}

// 解决方案
for i := 0; i < 3; i++ {
    i := i  // 创建新变量
    funcs = append(funcs, func() {
        fmt.Println(i)
    })
}
```

### 3. defer 中的变量

```go
// 问题：defer 捕获的是变量的引用
for i := 0; i < 3; i++ {
    defer fmt.Println(i)  // 输出 2, 1, 0（正确）
}

// 但是
for i := 0; i < 3; i++ {
    defer func() {
        fmt.Println(i)  // 输出 3, 3, 3
    }()
}

// 解决方案
for i := 0; i < 3; i++ {
    defer func(n int) {
        fmt.Println(n)  // 输出 2, 1, 0
    }(i)
}
```

### 4. := 声明新变量

```go
var x int = 10

func foo() {
    x := 20  // 声明新变量，遮蔽外部 x
    fmt.Println(x)  // 20
}

// 解决：使用 =
func bar() {
    x = 20  // 赋值外部变量
    fmt.Println(x)  // 20
}
```

### 5. switch 中的变量

```go
switch x := getValue(); x {
case 1:
    y := "one"
    fmt.Println(y)
case 2:
    // fmt.Println(y)  // 错误：y 在此 case 不可见
}
```

---

## 学习清单

- [ ] 理解四种作用域级别
- [ ] 掌握块作用域规则
- [ ] 理解词法作用域和变量遮蔽
- [ ] 理解闭包如何捕获变量
- [ ] 避免常见的作用域陷阱

---

## 参考资料

- 《Go语言圣经》第二章
- [Go语言规范 - Declarations and Scope](https://go.dev/ref/spec#Declarations_and_scope)
