# 多返回值

> Go语言的多返回值：语法、模式和应用
>
> **什么是多返回值？** Go 函数可以返回多个值，这是 Go 的特色功能。其他语言通常需要定义结构体或使用输出参数来返回多个值，而 Go 直接支持多返回值语法。最常见的用法是返回"结果 + 错误"。
>
> **多返回值的好处：** 1) 简洁——无需定义额外结构体；2) 明确——错误处理是强制的；3) 高效——避免堆分配。这种设计体现了 Go 的哲学：简单直接。

---

## 目录

- [多返回值基础](#多返回值基础)
- [命名返回值](#命名返回值)
- [错误处理模式](#错误处理模式)
- [常见应用场景](#常见应用场景)
- [最佳实践](#最佳实践)

---

## 多返回值基础

> **本节要点：** 掌握多返回值的基本语法，理解如何忽略返回值。

### 基本语法

```go
func functionName(params) (type1, type2, ...) {
    return value1, value2, ...
}
```

### 基本示例

```go
// 返回两个值
func divmod(a, b int) (int, int) {
    return a / b, a % b
}

quotient, remainder := divmod(17, 5)
fmt.Println(quotient, remainder)  // 3 2

// 忽略返回值
quotient, _ = divmod(10, 3)
```

### 返回错误

```go
func sqrt(x float64) (float64, error) {
    if x < 0 {
        return 0, errors.New("negative number")
    }
    return math.Sqrt(x), nil
}

result, err := sqrt(4)
if err != nil {
    fmt.Println("Error:", err)
    return
}
fmt.Println(result)  // 2
```

---

## 命名返回值

> **本节要点：** 理解命名返回值的作用，谨慎使用裸返回。

### 基本用法

```go
func rectangle(width, height int) (area, perimeter int) {
    area = width * height
    perimeter = 2 * (width + height)
    return  // 裸返回
}

a, p := rectangle(5, 3)
fmt.Println(a, p)  // 15 16
```

### 裸返回

```go
func process(data []int) (result int, err error) {
    if len(data) == 0 {
        err = errors.New("empty data")
        return  // 等价于 return result, err
    }
    
    for _, v := range data {
        result += v
    }
    return  // 等价于 return result, err
}
```

### 命名返回值与defer

```go
func doSomething() (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("panic recovered: %v", r)
        }
    }()
    
    // 可能panic的代码
    result = riskyOperation()
    return
}
```

### 注意事项

```go
// 命名返回值会被零值初始化
func example() (x int, s string) {
    // x = 0, s = ""  自动初始化
    return
}

// 可以覆盖命名返回值
func example2() (x int) {
    x = 10
    return x * 2  // 返回 20
}
```

---

## 错误处理模式

### 返回错误

```go
func readFile(filename string) ([]byte, error) {
    data, err := os.ReadFile(filename)
    if err != nil {
        return nil, fmt.Errorf("read file %s: %w", filename, err)
    }
    return data, nil
}
```

### 错误包装

```go
// 使用 %w 包装错误
func processFile(filename string) error {
    data, err := readFile(filename)
    if err != nil {
        return fmt.Errorf("process: %w", err)
    }
    // ...
    return nil
}

// 解包错误
err := processFile("test.txt")
if errors.Is(err, os.ErrNotExist) {
    // 文件不存在
}
```

### 布尔值返回

```go
// 返回值和布尔标志
func lookup(m map[string]int, key string) (int, bool) {
    v, ok := m[key]
    return v, ok
}

if v, ok := lookup(m, "key"); ok {
    // 找到了
}
```

---

## 常见应用场景

### 查找操作

```go
// map 查找
value, ok := m[key]

// 类型断言
value, ok := i.(string)

// channel 接收
value, ok := <-ch
```

### 容器操作

```go
// 获取最大最小
func minmax(nums []int) (min, max int) {
    if len(nums) == 0 {
        return 0, 0
    }
    min, max = nums[0], nums[0]
    for _, n := range nums[1:] {
        if n < min {
            min = n
        }
        if n > max {
            max = n
        }
    }
    return
}
```

### 解析操作

```go
// 解析整数
n, err := strconv.Atoi("42")

// 解析时间
t, err := time.Parse("2006-01-02", "2024-01-01")
```

### 函数返回函数

```go
func counter() (func() int, func()) {
    var count int
    increment := func() int {
        count++
        return count
    }
    reset := func() {
        count = 0
    }
    return increment, reset
}

inc, reset := counter()
fmt.Println(inc())  // 1
fmt.Println(inc())  // 2
reset()
fmt.Println(inc())  // 1
```

---

## 最佳实践

### 返回值数量

```go
// 推荐：2-3个返回值
func readFile(name string) ([]byte, error) { }  // 好

// 避免：过多返回值
func bad() (a, b, c, d, e int) { }  // 难以理解

// 多个值时考虑结构体
type Result struct {
    Value int
    Count int
    Sum   int
}
func calculate(nums []int) Result { }
```

### 命名规范

```go
// 推荐：有意义的名称
func getUser(id int) (user *User, err error) { }

// 不推荐：无意义的名称
func getUser(id int) (u *User, e error) { }

// 或者不命名（简单的函数）
func add(a, b int) (int, error) { }
```

### 错误放在最后

```go
// 标准模式：错误放最后
func doSomething() (result int, err error) { }

// 读取文件
data, err := os.ReadFile("file.txt")
```

### 文档化返回值

```go
// GetUser retrieves a user by ID.
// Returns the user and nil on success.
// Returns nil and an error on failure.
func GetUser(id int) (*User, error) {
    // ...
}
```

---

## 学习清单

- [ ] 掌握多返回值语法
- [ ] 理解命名返回值和裸返回
- [ ] 掌握错误处理模式
- [ ] 了解常见应用场景
- [ ] 遵循最佳实践

---

## 参考资料

- 《Go语言圣经》第五章
- [Go语言规范 - Return statements](https://go.dev/ref/spec#Return_statements)
