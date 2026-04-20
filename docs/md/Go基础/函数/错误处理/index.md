# 错误处理

> Go语言的错误处理机制：error接口、错误创建和处理模式
>
> **Go 的错误处理哲学：** 与大多数语言使用异常（try-catch）不同，Go 采用显式错误返回值。函数返回结果的同时返回错误，调用者必须处理错误。这种方式虽然代码略多，但错误处理逻辑清晰可见，不会被隐藏在异常传播链中。
>
> **if err != nil 的智慧：** 你会发现 Go 代码里到处是 `if err != nil`。这不是啰嗦，而是 Go 的设计理念：错误应该被显式处理，而不是被忽略或隐藏。好的 Go 代码会在错误发生时立即处理，要么返回上层，要么重试，要么记录日志。错误是值，可以像其他值一样被操作和传递。

---

## 目录

- [error接口](#error接口)
- [创建错误](#创建错误)
- [错误处理模式](#错误处理模式)
- [错误包装](#错误包装)
- [自定义错误](#自定义错误)
- [panic与错误](#panic与错误)

---

## error接口

> **本节要点：** 理解 error 接口的本质——只有一个 Error() 方法的接口，任何类型只要实现这个方法就是 error。

### 接口定义

> **error 是 Go 中最简单的接口之一**，只有一个方法。

```go
// error 是一个内置接口
type error interface {
    Error() string  // 返回错误的描述信息
}
```

**关键理解：**
- error 是接口类型，可以是任何实现了 `Error() string` 方法的类型
- nil 表示没有错误
- 非nil error 调用 `Error()` 方法返回错误描述

### 基本使用

> **Go 的错误处理模式：** 函数返回结果和错误，调用者检查错误。

```go
// 定义返回 error 的函数
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")  // 返回错误
    }
    return a / b, nil  // 成功时返回结果和 nil
}

// 调用并处理错误
result, err := divide(10, 0)
if err != nil {
    fmt.Println("Error:", err)
    return  // 处理错误后返回
}
fmt.Println("Result:", result)  // 只有没有错误时才执行
```

### nil检查

```go
// nil 表示没有错误
var err error = nil

if err != nil {
    // 处理错误
}
```

---

## 创建错误

> **本节要点：** 掌握创建错误的三种方式：errors.New、fmt.Errorf 和自定义错误类型。

### errors.New

> **最简单的创建方式：** 创建一个包含错误信息的 error。

```go
import "errors"

// 创建简单错误
err := errors.New("something went wrong")
fmt.Println(err)  // "something went wrong"

// 常用于定义哨兵错误（Sentinel Errors）
var (
    ErrNotFound     = errors.New("resource not found")
    ErrUnauthorized = errors.New("unauthorized access")
    ErrTimeout      = errors.New("operation timed out")
)
```

### fmt.Errorf

> **格式化错误信息：** 类似 fmt.Sprintf，但返回 error 类型。

```go
import "fmt"

// 格式化错误信息
err := fmt.Errorf("failed to open file %s", filename)
err := fmt.Errorf("user %d not found", userID)
```

**%w vs %v 的区别：**

```
┌─────────────────────────────────────────────────────────────┐
│                    %w vs %v 对比                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   原始错误:                                                 │
│   err := errors.New("connection refused")                  │
│                                                             │
│   使用 %w 包装:                                             │
│   wrapped := fmt.Errorf("dial failed: %w", err)            │
│   errors.Is(wrapped, err) → true  // 可以解包检查         │
│                                                             │
│   使用 %v 格式化:                                           │
│   formatted := fmt.Errorf("dial failed: %v", err)          │
│   errors.Is(formatted, err) → false  // 无法解包检查       │
│                                                             │
│   总结:                                                     │
│   - %w: 包装错误，保留错误链，可用 errors.Is/As 检查       │
│   - %v: 只格式化信息，不保留错误链                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 错误包装（Go 1.13+）

> **使用 %w 包装错误**，保留错误链以便后续检查。

```go
// %w 包装错误
err := fmt.Errorf("process failed: %w", originalErr)

// %v 不包装
err := fmt.Errorf("process failed: %v", originalErr)
```

### 常量错误（Go 1.13+）

```go
// Sentinel errors
var (
    ErrNotFound     = errors.New("not found")
    ErrUnauthorized = errors.New("unauthorized")
    ErrTimeout      = errors.New("timeout")
)

if err == ErrNotFound {
    // 处理
}
```

---

## 错误处理模式

> **本节要点：** 学习常见的错误处理模式，理解"快速返回"和"错误包装"原则。

### 即时返回

> **最常用的模式：** 遇到错误立即返回，保持代码扁平。

```go
// ✅ 好的模式：扁平的错误处理
func process() error {
    data, err := loadData()
    if err != nil {
        return err  // 立即返回
    }
    
    result, err := parse(data)
    if err != nil {
        return err  // 立即返回
    }
    
    return save(result)
}
```

### 错误包装

> **添加上下文：** 在返回错误时添加操作上下文，便于调试。

```go
func process() error {
    data, err := loadData()
    if err != nil {
        return fmt.Errorf("load data: %w", err)  // 添加上下文
    }
    
    result, err := parse(data)
    if err != nil {
        return fmt.Errorf("parse: %w", err)     // 添加上下文
    }
    
    if err := save(result); err != nil {
        return fmt.Errorf("save: %w", err)       // 添加上下文
    }
    
    return nil
}

// 最终错误信息可能是:
// "save: parse: load data: open /path/file: permission denied"
// 清晰地显示了错误发生的路径
```

### 错误检查

```go
import "errors"

// errors.Is：检查错误链中是否包含特定错误
if errors.Is(err, ErrNotFound) {
    // 处理未找到
}

// errors.As：提取特定类型的错误
var customErr *CustomError
if errors.As(err, &customErr) {
    // 使用 customErr
}

// errors.Unwrap：解包错误
underlying := errors.Unwrap(err)
```

### 多错误处理

```go
// Go 1.20+
import "errors"

func process() error {
    var errs []error
    
    if err := step1(); err != nil {
        errs = append(errs, err)
    }
    
    if err := step2(); err != nil {
        errs = append(errs, err)
    }
    
    return errors.Join(errs...)
}

// 检查
err := process()
if err != nil {
    // 检查是否包含特定错误
    if errors.Is(err, ErrStep1) {
        // ...
    }
}
```

---

## 错误包装

> **本节要点：** 理解错误链的概念，掌握 errors.Is 和 errors.As 的使用。

```go
err1 := errors.New("error 1")
err2 := fmt.Errorf("error 2: %w", err1)
err3 := fmt.Errorf("error 3: %w", err2)

// 错误链: error 3 -> error 2 -> error 1

// 遍历错误链
err := err3
for err != nil {
    fmt.Println(err)
    err = errors.Unwrap(err)
}
```

### errors.Is 示例

```go
var ErrNotFound = errors.New("not found")

func find(id int) error {
    return fmt.Errorf("find %d: %w", id, ErrNotFound)
}

err := find(42)
if errors.Is(err, ErrNotFound) {
    fmt.Println("Item not found")
}
```

### errors.As 示例

```go
type ValidationError struct {
    Field string
    Msg   string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("%s: %s", e.Field, e.Msg)
}

func validate(name string) error {
    if name == "" {
        return &ValidationError{Field: "name", Msg: "required"}
    }
    return nil
}

err := validate("")
var valErr *ValidationError
if errors.As(err, &valErr) {
    fmt.Printf("Field %s is invalid: %s\n", valErr.Field, valErr.Msg)
}
```

---

## 自定义错误

### 实现error接口

```go
type MyError struct {
    Code    int
    Message string
    Cause   error
}

func (e *MyError) Error() string {
    if e.Cause != nil {
        return fmt.Sprintf("[%d] %s: %v", e.Code, e.Message, e.Cause)
    }
    return fmt.Sprintf("[%d] %s", e.Code, e.Message)
}

func (e *MyError) Unwrap() error {
    return e.Cause
}

// 使用
func doSomething() error {
    return &MyError{
        Code:    500,
        Message: "Internal error",
        Cause:   errors.New("database connection failed"),
    }
}
```

### 额外方法

```go
type HTTPError struct {
    StatusCode int
    Message    string
}

func (e *HTTPError) Error() string {
    return e.Message
}

func (e *HTTPError) IsClientError() bool {
    return e.StatusCode >= 400 && e.StatusCode < 500
}

func (e *HTTPError) IsServerError() bool {
    return e.StatusCode >= 500
}

// 使用
err := &HTTPError{StatusCode: 404, Message: "Not Found"}
if httpErr, ok := err.(*HTTPError); ok {
    if httpErr.IsClientError() {
        // 客户端错误
    }
}
```

---

## panic与错误

### 何时使用panic

```go
// panic 用于不可恢复的错误
func init() {
    if config.Required == "" {
        panic("required config is missing")
    }
}

// 正常程序流程使用 error
func parse(input string) (int, error) {
    n, err := strconv.Atoi(input)
    if err != nil {
        return 0, fmt.Errorf("parse: %w", err)
    }
    return n, nil
}
```

### recover转错误

```go
func safeCall() (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("panic recovered: %v", r)
        }
    }()
    
    riskyOperation()
    return nil
}
```

---

## 学习清单

- [ ] 理解error接口
- [ ] 掌握创建错误的方法
- [ ] 掌握错误处理模式
- [ ] 理解错误包装和解包
- [ ] 能够创建自定义错误类型
- [ ] 理解panic与错误的区别

---

## 参考资料

- 《Go语言圣经》第五章
- [Go Blog - Error handling](https://go.dev/blog/error-handling-and-go)
- [errors包文档](https://pkg.go.dev/errors)
