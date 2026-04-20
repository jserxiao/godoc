# 函数声明

> Go语言的函数声明语法、参数和返回值
>
> **本节要点：** 掌握函数声明的核心语法，理解参数传递方式（值传递），掌握可变参数和命名返回值的使用。
>
> **初学者提示：** Go 的函数声明简洁明了。关键点：1）参数类型在参数名后面；2）相邻同类型参数可共享类型；3）Go 不支持函数重载和默认参数；4）多返回值让错误处理更清晰。

---

## 目录

- [函数语法](#函数语法)
- [参数](#参数)
- [返回值](#返回值)
- [函数类型](#函数类型)
- [函数值](#函数值)

---

## 函数语法

### 基本语法

```go
func 函数名(参数列表) (返回值列表) {
    函数体
}
```

### 示例

```go
// 无参数无返回值
func greet() {
    fmt.Println("Hello!")
}

// 有参数有返回值
func add(a, b int) int {
    return a + b
}

// 多返回值
func div(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// 命名返回值
func rectangle(w, h int) (area, perimeter int) {
    area = w * h
    perimeter = 2 * (w + h)
    return  // 裸返回
}
```

---

## 参数

### 参数类型

```go
// 相邻参数共享类型
func add(a, b int) int {
    return a + b
}

// 不同类型
func print(name string, age int) {
    fmt.Printf("%s is %d years old\n", name, age)
}
```

### 可变参数

```go
// 可变参数
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

// 调用
sum(1, 2, 3)      // 6
sum(1, 2, 3, 4)   // 10
sum()             // 0

// 传递切片
nums := []int{1, 2, 3}
sum(nums...)      // 6
```

### 可变参数位置

```go
// 可变参数必须是最后一个参数
func format(format string, args ...interface{}) string {
    return fmt.Sprintf(format, args...)
}

// 调用
format("%s: %d", "count", 42)
```

### 可变参数类型

```go
// 任意类型可变参数
func printAll(args ...interface{}) {
    for _, arg := range args {
        fmt.Println(arg)
    }
}

printAll(1, "hello", 3.14, true)
```

### 参数传递

```go
// 值传递：复制参数
func double(n int) {
    n *= 2  // 不影响原值
}

x := 10
double(x)
fmt.Println(x)  // 10

// 指针传递：修改原值
func doublePtr(n *int) {
    *n *= 2
}

doublePtr(&x)
fmt.Println(x)  // 20

// 切片、map、channel 是引用类型
func appendItem(s []int, item int) []int {
    return append(s, item)
}

s := []int{1, 2}
s = appendItem(s, 3)  // 需要接收返回值
```

---

## 返回值

### 单返回值

```go
func add(a, b int) int {
    return a + b
}

result := add(1, 2)
```

### 多返回值

```go
func div(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

result, err := div(10, 2)
if err != nil {
    // 处理错误
}
```

### 命名返回值

```go
func calculate(a, b int) (sum, diff int) {
    sum = a + b
    diff = a - b
    return  // 裸返回
}

// 等价于
func calculate(a, b int) (sum, diff int) {
    sum = a + b
    diff = a - b
    return sum, diff
}

// 调用
s, d := calculate(10, 3)
fmt.Println(s, d)  // 13 7
```

### 命名返回值的好处

```go
// 1. 文档化返回值
func readConfig() (config *Config, err error) {
    // 清晰表明返回什么
}

// 2. defer 中修改返回值
func process() (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("panic: %v", r)
        }
    }()
    // ...
    return
}
```

### 忽略返回值

```go
result, _ := someFunction()  // 忽略错误

// 使用 _ 忽略
func getData() (string, int, bool) {
    return "hello", 42, true
}

s, _, b := getData()  // 忽略 int
```

---

## 函数类型

### 函数类型定义

```go
// 定义函数类型
type Operation func(a, b int) int

// 使用
func calculate(a, b int, op Operation) int {
    return op(a, b)
}

add := func(a, b int) int { return a + b }
result := calculate(10, 5, add)  // 15
```

### 函数类型作为参数

```go
type FilterFunc func(int) bool

func filter(nums []int, f FilterFunc) []int {
    result := []int{}
    for _, n := range nums {
        if f(n) {
            result = append(result, n)
        }
    }
    return result
}

evens := filter([]int{1, 2, 3, 4, 5}, func(n int) bool {
    return n%2 == 0
})
// [2, 4]
```

### 函数类型作为返回值

```go
func getOperation(op string) func(int, int) int {
    switch op {
    case "add":
        return func(a, b int) int { return a + b }
    case "sub":
        return func(a, b int) int { return a - b }
    case "mul":
        return func(a, b int) int { return a * b }
    default:
        return nil
    }
}

op := getOperation("add")
result := op(10, 5)  // 15
```

---

## 函数值

### 函数作为值

```go
// 函数赋值给变量
add := func(a, b int) int {
    return a + b
}

result := add(1, 2)  // 3

// 函数变量
var op func(int, int) int
op = add
result = op(3, 4)  // 7
```

### 函数比较

```go
// 函数值只能与 nil 比较
var f func()
fmt.Println(f == nil)  // true

// 两个函数值不能比较
// add == sub  // 错误
```

### 函数作为map值

```go
type Handler func(http.ResponseWriter, *http.Request)

routes := map[string]Handler{
    "/":     homeHandler,
    "/api":  apiHandler,
    "/user": userHandler,
}

func handle(path string, w http.ResponseWriter, r *http.Request) {
    if h, ok := routes[path]; ok {
        h(w, r)
    }
}
```

---

## 学习清单

- [ ] 掌握函数声明语法
- [ ] 理解参数传递方式
- [ ] 掌握可变参数的使用
- [ ] 掌握多返回值和命名返回值
- [ ] 理解函数类型
- [ ] 掌握函数值的使用

---

## 参考资料

- 《Go语言圣经》第五章
- [Go语言规范 - Function declarations](https://go.dev/ref/spec#Function_declarations)
