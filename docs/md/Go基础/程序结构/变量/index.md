# 变量

> Go语言变量的声明、初始化、指针和生命周期
>
> **什么是变量？** 变量是一块有名字的内存空间，用来存储数据。你可以把它想象成一个贴了标签的盒子——标签是变量名，盒子里装的是值。Go 是静态类型语言，每个变量都有确定的类型，决定了能存储什么数据。
>
> **Go 变量的特点：** 1) 声明后自动初始化为零值，不存在未初始化的问题；2) 短变量声明 `:=` 非常方便；3) 变量声明的位置决定了它的作用域和生命周期。

---

## 目录

- [变量声明](#变量声明)
- [短变量声明](#短变量声明)
- [指针](#指针)
- [new函数](#new函数)
- [make函数](#make函数)
- [变量生命周期](#变量生命周期)
- [赋值](#赋值)

---

## 变量声明

> **本节要点：** 掌握三种变量声明方式，理解"零值"的概念。

### 三种声明方式

```go
// 1. var 声明（推荐用于零值初始化）
var x int
var name string

// 2. var 带初始值
var x int = 10
var name = "Alice"  // 类型推断

// 3. 短声明（仅函数内）
x := 10
name := "Alice"
```

### 批量声明

```go
// var 块
var (
    name    string
    age     int
    active  bool
)

// 初始化
var (
    name   = "Alice"
    age    = 30
    active = true
)
```

### 零值

未初始化的变量自动获得**零值**：

```go
var (
    i    int       // 0
    f    float64   // 0.0
    s    string    // ""
    b    bool      // false
    ptr  *int      // nil
    sl   []int     // nil
    m    map[string]int // nil
    ch   chan int  // nil
    fn   func()    // nil
)
```

### 并行声明

```go
// 多变量同类型
var x, y, z int

// 多变量不同类型
var (
    name string
    age  int
    ok   bool
)

// 短声明多变量
x, y, z := 1, 2, 3
name, age := "Alice", 30
```

---

## 短变量声明

### 基本用法

```go
// 函数内使用
func main() {
    x := 10
    name := "Alice"
    
    // 多变量
    x, y := 1, 2
    
    // 不同类型
    name, age, active := "Alice", 30, true
}
```

### 限制

```go
// 1. 仅在函数内
// x := 10  // 错误：函数外不能使用

// 2. 必须至少有一个新变量
x := 1
x := 2  // 错误：no new variables

// 3. 可以部分重声明
x, y := 1, 2    // x, y 都是新的
x, z := 3, 4    // z 是新的，x 是重赋值
```

### 使用场景

```go
// 好：局部变量
func process() {
    result := calculate()
    data := loadData()
    err := validate(data)
}

// 好：接收函数返回值
result, err := someFunction()

// 好：类型转换
s := string(bytes)

// 不好：包级别变量（用 var）
// pkgLevel := "value"  // 错误
```

---

## 指针

> **本节要点：** 理解指针是变量的内存地址，掌握指针的使用场景。

### 指针基础

指针是变量的**内存地址**：

**指针内存图解：**

```
┌─────────────────────────────────────────────────────────────┐
│                    变量与指针的关系                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   内存:                                                    │
│   ┌──────────────────────────────────────────────────┐     │
│   │ 地址     0x001   0x002   0x003   0x004   ...    │     │
│   │          ├────┤  ├────┤  ├────┤  ├────┤         │     │
│   │ 值       │ 42 │  │    │  │    │  │    │         │     │
│   │          └────┘  └────┘  └────┘  └────┘         │     │
│   └──────────────────────────────────────────────────┘     │
│                ▲                                            │
│                │                                            │
│   变量 x:    name = "x", value = 42, addr = 0x001          │
│                                                             │
│   指针 p := &x:                                             │
│   ┌──────────────────────────────────────────────────┐     │
│   │ p 是另一个变量，存储的是 x 的地址               │     │
│   │ p 的值 = 0x001                                   │     │
│   │ *p = 通过地址访问 x 的值 = 42                   │     │
│   └──────────────────────────────────────────────────┘     │
│                                                             │
│   代码示例:                                                │
│   x := 42                                                  │
│   p := &x    // p 现在指向 x                              │
│   fmt.Println(x)   // 42                                   │
│   fmt.Println(p)   // 0x001 (地址)                         │
│   fmt.Println(*p)  // 42 (解引用)                          │
│   *p = 100        // 通过指针修改 x                        │
│   fmt.Println(x)   // 100                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```go
x := 42
p := &x  // p 是指向 x 的指针

fmt.Println(x)   // 42
fmt.Println(p)   // 0xc0000b2008 (地址)
fmt.Println(*p)  // 42 (解引用)

// 通过指针修改
*p = 100
fmt.Println(x)   // 100
```

### 指针类型

```go
var p *int       // int指针
var pp **int     // int指针的指针
var sp *string   // string指针

// 零值
var nilPtr *int  // nil
```

### 指针操作

```go
// 取地址
x := 42
p := &x

// 解引用
value := *p

// 修改值
*p = 100

// 指针运算（Go不支持）
// p++        // 错误
// p += 4     // 错误
```

### 指针作为参数

```go
func increment(p *int) {
    *p++  // 修改指针指向的值
}

func swap(a, b *int) {
    *a, *b = *b, *a
}

func main() {
    x := 10
    increment(&x)
    fmt.Println(x)  // 11
    
    a, b := 1, 2
    swap(&a, &b)
    fmt.Println(a, b)  // 2 1
}
```

### 指针与结构体

```go
type User struct {
    Name string
    Age  int
}

func main() {
    u := User{Name: "Alice", Age: 30}
    p := &u
    
    // 访问字段
    fmt.Println(p.Name)   // 自动解引用
    
    // 修改字段
    p.Age = 31
    fmt.Println(u.Age)    // 31
}
```

### 何时使用指针

```go
// 1. 需要修改参数
func updateConfig(c *Config) {
    c.Timeout = 30
}

// 2. 避免大结构体复制
func processLargeData(d *LargeData) {
    // 传递指针避免复制
}

// 3. 表示可选值
var config *Config  // nil 表示未配置
if config != nil {
    // 使用 config
}

// 4. 实现修改接收者
func (u *User) SetName(name string) {
    u.Name = name
}
```

---

## new函数

### 基本用法

`new(T)` 分配类型 T 的零值内存，返回指针：

```go
// new 分配
p := new(int)       // *int, 值为 0
s := new(string)    // *string, 值为 ""
u := new(User)      // *User, 零值结构体

// 使用
*p = 42
*s = "hello"
u.Name = "Alice"
```

### new vs 字面量

```go
// new 方式
p := new(int)

// 字面量方式
p2 := &int{}        // 等价
p3 := new(User)     // 等价
p4 := &User{}       // 等价

// 字面量可初始化
p5 := &User{Name: "Alice"}  // 带初始值
```

### 使用场景

```go
// 创建零值指针
p := new(int)

// 创建结构体指针
type Config struct {
    Timeout int
    Retry   int
}

func NewConfig() *Config {
    return new(Config)  // 或 &Config{}
}
```

---

## make函数

### 基本用法

`make` 仅用于 **slice、map、channel**：

```go
// 切片
s := make([]int, 5)        // len=5, cap=5
s := make([]int, 5, 10)    // len=5, cap=10

// map
m := make(map[string]int)
m := make(map[string]int, 100)  // 预分配容量

// channel
ch := make(chan int)
ch := make(chan int, 10)   // 带缓冲
```

### make vs new

```go
// make: 返回初始化后的值
s := make([]int, 5)    // []int, len=5, cap=5

// new: 返回指针
p := new([]int)        // *[]int, 值为 nil

// new 的切片不可用
// *p 是 nil 切片
```

### 为什么需要 make

这三种类型必须初始化才能使用：

```go
// map 必须初始化
var m map[string]int
m["key"] = 1  // panic: nil map

// 正确方式
m := make(map[string]int)
m["key"] = 1  // OK

// channel 必须初始化
var ch chan int
ch <- 1  // 死锁（nil channel）

// 正确方式
ch := make(chan int)
ch <- 1  // OK
```

---

## 变量生命周期

### 栈与堆

```go
// 栈分配（函数返回后释放）
func stackAlloc() int {
    var x int = 42
    return x  // 复制返回
}

// 堆分配（GC回收）
func heapAlloc() *int {
    x := 42
    return &x  // 逃逸到堆
}
```

### 逃逸分析

```bash
# 查看逃逸分析
go build -gcflags="-m"

# 示例输出
# ./main.go:10:6: moved to heap: x
```

### 常见逃逸情况

```go
// 1. 返回局部变量指针
func escape1() *int {
    x := 42
    return &x  // x 逃逸
}

// 2. 存储在全局变量
var global *int
func escape2() {
    x := 42
    global = &x  // x 逃逸
}

// 3. 闭包捕获
func escape3() func() int {
    x := 42
    return func() int { return x }  // x 逃逸
}

// 4. 接口转换
func escape4() interface{} {
    x := 42
    return x  // x 逃逸（接口装箱）
}

// 5. 大对象
func escape5() {
    x := make([]byte, 64*1024)  // 大对象可能逃逸
}
```

### 减少逃逸

```go
// 好：值传递小对象
func process(u User) { }  // 小结构体

// 好：使用 sync.Pool 复用
var pool = sync.Pool{
    New: func() interface{} { return &Object{} },
}

// 好：预分配切片
s := make([]int, 0, 1000)  // 预分配避免扩容
```

---

## 赋值

### 基本赋值

```go
x = 10
name = "Alice"
```

### 多重赋值

```go
// 交换变量
x, y = y, x

// 函数多返回值
result, err := someFunction()

// 忽略返回值
result, _ := someFunction()
```

### 元组赋值

```go
// 计算
x, y = y, x+y

// map 查找
v, ok := m["key"]

// 类型断言
v, ok := i.(string)

// channel 接收
v, ok := <-ch
```

### 可赋值性

```go
// 类型必须匹配
var x int
x = 10      // OK
// x = 10.5  // 错误

// nil 可以赋给指针、切片、map、channel、接口
var p *int = nil
var s []int = nil
var m map[string]int = nil

// 常量可以赋给变量
const PI = 3.14
var f float64 = PI  // OK
```

---

## 学习清单

- [ ] 掌握变量的三种声明方式
- [ ] 理解短变量声明的限制
- [ ] 理解指针的概念和使用场景
- [ ] 掌握 new 和 make 的区别
- [ ] 理解变量生命周期和逃逸分析
- [ ] 掌握多重赋值

---

## 参考资料

- 《Go语言圣经》第二章
- [Go语言规范 - Variables](https://go.dev/ref/spec#Variables)
