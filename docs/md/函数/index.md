# 函数

> 本章节介绍Go语言的函数，包括声明、递归、错误处理、闭包、defer、panic和recover

---

## 目录

- [5.1 函数声明](#51-函数声明)
- [5.2 递归](#52-递归)
- [5.3 多返回值](#53-多返回值)
- [5.4 错误处理](#54-错误处理)
- [5.5 函数值](#55-函数值)
- [5.6 匿名函数](#56-匿名函数)
- [5.7 可变参数](#57-可变参数)
- [5.8 Deferred函数](#58-deferred函数)
- [5.9 Panic异常](#59-panic异常)
- [5.10 Recover捕获](#510-recover捕获)

---

## 5.1 函数声明

### 学习清单

- [ ] 函数定义
- [ ] 参数传递（值传递）
- [ ] 返回值
- [ ] 命名返回值
- [ ] 参数默认值实现
- [ ] 函数签名

### 函数示例

```go
// 基本函数
func add(a, b int) int {
    return a + b
}

// 多返回值
func div(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// 命名返回值
func calculate(a, b int) (sum, diff int) {
    sum = a + b
    diff = a - b
    return  // 裸返回
}
```

---

## 5.2 递归

### 学习清单

- [ ] 递归函数
- [ ] 尾递归优化
- [ ] 递归与栈溢出

### 递归示例

```go
// 阶乘
func factorial(n int) int {
    if n <= 1 {
        return 1
    }
    return n * factorial(n-1)
}

// 斐波那契
func fibonacci(n int) int {
    if n <= 1 {
        return n
    }
    return fibonacci(n-1) + fibonacci(n-2)
}
```

---

## 5.3 多返回值

### 学习清单

- [ ] 多返回值函数
- [ ] 空白标识符（_）忽略返回值
- [ ] 命名多返回值

### 多返回值示例

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// 使用
result, err := divide(10, 2)
result, _ = divide(10, 3)  // 忽略错误（不推荐）
```

---

## 5.4 错误处理

### 学习清单

- [ ] error接口
- [ ] errors包
- [ ] errors.New创建错误
- [ ] fmt.Errorf格式化错误
- [ ] 错误处理策略
- [ ] 自定义错误类型
- [ ] 错误包装（%w）
- [ ] 错误解包（errors.Is、errors.As）
- [ ] panic与recover
- [ ] 错误处理最佳实践
- [ ] pkg/errors库

### 错误处理示例

```go
// 创建错误
err := errors.New("something went wrong")
err = fmt.Errorf("failed to open file: %w", err)

// 错误包装（Go 1.13+）
if errors.Is(err, os.ErrNotExist) {
    // 文件不存在
}

var pathErr *os.PathError
if errors.As(err, &pathErr) {
    // 是路径错误
}

// 自定义错误
type MyError struct {
    Msg string
    Code int
}

func (e *MyError) Error() string {
    return fmt.Sprintf("%s (code: %d)", e.Msg, e.Code)
}
```

---

## 5.5 函数值

### 学习清单

- [ ] 函数作为值
- [ ] 函数类型
- [ ] 高阶函数
- [ ] 函数作为参数
- [ ] 函数作为返回值

### 函数值示例

```go
// 函数类型
type Calculator func(int, int) int

// 函数作为参数
func apply(a, b int, f Calculator) int {
    return f(a, b)
}

// 函数作为返回值
func getOperator(op string) Calculator {
    switch op {
    case "+":
        return func(a, b int) int { return a + b }
    case "-":
        return func(a, b int) int { return a - b }
    default:
        return nil
    }
}
```

---

## 5.6 匿名函数

### 学习清单

- [ ] 匿名函数定义
- [ ] 闭包概念
- [ ] 闭包与循环变量陷阱
- [ ] 闭包实现原理
- [ ] 闭包内存泄漏

### 闭包示例

```go
// 匿名函数
func() {
    fmt.Println("anonymous function")
}()

// 闭包
func counter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}

c := counter()
fmt.Println(c())  // 1
fmt.Println(c())  // 2

// 循环变量陷阱
for i := 0; i < 3; i++ {
    go func() {
        fmt.Println(i)  // 可能输出 3, 3, 3
    }()
}

// 正确写法
for i := 0; i < 3; i++ {
    go func(n int) {
        fmt.Println(n)
    }(i)
}
```

---

## 5.7 可变参数

### 学习清单

- [ ] 可变参数函数
- [ ] ...语法
- [ ] 可变参数与切片
- [ ] 可变参数位置

### 可变参数示例

```go
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

sum(1, 2, 3)           // 6
sum(1, 2, 3, 4, 5)     // 15

// 展开切片
nums := []int{1, 2, 3}
sum(nums...)  // 6
```

---

## 5.8 Deferred函数

### 学习清单

- [ ] defer关键字
- [ ] defer执行时机（LIFO顺序）
- [ ] defer与闭包
- [ ] defer性能考量
- [ ] defer预计算参数
- [ ] defer用于资源释放

### defer示例

```go
func readFile(path string) error {
    f, err := os.Open(path)
    if err != nil {
        return err
    }
    defer f.Close()  // 确保关闭文件

    // 处理文件...
    return nil
}

// LIFO顺序
func demo() {
    defer fmt.Println(1)
    defer fmt.Println(2)
    defer fmt.Println(3)
}
// 输出: 3, 2, 1

// 预计算参数
func demo() {
    i := 1
    defer fmt.Println(i)  // 输出1，不是2
    i = 2
}
```

---

## 5.9 Panic异常

### 学习清单

- [ ] panic触发
- [ ] panic传播机制
- [ ] panic使用场景

### panic示例

```go
func mustDivide(a, b int) int {
    if b == 0 {
        panic("division by zero")
    }
    return a / b
}
```

---

## 5.10 Recover捕获

### 学习清单

- [ ] recover函数
- [ ] panic/recover模式
- [ ] recover使用限制

### recover示例

```go
func safeOperation() (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("panic recovered: %v", r)
        }
    }()
    
    // 可能panic的操作
    riskyOperation()
    return nil
}
```

---

## 参考资料

- 《Go语言圣经》第五章
- [Go by Example - Errors](https://gobyexample.com/errors)
