# 接口值

> Go语言接口值的内部结构和动态特性

---

## 目录

- [接口值结构](#接口值结构)
- [动态类型和动态值](#动态类型和动态值)
- [nil接口值](#nil接口值)
- [接口比较](#接口比较)

---

## 接口值结构

### 内部表示

接口值在内部由两部分组成：

```go
// 概念模型
type interfaceValue struct {
    dynamicType  *type   // 动态类型
    dynamicValue value   // 动态值
}
```

### 示例

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type File struct {
    name string
}

func (f *File) Read(p []byte) (n int, err error) {
    return 0, nil
}

func main() {
    var r Reader
    
    // 接口值 = 类型(*File) + 值(&File{name: "test"})
    r = &File{name: "test"}
    
    fmt.Printf("%T\n", r)   // *main.File
    fmt.Printf("%v\n", r)   // &{test}
}
```

---

## 动态类型和动态值

### 动态类型

```go
var i interface{}

i = 42
fmt.Printf("%T\n", i)  // int

i = "hello"
fmt.Printf("%T\n", i)  // string

i = []int{1, 2, 3}
fmt.Printf("%T\n", i)  // []int
```

### 动态值

```go
type Printer interface {
    Print()
}

type A struct{ name string }
func (a A) Print() { fmt.Println("A:", a.name) }

type B struct{ name string }
func (b B) Print() { fmt.Println("B:", b.name) }

func main() {
    var p Printer
    
    p = A{name: "Alice"}
    p.Print()  // A: Alice
    
    p = B{name: "Bob"}
    p.Print()  // B: Bob
}
```

### 类型变化

```go
var i interface{}

i = 42
fmt.Printf("类型: %T, 值: %v\n", i, i)  // 类型: int, 值: 42

i = "hello"
fmt.Printf("类型: %T, 值: %v\n", i, i)  // 类型: string, 值: hello

i = nil
fmt.Printf("类型: %T, 值: %v\n", i, i)  // 类型: <nil>, 值: <nil>
```

---

## nil接口值

### nil接口值

```go
var r Reader  // nil 接口值
fmt.Println(r == nil)  // true
fmt.Printf("%T\n", r)  // <nil>

// 调用方法会 panic
// r.Read(nil)  // panic: nil pointer dereference
```

### 包含nil指针的接口

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type File struct{}

func (f *File) Read(p []byte) (n int, err error) {
    return 0, nil
}

func main() {
    var r Reader
    var f *File = nil
    
    r = f  // 接口包含 nil 指针
    
    fmt.Println(r == nil)  // false！接口不为nil
    
    // 但方法可以调用
    r.Read(nil)  // OK
}
```

### nil指针陷阱

```go
func returnsError() error {
    var err *MyError = nil  // nil 指针
    return err              // 返回 nil 指针的接口
}

type MyError struct{}

func (e *MyError) Error() string { return "error" }

func main() {
    err := returnsError()
    
    if err == nil {
        fmt.Println("no error")
    } else {
        fmt.Println("has error")  // 输出这个！
    }
}

// 正确做法
func returnsError2() error {
    return nil  // 返回 nil 接口
}
```

### 检查nil

```go
func isNil(i interface{}) bool {
    if i == nil {
        return true
    }
    
    v := reflect.ValueOf(i)
    switch v.Kind() {
    case reflect.Ptr, reflect.Map, reflect.Slice, reflect.Chan, reflect.Func, reflect.Interface:
        return v.IsNil()
    }
    return false
}
```

---

## 接口比较

### 可比较性

```go
type Printer interface {
    Print()
}

type A int
func (a A) Print() {}

func main() {
    var p1, p2 Printer
    
    p1 = A(1)
    p2 = A(1)
    
    // 接口可以比较
    fmt.Println(p1 == p2)  // true
    
    p2 = A(2)
    fmt.Println(p1 == p2)  // false
}
```

### 比较规则

```go
// 1. 两个nil接口值相等
var i1, i2 interface{}
fmt.Println(i1 == i2)  // true

// 2. 动态类型相同且动态值相等
i1 = 42
i2 = 42
fmt.Println(i1 == i2)  // true

// 3. 动态类型不同则不相等
i1 = 42
i2 = "42"
fmt.Println(i1 == i2)  // false

// 4. 动态值不可比较时 panic
i1 = []int{1, 2}
i2 = []int{1, 2}
// fmt.Println(i1 == i2)  // panic: comparing uncomparable type []int
```

### 使用map和slice

```go
// 接口作为 map 键
var m map[interface{}]int
m = make(map[interface{}]int)
m[1] = 100
m["hello"] = 200

// 注意：不可比较的类型会导致 panic
// m[[]int{1, 2}] = 300  // panic
```

---

## 学习清单

- [ ] 理解接口值的内部结构
- [ ] 理解动态类型和动态值
- [ ] 理解nil接口值的陷阱
- [ ] 掌握接口比较规则

---

## 参考资料

- 《Go语言圣经》第七章
- [Go语言规范 - Comparison operators](https://go.dev/ref/spec#Comparison_operators)
