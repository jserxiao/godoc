# 内存管理

> CGO内存管理的核心知识：理解Go GC与C内存的边界

## 内存管理的重要性

CGO编程中最容易出错的地方就是内存管理。Go有垃圾回收(GC),而C需要手动管理内存。理解两者的边界至关重要。

```
┌─────────────────────────────────────────────────────────────┐
│                 Go与C内存管理对比                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go内存管理:                                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                                                     │   │
│  │  ┌───┐  ┌───┐  ┌───┐  ┌───┐  ┌───┐                │   │
│  │  │对象│  │对象│  │对象│  │对象│  │对象│  Go堆      │   │
│  │  └───┘  └───┘  └───┘  └───┘  └───┘                │   │
│  │    ↑                                              │   │
│  │    │                                              │   │
│  │  ┌─┴───┐                                          │   │
│  │  │  GC │  ← 自动标记和回收                        │   │
│  │  └─────┘                                          │   │
│  │                                                     │   │
│  │  特点: 自动管理、安全、有STW暂停                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  C内存管理:                                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                                                     │   │
│  │  ┌───┐  ┌───┐  ┌───┐  ┌───┐  ┌───┐                │   │
│  │  │已分配│ │已分配│ │已分配│ │泄漏! │ │已释放│      │   │
│  │  └───┘  └───┘  └───┘  └───┘  └───┘                │   │
│  │                                                     │   │
│  │  程序员必须:                                        │   │
│  │  - malloc() 分配                                   │   │
│  │  - free() 释放                                     │   │
│  │  - 记住每个分配的内存                              │   │
│  │                                                     │   │
│  │  特点: 手动管理、灵活、容易出错                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## CGO内存管理黄金法则

```
┌─────────────────────────────────────────────────────────────┐
│                CGO内存管理三大黄金法则                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  法则1: 谁分配，谁释放                                      │
│  ──────────────────────────────────────────────────────    │
│  Go分配 → Go释放 (GC管理)                                   │
│  C分配  → C释放  (手动free)                                 │
│                                                             │
│  法则2: 不要跨越边界管理                                    │
│  ──────────────────────────────────────────────────────    │
│  ❌ 在C中free Go内存                                        │
│  ❌ 依赖Go GC管理C内存                                      │
│  ✅ 各管各的，井水不犯河水                                  │
│                                                             │
│  法则3: 及时释放，使用defer                                 │
│  ──────────────────────────────────────────────────────    │
│  cs := C.CString("hello")                                   │
│  defer C.free(unsafe.Pointer(cs))  // 立即defer!           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 内存分配与释放

### C内存分配函数

```go
package main

/*
#include <stdlib.h>
#include <string.h>

// C内存分配函数
void* my_malloc(size_t size) {
    return malloc(size);
}

void* my_calloc(size_t count, size_t size) {
    return calloc(count, size);  // 分配并清零
}

void* my_realloc(void* ptr, size_t size) {
    return realloc(ptr, size);   // 调整大小
}

void my_free(void* ptr) {
    free(ptr);
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // ===== malloc: 分配内存 =====
    ptr := C.malloc(100)
    fmt.Printf("Allocated 100 bytes at: %p\n", ptr)
    defer C.free(ptr)  // 必须手动释放!
    
    // 使用内存
    C.memset(ptr, 0, 100)
    
    // ===== calloc: 分配并清零 =====
    arr := C.calloc(10, C.size_t(unsafe.Sizeof(C.int(0))))
    defer C.free(arr)
    fmt.Printf("Allocated array at: %p\n", arr)
    
    // ===== realloc: 调整大小 =====
    newPtr := C.realloc(ptr, 200)
    if newPtr != nil {
        ptr = newPtr
        fmt.Printf("Reallocated to 200 bytes at: %p\n", ptr)
    }
}
```

### Go内存到C的传递

