# CGO编程

> Go语言与C语言交互的桥梁
>
> **什么是CGO？** CGO是Go语言调用C代码的机制。通过CGO，你可以在Go程序中调用C函数、使用C库，实现与现有C生态的互操作。CGO是Go语言系统编程能力的重要组成，很多底层库（如`os/signal`、`net`）都使用了CGO。
>
> **什么时候需要CGO？** 1) 使用现有的C库（如OpenSSL、SQLite、OpenCV）；2) 性能优化（C代码在某些场景更快）；3) 操作系统底层调用；4) 遗留系统集成。但要注意：CGO会降低程序的可移植性，增加编译复杂度，并有性能开销。
>
> **初学者提示：** CGO是把双刃剑。它让你能利用C生态，但也带来了C的问题（内存泄漏、缓冲区溢出）。只有在确实需要时才使用CGO，优先考虑纯Go实现。

---

## 目录

- [CGO基础](./CGO基础/index.md)
- [类型映射](./类型映射/index.md)
- [函数调用](./函数调用/index.md)
- [内存管理](./内存管理/index.md)
- [回调函数](./回调函数/index.md)
- [实际应用](./实际应用/index.md)
- [性能分析](./性能分析/index.md)
- [常见陷阱](./常见陷阱/index.md)

---

## CGO基础

### 启用CGO

```go
// 默认情况下，CGO是启用的
// 但在交叉编译或使用纯Go实现时，可能需要禁用

// 启用CGO（默认）
// export CGO_ENABLED=1

// 禁用CGO（纯Go编译）
// export CGO_ENABLED=0
```

### 基本语法

```go
package main

/*
// C代码写在注释中，紧跟import "C"
#include <stdio.h>
#include <stdlib.h>

// 可以定义C函数
void myPrint(const char* s) {
    printf("C says: %s\n", s);
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // 调用C标准库函数
    C.puts(C.CString("Hello from Go!"))
    
    // 调用自定义C函数
    C.myPrint(C.CString("Custom C function"))
    
    fmt.Println("Back to Go")
}
```

### CGO工作原理

```
┌─────────────────────────────────────────────────────────────┐
│                     CGO 工作流程                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go源码                                                     │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ /*                                                  │   │
│  │ #include <stdio.h>                                  │   │
│  │ */                                                  │   │
│  │ import "C"                                          │   │
│  └─────────────────────────────────────────────────────┘   │
│                      │                                      │
│                      ▼                                      │
│  cgo工具处理                                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 1. 解析C注释                                        │   │
│  │ 2. 生成C代码桩（.c文件）                            │   │
│  │ 3. 生成Go绑定代码（.go文件）                        │   │
│  └─────────────────────────────────────────────────────┘   │
│                      │                                      │
│                      ▼                                      │
│  编译链接                                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ C编译器(gcc/clang) → C目标文件                      │   │
│  │ Go编译器 → Go目标文件                               │   │
│  │ 链接器 → 最终可执行文件                              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 编译选项

```go
/*
// 链接选项（放在C注释开头）
#cgo CFLAGS: -I./include        // C编译选项
#cgo LDFLAGS: -L./lib -lmylib   // 链接选项
#cgo pkg-config: openssl        // 使用pkg-config

#include <mylib.h>
*/
import "C"

// 按平台设置不同选项
/*
#cgo linux CFLAGS: -DLINUX
#cgo darwin CFLAGS: -DDARWIN
#cgo windows LDFLAGS: -lws2_32

#include <stdio.h>
*/
import "C"
```

---

## 类型映射

### 基本类型对应

```
┌─────────────────────────────────────────────────────────────┐
│                   Go与C类型映射                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  C类型                Go类型（C包中）                       │
│  ─────────────────────────────────────────────────────     │
│  char                 C.char                                │
│  signed char          C.schar                               │
│  unsigned char        C.uchar                               │
│  short                C.short                               │
│  unsigned short       C.ushort                              │
│  int                  C.int                                 │
│  unsigned int         C.uint                                │
│  long                 C.long                                │
│  unsigned long        C.ulong                               │
│  long long            C.longlong                            │
│  unsigned long long   C.ulonglong                           │
│  float                C.float                               │
│  double               C.double                              │
│  void*                unsafe.Pointer                        │
│  char*                *C.char                               │
│                                                             │
│  注意：                                                    │
│  - C.int 在64位系统上通常是32位                            │
│  - C.long 在Windows 64位是32位，Linux 64位是64位          │
│  - 指针大小与平台相关                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 类型转换示例

