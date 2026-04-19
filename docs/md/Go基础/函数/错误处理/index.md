# 错误处理

> Go语言的错误处理机制：error接口、错误创建和处理模式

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

### 接口定义

```go
type error interface {
    Error() string
}
```

### 基本使用

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

result, err := divide(10, 0)
if err != nil {
    fmt.Println("Error:", err)
    return
}
fmt.Println("Result:", result)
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

### errors.New

```go
import "errors"

err := errors.New("something went wrong")
```

### fmt.Errorf

```go
import "fmt"

err := fmt.Errorf("failed to process %s", filename)
```

### 错误包装（Go 1.13+）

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

### 即时返回

```go
func process() error {
    data, err := loadData()
    if err != nil {
        return err
    }
    
    result, err := parse(data)
    if err != nil {
        return err
    }
    
    return save(result)
}
```

### 错误包装

```go
func process() error {
    data, err := loadData()
    if err != nil {
        return fmt.Errorf("load data: %w", err)
    }
    
    result, err := parse(data)
    if err != nil {
        return fmt.Errorf("parse: %w", err)
    }
    
    if err := save(result); err != nil {
        return fmt.Errorf("save: %w", err)
    }
    
    return nil
}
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

### 包装链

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
