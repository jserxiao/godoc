# unsafe

> unsafe包详解：绕过Go类型安全机制直接操作内存
>
> **为什么叫 unsafe？** 这个名字是警告——使用 unsafe 包意味着你放弃了 Go 的类型安全保证。正常情况下，Go 编译器会检查类型匹配、数组越界等；使用 unsafe 后，这些保护都不存在了。如果使用不当，可能导致程序崩溃、数据损坏、安全漏洞。
>
> **unsafe 的合法用途：** 1) 与 C 代码交互（cgo）；2) 实现高性能库（如 `strings.Builder` 的底层优化）；3) 访问未导出字段（调试、序列化）；4) 类型转换（如 `[]byte` 和 `string` 零拷贝转换）。除非必要，否则不要使用 unsafe——它可能在 Go 版本升级后失效。

---

## 目录

- [unsafe包概述](#unsafe包概述)
- [unsafe.Pointer详解](#unsafepointer详解)
- [内存大小函数](#内存大小函数)
- [类型转换技巧](#类型转换技巧)
- [结构体字段操作](#结构体字段操作)
- [新增API（Go 1.17+）](#新增api-go-117)
- [典型应用场景](#典型应用场景)
- [安全使用指南](#安全使用指南)

---

## unsafe包概述

### 包内容

```go
import "unsafe"

// 核心类型
type Pointer *ArbitraryType

// 核心函数
func Sizeof(x ArbitraryType) uintptr   // 返回x的大小
func Alignof(x ArbitraryType) uintptr  // 返回x的对齐要求
func Offsetof(x ArbitraryType) uintptr // 返回字段偏移量

// Go 1.17+ 新增
func Add(ptr Pointer, len uintptr) Pointer          // 指针加法
func Slice(ptr *ArbitraryType, len uintptr) []ArbitraryType  // 从指针创建切片

// Go 1.20+ 新增
func String(ptr *byte, len uintptr) string          // 从指针创建字符串
func StringData(s string) *byte                     // 获取字符串底层数据指针
func SliceData(s []ArbitraryType) *ArbitraryType    // 获取切片底层数据指针
```

### 使用场景

| 场景 | 描述 | 风险等级 |
|------|------|---------|
| CGO交互 | 与C语言代码交互 | 中 |
| 高性能优化 | 零拷贝类型转换 | 高 |
| 序列化 | 直接读写内存 | 高 |
| 反射优化 | 绕过反射开销 | 高 |
| 内存映射 | 操作特定内存地址 | 极高 |

---

## unsafe.Pointer详解

### 指针类型体系

```
Go语言的指针类型体系：

        ┌─────────────────┐
        │  unsafe.Pointer │ ◄── 通用指针类型
        │   (任意类型)     │
        └────────┬────────┘
                 │
        ┌────────┼────────┐
        │        │        │
        ▼        ▼        ▼
     ┌─────┐  ┌─────┐  ┌─────┐
     │ *T  │  │uintptr│ │ 其他 │
     │类型指针│ │整数  │ │指针 │
     └─────┘  └─────┘  └─────┘
```

### 六条转换规则

```
规则1: *T ←→ unsafe.Pointer（任意类型指针与unsafe.Pointer互转）
规则2: unsafe.Pointer ←→ uintptr（与整数互转用于运算）
规则3: unsafe.Pointer ←→ *T（转换后的指针必须正确对齐）
规则4: uintptr本身不是指针，GC不感知
规则5: 运算后的uintptr必须立即转回unsafe.Pointer
规则6: 不要假设内存布局（编译器可能重排）
```

### 四种指针互转

```go
package main

import (
    "fmt"
    "unsafe"
)

func main() {
    var i int = 42
    
    // 1. *T → unsafe.Pointer
    p1 := unsafe.Pointer(&i)
    fmt.Printf("unsafe.Pointer: %p\n", p1)
    
    // 2. unsafe.Pointer → *T
    pi := (*int)(p1)
    fmt.Printf("*int: %d\n", *pi)
    
    // 3. unsafe.Pointer → uintptr
    up := uintptr(p1)
    fmt.Printf("uintptr: %x\n", up)
    
    // 4. uintptr → unsafe.Pointer
    p2 := unsafe.Pointer(up)
    fmt.Printf("back to unsafe.Pointer: %p\n", p2)
}
```

### Pointer与uintptr的关键区别

```go
// unsafe.Pointer 是真正的指针
// - GC知道它的存在
// - 当对象移动时，指针会更新

// uintptr 是整数，不是指针
// - GC不知道它指向对象
// - 如果对象移动，uintptr值不变，可能指向无效内存

func dangerousExample() {
    var x int = 42
    
    // 危险：保存uintptr
    up := uintptr(unsafe.Pointer(&x))
    
    // 此时可能发生GC，x可能被移动
    runtime.GC()
    
    // up现在可能指向无效内存！
    p := (*int)(unsafe.Pointer(up))  // 危险！
    fmt.Println(*p)  // 可能打印垃圾值或崩溃
}

func safeExample() {
    var x int = 42
    
    // 安全：在同一表达式内完成转换和运算
    p := (*int)(unsafe.Pointer(uintptr(unsafe.Pointer(&x)) + 0))
    fmt.Println(*p)  // 42
}
```

---

## 内存大小函数

### unsafe.Sizeof

```go
func main() {
    // 基本类型
    fmt.Println("int:", unsafe.Sizeof(int(0)))           // 8 (64位)
    fmt.Println("int32:", unsafe.Sizeof(int32(0)))       // 4
    fmt.Println("int64:", unsafe.Sizeof(int64(0)))       // 8
    fmt.Println("float64:", unsafe.Sizeof(float64(0)))   // 8
    fmt.Println("bool:", unsafe.Sizeof(false))           // 1
    
    // 复合类型
    fmt.Println("string:", unsafe.Sizeof("hello"))       // 16 (ptr + len)
    fmt.Println("[]int:", unsafe.Sizeof([]int{}))        // 24 (ptr + len + cap)
    fmt.Println("map:", unsafe.Sizeof(map[string]int{})) // 8 (指针)
    fmt.Println("func:", unsafe.Sizeof(func() {}))       // 8 (指针)
    
    // 指针
    fmt.Println("*int:", unsafe.Sizeof(new(int)))        // 8
}
```

### unsafe.Alignof

```go
func main() {
    // 基本类型的对齐
    fmt.Println("bool align:", unsafe.Alignof(false))      // 1
    fmt.Println("int8 align:", unsafe.Alignof(int8(0)))     // 1
    fmt.Println("int16 align:", unsafe.Alignof(int16(0)))   // 2
    fmt.Println("int32 align:", unsafe.Alignof(int32(0)))   // 4
    fmt.Println("int64 align:", unsafe.Alignof(int64(0)))   // 8
    fmt.Println("string align:", unsafe.Alignof(""))        // 8
    fmt.Println("slice align:", unsafe.Alignof([]int{}))    // 8
    
    // 结构体对齐取决于最大字段的对齐
    type S struct {
        a byte
        b int64
    }
    fmt.Println("struct align:", unsafe.Alignof(S{}))  // 8
}
```

### unsafe.Offsetof

```go
type User struct {
    ID       int64
    Name     string
    Age      int
    Email    string
    Active   bool
}

func main() {
    var u User
    
    // 获取字段偏移量
    fmt.Println("ID offset:", unsafe.Offsetof(u.ID))       // 0
    fmt.Println("Name offset:", unsafe.Offsetof(u.Name))   // 8
    fmt.Println("Age offset:", unsafe.Offsetof(u.Age))     // 24
    fmt.Println("Email offset:", unsafe.Offsetof(u.Email)) // 32
    fmt.Println("Active offset:", unsafe.Offsetof(u.Active)) // 48
    
    fmt.Println("Total size:", unsafe.Sizeof(u))           // 56
}
```

### 内存布局可视化

```
User 结构体内存布局：

Offset  0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15
       ┌───────────────────────┬───────────────────────┐
       │ ID (int64, 8 bytes)   │ Name ptr (8 bytes)    │
       └───────────────────────┴───────────────────────┘
       
Offset 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31
       ┌───────────────────────┬───────────────────────┐
       │ Name len (8 bytes)    │ Age (int, 8 bytes)    │
       └───────────────────────┴───────────────────────┘

Offset 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47
       ┌───────────────────────┬───────────────────────┐
       │ Email ptr (8 bytes)   │ Email len (8 bytes)   │
       └───────────────────────┴───────────────────────┘

Offset 48 49 50 51 52 53 54 55
       ┌───┬───────────────────────┐
       │ A │ padding (7 bytes)     │
       └───┴───────────────────────┘
```

---

## 类型转换技巧

### 零拷贝字符串与字节切片转换

```go
// 传统方式（有拷贝）
func traditionalConvert() {
    s := "hello"
    b := []byte(s)  // 分配新内存并拷贝
    s2 := string(b) // 再次分配并拷贝
}

// unsafe方式（零拷贝）
func fastConvert() {
    s := "hello, world"
    
    // string → []byte (零拷贝)
    b := unsafe.Slice(unsafe.StringData(s), len(s))
    
    // []byte → string (零拷贝)
    s2 := unsafe.String(&b[0], len(b))
    
    // 注意：修改b会影响s2（它们共享内存）
    // 因此只应在确定不会修改时使用
}

// 安全封装
func StringToBytes(s string) []byte {
    if s == "" {
        return nil
    }
    return unsafe.Slice(unsafe.StringData(s), len(s))
}

func BytesToString(b []byte) string {
    if len(b) == 0 {
        return ""
    }
    return unsafe.String(&b[0], len(b))
}
```

### 整数与浮点数位转换

```go
import (
    "math"
    "unsafe"
)

// float64 → uint64 (位模式转换)
func Float64ToUint64(f float64) uint64 {
    return math.Float64bits(f)
    // 或使用unsafe
    // return *(*uint64)(unsafe.Pointer(&f))
}

// uint64 → float64
func Uint64ToFloat64(u uint64) float64 {
    return math.Float64frombits(u)
    // 或使用unsafe
    // return *(*float64)(unsafe.Pointer(&u))
}

// 示例：提取浮点数的符号位、指数位、尾数位
func analyzeFloat64(f float64) (sign int, exp int, mantissa uint64) {
    bits := math.Float64bits(f)
    
    sign = int(bits >> 63)
    exp = int((bits >> 52) & 0x7FF)
    mantissa = bits & 0xFFFFFFFFFFFFF
    
    return
}

func main() {
    f := -123.456
    sign, exp, mantissa := analyzeFloat64(f)
    fmt.Printf("float: %v\n", f)
    fmt.Printf("sign: %d, exp: %d, mantissa: %x\n", sign, exp, mantissa)
}
```

### 切片类型转换

```go
// []int64 → []float64 (零拷贝)
func Int64SliceToFloat64(s []int64) []float64 {
    if len(s) == 0 {
        return nil
    }
    return unsafe.Slice(
        (*float64)(unsafe.Pointer(&s[0])),
        len(s),
    )
}

// 通用切片类型转换
func ConvertSlice[T, U any](s []T) []U {
    if len(s) == 0 {
        return nil
    }
    
    // 检查大小是否匹配
    if unsafe.Sizeof(*new(T)) != unsafe.Sizeof(*new(U)) {
        panic("type sizes must match")
    }
    
    return unsafe.Slice(
        (*U)(unsafe.Pointer(unsafe.SliceData(s))),
        len(s),
    )
}

// 示例
func main() {
    ints := []int64{1, 2, 3, 4, 5}
    floats := Int64SliceToFloat64(ints)
    fmt.Println(floats)  // [1 2 3 4 5]
    
    // 修改floats会影响ints
    floats[0] = 3.14
    fmt.Println(ints[0])  // 4614253070214980108 (位模式解释)
}
```

### 直接读写结构体内存

```go
type Data struct {
    A uint32
    B uint32
    C uint32
}

func main() {
    d := Data{A: 1, B: 2, C: 3}
    
    // 将结构体作为字节数组访问
    bytes := unsafe.Slice((*byte)(unsafe.Pointer(&d)), unsafe.Sizeof(d))
    
    fmt.Printf("Bytes: %v\n", bytes)
    // 输出: [1 0 0 0 2 0 0 0 3 0 0 0] (小端序)
    
    // 直接修改字节
    bytes[0] = 0xFF
    fmt.Printf("d.A = %d\n", d.A)  // 255
}
```

---

## 结构体字段操作

### 通过偏移访问字段

```go
type Person struct {
    Name string
    Age  int
    City string
}

// 通过偏移获取字段值
func getField[T any](obj interface{}, offset uintptr) *T {
    v := reflect.ValueOf(obj)
    if v.Kind() == reflect.Ptr {
        v = v.Elem()
    }
    
    base := unsafe.Pointer(v.UnsafeAddr())
    return (*T)(unsafe.Pointer(uintptr(base) + offset))
}

func main() {
    p := Person{Name: "Alice", Age: 30, City: "Beijing"}
    
    // 方法1：使用unsafe.Offsetof
    agePtr := (*int)(unsafe.Pointer(
        uintptr(unsafe.Pointer(&p)) + unsafe.Offsetof(p.Age),
    ))
    fmt.Println("Age:", *agePtr)  // 30
    
    // 方法2：使用通用函数
    name := getField[string](&p, unsafe.Offsetof(p.Name))
    fmt.Println("Name:", *name)  // Alice
    
    // 修改值
    *agePtr = 31
    fmt.Println(p.Age)  // 31
}
```

### 遍历结构体字段

```go
import (
    "fmt"
    "reflect"
    "unsafe"
)

func iterateFields(s interface{}) {
    v := reflect.ValueOf(s)
    if v.Kind() == reflect.Ptr {
        v = v.Elem()
    }
    
    if v.Kind() != reflect.Struct {
        return
    }
    
    t := v.Type()
    base := unsafe.Pointer(v.UnsafeAddr())
    
    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        
        // 跳过未导出字段
        if !v.Field(i).CanInterface() {
            continue
        }
        
        offset := unsafe.Offsetof(field)
        fieldPtr := unsafe.Pointer(uintptr(base) + offset)
        
        fmt.Printf("%s: offset=%d, value=%v\n",
            field.Name, offset, v.Field(i).Interface())
    }
}
```

### 动态修改字段值

```go
func setFieldValue(obj interface{}, fieldName string, value interface{}) error {
    v := reflect.ValueOf(obj).Elem()
    t := v.Type()
    
    field, ok := t.FieldByName(fieldName)
    if !ok {
        return fmt.Errorf("field not found: %s", fieldName)
    }
    
    fieldValue := v.FieldByName(fieldName)
    if !fieldValue.CanSet() {
        return fmt.Errorf("cannot set field: %s", fieldName)
    }
    
    valueV := reflect.ValueOf(value)
    if !valueV.Type().ConvertibleTo(fieldValue.Type()) {
        return fmt.Errorf("type mismatch")
    }
    
    fieldValue.Set(valueV.Convert(fieldValue.Type()))
    return nil
}

// 使用unsafe直接设置（绕过CanSet检查）
func setFieldValueUnsafe(obj interface{}, fieldName string, value interface{}) error {
    v := reflect.ValueOf(obj).Elem()
    t := v.Type()
    
    field, ok := t.FieldByName(fieldName)
    if !ok {
        return fmt.Errorf("field not found: %s", fieldName)
    }
    
    base := unsafe.Pointer(v.UnsafeAddr())
    fieldPtr := unsafe.Pointer(uintptr(base) + field.Offset)
    
    switch field.Type.Kind() {
    case reflect.String:
        *(*string)(fieldPtr) = value.(string)
    case reflect.Int:
        *(*int)(fieldPtr) = value.(int)
    case reflect.Int64:
        *(*int64)(fieldPtr) = value.(int64)
    case reflect.Bool:
        *(*bool)(fieldPtr) = value.(bool)
    default:
        return fmt.Errorf("unsupported type: %s", field.Type)
    }
    
    return nil
}
```

---

## 新增API (Go 1.17+)

### unsafe.Add

```go
// 指针加法，替代uintptr运算
func demoAdd() {
    arr := [5]int{10, 20, 30, 40, 50}
    
    // 旧方式
    ptr1 := unsafe.Pointer(uintptr(unsafe.Pointer(&arr[0])) + 2*unsafe.Sizeof(arr[0]))
    
    // 新方式（Go 1.17+）
    ptr2 := unsafe.Add(unsafe.Pointer(&arr[0]), 2*int(unsafe.Sizeof(arr[0])))
    
    fmt.Println(*(*int)(ptr1))  // 30
    fmt.Println(*(*int)(ptr2))  // 30
}
```

### unsafe.Slice

```go
// 从指针创建切片
func demoSlice() {
    arr := [5]int{10, 20, 30, 40, 50}
    
    // 从数组指针创建切片
    slice := unsafe.Slice(&arr[0], 3)
    fmt.Println(slice)  // [10 20 30]
    
    // 从C数组创建切片
    // var cArray *C.int
    // goSlice := unsafe.Slice(cArray, 100)
}
```

### unsafe.String 和 unsafe.StringData

```go
// Go 1.20+
func demoString() {
    // 从字节数组创建字符串
    bytes := []byte{'h', 'e', 'l', 'l', 'o'}
    s := unsafe.String(&bytes[0], len(bytes))
    fmt.Println(s)  // hello
    
    // 获取字符串底层数据指针
    str := "world"
    data := unsafe.StringData(str)
    fmt.Printf("%c\n", *data)  // w
    
    // 注意：不要修改通过StringData获得的指针指向的内容
    // Go字符串是不可变的
}
```

### unsafe.SliceData

```go
// Go 1.20+
func demoSliceData() {
    s := []int{1, 2, 3, 4, 5}
    
    // 获取底层数据指针
    data := unsafe.SliceData(s)
    fmt.Println(*data)  // 1
    
    // 创建共享底层数组的新切片
    s2 := unsafe.Slice(data, 3)
    fmt.Println(s2)  // [1 2 3]
    
    // 修改s2会影响s
    s2[0] = 100
    fmt.Println(s[0])  // 100
}
```

---

## 典型应用场景

### 高性能字符串拼接

```go
import (
    "strings"
    "unsafe"
)

// 传统方式
func concatTraditional(strs ...string) string {
    var b strings.Builder
    for _, s := range strs {
        b.WriteString(s)
    }
    return b.String()
}

// 优化：预计算大小
func concatOptimized(strs ...string) string {
    var total int
    for _, s := range strs {
        total += len(s)
    }
    
    var b strings.Builder
    b.Grow(total)
    for _, s := range strs {
        b.WriteString(s)
    }
    return b.String()
}
```

### 高效的Map实现

```go
// 使用unsafe实现string到interface{}的map
// 避免interface{}的额外开销

type stringKey struct {
    ptr unsafe.Pointer
    len int
}

func (k stringKey) String() string {
    return unsafe.String(k.ptr, k.len)
}

func stringToKey(s string) stringKey {
    return stringKey{
        ptr: unsafe.StringData(s),
        len: len(s),
    }
}
```

### 访问未导出字段

```go
type secret struct {
    hidden string  // 未导出字段
}

func accessHidden() {
    s := secret{hidden: "secret value"}
    
    // 使用反射 + unsafe访问
    v := reflect.ValueOf(&s).Elem()
    field := v.FieldByName("hidden")
    
    // 通过unsafe获取指针
    fieldPtr := unsafe.Pointer(field.UnsafeAddr())
    realPtr := (*string)(fieldPtr)
    
    fmt.Println(*realPtr)  // secret value
    
    // 修改值
    *realPtr = "modified"
    fmt.Println(*realPtr)  // modified
}
```

### CGO内存共享

```go
/*
#include <stdlib.h>
#include <string.h>
*/
import "C"
import "unsafe"

func cgoExample() {
    // Go字符串 → C字符串
    goStr := "hello"
    cStr := C.CString(goStr)
    defer C.free(unsafe.Pointer(cStr))  // 记得释放
    
    // C字符串 → Go字符串（无拷贝）
    goStr2 := C.GoString(cStr)
    
    // C数组 → Go切片
    cArray := C.malloc(C.size_t(10 * unsafe.Sizeof(C.int(0))))
    defer C.free(cArray)
    
    goSlice := unsafe.Slice((*C.int)(cArray), 10)
    goSlice[0] = 42
}
```

---

## 安全使用指南

### 危险操作清单

```go
// ❌ 危险：保存uintptr
func bad1() {
    var x int = 42
    up := uintptr(unsafe.Pointer(&x))
    // ... 可能发生GC
    p := unsafe.Pointer(up)  // 可能无效
}

// ❌ 危险：假设内存布局
func bad2() {
    type T1 struct { a, b int }
    type T2 struct { a, b int }
    
    // 不同类型的指针互转可能不安全
    var t1 T1
    t2 := (*T2)(unsafe.Pointer(&t1))  // 可能工作，但不保证
}

// ❌ 危险：越界访问
func bad3() {
    arr := [5]int{}
    ptr := unsafe.Pointer(&arr[0])
    // 访问越界
    p := (*int)(unsafe.Add(ptr, 100))
    fmt.Println(*p)  // 未定义行为
}

// ❌ 危险：错误的类型转换
func bad4() {
    var b byte = 42
    // int64和byte大小不同
    p := (*int64)(unsafe.Pointer(&b))  // 越界读取
    fmt.Println(*p)
}
```

### 安全模式

```go
// ✅ 安全：在同一表达式内完成
func good1() {
    var x int = 42
    p := (*int)(unsafe.Pointer(uintptr(unsafe.Pointer(&x))))
    fmt.Println(*p)
}

// ✅ 安全：使用新API
func good2() {
    s := "hello"
    b := unsafe.Slice(unsafe.StringData(s), len(s))
    fmt.Println(b)
}

// ✅ 安全：检查大小
func good3[T, U any](s []T) []U {
    if unsafe.Sizeof(*new(T)) != unsafe.Sizeof(*new(U)) {
        panic("size mismatch")
    }
    if len(s) == 0 {
        return nil
    }
    return unsafe.Slice((*U)(unsafe.Pointer(unsafe.SliceData(s))), len(s))
}
```

### 最佳实践总结

```
┌─────────────────────────────────────────────────────────────┐
│                    unsafe 使用准则                          │
├─────────────────────────────────────────────────────────────┤
│ 1. 优先使用标准库替代方案                                   │
│ 2. 封装unsafe操作，提供安全的API                            │
│ 3. 添加详细注释说明假设和风险                               │
│ 4. 在同一表达式内完成uintptr运算和转换                      │
│ 5. 不要假设结构体字段的内存布局                             │
│ 6. 验证指针运算不会越界                                     │
│ 7. 类型转换时确保大小和对齐匹配                             │
│ 8. 使用单元测试验证unsafe代码                               │
│ 9. 在性能关键路径才使用unsafe                               │
│ 10. 使用go vet检查unsafe使用                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 学习清单

- [ ] 理解unsafe.Pointer的六条转换规则
- [ ] 掌握Sizeof、Alignof、Offsetof函数
- [ ] 理解Pointer与uintptr的本质区别
- [ ] 掌握零拷贝类型转换技巧
- [ ] 掌握结构体字段偏移访问
- [ ] 熟悉Go 1.17+新增API
- [ ] 了解unsafe的典型应用场景
- [ ] 理解安全使用准则

---

## 参考资料

- 《Go语言圣经》第十三章
- [unsafe包文档](https://pkg.go.dev/unsafe)
- [Go unsafe Pointer 使用规则](https://go101.org/article/unsafe.html)
- [unsafe.Pointer 规范](https://go.dev/ref/spec#Package_unsafe)
- [Go 1.17 Release Notes - unsafe](https://go.dev/doc/go1.17#unsafe)
- [Go 1.20 Release Notes - unsafe](https://go.dev/doc/go1.20#unsafe)