```go
package main

/*
#include <stdio.h>
#include <stdint.h>
*/
import "C"
import "fmt"

func main() {
    // Go int → C int
    var goInt int = 42
    cInt := C.int(goInt)
    
    // Go string → C string
    goStr := "hello"
    cStr := C.CString(goStr)
    defer C.free(unsafe.Pointer(cStr))  // 必须手动释放！
    
    // C string → Go string
    goStr2 := C.GoString(cStr)
    
    // Go []byte → C数组
    goSlice := []byte{1, 2, 3, 4, 5}
    cArray := (*C.char)(unsafe.Pointer(&goSlice[0]))
    
    // C数组 → Go切片
    cArr := [...]C.int{1, 2, 3, 4, 5}
    goSlice2 := unsafe.Slice(&cArr[0], len(cArr))
    
    fmt.Printf("Go int: %d, C int: %d\n", goInt, cInt)
    fmt.Printf("Go string: %s, C string: %s\n", goStr, goStr2)
    fmt.Printf("Go slice: %v\n", goSlice2)
}
```

### 字符串转换函数

```go
package main

/*
#include <string.h>
*/
import "C"
import "unsafe"

func main() {
    // ===== Go字符串 → C字符串 =====
    
    // C.CString: 分配C内存，复制Go字符串内容
    // 返回 *C.char，需要手动free
    cStr := C.CString("hello")
    defer C.free(unsafe.Pointer(cStr))
    
    // C.CBytes: 分配C内存，复制Go字节切片
    // 返回 unsafe.Pointer，需要手动free
    cBytes := C.CBytes([]byte("hello"))
    defer C.free(cBytes)
    
    // ===== C字符串 → Go字符串 =====
    
    // C.GoString: 从C字符串创建Go字符串（复制）
    goStr := C.GoString(cStr)
    
    // C.GoStringN: 从C字符串创建指定长度的Go字符串
    goStrN := C.GoStringN(cStr, 5)
    
    // C.GoBytes: 从C数组创建Go字节切片（复制）
    goBytes := C.GoBytes(unsafe.Pointer(cStr), 5)
}
```

### 结构体映射

```go
package main

/*
#include <stdlib.h>

typedef struct {
    int id;
    char* name;
    double score;
} Person;

Person* newPerson(int id, char* name, double score) {
    Person* p = (Person*)malloc(sizeof(Person));
    p->id = id;
    p->name = name;
    p->score = score;
    return p;
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

// 在Go中定义对应的结构体
type Person struct {
    ID    int
    Name  string
    Score float64
}

func main() {
    // 创建C结构体
    name := C.CString("Alice")
    defer C.free(unsafe.Pointer(name))
    
    p := C.newPerson(1, name, 95.5)
    defer C.free(unsafe.Pointer(p))
    
    // 访问C结构体字段
    fmt.Printf("ID: %d\n", p.id)
    fmt.Printf("Name: %s\n", C.GoString(p.name))
    fmt.Printf("Score: %.1f\n", p.score)
    
    // 转换为Go结构体
    goPerson := Person{
        ID:    int(p.id),
        Name:  C.GoString(p.name),
        Score: float64(p.score),
    }
    fmt.Printf("%+v\n", goPerson)
}
```

---

## 函数调用

### 调用C标准库

```go
package main

/*
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>
*/
import "C"
import "fmt"

func main() {
    // printf
    C.printf(C.CString("Hello %s!\n"), C.CString("World"))
    
    // malloc/free
    ptr := C.malloc(100)
    defer C.free(ptr)
    
    // memset
    C.memset(ptr, 0, 100)
    
    // memcpy
    src := C.CString("hello")
    defer C.free(unsafe.Pointer(src))
    C.memcpy(ptr, unsafe.Pointer(src), 5)
    
    // 数学函数
    fmt.Printf("sin(1.0) = %f\n", C.sin(1.0))
    fmt.Printf("cos(1.0) = %f\n", C.cos(1.0))
    fmt.Printf("sqrt(2.0) = %f\n", C.sqrt(2.0))
}
```

