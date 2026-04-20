# 常见陷阱

> CGO开发中的常见错误和解决方案

## 陷阱1：内存泄漏

```go
// ❌ 错误：忘记释放C内存
func bad1() {
    cs := C.CString("leaked")  // 泄漏！
    _ = cs
}

// ✅ 正确：立即defer释放
func good1() {
    cs := C.CString("not leaked")
    defer C.free(unsafe.Pointer(cs))
    _ = cs
}
```

## 陷阱2：悬垂指针

```go
// ❌ 错误：返回C字符串后释放
func bad2() string {
    cs := C.CString("hello")
    defer C.free(unsafe.Pointer(cs))
    return C.GoString(cs)  // 可能工作，但不安全
}

// ✅ 正确：先复制再释放
func good2() string {
    cs := C.CString("hello")
    defer C.free(unsafe.Pointer(cs))
    return C.GoString(cs)  // GoString会复制
}
```

## 陷阱3：Go指针传给C

```go
// ❌ 危险：C可能存储这个指针
func bad3() {
    data := []byte{1, 2, 3}
    cFunc((*C.char)(unsafe.Pointer(&data[0])))  // 危险！
}

// ✅ 正确：复制到C内存
func good3() {
    data := []byte{1, 2, 3}
    cData := C.CBytes(data)
    defer C.free(cData)
    cFunc((*C.char)(cData))
}
```

## 陷阱4：线程安全

```go
// C代码可能在不同线程执行
// Go的goroutine模型与C线程不同

/*
#include <pthread.h>

void* threadFunc(void* arg) {
    // 这里不能直接调用Go函数！
    // 因为没有Go栈
    return NULL;
}
*/
import "C"

// 如果需要从C线程调用Go，使用：
// - cgo_export的函数
// - 确保Go运行时已初始化
```

## 陷阱5：跨平台问题

```go
// ❌ 硬编码路径
#cgo LDFLAGS: -L/usr/local/lib

// ✅ 使用平台特定的选项
#cgo linux LDFLAGS: -L/usr/local/lib
#cgo darwin LDFLAGS: -L/opt/homebrew/lib
#cgo windows LDFLAGS: -LC:/libs
```

## 陷阱6：指针运算错误

```go
// ❌ 错误的指针运算
func bad6() {
    arr := C.malloc(100)
    // arr + 10 是错误的！
    ptr := unsafe.Pointer(uintptr(arr) + 10)
}

// ✅ 正确的指针运算
func good6() {
    arr := C.malloc(100)
    defer C.free(arr)
    ptr := unsafe.Pointer(uintptr(arr) + 10)
    // 使用ptr...
}
```

## 调试技巧

```bash
# 查看CGO生成的中间文件
go build -x

# 使用GDB调试
GODEBUG=cgocheck=0 go build -gcflags="-N -l" -o app
gdb ./app

# 检查内存泄漏（使用valgrind）
valgrind --leak-check=full ./app

# CGO检查
GODEBUG=cgocheck=1 ./app  # 基本检查
GODEBUG=cgocheck=2 ./app  # 严格检查
```

## 学习要点

- 掌握内存管理的基本原则
- 理解Go和C内存的边界
- 了解线程安全和并发问题
- 学会使用调试工具排查问题
