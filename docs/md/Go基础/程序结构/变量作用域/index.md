# 变量作用域

> Go语言变量作用域详解

---

## 目录

- [作用域规则](#作用域规则)
- [块作用域](#块作用域)
- [变量遮蔽](#变量遮蔽)
- [最佳实践](#最佳实践)

---

## 作用域规则

### 四种作用域

```
Go语言四种作用域：

┌─────────────────────────────────────────┐
│  宇宙作用域 (Universe)                  │
│  - 内置类型：int, string, bool...       │
│  - 内置函数：len, cap, make...          │
│  - 内置常量：true, false, nil           │
└─────────────────────────────────────────┘
              ▼
┌─────────────────────────────────────────┐
│  包作用域 (Package)                     │
│  - 包级变量、常量、函数、类型           │
│  - 首字母大写可导出                     │
└─────────────────────────────────────────┘
              ▼
┌─────────────────────────────────────────┐
│  文件作用域 (File)                      │
│  - import语句                           │
│  - 只在当前文件有效                     │
└─────────────────────────────────────────┘
              ▼
┌─────────────────────────────────────────┐
│  块作用域 (Block)                       │
│  - 函数内部变量                         │
│  - 控制结构内的变量                     │
└─────────────────────────────────────────┘
```

### 作用域查找顺序

```go
// 从内到外查找
var x = "package"  // 包作用域

func main() {
    x := "local"   // 块作用域
    {
        x := "inner"  // 更内层块作用域
        fmt.Println(x)  // "inner"
    }
    fmt.Println(x)  // "local"
}
```

---

## 块作用域

### 函数参数

```go
// 函数参数在函数体作用域内
func add(a, b int) int {
    // a, b 在此作用域内有效
    return a + b
}
```

### if语句

```go
// if语句中的变量作用域
if err := doSomething(); err != nil {
    // err 在此块内有效
    fmt.Println(err)
}
// err 在这里不可访问

// 等价于
{
    err := doSomething()
    if err != nil {
        fmt.Println(err)
    }
}
```

### for循环

```go
// for循环变量作用域
for i := 0; i < 10; i++ {
    // i 在循环体内有效
    fmt.Println(i)
}
// i 在这里不可访问

// range变量
for i, v := range []int{1, 2, 3} {
    // i, v 在循环体内有效
}

// 注意：循环变量在每次迭代中共享
for i := 0; i < 3; i++ {
    go func() {
        fmt.Println(i)  // 可能输出 3, 3, 3
    }()
}

// 修复：传递参数
for i := 0; i < 3; i++ {
    go func(n int) {
        fmt.Println(n)  // 输出 0, 1, 2
    }(i)
}
```

### switch语句

```go
// switch中的变量作用域
switch v := getValue(); v {
case 1:
    // v 在此case内有效
    fmt.Println("one:", v)
case 2:
    // v 在此case内有效
    fmt.Println("two:", v)
}
// v 在这里不可访问
```

---

## 变量遮蔽

### 遮蔽问题示例

```go
var x = 1  // 包级变量

func main() {
    x := 2  // 遮蔽包级变量
    
    {
        x := 3  // 遮蔽外层变量
        fmt.Println(x)  // 3
    }
    
    fmt.Println(x)  // 2
}

// 使用 :: 无法访问被遮蔽的变量（Go没有::操作符）
```

### 常见遮蔽陷阱

```go
// 陷阱1：if中的err遮蔽
func process() error {
    err := validate()
    
    if err := doSomething(); err != nil {
        // 这个err遮蔽了外层err
        return err
    }
    
    return err  // 这是validate()的err
}

// 陷阱2：for循环变量遮蔽
func processItems(items []Item) {
    for _, item := range items {
        item := item  // 遮蔽循环变量
        // ... 使用局部item
    }
}

// 陷阱3：:=声明新变量
var count int
count, err := getCount()  // 声明新的count，遮蔽包级count
```

### 检测遮蔽

```bash
# 使用go vet检测
go vet -shadow ./...

# 或使用shadow工具
go install golang.org/x/tools/go/analysis/passes/shadow/cmd/shadow@latest
shadow ./...
```

---

## 最佳实践

### 避免遮蔽

```go
// 错误：使用相同的变量名
func process() error {
    err := validate()
    if err := doSomething(); err != nil {
        return err
    }
    return err
}

// 正确：使用不同的变量名
func process() error {
    validationErr := validate()
    if processErr := doSomething(); processErr != nil {
        return processErr
    }
    return validationErr
}
```

### 最小化作用域

```go
// 错误：变量声明过早
func process() {
    var data []byte
    var err error
    
    data, err = readData()
    if err != nil {
        return
    }
    // ... 使用data
}

// 正确：在使用处声明
func process() {
    data, err := readData()
    if err != nil {
        return
    }
    // ... 使用data
}
```

### 短变量声明

```go
// 在函数内部优先使用 :=
func process() {
    x := 1
    y := "hello"
    z := []int{1, 2, 3}
}

// 在包级别使用var
var (
    defaultPort = 8080
    defaultHost = "localhost"
)
```

---

## 学习清单

- [ ] 理解四种作用域
- [ ] 理解块作用域规则
- [ ] 理解变量遮蔽问题
- [ ] 掌握最佳实践

---

## 参考资料

- [Go语言规范 - 声明和作用域](https://go.dev/ref/spec#Declarations_and_scope)