### 调用自定义C函数

```go
package main

/*
#include <stdlib.h>

// 简单函数
int add(int a, int b) {
    return a + b;
}

// 操作指针的函数
void fillArray(int* arr, int size, int value) {
    for (int i = 0; i < size; i++) {
        arr[i] = value;
    }
}

// 返回指针的函数
int* createArray(int size) {
    return (int*)malloc(size * sizeof(int));
}

// 回调函数类型
typedef int (*CompareFunc)(int a, int b);
int compareAndAct(int a, int b, CompareFunc cmp) {
    return cmp(a, b);
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // 调用简单函数
    result := C.add(10, 20)
    fmt.Printf("add(10, 20) = %d\n", result)
    
    // 调用操作数组的函数
    arr := make([]C.int, 5)
    C.fillArray(&arr[0], C.int(len(arr)), 42)
    fmt.Printf("Array: %v\n", arr)
    
    // 调用返回指针的函数
    cArr := C.createArray(10)
    defer C.free(unsafe.Pointer(cArr))
    goSlice := unsafe.Slice(cArr, 10)
    fmt.Printf("Go slice from C array: %v\n", goSlice)
}
```

### 调用外部C库

```go
package main

/*
#cgo LDFLAGS: -lm
#include <math.h>
*/
import "C"
import "fmt"

func main() {
    // 使用数学库
    fmt.Printf("π = %f\n", C.M_PI)
    fmt.Printf("e = %f\n", C.M_E)
}

// 使用第三方库示例（如SQLite）
/*
#cgo CFLAGS: -I/usr/local/include
#cgo LDFLAGS: -L/usr/local/lib -lsqlite3
#include <sqlite3.h>
*/
import "C"
```

---

## 内存管理

### 内存管理责任

```
┌─────────────────────────────────────────────────────────────┐
│                   CGO内存管理规则                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go内存 → 由Go GC管理                                      │
│  ├── 普通变量（栈/堆）                                      │
│  ├── make/new 创建的对象                                   │
│  └── Go字符串、切片、Map                                   │
│                                                             │
│  C内存 → 必须手动管理                                      │
│  ├── C.CString 创建的字符串                                │
│  ├── C.CBytes 创建的字节数组                               │
│  ├── C.malloc 分配的内存                                   │
│  └── C函数返回的指针（如果文档说明需要free）               │
│                                                             │
│  禁止操作：                                                 │
│  ❌ 在C中free Go分配的内存                                 │
│  ❌ 在Go中free（非C.CString/C.malloc）的内存               │
│  ❌ 将Go指针存储到C全局变量                                │
│  ❌ Go GC运行时访问C内存                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 正确的内存管理示例

```go
package main

