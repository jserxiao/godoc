# 类型断言

> Go语言的类型断言和type switch
>
> **什么是类型断言？** 类型断言是从接口值中提取具体类型的操作。接口值包含一个具体类型的值，但编译器只知道它是接口类型。类型断言告诉编译器："我知道这个接口值里面实际是 X 类型，请把它当作 X 类型使用"。
>
> **类型断言 vs 类型转换：** 类型断言（`x.(T)`）用于接口值到具体类型；类型转换（`T(x)`）用于兼容类型之间。类型断言可能失败（如果接口值不是断言的类型），所以推荐使用"逗号 ok"模式（`v, ok := x.(T)`）来安全断言，避免 panic。

---

## 目录

- [类型断言语法](#类型断言语法)
- [安全断言](#安全断言)
- [type switch](#type-switch)
- [类型断言应用](#类型断言应用)

---

## 类型断言语法

### 基本语法

```go
// 不安全断言
v := x.(T)

// 安全断言
v, ok := x.(T)
```

### 基本示例

```go
var i interface{} = "hello"

// 不安全断言
s := i.(string)
fmt.Println(s)  // hello

// 类型不匹配会 panic
// n := i.(int)  // panic: interface conversion: interface {} is string, not int
```

---

## 安全断言

### ok模式

```go
var i interface{} = "hello"

// 安全断言
s, ok := i.(string)
if ok {
    fmt.Println("是字符串:", s)
} else {
    fmt.Println("不是字符串")
}

// 检查 nil
i = nil
s, ok = i.(string)
fmt.Println(s, ok)  // "" false
```

### 断言接口类型

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type File struct{}

func (f *File) Read(p []byte) (n int, err error) { return 0, nil }
func (f *File) Write(p []byte) (n int, err error) { return 0, nil }

func main() {
    var r Reader = &File{}
    
    // 断言为另一个接口
    w, ok := r.(Writer)
    if ok {
        fmt.Println("实现了 Writer")
        w.Write(nil)
    }
}
```

---

## type switch

### 基本语法

```go
switch v := x.(type) {
case T1:
    // v 是 T1 类型
case T2:
    // v 是 T2 类型
default:
    // v 是原类型
}
```

### 示例

```go
func whatType(x interface{}) {
    switch v := x.(type) {
    case nil:
        fmt.Println("nil")
    case int:
        fmt.Printf("int: %d\n", v)
    case string:
        fmt.Printf("string: %s\n", v)
    case bool:
        fmt.Printf("bool: %t\n", v)
    case []int:
        fmt.Printf("[]int: %v\n", v)
    default:
        fmt.Printf("unknown: %T\n", v)
    }
}

whatType(42)          // int: 42
whatType("hello")     // string: hello
whatType(true)        // bool: true
whatType([]int{1, 2}) // []int: [1 2]
```

### 多类型匹配

```go
func checkType(x interface{}) {
    switch x.(type) {
    case int, int32, int64:
        fmt.Println("整数类型")
    case float32, float64:
        fmt.Println("浮点类型")
    case string:
        fmt.Println("字符串类型")
    default:
        fmt.Println("其他类型")
    }
}
```

### 接口类型匹配

```go
func process(r io.Reader) {
    switch v := r.(type) {
    case *os.File:
        fmt.Println("文件:", v.Name())
    case *bytes.Buffer:
        fmt.Println("Buffer:", v.String())
    default:
        fmt.Println("未知Reader类型")
    }
}
```

---

## 类型断言应用

### 检查接口实现

```go
func isReader(v interface{}) bool {
    _, ok := v.(io.Reader)
    return ok
}

func isWriter(v interface{}) bool {
    _, ok := v.(io.Writer)
    return ok
}
```

### 错误类型检查

```go
type TimeoutError struct {
    Duration time.Duration
}

func (e *TimeoutError) Error() string {
    return fmt.Sprintf("timeout after %v", e.Duration)
}

func handleError(err error) {
    var timeoutErr *TimeoutError
    if errors.As(err, &timeoutErr) {
        fmt.Println("超时错误:", timeoutErr.Duration)
    }
}
```

### 解包错误

```go
import (
    "errors"
    "os"
)

func readFile(path string) error {
    _, err := os.Open(path)
    if err != nil {
        return fmt.Errorf("open: %w", err)
    }
    return nil
}

func main() {
    err := readFile("nonexistent.txt")
    
    // 检查是否是特定错误
    var pathErr *os.PathError
    if errors.As(err, &pathErr) {
        fmt.Println("路径错误:", pathErr.Path)
    }
}
```

### 实现多态

```go
type Shape interface {
    Area() float64
}

type Circle struct{ Radius float64 }
func (c Circle) Area() float64 { return math.Pi * c.Radius * c.Radius }

type Rectangle struct{ Width, Height float64 }
func (r Rectangle) Area() float64 { return r.Width * r.Height }

func describe(s Shape) {
    switch v := s.(type) {
    case Circle:
        fmt.Printf("Circle with radius %.2f\n", v.Radius)
    case Rectangle:
        fmt.Printf("Rectangle %.2f x %.2f\n", v.Width, v.Height)
    }
    fmt.Printf("Area: %.2f\n", s.Area())
}
```

---

## 学习清单

- [ ] 掌握类型断言语法
- [ ] 理解安全断言的使用
- [ ] 掌握type switch
- [ ] 掌握类型断言的应用场景

---

## 参考资料

- 《Go语言圣经》第七章
- [Go语言规范 - Type assertions](https://go.dev/ref/spec#Type_assertions)
