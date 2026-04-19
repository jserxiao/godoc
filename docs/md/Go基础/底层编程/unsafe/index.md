# unsafe

> unsafe包详解：直接操作内存

---

## 目录

- [unsafe包概述](#unsafe包概述)
- [unsafe.Pointer](#unsafepointer)
- [内存大小与对齐](#内存大小与对齐)
- [类型转换](#类型转换)
- [结构体偏移](#结构体偏移)
- [安全使用](#安全使用)

---

## unsafe包概述

### 包含内容

```go
import "unsafe"

// 类型
type Pointer *ArbitraryType

// 函数
func Sizeof(x ArbitraryType) uintptr
func Alignof(x ArbitraryType) uintptr
func Offsetof(x ArbitraryType) uintptr

// Go 1.17+
func Add(ptr Pointer, len uintptr) Pointer
func Slice(ptr *ArbitraryType, len uintptr) []ArbitraryType

// Go 1.20+
func String(ptr *byte, len uintptr) string
func StringData(s string) *byte
func SliceData(s []ArbitraryType) *ArbitraryType
```

### 使用场景

- 与C语言交互
- 高性能代码优化
- 深度类型转换
- 内存直接操作

---

## unsafe.Pointer

### 四种操作

1. 任何类型的指针可以转为 `unsafe.Pointer`
2. `unsafe.Pointer` 可以转为任何类型的指针
3. `uintptr` 可以转为 `unsafe.Pointer`
4. `unsafe.Pointer` 可以转为 `uintptr`

```go
var i int = 42

// 1. *T -> unsafe.Pointer
p := unsafe.Pointer(&i)

// 2. unsafe.Pointer -> *T
pi := (*int)(p)

// 3. uintptr -> unsafe.Pointer
up := uintptr(0x1000)
p2 := unsafe.Pointer(up)

// 4. unsafe.Pointer -> uintptr
up2 := uintptr(p)
```

### 通用指针

```go
// unsafe.Pointer 是通用指针类型
var i int = 42
var f float64 = 3.14
var s string = "hello"

pi := unsafe.Pointer(&i)
pf := unsafe.Pointer(&f)
ps := unsafe.Pointer(&s)

// 它们都是 unsafe.Pointer 类型
```

---

## 内存大小与对齐

### unsafe.Sizeof

```go
fmt.Println(unsafe.Sizeof(int(0)))       // 8
fmt.Println(unsafe.Sizeof(float64(0)))   // 8
fmt.Println(unsafe.Sizeof(string("")))   // 16
fmt.Println(unsafe.Sizeof([]int{}))      // 24

type User struct {
    Name string  // 16
    Age  int     // 8
}
fmt.Println(unsafe.Sizeof(User{}))  // 24
```

### unsafe.Alignof

```go
fmt.Println(unsafe.Alignof(int(0)))      // 8
fmt.Println(unsafe.Alignof(float64(0)))  // 8
fmt.Println(unsafe.Alignof(bool(false))) // 1

type User struct {
    Name string
    Age  int
}
fmt.Println(unsafe.Alignof(User{}))  // 8
```

### 内存对齐示例

```go
type Bad struct {
    a bool   // 1 byte + 7 padding
    b int64  // 8 bytes
    c bool   // 1 byte + 7 padding
}
// 总大小: 24 bytes

type Good struct {
    b int64  // 8 bytes
    a bool   // 1 byte
    c bool   // 1 byte + 6 padding
}
// 总大小: 16 bytes

fmt.Println(unsafe.Sizeof(Bad{}))   // 24
fmt.Println(unsafe.Sizeof(Good{}))  // 16
```

---

## 类型转换

### 切片与字符串

```go
// []byte 和 string 转换（零拷贝）
func BytesToString(b []byte) string {
    return unsafe.String(&b[0], len(b))
}

func StringToBytes(s string) []byte {
    return unsafe.Slice(unsafe.StringData(s), len(s))
}

// 注意：修改返回的切片会影响原字符串
```

### 不同类型的指针转换

```go
// int64 -> float64
func Int64ToFloat64(i int64) float64 {
    return *(*float64)(unsafe.Pointer(&i))
}

// float64 -> int64
func Float64ToInt64(f float64) int64 {
    return *(*int64)(unsafe.Pointer(&f))
}
```

### 切片类型转换

```go
// []int64 -> []float64
func Int64SliceToFloat64(s []int64) []float64 {
    return unsafe.Slice(
        (*float64)(unsafe.Pointer(&s[0])),
        len(s),
    )
}
```

---

## 结构体偏移

### unsafe.Offsetof

```go
type User struct {
    Name string
    Age  int
    City string
}

var u User

// 获取字段偏移量
nameOffset := unsafe.Offsetof(u.Name)  // 0
ageOffset := unsafe.Offsetof(u.Age)    // 16
cityOffset := unsafe.Offsetof(u.City)  // 24

fmt.Println(nameOffset, ageOffset, cityOffset)
```

### 通过偏移访问字段

```go
type User struct {
    Name string
    Age  int
}

func setAge(u *User, age int) {
    // 获取 Age 字段的指针
    agePtr := (*int)(unsafe.Pointer(
        uintptr(unsafe.Pointer(u)) + unsafe.Offsetof(u.Age),
    ))
    *agePtr = age
}
```

### 遍历结构体字段

```go
func iterateFields(s interface{}) {
    v := reflect.ValueOf(s).Elem()
    t := v.Type()
    
    base := uintptr(unsafe.Pointer(v.UnsafeAddr()))
    
    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        offset := unsafe.Offsetof(field)
        
        // 字段地址
        addr := base + offset
        
        fmt.Printf("%s: offset=%d, addr=%x\n",
            field.Name, offset, addr)
    }
}
```

---

## 安全使用

### 风险

1. **内存安全**：可能导致内存越界
2. **类型安全**：破坏类型系统
3. **可移植性**：依赖平台特性
4. **兼容性**：Go版本升级可能失效

### 安全模式

```go
// 1. 转换要在同一表达式内完成
// 正确
p := (*int)(unsafe.Pointer(&x))

// 错误（uintptr 可能被垃圾回收）
up := uintptr(unsafe.Pointer(&x))
// ... GC 可能发生
p := (*int)(unsafe.Pointer(up))

// 2. 不要假设内存布局
// 错误：假设结构体布局
type Data struct {
    a int64
    b int32
}
// 不要假设 b 在 a 之后的固定位置

// 3. 使用 reflect 替代（如果可行）
// 优先使用 reflect
v := reflect.ValueOf(x)
```

### 最佳实践

```go
// 1. 封装 unsafe 操作
func FastBytesToString(b []byte) string {
    if len(b) == 0 {
        return ""
    }
    return unsafe.String(&b[0], len(b))
}

// 2. 添加注释说明
//go:noescape
func unsafeOperation() {
    // UNSAFE: 直接操作内存，确保...
}

// 3. 提供安全替代
func SafeBytesToString(b []byte) string {
    return string(b)  // 安全但有拷贝
}

func FastBytesToString(b []byte) string {
    return unsafe.String(&b[0], len(b))  // 快速但不安全
}
```

---

## 学习清单

- [ ] 理解unsafe.Pointer的四种操作
- [ ] 掌握Sizeof、Alignof、Offsetof
- [ ] 理解内存对齐
- [ ] 掌握类型转换技巧
- [ ] 理解unsafe的风险和安全使用

---

## 参考资料

- 《Go语言圣经》第十三章
- [unsafe包文档](https://pkg.go.dev/unsafe)
- [Go unsafe Pointer Rules](https://go101.org/article/unsafe.html)