```go
package main

/*
#include <stdlib.h>
#include <string.h>

void process_data(unsigned char* data, size_t len) {
    for (size_t i = 0; i < len; i++) {
        data[i] ^= 0xFF;  // 简单的XOR操作
    }
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // ===== 方法1: 传递Go内存指针(高效但需谨慎) =====
    
    goData := []byte{1, 2, 3, 4, 5}
    
    // ⚠️ 注意: C代码不能长期持有这个指针!
    // Go的GC可能会移动或回收这个对象
    C.process_data(
        (*C.uchar)(unsafe.Pointer(&goData[0])),
        C.size_t(len(goData)),
    )
    fmt.Printf("Processed (Go memory): %v\n", goData)
    
    // ===== 方法2: 复制到C内存(安全但开销大) =====
    
    goData2 := []byte{10, 20, 30, 40, 50}
    
    // 分配C内存
    cData := C.malloc(C.size_t(len(goData2)))
    defer C.free(cData)
    
    // 复制数据到C内存
    C.memcpy(
        cData,
        unsafe.Pointer(&goData2[0]),
        C.size_t(len(goData2)),
    )
    
    // 处理C内存中的数据
    C.process_data((*C.uchar)(cData), C.size_t(len(goData2)))
    
    // 读回结果
    result := C.GoBytes(cData, C.int(len(goData2)))
    fmt.Printf("Processed (C memory): %v\n", result)
    
    // ===== 方法3: 使用C.CBytes(推荐) =====
    
    goData3 := []byte{100, 110, 120}
    cData3 := C.CBytes(goData3)  // 分配并复制
    defer C.free(cData3)          // 释放
    
    C.process_data((*C.uchar)(cData3), C.size_t(len(goData3)))
    
    result3 := C.GoBytes(cData3, C.int(len(goData3)))
    fmt.Printf("Processed (CBytes): %v\n", result3)
}
```

## 内存管理常见陷阱

### 陷阱1: 内存泄漏

```go
package main

/*
#include <stdlib.h>
#include <string.h>

char* duplicate(const char* s) {
    return strdup(s);  // 返回需要手动释放的内存
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

// ❌ 内存泄漏示例
func leakExample() {
    cs := C.CString("leaked")  // 泄漏!
    _ = cs
}

// ✅ 正确做法
func noLeakExample() {
    cs := C.CString("not leaked")
    defer C.free(unsafe.Pointer(cs))  // 立即defer
    _ = cs
}

// ⚠️ 容易忽略的泄漏
func hiddenLeak() string {
    cs := C.duplicate(C.CString("hello"))  // 两个分配!
    // C.CString的内存泄漏了!
    return C.GoString(cs)
}

// ✅ 正确做法
func noHiddenLeak() string {
    original := C.CString("hello")
    defer C.free(unsafe.Pointer(original))
    
    dup := C.duplicate(original)
    defer C.free(unsafe.Pointer(dup))
    
    return C.GoString(dup)
}

func main() {
    // 使用正确的方法
    result := noHiddenLeak()
    fmt.Printf("Result: %s\n", result)
}
```

### 陷阱2: 悬垂指针

```go
package main

/*
#include <stdlib.h>
*/
import "C"
import (
    "fmt"
    "unsafe"
)

// ❌ 返回C内存指针给Go(危险!)
func dangerousReturn() *C.char {
    cs := C.CString("hello")
    defer C.free(unsafe.Pointer(cs))
    return cs  // 返回后cs已被释放!
}

// ✅ 返回Go字符串(安全)
func safeReturn() string {
    cs := C.CString("hello")
    defer C.free(unsafe.Pointer(cs))
    return C.GoString(cs)  // GoString会复制数据
}

// ❌ 在Go中使用已释放的C内存
func useAfterFree() {
    ptr := C.malloc(100)
    C.free(ptr)
    
    // 危险! 使用已释放的内存
    data := (*C.int)(ptr)
    *data = 42  // 可能崩溃或数据损坏
    fmt.Println(data)
}

func main() {
    s := safeReturn()
    fmt.Printf("Safe result: %s\n", s)
}
```

### 陷阱3: Double Free

```go
package main

/*
#include <stdlib.h>
*/
import "C"
import "unsafe"

// ❌ Double free
func doubleFree() {
    ptr := C.malloc(100)
    C.free(ptr)
    C.free(ptr)  // 崩溃! 重复释放
}

// ✅ 设置指针为nil防止重复释放
func safeFree() {
    ptr := C.malloc(100)
    C.free(ptr)
    ptr = nil  // 设置为nil
    
    // 即使再次调用free(nil)也是安全的
    if ptr != nil {
        C.free(ptr)
    }
}
```

### 陷阱4: Go指针传给C

```go
package main

/*
#include <stdlib.h>

// 存储指针的全局变量
void* global_ptr = NULL;

void store_pointer(void* p) {
    global_ptr = p;  // 存储Go指针!危险!
}

void use_stored_pointer() {
    if (global_ptr != NULL) {
        // 使用存储的Go指针
        // 此时Go的GC可能已经移动或回收了对象!
        int* p = (int*)global_ptr;
        *p = 42;  // 可能访问无效内存!
    }
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

// ❌ 危险: 将Go指针存储到C全局变量
func dangerousStore() {
    goInt := 42
    C.store_pointer(unsafe.Pointer(&goInt))
    
    // goInt可能在栈上，函数返回后失效
}

// ✅ 正确: 使用C内存存储长期数据
func safeStore() {
    cInt := (*C.int)(C.malloc(C.size_t(unsafe.Sizeof(C.int(0)))))
    defer C.free(unsafe.Pointer(cInt))
    
    *cInt = 42
    C.store_pointer(unsafe.Pointer(cInt))
}

func main() {
    // 使用Go运行时检查检测问题
    // export GODEBUG=cgocheck=2
    
    safeStore()
    fmt.Println("Safe store completed")
}
```