/*
#include <stdlib.h>
#include <string.h>

char* duplicate(const char* s) {
    char* d = malloc(strlen(s) + 1);
    strcpy(d, s);
    return d;  // 调用者负责free
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // ===== 正确示例 =====
    
    // C.CString: Go分配C内存，必须手动free
    cs := C.CString("hello")
    defer C.free(unsafe.Pointer(cs))  // ✅ 正确
    
    // C函数返回的指针：检查文档决定是否需要free
    dup := C.duplicate(cs)
    defer C.free(unsafe.Pointer(dup))  // ✅ 正确
    
    // 使用unsafe.Slice创建切片视图（不复制）
    cArray := (*C.char)(C.malloc(10))
    defer C.free(unsafe.Pointer(cArray))  // ✅ 正确
    goSlice := unsafe.Slice(cArray, 10)
    _ = goSlice
    
    // ===== 错误示例 =====
    
    // ❌ 忘记释放C内存
    // leaked := C.CString("will leak")
    
    // ❌ 释放Go内存
    // goStr := "hello"
    // C.free(unsafe.Pointer(&goStr))  // 崩溃！
    
    // ❌ double free
    // C.free(unsafe.Pointer(cs))
    // C.free(unsafe.Pointer(cs))  // 崩溃！
    
    fmt.Println("Memory managed correctly")
}
```

### 传递Go内存给C

```go
package main

/*
#include <string.h>

// C函数接收指针
void processBytes(unsigned char* data, int len) {
    for (int i = 0; i < len; i++) {
        data[i] = data[i] ^ 0xFF;  // 简单XOR
    }
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // 方法1：传递Go切片的指针（不安全，但高效）
    // 注意：C代码不能存储这个指针
    data := []byte{1, 2, 3, 4, 5}
    C.processBytes((*C.uchar)(unsafe.Pointer(&data[0])), C.int(len(data)))
    fmt.Printf("After processing: %v\n", data)
    
    // 方法2：复制到C内存（安全，但有开销）
    cData := C.CBytes(data)
    defer C.free(cData)
    C.processBytes((*C.uchar)(cData), C.int(len(data)))
    
    // 读取处理后的数据
    result := C.GoBytes(cData, C.int(len(data)))
    fmt.Printf("Result: %v\n", result)
}
```

---

## 回调函数

### 从C回调Go函数

```go
package main

/*
#include <stdlib.h>

// 定义回调函数类型
typedef void (*CallbackFunc)(int value);

// 存储回调
CallbackFunc g_callback = NULL;

void registerCallback(CallbackFunc cb) {
    g_callback = cb;
}

void triggerCallback(int value) {
    if (g_callback != NULL) {
        g_callback(value);
    }
}
*/
import "C"
import (
    "fmt"
    "sync"
)

// 导出的Go函数（可以被C调用）
//export myCallback
func myCallback(value C.int) {
    fmt.Printf("Callback called with value: %d\n", value)
}

func main() {
    // 注册回调
    C.registerCallback(C.CallbackFunc(C.myCallback))
    
    // 触发回调
    C.triggerCallback(42)
    C.triggerCallback(100)
}

// ===== 带状态的回调 =====

var (
    callbackMu    sync.Mutex
    callbackState = make(map[int]func(int))
    callbackID    int
)

//export statefulCallback
func statefulCallback(id C.int, value C.int) {
    callbackMu.Lock()
    cb, ok := callbackState[int(id)]
    callbackMu.Unlock()
    
    if ok {
        cb(int(value))
    }
}

func registerStatefulCallback(cb func(int)) C.int {
    callbackMu.Lock()
    defer callbackMu.Unlock()
    
    callbackID++
    callbackState[callbackID] = cb
    return C.int(callbackID)
}
```

### C调用Go函数示例

```go
package main

/*
// C代码可以调用export的Go函数
extern int GoAdd(int a, int b);
extern void GoPrint(const char* s);

int callGoFunctions() {
    int result = GoAdd(10, 20);
    GoPrint("Hello from C via Go");
    return result;
}
*/
import "C"
import "fmt"

//export GoAdd
func GoAdd(a, b C.int) C.int {
    return a + b
}

//export GoPrint
func GoPrint(s *C.char) {
    fmt.Printf("Go says: %s\n", C.GoString(s))
}

func main() {
    result := C.callGoFunctions()
    fmt.Printf("Result: %d\n", result)
}
```

---

## 实际应用

### 调用SQLite

```go
package main

