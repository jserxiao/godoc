# 指针运算

> Go语言unsafe指针运算深度解析

---

## 目录

- [指针类型体系](#指针类型体系)
- [指针转换规则](#指针转换规则)
- [指针算术运算](#指针算术运算)
- [数组与切片指针操作](#数组与切片指针操作)
- [结构体字段指针操作](#结构体字段指针操作)
- [函数指针操作](#函数指针操作)
- [CGO指针处理](#cgo指针处理)
- [安全与最佳实践](#安全与最佳实践)

---

## 指针类型体系

### Go语言中的指针类型

```go
// 1. 类型指针 *T
var intPtr *int
var strPtr *string
var slicePtr *[]int

// 2. unsafe.Pointer（通用指针）
var unsafePtr unsafe.Pointer

// 3. uintptr（整数类型，可用于运算）
var addr uintptr
```

### 三者之间的关系

```
指针类型转换关系图：

          ┌───────────────────────────────┐
          │         *T (类型指针)          │
          │   如 *int, *string, *[]int    │
          └───────────────┬───────────────┘
                          │
               unsafe.Pointer(&x)
                          │
                          ▼
          ┌───────────────────────────────┐
          │      unsafe.Pointer           │ ◄─── 通用指针桥梁
          │   (任意类型的指针表示)        │
          └───────────────┬───────────────┘
                          │
                  uintptr(ptr)
                          │
                          ▼
          ┌───────────────────────────────┐
          │         uintptr               │
          │   (整数，可用于算术运算)      │
          └───────────────────────────────┘
```

### 各类型特点

| 类型 | 大小 | GC感知 | 可运算 | 用途 |
|------|------|--------|--------|------|
| *T | 8 bytes | ✓ | ✗ | 类型安全指针 |
| unsafe.Pointer | 8 bytes | ✓ | ✗ | 通用指针桥梁 |
| uintptr | 8 bytes | ✗ | ✓ | 指针算术运算 |

```go
func main() {
    var x int = 42
    
    // *T → unsafe.Pointer
    p1 := unsafe.Pointer(&x)
    
    // unsafe.Pointer → uintptr
    addr := uintptr(p1)
    fmt.Printf("Address: %x\n", addr)
    
    // 运算
    addr += 0
    
    // uintptr → unsafe.Pointer
    p2 := unsafe.Pointer(addr)
    
    // unsafe.Pointer → *T
    p3 := (*int)(p2)
    fmt.Println(*p3)  // 42
}
```

---

## 指针转换规则

### unsafe.Pointer六条规则详解

```
规则1: *T 可以转换为 unsafe.Pointer
规则2: unsafe.Pointer 可以转换为 *T
规则3: unsafe.Pointer 可以转换为 uintptr
规则4: uintptr 可以转换为 unsafe.Pointer
规则5: unsafe.Pointer 转换后的指针必须正确对齐
规则6: 不要保留 uintptr 值（GC不会更新它）
```

### 规则应用示例

```go
package main

import (
    "fmt"
    "unsafe"
)

// 规则1&2: *T ←→ unsafe.Pointer
func rule1and2() {
    var i int = 42
    
    // *int → unsafe.Pointer
    p := unsafe.Pointer(&i)
    
    // unsafe.Pointer → *int64
    p2 := (*int64)(p)  // 注意：int和int64大小可能不同
    
    fmt.Println(*p2)
}

// 规则3&4: unsafe.Pointer ←→ uintptr
func rule3and4() {
    var i int = 42
    
    // 安全：同一表达式内
    p := (*int)(unsafe.Pointer(uintptr(unsafe.Pointer(&i))))
    fmt.Println(*p)
}

// 规则5: 对齐要求
func rule5() {
    var b [8]byte
    // 正确：byte数组可以对齐任何类型
    p := (*int64)(unsafe.Pointer(&b[0]))
    *p = 0x12345678
    fmt.Printf("%x\n", *p)
}

// 规则6: 不要保留uintptr
func rule6() {
    var x int = 42
    
    // 错误：保留uintptr值
    addr := uintptr(unsafe.Pointer(&x))
    // ... 可能发生GC
    // p := unsafe.Pointer(addr)  // 危险！
    
    // 正确：立即使用
    p := unsafe.Pointer(uintptr(unsafe.Pointer(&x)))
    fmt.Println(*(*int)(p))
}
```

### 类型转换完整示例

```go
import (
    "math"
    "unsafe"
)

// float64 ↔ uint64 位模式转换
func float64ToUint64(f float64) uint64 {
    // 方法1：使用math包（推荐）
    return math.Float64bits(f)
    
    // 方法2：使用unsafe
    // return *(*uint64)(unsafe.Pointer(&f))
}

func uint64ToFloat64(u uint64) float64 {
    return math.Float64frombits(u)
    // 或：return *(*float64)(unsafe.Pointer(&u))
}

// float32 ↔ uint32
func float32ToUint32(f float32) uint32 {
    return math.Float32bits(f)
}

func uint32ToFloat32(u uint32) float32 {
    return math.Float32frombits(u)
}

// 示例：浮点数位操作
func main() {
    f := 3.14
    bits := float64ToUint64(f)
    
    fmt.Printf("Float: %v\n", f)
    fmt.Printf("Bits:  %x\n", bits)
    fmt.Printf("Back:  %v\n", uint64ToFloat64(bits))
}
```

---

## 指针算术运算

### 基本运算

```go
import "unsafe"

// 指针加法
func pointerAdd() {
    arr := [5]int{10, 20, 30, 40, 50}
    
    // 方法1：使用uintptr运算
    ptr := unsafe.Pointer(&arr[0])
    elemSize := unsafe.Sizeof(arr[0])
    
    // 访问第3个元素
    elem2Ptr := (*int)(unsafe.Pointer(uintptr(ptr) + 2*uintptr(elemSize)))
    fmt.Println(*elem2Ptr)  // 30
    
    // 方法2：使用unsafe.Add（Go 1.17+）
    elem2Ptr2 := (*int)(unsafe.Add(ptr, 2*int(elemSize)))
    fmt.Println(*elem2Ptr2)  // 30
}

// 指针减法（计算偏移）
func pointerSub() {
    arr := [5]int{10, 20, 30, 40, 50}
    
    ptr1 := unsafe.Pointer(&arr[0])
    ptr2 := unsafe.Pointer(&arr[3])
    
    // 计算索引差
    offset := uintptr(ptr2) - uintptr(ptr1)
    index := offset / unsafe.Sizeof(arr[0])
    
    fmt.Println("Index difference:", index)  // 3
}
```

### 安全的指针运算封装

```go
// 安全的指针偏移
func offsetPointer[T any](ptr *T, offset int) *T {
    if ptr == nil {
        return nil
    }
    return (*T)(unsafe.Add(unsafe.Pointer(ptr), offset*int(unsafe.Sizeof(*ptr))))
}

// 使用示例
func main() {
    arr := [5]int{10, 20, 30, 40, 50}
    
    // 获取指向第3个元素的指针
    ptr := offsetPointer(&arr[0], 2)
    fmt.Println(*ptr)  // 30
    
    // 修改值
    *ptr = 300
    fmt.Println(arr[2])  // 300
}
```

---

## 数组与切片指针操作

### 数组指针操作

```go
// 遍历数组元素
func iterateArray(arr *[5]int) {
    ptr := unsafe.Pointer(arr)
    size := unsafe.Sizeof(arr[0])
    
    for i := 0; i < len(arr); i++ {
        elemPtr := (*int)(unsafe.Add(ptr, i*int(size)))
        fmt.Printf("arr[%d] = %d\n", i, *elemPtr)
    }
}

// 数组转切片
func arrayToSlice[T any](arr *[5]T) []T {
    return unsafe.Slice(&arr[0], len(arr))
}

// 示例
func main() {
    arr := [5]int{1, 2, 3, 4, 5}
    iterateArray(&arr)
    
    slice := arrayToSlice(&arr)
    fmt.Println(slice)  // [1 2 3 4 5]
}
```

### 切片底层操作

```go
import "reflect"

// 切片头结构
type SliceHeader struct {
    Data uintptr
    Len  int
    Cap  int
}

// 获取切片信息
func inspectSlice(s []int) {
    header := (*SliceHeader)(unsafe.Pointer(&s))
    
    fmt.Printf("Data: %x\n", header.Data)
    fmt.Printf("Len:  %d\n", header.Len)
    fmt.Printf("Cap:  %d\n", header.Cap)
}

// 手动创建切片
func createSlice(ptr *int, len, cap int) []int {
    var s []int
    header := (*SliceHeader)(unsafe.Pointer(&s))
    header.Data = uintptr(unsafe.Pointer(ptr))
    header.Len = len
    header.Cap = cap
    return s
}

// 切片重设容量
func reslice(s []int, newCap int) []int {
    if newCap < len(s) {
        panic("new capacity must be >= length")
    }
    return unsafe.Slice(unsafe.SliceData(s), newCap)[:len(s)]
}
```

### 切片类型转换

```go
// []int64 → []float64 (零拷贝)
func int64ToFloat64Slice(s []int64) []float64 {
    if len(s) == 0 {
        return nil
    }
    return unsafe.Slice(
        (*float64)(unsafe.Pointer(unsafe.SliceData(s))),
        len(s),
    )
}

// []byte → [8]byte 数组视图
func bytesToArray(b []byte) *[8]byte {
    if len(b) < 8 {
        return nil
    }
    return (*[8]byte)(unsafe.Pointer(unsafe.SliceData(b)))
}

// 字符串与字节切片零拷贝转换
func stringToBytes(s string) []byte {
    return unsafe.Slice(unsafe.StringData(s), len(s))
}

func bytesToString(b []byte) string {
    if len(b) == 0 {
        return ""
    }
    return unsafe.String(&b[0], len(b))
}
```

---

## 结构体字段指针操作

### 字段偏移计算

```go
type Person struct {
    Name    string
    Age     int
    Email   string
    Active  bool
}

func main() {
    var p Person
    
    // 计算各字段偏移
    fmt.Printf("Name offset:   %d\n", unsafe.Offsetof(p.Name))    // 0
    fmt.Printf("Age offset:    %d\n", unsafe.Offsetof(p.Age))     // 16
    fmt.Printf("Email offset:  %d\n", unsafe.Offsetof(p.Email))   // 24
    fmt.Printf("Active offset: %d\n", unsafe.Offsetof(p.Active))  // 40
    
    // 结构体大小
    fmt.Printf("Total size:    %d\n", unsafe.Sizeof(p))           // 48
}
```

### 通过指针访问字段

```go
// 通过偏移获取字段指针
func getFieldPtr[T any](obj interface{}, offset uintptr) *T {
    v := reflect.ValueOf(obj)
    if v.Kind() == reflect.Ptr {
        v = v.Elem()
    }
    
    base := unsafe.Pointer(v.UnsafeAddr())
    return (*T)(unsafe.Add(base, int(offset)))
}

// 使用示例
func main() {
    p := Person{
        Name:   "Alice",
        Age:    30,
        Email:  "alice@example.com",
        Active: true,
    }
    
    // 获取Age字段指针
    agePtr := getFieldPtr[int](&p, unsafe.Offsetof(p.Age))
    fmt.Println("Age:", *agePtr)  // 30
    
    // 修改值
    *agePtr = 31
    fmt.Println(p.Age)  // 31
    
    // 获取Name字段指针
    namePtr := getFieldPtr[string](&p, unsafe.Offsetof(p.Name))
    fmt.Println("Name:", *namePtr)  // Alice
}
```

### 遍历结构体字段

```go
import (
    "fmt"
    "reflect"
    "unsafe"
)

func iterateStructFields(s interface{}) {
    v := reflect.ValueOf(s)
    if v.Kind() == reflect.Ptr {
        v = v.Elem()
    }
    
    if v.Kind() != reflect.Struct {
        return
    }
    
    t := v.Type()
    base := unsafe.Pointer(v.UnsafeAddr())
    
    fmt.Println("=== Fields ===")
    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        
        // 跳过未导出字段
        if !v.Field(i).CanInterface() {
            continue
        }
        
        offset := unsafe.Offsetof(field)
        fieldPtr := unsafe.Add(base, int(offset))
        
        fmt.Printf("%s: offset=%2d, size=%2d, value=%v\n",
            field.Name,
            offset,
            unsafe.Sizeof(v.Field(i).Interface()),
            v.Field(i).Interface(),
        )
        
        // 通过指针访问
        switch field.Type.Kind() {
        case reflect.String:
            val := *(*string)(fieldPtr)
            fmt.Printf("  via ptr: %s\n", val)
        case reflect.Int:
            val := *(*int)(fieldPtr)
            fmt.Printf("  via ptr: %d\n", val)
        case reflect.Bool:
            val := *(*bool)(fieldPtr)
            fmt.Printf("  via ptr: %v\n", val)
        }
    }
}
```

### 嵌套结构体操作

```go
type Address struct {
    City    string
    Country string
}

type User struct {
    Name    string
    Age     int
    Address Address  // 嵌套结构体
}

func main() {
    u := User{
        Name: "Bob",
        Age:  25,
        Address: Address{
            City:    "Beijing",
            Country: "China",
        },
    }
    
    // 访问嵌套字段
    addrOffset := unsafe.Offsetof(u.Address)
    cityOffset := unsafe.Offsetof(u.Address.City)
    
    // 计算City字段的绝对偏移
    absOffset := addrOffset + cityOffset
    
    base := unsafe.Pointer(&u)
    cityPtr := (*string)(unsafe.Add(base, int(absOffset)))
    
    fmt.Println("City:", *cityPtr)  // Beijing
    
    // 修改
    *cityPtr = "Shanghai"
    fmt.Println(u.Address.City)  // Shanghai
}
```

---

## 函数指针操作

### 函数值结构

```go
// 函数值的内部表示
type funcVal struct {
    fn uintptr  // 函数地址
    // 可能还有闭包捕获的变量
}

// 获取函数地址
func getFuncAddr(f interface{}) uintptr {
    v := reflect.ValueOf(f)
    if v.Kind() != reflect.Func {
        return 0
    }
    
    // 函数值的指针
    ptr := unsafe.Pointer(v.Pointer())
    return uintptr(ptr)
}

// 示例
func add(a, b int) int {
    return a + b
}

func main() {
    fn := add
    addr := getFuncAddr(fn)
    fmt.Printf("Function address: %x\n", addr)
}
```

### 方法值与方法表达式

```go
type Calculator struct{}

func (c *Calculator) Add(a, b int) int {
    return a + b
}

func (c *Calculator) Multiply(a, b int) int {
    return a * b
}

func main() {
    calc := &Calculator{}
    
    // 方法值（绑定接收者）
    addFunc := calc.Add
    
    // 方法表达式（未绑定接收者）
    multiplyFunc := (*Calculator).Multiply
    
    fmt.Println(addFunc(1, 2))       // 3
    fmt.Println(multiplyFunc(calc, 3, 4))  // 12
    
    // 通过反射获取方法信息
    v := reflect.ValueOf(calc)
    m := v.MethodByName("Add")
    
    args := []reflect.Value{
        reflect.ValueOf(5),
        reflect.ValueOf(3),
    }
    result := m.Call(args)
    fmt.Println(result[0].Int())  // 8
}
```

---

## CGO指针处理

### Go与C指针转换

```go
/*
#include <stdlib.h>
#include <string.h>

void* alloc_bytes(int size) {
    return malloc(size);
}

void free_bytes(void* ptr) {
    free(ptr);
}

int sum_array(int* arr, int len) {
    int sum = 0;
    for (int i = 0; i < len; i++) {
        sum += arr[i];
    }
    return sum;
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func cgoExample() {
    // C内存分配
    ptr := C.alloc_bytes(100)
    defer C.free_bytes(ptr)
    
    // 转换为Go切片
    slice := unsafe.Slice((*byte)(ptr), 100)
    
    // 使用
    for i := range slice {
        slice[i] = byte(i)
    }
    
    // Go切片传给C函数
    arr := []C.int{1, 2, 3, 4, 5}
    sum := C.sum_array((*C.int)(unsafe.Pointer(unsafe.SliceData(arr))), C.int(len(arr)))
    fmt.Println("Sum:", sum)  // 15
}
```

### 字符串处理

```go
/*
#include <string.h>
*/
import "C"
import "unsafe"

// Go字符串 → C字符串
func goStringToCString(s string) *C.char {
    // 方法1：使用C.CString（会拷贝，需要手动释放）
    cs := C.CString(s)
    return cs
    
    // 方法2：直接使用Go字符串的数据（危险，只读）
    // return (*C.char)(unsafe.Pointer(unsafe.StringData(s)))
}

// C字符串 → Go字符串
func cStringToGoString(cs *C.char) string {
    // 方法1：使用C.GoString（会拷贝）
    return C.GoString(cs)
    
    // 方法2：使用unsafe（零拷贝，只读）
    // return unsafe.String((*byte)(unsafe.Pointer(cs)), C.strlen(cs))
}

func main() {
    goStr := "hello, world"
    
    // 转换为C字符串
    cStr := goStringToCString(goStr)
    defer C.free(unsafe.Pointer(cStr))  // 必须手动释放
    
    // 转回Go字符串
    backStr := cStringToGoString(cStr)
    fmt.Println(backStr)  // hello, world
}
```

### CGO指针规则

```
┌─────────────────────────────────────────────────────────────┐
│                   CGO指针安全规则                           │
├─────────────────────────────────────────────────────────────┤
│ 1. Go指针可以传给C代码（但C代码不能存储该指针）             │
│                                                            │
│ 2. C代码返回的指针必须由Go代码管理生命周期                 │
│                                                            │
│ 3. 使用C.CString分配的内存必须用C.free释放                 │
│                                                            │
│ 4. Go切片传递给C时，确保底层数据不会被移动                 │
│                                                            │
│ 5. 避免在C代码中持有Go指针超过调用周期                     │
│                                                            │
│ 6. 使用runtime.KeepAlive防止过早GC                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 安全与最佳实践

### 常见危险模式

```go
// ❌ 危险1：保留uintptr值
func dangerous1() {
    var x int = 42
    addr := uintptr(unsafe.Pointer(&x))
    
    // 此时可能发生GC
    runtime.GC()
    
    // addr可能已失效
    p := unsafe.Pointer(addr)
    fmt.Println(*(*int)(p))  // 未定义行为
}

// ❌ 危险2：越界访问
func dangerous2() {
    arr := [5]int{1, 2, 3, 4, 5}
    ptr := unsafe.Pointer(&arr[0])
    
    // 访问越界
    p := (*int)(unsafe.Add(ptr, 100))
    fmt.Println(*p)  // panic或未定义行为
}

// ❌ 危险3：对齐错误
func dangerous3() {
    var b [4]byte
    // 在32位系统上，int64需要8字节对齐
    p := (*int64)(unsafe.Pointer(&b[0]))
    *p = 0x12345678  // 可能panic
}

// ❌ 危险4：类型大小不匹配
func dangerous4() {
    var b byte = 42
    // byte和int64大小不同
    p := (*int64)(unsafe.Pointer(&b))
    fmt.Println(*p)  // 读取越界
}

// ❌ 危险5：修改只读数据
func dangerous5() {
    s := "hello"
    // 通过unsafe修改只读字符串
    p := (*byte)(unsafe.Pointer(unsafe.StringData(s)))
    *p = 'H'  // panic或未定义行为
}
```

### 安全模式

```go
// ✅ 安全：同一表达式内完成运算
func safe1() {
    var x int = 42
    p := (*int)(unsafe.Pointer(uintptr(unsafe.Pointer(&x))))
    fmt.Println(*p)
}

// ✅ 安全：使用新API
func safe2() {
    s := "hello"
    // 只读转换
    b := unsafe.Slice(unsafe.StringData(s), len(s))
    fmt.Println(b)
}

// ✅ 安全：检查边界
func safe3(arr *[5]int, index int) int {
    if index < 0 || index >= len(arr) {
        panic("index out of bounds")
    }
    ptr := unsafe.Pointer(arr)
    return *(*int)(unsafe.Add(ptr, index*int(unsafe.Sizeof(arr[0]))))
}

// ✅ 安全：验证对齐
func safe4() {
    var b [8]byte
    ptr := unsafe.Pointer(&b[0])
    
    // 检查对齐
    if uintptr(ptr)%unsafe.Alignof(int64(0)) != 0 {
        panic("misaligned")
    }
    
    p := (*int64)(ptr)
    *p = 123
}
```

### 封装最佳实践

```go
package unsafetools

import "unsafe"

// 安全的切片类型转换
func ConvertSlice[T, U any](s []T) []U {
    if len(s) == 0 {
        return nil
    }
    
    sizeT := unsafe.Sizeof(*new(T))
    sizeU := unsafe.Sizeof(*new(U))
    
    if sizeT != sizeU {
        panic("type sizes must match")
    }
    
    return unsafe.Slice((*U)(unsafe.Pointer(unsafe.SliceData(s))), len(s))
}

// 安全的字符串/字节转换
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

// 安全的结构体字段访问
func GetField[T any](obj interface{}, name string) (T, error) {
    v := reflect.ValueOf(obj)
    if v.Kind() == reflect.Ptr {
        v = v.Elem()
    }
    
    field := v.FieldByName(name)
    if !field.IsValid() {
        return *new(T), fmt.Errorf("field not found: %s", name)
    }
    
    val, ok := field.Interface().(T)
    if !ok {
        return *new(T), fmt.Errorf("type mismatch")
    }
    
    return val, nil
}
```

### 调试技巧

```go
// 打印指针信息
func debugPointer(p unsafe.Pointer) {
    fmt.Printf("Pointer: %p\n", p)
    fmt.Printf("uintptr: %x\n", uintptr(p))
}

// 检查内存对齐
func checkAlignment(p unsafe.Pointer, align uintptr) bool {
    return uintptr(p)%align == 0
}

// 内存dump
func dumpMemory(p unsafe.Pointer, size int) {
    bytes := unsafe.Slice((*byte)(p), size)
    for i, b := range bytes {
        if i%16 == 0 {
            fmt.Printf("\n%04x: ", i)
        }
        fmt.Printf("%02x ", b)
    }
    fmt.Println()
}
```

---

## 学习清单

- [ ] 理解Go指针类型体系
- [ ] 掌握unsafe.Pointer的六条规则
- [ ] 掌握指针算术运算
- [ ] 掌握数组/切片的指针操作
- [ ] 掌握结构体字段的指针操作
- [ ] 理解函数指针的实现
- [ ] 了解CGO指针处理
- [ ] 理解安全使用准则

---

## 参考资料

- 《Go语言圣经》第13章
- [unsafe包文档](https://pkg.go.dev/unsafe)
- [unsafe.Pointer使用规则](https://go.dev/pkg/unsafe/#Pointer)
- [CGO文档](https://go.dev/cmd/cgo/)
- [Go指针 vs C指针](https://go101.org/article/unsafe.html)
