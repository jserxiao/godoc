# 匿名函数与闭包

> Go语言的匿名函数和闭包：定义、捕获和应用
>
> **什么是匿名函数？** 匿名函数就是没有名字的函数，可以在代码中直接定义并使用。想象一下，你只需要一个简单的操作（比如把每个数字翻倍），专门为此定义一个命名函数太麻烦——这时匿名函数就派上用场了。
>
> **什么是闭包？** 闭包是匿名函数的进阶形态——它"记住"了定义时的外部变量。想象一个背包，里面装着你需要的物品。每次打开背包，里面的东西还在。闭包就是这个"背包"，函数走到哪里，变量就带到哪里。

---

## 目录

- [匿名函数](#匿名函数)
- [闭包基础](#闭包基础)
- [闭包应用](#闭包应用)
- [闭包陷阱](#闭包陷阱)
- [函数作为值](#函数作为值)

---

## 匿名函数

> **本节要点：** 掌握匿名函数的定义方式，理解它作为"一次性函数"的用途。

### 定义匿名函数

```go
// 定义并立即调用
func() {
    fmt.Println("匿名函数")
}()

// 定义并赋值
f := func() {
    fmt.Println("匿名函数")
}
f()

// 带参数
f = func(name string) {
    fmt.Println("Hello,", name)
}
f("Alice")

// 带返回值
add := func(a, b int) int {
    return a + b
}
result := add(1, 2)
```

### 作为参数

```go
// 函数参数
func process(data []int, fn func(int) int) []int {
    result := make([]int, len(data))
    for i, v := range data {
        result[i] = fn(v)
    }
    return result
}

nums := []int{1, 2, 3}
doubled := process(nums, func(x int) int { return x * 2 })
// [2, 4, 6]
```

### 作为返回值

```go
func getAdder(x int) func(int) int {
    return func(y int) int {
        return x + y
    }
}

add5 := getAdder(5)
fmt.Println(add5(10))  // 15
```

---

## 闭包基础

> **本节要点：** 理解闭包的核心概念——变量捕获，以及捕获的是"引用"而非"值"。

### 什么是闭包

闭包是**引用了外部变量**的函数，捕获的变量在函数生命周期内存在。

**闭包的工作原理：**

```
┌─────────────────────────────────────────────────────────────┐
│                    闭包如何捕获变量                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   普通函数:                                                 │
│   ┌─────────────────────────────────────────────────────┐   │
│   │ func add(a, b int) int {                           │   │
│   │     return a + b  // 只能使用参数                   │   │
│   │ }                                                   │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                             │
│   闭包:                                                     │
│   ┌─────────────────────────────────────────────────────┐   │
│   │ func counter() func() int {                        │   │
│   │     count := 0           // 外部变量               │   │
│   │     return func() int {  // 匿名函数               │   │
│   │         count++          // 捕获并修改外部变量     │   │
│   │         return count                                │   │
│   │     }                                               │   │
│   │ }                                                   │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                             │
│   调用过程:                                                 │
│   c1 := counter()   // 创建闭包，count 被捕获            │
│   c1()  // count: 0 → 1                                   │
│   c1()  // count: 1 → 2                                   │
│   c1()  // count: 2 → 3                                   │
│                                                             │
│   c2 := counter()   // 新闭包，新的 count                │
│   c2()  // count: 0 → 1  （与 c1 隔离）                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```go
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
fmt.Println(c())  // 3

c2 := counter()
fmt.Println(c2())  // 1（新的闭包）
```

### 捕获变量

```go
func main() {
    x := 10
    
    f := func() {
        fmt.Println(x)  // 捕获外部变量
    }
    
    x = 20
    f()  // 20（捕获的是变量的引用）
    
    x = 30
    f()  // 30
}
```

### 捕获变量 vs 复制

```go
func main() {
    x := 10
    
    // 捕获变量的引用
    f1 := func() {
        fmt.Println(x)
    }
    
    // 创建副本
    y := x
    f2 := func() {
        fmt.Println(y)
    }
    
    x = 20
    
    f1()  // 20
    f2()  // 10
}
```

---

## 闭包应用

### 工厂函数

```go
func makeAdder(x int) func(int) int {
    return func(y int) int {
        return x + y
    }
}

add5 := makeAdder(5)
add10 := makeAdder(10)

fmt.Println(add5(3))   // 8
fmt.Println(add10(3))  // 13
```

### 状态维护

```go
type Counter struct {
    value int
}

func NewCounter() *Counter {
    return &Counter{}
}

func (c *Counter) Increment() int {
    c.value++
    return c.value
}

// 使用闭包实现
func newCounter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}
```

### 回调函数

```go
func processData(data []int, callback func(int)) {
    for _, v := range data {
        callback(v)
    }
}

// 使用
sum := 0
processData([]int{1, 2, 3}, func(v int) {
    sum += v
})
fmt.Println(sum)  // 6
```

### 中间件模式

```go
type Handler func(http.ResponseWriter, *http.Request)

func LoggingMiddleware(next Handler) Handler {
    return func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next(w, r)
        fmt.Printf("%s %s %v\n", r.Method, r.URL, time.Since(start))
    }
}

func AuthMiddleware(next Handler) Handler {
    return func(w http.ResponseWriter, r *http.Request) {
        if !isAuthenticated(r) {
            http.Error(w, "Unauthorized", 401)
            return
        }
        next(w, r)
    }
}
```

### 延迟执行

```go
func debounce(duration time.Duration, f func()) func() {
    var timer *time.Timer
    return func() {
        if timer != nil {
            timer.Stop()
        }
        timer = time.AfterFunc(duration, f)
    }
}

// 使用
save := debounce(500*time.Millisecond, func() {
    fmt.Println("Saving...")
})
save()  // 500ms 后执行
save()  // 重置计时
```

---

## 闭包陷阱

### 循环变量问题

```go
// 错误示例
var funcs []func()
for i := 0; i < 3; i++ {
    funcs = append(funcs, func() {
        fmt.Println(i)
    })
}
for _, f := range funcs {
    f()  // 3, 3, 3
}

// 解决方案1：传参
for i := 0; i < 3; i++ {
    funcs = append(funcs, func(n int) func() {
        return func() { fmt.Println(n) }
    }(i))
}

// 解决方案2：局部变量
for i := 0; i < 3; i++ {
    i := i  // 创建新变量
    funcs = append(funcs, func() {
        fmt.Println(i)
    })
}
```

### goroutine捕获问题

```go
// 错误
for i := 0; i < 3; i++ {
    go func() {
        fmt.Println(i)  // 可能打印 3, 3, 3
    }()
}

// 正确
for i := 0; i < 3; i++ {
    go func(n int) {
        fmt.Println(n)
    }(i)
}

// 或
for i := 0; i < 3; i++ {
    i := i
    go func() {
        fmt.Println(i)
    }()
}
```

### defer捕获问题

```go
// 问题
for i := 0; i < 3; i++ {
    defer func() {
        fmt.Println(i)  // 3, 3, 3
    }()
}

// 解决
for i := 0; i < 3; i++ {
    defer func(n int) {
        fmt.Println(n)  // 2, 1, 0
    }(i)
}
```

---

## 函数作为值

### 函数变量

```go
// 函数类型
type Op func(int, int) int

// 函数变量
var add Op = func(a, b int) int {
    return a + b
}

var sub Op = func(a, b int) int {
    return a - b
}

// 使用
func calculate(a, b int, op Op) int {
    return op(a, b)
}

fmt.Println(calculate(10, 5, add))  // 15
fmt.Println(calculate(10, 5, sub))  // 5
```

### 函数map

```go
var operations = map[string]func(int, int) int{
    "add": func(a, b int) int { return a + b },
    "sub": func(a, b int) int { return a - b },
    "mul": func(a, b int) int { return a * b },
    "div": func(a, b int) int { return a / b },
}

func calculate(op string, a, b int) (int, error) {
    fn, ok := operations[op]
    if !ok {
        return 0, fmt.Errorf("unknown operation: %s", op)
    }
    return fn(a, b), nil
}
```

### 函数切片

```go
// 函数管道
var pipeline = []func(int) int{
    func(x int) int { return x + 1 },
    func(x int) int { return x * 2 },
    func(x int) int { return x * x },
}

func process(n int) int {
    for _, fn := range pipeline {
        n = fn(n)
    }
    return n
}

fmt.Println(process(2))  // ((2+1)*2)^2 = 36
```

---

## 学习清单

- [ ] 掌握匿名函数的定义和使用
- [ ] 理解闭包的概念和原理
- [ ] 掌握闭包的应用场景
- [ ] 避免闭包的常见陷阱
- [ ] 掌握函数作为值的使用

---

## 参考资料

- 《Go语言圣经》第五章
- [Go语言规范 - Function literals](https://go.dev/ref/spec#Function_literals)