/*
#cgo LDFLAGS: -lsqlite3
#include <sqlite3.h>
#include <stdlib.h>

// 辅助函数：执行SQL
int execSQL(sqlite3* db, const char* sql) {
    char* errMsg = NULL;
    int rc = sqlite3_exec(db, sql, NULL, NULL, &errMsg);
    if (errMsg != NULL) {
        sqlite3_free(errMsg);
    }
    return rc;
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // 打开数据库
    var db *C.sqlite3
    dbName := C.CString("test.db")
    defer C.free(unsafe.Pointer(dbName))
    
    rc := C.sqlite3_open(dbName, &db)
    if rc != 0 {
        fmt.Printf("Can't open database: %s\n", C.GoString(C.sqlite3_errmsg(db)))
        return
    }
    defer C.sqlite3_close(db)
    
    // 创建表
    sql := C.CString(`
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            age INTEGER
        )
    `)
    defer C.free(unsafe.Pointer(sql))
    
    if C.execSQL(db, sql) != 0 {
        fmt.Printf("SQL error: %s\n", C.GoString(C.sqlite3_errmsg(db)))
        return
    }
    
    fmt.Println("Database created successfully")
}
```

### 调用OpenSSL

```go
package main

/*
#cgo LDFLAGS: -lssl -lcrypto
#include <openssl/md5.h>
#include <openssl/sha.h>
#include <string.h>
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func MD5(data []byte) []byte {
    result := make([]byte, C.MD5_DIGEST_LENGTH)
    C.MD5(
        (*C.uchar)(unsafe.Pointer(&data[0])),
        C.size_t(len(data)),
        (*C.uchar)(unsafe.Pointer(&result[0])),
    )
    return result
}

func SHA256(data []byte) []byte {
    result := make([]byte, C.SHA256_DIGEST_LENGTH)
    C.SHA256(
        (*C.uchar)(unsafe.Pointer(&data[0])),
        C.size_t(len(data)),
        (*C.uchar)(unsafe.Pointer(&result[0])),
    )
    return result
}

func main() {
    data := []byte("hello world")
    
    md5 := MD5(data)
    fmt.Printf("MD5: %x\n", md5)
    
    sha := SHA256(data)
    fmt.Printf("SHA256: %x\n", sha)
}
```

---

## 性能分析

### CGO调用开销

```
┌─────────────────────────────────────────────────────────────┐
│                    CGO调用开销分析                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go调用Go函数: ~1-5 纳秒                                   │
│  Go调用C函数:  ~50-100 纳秒                                │
│                                                             │
│  开销来源:                                                  │
│  1. 栈切换 (Go栈 → C栈)                                    │
│  2. 参数转换 (Go类型 → C类型)                              │
│  3. GC处理 (确保Go指针在C调用期间有效)                     │
│  4. 返回值转换                                             │
│                                                             │
│  优化建议:                                                  │
│  ├── 批量处理，减少调用次数                                │
│  ├── 避免频繁的类型转换                                    │
│  ├── 在C端完成更多工作                                     │
│  └── 缓存CGO结果                                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 性能测试示例

```go
package main

import (
    "fmt"
    "testing"
)

/*
#include <stdint.h>

// 简单C函数
int64_t addC(int64_t a, int64_t b) {
    return a + b;
}
*/
import "C"

// Go版本
func addGo(a, b int64) int64 {
    return a + b
}

func BenchmarkGoCall(b *testing.B) {
    for i := 0; i < b.N; i++ {
        _ = addGo(1, 2)
    }
}

func BenchmarkCGOCall(b *testing.B) {
    for i := 0; i < b.N; i++ {
        _ = C.addC(1, 2)
    }
}

func main() {
    // 运行基准测试
    result := testing.Benchmark(BenchmarkGoCall)
    fmt.Printf("Go call: %s\n", result)
    
    result = testing.Benchmark(BenchmarkCGOCall)
    fmt.Printf("CGO call: %s\n", result)
}
```

---

## 常见陷阱

### 陷阱1：内存泄漏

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

### 陷阱2：悬垂指针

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

### 陷阱3：Go指针传给C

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

### 陷阱4：线程安全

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

### 调试技巧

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

---

## 学习清单

- [ ] 理解CGO的基本原理和工作流程
- [ ] 掌握Go与C类型映射
- [ ] 掌握字符串转换和内存管理
- [ ] 理解回调函数的实现
- [ ] 了解CGO的性能开销
- [ ] 掌握常见陷阱和调试方法

---

## 参考资料

- 《Go语言圣经》第十三章
- [CGO文档](https://go.dev/cmd/cgo/)
- [CGO Wiki](https://go.dev/wiki/cgo)
- [Go与C的类型映射](https://go.dev/cmd/cgo/#hdr-Go_references_to_C)
