# panic与recover

> Go语言异常处理机制
>
> **什么是 panic？** panic 是 Go 的"紧急停止"机制。当程序遇到无法继续执行的严重错误（如空指针、数组越界）时，会触发 panic，立即停止当前函数，并开始展开调用栈，执行所有 defer。
>
> **什么是 recover？** recover 是 panic 的"刹车"。它只能在 defer 中使用，用于捕获 panic，阻止程序崩溃。recover 让 panic 变成可控的错误，类似于其他语言的 try-catch，但更受限。
>
> **初学者提示：** panic/recover 不是常规的错误处理方式！Go 的哲学是"错误是值"，应该用 error 处理可预见的错误。panic 只用于真正不可恢复的情况（如程序逻辑错误、初始化失败）。滥用 panic 会破坏代码的可预测性。

---

## 目录

- [panic](#panic)
- [recover](#recover)
- [使用模式](#使用模式)
- [最佳实践](#最佳实践)

---

## panic

### 什么是panic

panic会立即停止当前函数执行，开始展开调用栈。

```go
func main() {
    fmt.Println("开始")
    panic("出错了！")
    fmt.Println("不会执行")
}
```

### panic传播

```
调用栈展开:
┌─────────────────┐
│     main()      │ ← panic
├─────────────────┤
│   funcA()       │ ↑ 展开
├─────────────────┤
│   funcB()       │ ↑ 展开
├─────────────────┤
│   funcC()       │ panic发生
└─────────────────┘

每个defer按LIFO顺序执行
```

### 内置panic

```go
// 数组越界
arr := [3]int{1, 2, 3}
arr[5]  // panic: index out of range

// 空指针
var p *int
*p = 42  // panic: nil pointer dereference

// 类型断言失败
var i interface{} = "hello"
n := i.(int)  // panic: interface conversion

// 除零
x := 1 / 0  // panic: division by zero
```

---

## recover

### 什么是recover

recover用于捕获panic，停止展开调用栈。

```go
func main() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("捕获panic:", r)
        }
    }()
    
    panic("出错了！")
    fmt.Println("不会执行")
}
// 输出: 捕获panic: 出错了！
```

### recover规则

```go
// 只能在defer中有效
func wrong() {
    recover()  // 无效，返回nil
}

// 必须直接在defer函数中调用
func wrong2() {
    defer func() {
        func() {
            recover()  // 无效，嵌套调用
        }()
    }()
    panic("test")
}

// 正确用法
func correct() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("recovered:", r)
        }
    }()
    panic("test")
}
```

---

## 使用模式

### HTTP中间件

```go
func RecoveryMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if err := recover(); err != nil {
                log.Printf("panic: %v", err)
                http.Error(w, "Internal Server Error", 500)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

### 包级保护

```go
func SafeCall(fn func() error) (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("panic: %v", r)
        }
    }()
    return fn()
}

// 使用
err := SafeCall(func() error {
    // 可能panic的代码
    return nil
})
```

### 返回错误

```go
func doSomething() (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("panic: %v", r)
        }
    }()
    
    // 可能panic的操作
    result = riskyOperation()
    return result, nil
}
```

---

## 最佳实践

### 不要滥用panic

```go
// 错误：用panic做错误处理
func divide(a, b int) int {
    if b == 0 {
        panic("division by zero")  // 不推荐
    }
    return a / b
}

// 正确：返回错误
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}
```

### 合理使用panic的场景

```go
// 1. 初始化失败
func MustParse(s string) *Config {
    cfg, err := Parse(s)
    if err != nil {
        panic(err)  // 类似regexp.MustCompile
    }
    return cfg
}

// 2. 不可能发生的情况
func (c *Config) Get(key string) string {
    if !c.initialized {
        panic("config not initialized")  // 程序错误
    }
    return c.values[key]
}

// 3. 接口实现检查
var _ Reader = (*MyReader)(nil)  // 编译时检查
```

### 记录堆栈

```go
func RecoverWithStack() {
    if r := recover(); r != nil {
        buf := make([]byte, 4096)
        n := runtime.Stack(buf, true)
        log.Printf("panic: %v\n%s", r, buf[:n])
    }
}
```

---

## 学习清单

- [ ] 理解panic机制
- [ ] 理解recover机制
- [ ] 掌握使用模式
- [ ] 理解最佳实践

---

## 参考资料

- [panic和recover规范](https://go.dev/ref/spec#Handling_panics)
- [Go Blog - Defer, Panic, and Recover](https://go.dev/blog/defer-panic-and-recover)