## 内存管理工具

### 使用defer确保释放

```go
package main

/*
#include <stdlib.h>
#include <string.h>

typedef struct {
    char* name;
    int* data;
    int data_len;
} ComplexStruct;

ComplexStruct* create_complex(const char* name, int data_len) {
    ComplexStruct* s = malloc(sizeof(ComplexStruct));
    s->name = strdup(name);
    s->data = malloc(data_len * sizeof(int));
    s->data_len = data_len;
    return s;
}

void free_complex(ComplexStruct* s) {
    if (s) {
        free(s->name);
        free(s->data);
        free(s);
    }
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

// 封装C资源,使用Go的defer管理生命周期
type ComplexResource struct {
    ptr *C.ComplexStruct
}

func NewComplexResource(name string, dataLen int) (*ComplexResource, error) {
    cName := C.CString(name)
    defer C.free(unsafe.Pointer(cName))
    
    ptr := C.create_complex(cName, C.int(dataLen))
    if ptr == nil {
        return nil, fmt.Errorf("failed to create complex struct")
    }
    
    return &ComplexResource{ptr: ptr}, nil
}

func (r *ComplexResource) Close() {
    if r.ptr != nil {
        C.free_complex(r.ptr)
        r.ptr = nil
    }
}

func (r *ComplexResource) SetData(data []int) {
    for i, v := range data {
        r.ptr.data[i] = C.int(v)
    }
}

func main() {
    // 使用封装的资源
    res, err := NewComplexResource("test", 5)
    if err != nil {
        panic(err)
    }
    defer res.Close()  // 确保释放
    
    res.SetData([]int{1, 2, 3, 4, 5})
    fmt.Println("Resource created and initialized")
}
```

### 调试内存问题

```bash
# 1. 启用CGO检查
export GODEBUG=cgocheck=2
./your_program

# 2. 使用valgrind检测内存泄漏
valgrind --leak-check=full \
         --show-leak-kinds=all \
         --track-origins=yes \
         ./your_program

# 3. 使用AddressSanitizer (gcc/clang)
# 编译时添加标志
go build -ldflags="-extldflags=-fsanitize=address"

# 4. 使用pprof分析内存
go tool pprof http://localhost:6060/debug/pprof/heap
```

## 最佳实践总结

### 1. 内存管理检查清单

```go
/*
┌─────────────────────────────────────────────────────────────┐
│               CGO内存管理检查清单                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ✅ 每个C.CString都有对应的C.free?                         │
│  ✅ 每个C.malloc都有对应的C.free?                          │
│  ✅ 使用defer确保释放?                                      │
│  ✅ 没有将Go指针存储到C全局变量?                           │
│  ✅ 长期持有的数据使用C内存?                                │
│  ✅ 批量操作减少内存分配?                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
*/
```

### 2. 内存管理辅助函数

```go
package cgoUtil

import "C"
import "unsafe"

// CString 自动管理C字符串
func CString(s string, fn func(*C.char)) {
    cs := C.CString(s)
    defer C.free(unsafe.Pointer(cs))
    fn(cs)
}

// CBytes 自动管理C字节切片
func CBytes(b []byte, fn func(unsafe.Pointer)) {
    cb := C.CBytes(b)
    defer C.free(cb)
    fn(cb)
}

// CMalloc 分配并自动释放内存
func CMalloc(size int, fn func(unsafe.Pointer)) {
    ptr := C.malloc(C.size_t(size))
    defer C.free(ptr)
    fn(ptr)
}
```

## 学习清单

- [ ] 理解Go GC和C内存管理的区别
- [ ] 掌握CGO内存管理三大黄金法则
- [ ] 熟悉内存分配函数的使用
- [ ] 了解内存管理的常见陷阱
- [ ] 学会使用调试工具检测内存问题
- [ ] 掌握内存管理的最佳实践

## 参考资料

- 《Go语言圣经》第13章
- 《C语言程序设计》第5章
- [CGO文档](https://go.dev/cmd/cgo/)
- [Valgrind手册](https://valgrind.org/docs/manual/)

## 下一步

接下来学习:
- [回调函数](../回调函数/index.md) - 学习从C回调Go函数
