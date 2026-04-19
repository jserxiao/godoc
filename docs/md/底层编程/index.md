# 底层编程

> 本章节介绍Go语言的底层编程，包括unsafe包、CGO和汇编

---

## 目录

- [13.1 unsafe包](#131-unsafe包)
- [13.2 unsafe.Pointer转换](#132-unsafepointer转换)
- [13.3 CGO编程](#133-cgo编程)
- [13.4 Go汇编](#134-go汇编)
- [13.5 内存布局](#135-内存布局)

---

## 13.1 unsafe包

### 学习清单

- [ ] unsafe包概述
- [ ] unsafe.Sizeof 获取大小
- [ ] unsafe.Alignof 获取对齐
- [ ] unsafe.Offsetof 获取偏移量
- [ ] unsafe.Pointer 通用指针

### unsafe函数

```go
import "unsafe"

type User struct {
    Name string
    Age  int
}

u := User{Name: "Alice", Age: 30}

// 获取大小
fmt.Println(unsafe.Sizeof(u))      // 结构体大小
fmt.Println(unsafe.Sizeof(u.Name)) // 字段大小

// 获取对齐
fmt.Println(unsafe.Alignof(u))

// 获取偏移量
fmt.Println(unsafe.Offsetof(u.Age))  // Age字段的偏移量
```

---

## 13.2 unsafe.Pointer转换

### 学习清单

- [ ] unsafe.Pointer安全模式
- [ ] 指针类型转换
- [ ] uintptr与Pointer互转
- [ ] 切片底层数组访问
- [ ] 字符串与字节切片零拷贝

### 指针转换

```go
// 安全模式
// 1. *T1 -> *T2 (不同类型指针转换)
// 2. Pointer -> uintptr
// 3. uintptr -> Pointer
// 4. *T -> Pointer
// 5. Pointer -> *T

var i int64 = 42
// int64指针转float64指针
f := *(*float64)(unsafe.Pointer(&i))

// uintptr与Pointer互转（用于指针运算）
ptr := uintptr(unsafe.Pointer(&i))
ptr += 8
p := (*int64)(unsafe.Pointer(ptr))
```

### 零拷贝转换

```go
// 字符串转字节切片（零拷贝）
func StringToBytes(s string) []byte {
    return *(*[]byte)(unsafe.Pointer(
        &struct {
            string
            int
        }{s, len(s)},
    ))
}

// 字节切片转字符串（零拷贝）
func BytesToString(b []byte) string {
    return *(*string)(unsafe.Pointer(&b))
}
```

---

## 13.3 CGO编程

### 学习清单

- [ ] cgo工具
- [ ] import "C"
- [ ] C类型映射
- [ ] C函数调用
- [ ] Go函数导出给C
- [ ] C字符串处理
- [ ] CGO性能考量
- [ ] CGO内存管理

### CGO基础

```go
/*
#include <stdio.h>
#include <stdlib.h>

// C函数
int add(int a, int b) {
    return a + b;
}
*/
import "C"
import "unsafe"

func main() {
    // 调用C函数
    result := C.add(1, 2)
    fmt.Println(result)

    // C字符串处理
    cstr := C.CString("Hello")     // Go分配C内存
    defer C.free(unsafe.Pointer(cstr))
    
    gostr := C.GoString(cstr)      // C转Go字符串
    
    // 输出到C的stdout
    C.puts(cstr)
}
```

### Go函数导出给C

```go
/*
extern void callGoFunc(int n);
*/
import "C"

//export goFunc
func goFunc(n C.int) {
    fmt.Println("called from C:", n)
}

func main() {
    C.callGoFunc(42)
}
```

---

## 13.4 Go汇编

### 学习清单

- [ ] Go汇编语言基础
- [ ] 函数定义
- [ ] 寄存器使用
- [ ] 与Go代码交互

### 汇编示例

```go
// add.go
package mypkg

func Add(a, b int) int

// add_amd64.s
TEXT ·Add(SB), NOSPLIT, $0
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    ADDQ BX, AX
    MOVQ AX, ret+16(FP)
    RET
```

---

## 13.5 内存布局

### 学习清单

- [ ] 结构体内存对齐
- [ ] 大小端（Byte Order）
- [ ] 内存模型
- [ ] 内存分配器原理

### 内存对齐

```go
type User struct {
    A bool   // 1 byte
    B int64  // 8 bytes
    C bool   // 1 byte
}

// 未优化的布局：
// A: 1 byte + 7 bytes padding
// B: 8 bytes
// C: 1 byte + 7 bytes padding
// 总共: 24 bytes

type UserOptimized struct {
    B int64  // 8 bytes
    A bool   // 1 byte
    C bool   // 1 byte
    // 6 bytes padding
}

// 优化后的布局：
// B: 8 bytes
// A: 1 byte
// C: 1 byte
// padding: 6 bytes
// 总共: 16 bytes
```

---

## 参考资料

- 《Go语言圣经》第十三章
- 《Go语言高级编程》CGO章节
- [unsafe包文档](https://golang.org/pkg/unsafe/)
- [CGO文档](https://golang.org/cmd/cgo/)
