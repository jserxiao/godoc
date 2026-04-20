# 函数调用

> 掌握Go调用C函数的各种方式，理解函数调用约定和参数传递

## 函数调用基础

### 简单函数调用

```go
package main

/*
#include <stdio.h>
#include <stdlib.h>

// 简单的无参函数
void sayHello() {
    printf("Hello from C!\n");
}

// 带参数的函数
int add(int a, int b) {
    return a + b;
}

// 带多个参数的函数
double calculate(double a, double b, double c) {
    return a * b + c;
}
*/
import "C"
import "fmt"

func main() {
    // 调用无参函数
    C.sayHello()
    
    // 调用带参数的函数
    sum := C.add(10, 20)
    fmt.Printf("add(10, 20) = %d\n", sum)
    
    // 调用带多个参数的函数
    result := C.calculate(1.5, 2.5, 3.0)
    fmt.Printf("calculate(1.5, 2.5, 3.0) = %f\n", float64(result))
}
```

## C标准库函数调用

### 常用标准库函数

```
┌─────────────────────────────────────────────────────────────┐
│                   常用C标准库函数                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  <stdio.h> - 输入输出                                       │
│  ├── printf()    格式化输出                                 │
│  ├── puts()      输出字符串                                 │
│  ├── fopen()     打开文件                                   │
│  └── fclose()    关闭文件                                   │
│                                                             │
│  <stdlib.h> - 通用工具                                      │
│  ├── malloc()    动态内存分配                               │
│  ├── free()      释放内存                                   │
│  ├── atoi()      字符串转整数                               │
│  └── atof()      字符串转浮点                               │
│                                                             │
│  <string.h> - 字符串操作                                    │
│  ├── strlen()    字符串长度                                 │
│  ├── strcpy()    字符串复制                                 │
│  ├── strcat()    字符串连接                                 │
│  └── strcmp()    字符串比较                                 │
│                                                             │
│  <math.h> - 数学函数                                        │
│  ├── sin()       正弦                                       │
│  ├── cos()       余弦                                       │
│  ├── sqrt()      平方根                                     │
│  └── pow()       幂运算                                     │
│                                                             │
│  <time.h> - 时间日期                                        │
│  ├── time()      获取时间                                   │
│  └── clock()     处理器时间                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 标准库调用示例

```go
package main

/*
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>
#include <time.h>
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // ===== stdio.h =====
    fmt.Println("=== stdio.h ===")
    
    // printf
    C.printf(C.CString("Hello %s!\n"), C.CString("World"))
    
    // ===== stdlib.h =====
    fmt.Println("\n=== stdlib.h ===")
    
    // malloc/free
    ptr := C.malloc(100)
    defer C.free(ptr)
    fmt.Printf("Allocated 100 bytes at: %p\n", ptr)
    
    // atoi
    num := C.atoi(C.CString("12345"))
    fmt.Printf("atoi('12345') = %d\n", num)
    
    // ===== string.h =====
    fmt.Println("\n=== string.h ===")
    
    // strlen
    s := C.CString("Hello, CGO!")
    defer C.free(unsafe.Pointer(s))
    length := C.strlen(s)
    fmt.Printf("strlen('Hello, CGO!') = %d\n", length)
    
    // strcmp
    s1 := C.CString("apple")
    s2 := C.CString("banana")
    defer C.free(unsafe.Pointer(s1))
    defer C.free(unsafe.Pointer(s2))
    cmp := C.strcmp(s1, s2)
    fmt.Printf("strcmp('apple', 'banana') = %d\n", cmp)
    
    // ===== math.h =====
    fmt.Println("\n=== math.h ===")
    
    fmt.Printf("sin(1.0) = %f\n", C.sin(1.0))
    fmt.Printf("cos(1.0) = %f\n", C.cos(1.0))
    fmt.Printf("sqrt(2.0) = %f\n", C.sqrt(2.0))
    fmt.Printf("pow(2.0, 10.0) = %f\n", C.pow(2.0, 10.0))
    fmt.Printf("π = %f\n", C.M_PI)
    
    // ===== time.h =====
    fmt.Println("\n=== time.h ===")
    
    t := C.time(nil)
    fmt.Printf("Current time: %d\n", t)
}
```

## 自定义C函数

### 定义不同类型的函数

```go
package main

/*
#include <stdlib.h>
#include <string.h>

// 1. 简单函数
int add(int a, int b) {
    return a + b;
}

// 2. 指针参数函数
void add_to_array(int* arr, int len, int value) {
    for (int i = 0; i < len; i++) {
        arr[i] += value;
    }
}

// 3. 返回指针的函数
int* create_array(int size, int init_value) {
    int* arr = (int*)malloc(size * sizeof(int));
    for (int i = 0; i < size; i++) {
        arr[i] = init_value;
    }
    return arr;
}

// 4. 字符串处理函数
char* duplicate_string(const char* s) {
    return strdup(s);  // 调用者需要free
}

// 5. 结构体相关函数
typedef struct {
    int x;
    int y;
} Point;

Point create_point(int x, int y) {
    Point p = {x, y};
    return p;
}

Point* create_point_ptr(int x, int y) {
    Point* p = (Point*)malloc(sizeof(Point));
    p->x = x;
    p->y = y;
    return p;
}

// 6. 回调函数类型
typedef int (*CompareFunc)(int, int);
int max_with_comparator(int a, int b, CompareFunc cmp) {
    return cmp(a, b) > 0 ? a : b;
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // 1. 简单函数
    sum := C.add(10, 20)
    fmt.Printf("add(10, 20) = %d\n", sum)
    
    // 2. 指针参数函数
    arr := []C.int{1, 2, 3, 4, 5}
    C.add_to_array(&arr[0], C.int(len(arr)), 10)
    fmt.Printf("Array after add: %v\n", arr)
    
    // 3. 返回指针的函数
    cArr := C.create_array(5, 42)
    defer C.free(unsafe.Pointer(cArr))
    
    // 使用unsafe.Slice访问C数组
    goSlice := unsafe.Slice(cArr, 5)
    fmt.Printf("Created array: %v\n", goSlice)
    
    // 4. 字符串处理函数
    original := C.CString("Hello")
    defer C.free(unsafe.Pointer(original))
    
    dup := C.duplicate_string(original)
    defer C.free(unsafe.Pointer(dup))
    fmt.Printf("Duplicated: %s\n", C.GoString(dup))
    
    // 5. 结构体相关函数
    p := C.create_point(10, 20)
    fmt.Printf("Point: (%d, %d)\n", p.x, p.y)
    
    pPtr := C.create_point_ptr(30, 40)
    defer C.free(unsafe.Pointer(pPtr))
    fmt.Printf("Point ptr: (%d, %d)\n", pPtr.x, pPtr.y)
    
    // 6. 回调函数(稍后详细讲解)
    // ...
}
```

## 多返回值处理

Go函数可以有多个返回值,但C函数只能返回一个值。在CGO中,通常通过以下方式处理:

### 方法1: 通过指针参数返回

```go
package main

/*
#include <stdlib.h>

// 通过指针参数返回多个值
void divmod(int a, int b, int* div, int* mod) {
    *div = a / b;
    *mod = a % b;
}

// 通过结构体返回多个值
typedef struct {
    int div;
    int mod;
} DivResult;

DivResult divmod2(int a, int b) {
    DivResult r;
    r.div = a / b;
    r.mod = a % b;
    return r;
}
*/
import "C"
import "fmt"

func main() {
    // 方法1: 指针参数
    var div, mod C.int
    C.divmod(17, 5, &div, &mod)
    fmt.Printf("17 ÷ 5 = %d ... %d\n", div, mod)
    
    // 方法2: 结构体返回
    result := C.divmod2(17, 5)
    fmt.Printf("17 ÷ 5 = %d ... %d\n", result.div, result.mod)
}
```

### 方法2: Go包装函数

```go
package main

/*
#include <stdlib.h>

void minmax(int* arr, int len, int* min, int* max) {
    *min = arr[0];
    *max = arr[0];
    for (int i = 1; i < len; i++) {
        if (arr[i] < *min) *min = arr[i];
        if (arr[i] > *max) *max = arr[i];
    }
}
*/
import "C"
import "fmt"

// Go包装函数,提供更自然的Go API
func minmax(arr []int32) (min, max int32) {
    if len(arr) == 0 {
        return 0, 0
    }
    
    var cmin, cmax C.int
    C.minmax(
        (*C.int)(unsafe.Pointer(&arr[0])),
        C.int(len(arr)),
        &cmin,
        &cmax,
    )
    
    return int32(cmin), int32(cmax)
}

func main() {
    arr := []int32{5, 2, 9, 1, 7, 3}
    min, max := minmax(arr)
    fmt.Printf("Min: %d, Max: %d\n", min, max)
}
```

## 可变参数函数

### C的可变参数函数

```go
package main

/*
#include <stdio.h>
#include <stdarg.h>
#include <string.h>

// C的可变参数函数
int sum_ints(int count, ...) {
    va_list args;
    va_start(args, count);
    
    int sum = 0;
    for (int i = 0; i < count; i++) {
        sum += va_arg(args, int);
    }
    
    va_end(args);
    return sum;
}

// 包装函数,供Go调用
int sum_three(int a, int b, int c) {
    return sum_ints(3, a, b, c);
}

int sum_five(int a, int b, int c, int d, int e) {
    return sum_ints(5, a, b, c, d, e);
}
*/
import "C"
import "fmt"

func main() {
    // 不能直接调用可变参数函数,需要包装
    sum3 := C.sum_three(1, 2, 3)
    fmt.Printf("sum(1,2,3) = %d\n", sum3)
    
    sum5 := C.sum_five(1, 2, 3, 4, 5)
    fmt.Printf("sum(1,2,3,4,5) = %d\n", sum5)
}
```

## 调用外部C库

### 使用系统库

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
    fmt.Printf("sin(π/2) = %f\n", C.sin(C.M_PI/2))
}
```

### 使用第三方库

```go
package main

/*
#cgo CFLAGS: -I/usr/local/include
#cgo LDFLAGS: -L/usr/local/lib -lsqlite3
#include <sqlite3.h>
#include <stdlib.h>

int open_database(const char* path, sqlite3** db) {
    return sqlite3_open(path, db);
}

int close_database(sqlite3* db) {
    return sqlite3_close(db);
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    var db *C.sqlite3
    
    // 打开数据库
    path := C.CString("test.db")
    defer C.free(unsafe.Pointer(path))
    
    rc := C.open_database(path, &db)
    if rc != 0 {
        fmt.Printf("Can't open database: %s\n", C.GoString(C.sqlite3_errmsg(db)))
        return
    }
    defer C.close_database(db)
    
    fmt.Println("Database opened successfully")
    
    // 获取SQLite版本
    version := C.GoString(C.sqlite3_libversion())
    fmt.Printf("SQLite version: %s\n", version)
}
```

### 使用pkg-config

```go
package main

/*
#cgo pkg-config: openssl
#include <openssl/ssl.h>
#include <openssl/evp.h>
*/
import "C"
import "fmt"

func main() {
    // 获取OpenSSL版本
    fmt.Printf("OpenSSL version: %s\n", C.GoString(C.OpenSSL_version(C.OPENSSL_VERSION)))
}
```

## 错误处理

### C风格的错误处理

```go
package main

/*
#include <stdio.h>
#include <stdlib.h>
#include <errno.h>
#include <string.h>

// 返回错误码的函数
int divide(int a, int b, double* result) {
    if (b == 0) {
        errno = EDOM;  // 设置错误码
        return -1;
    }
    *result = (double)a / b;
    return 0;
}

// 返回错误字符串
const char* get_last_error() {
    return strerror(errno);
}
*/
import "C"
import (
    "fmt"
    "syscall"
)

func divide(a, b int) (float64, error) {
    var result C.double
    ret := C.divide(C.int(a), C.int(b), &result)
    
    if ret != 0 {
        // 获取错误信息
        errStr := C.GoString(C.get_last_error())
        return 0, fmt.Errorf("divide error: %s", errStr)
    }
    
    return float64(result), nil
}

func main() {
    // 正常情况
    if result, err := divide(10, 3); err != nil {
        fmt.Printf("Error: %v\n", err)
    } else {
        fmt.Printf("10 / 3 = %f\n", result)
    }
    
    // 错误情况
    if result, err := divide(10, 0); err != nil {
        fmt.Printf("Error: %v\n", err)
    } else {
        fmt.Printf("10 / 0 = %f\n", result)
    }
}
```

### 转换C错误到Go错误

```go
package main

/*
#include <stdio.h>
#include <stdlib.h>
#include <errno.h>

typedef struct {
    double value;
    int error;
} DoubleResult;

DoubleResult safe_divide(int a, int b) {
    DoubleResult r;
    if (b == 0) {
        r.error = EDOM;
        r.value = 0;
    } else {
        r.error = 0;
        r.value = (double)a / b;
    }
    return r;
}
*/
import "C"
import (
    "fmt"
    "syscall"
)

// 将C错误转换为Go错误
func cError(errno C.int) error {
    if errno == 0 {
        return nil
    }
    return syscall.Errno(errno)
}

func safeDivide(a, b int) (float64, error) {
    result := C.safe_divide(C.int(a), C.int(b))
    return float64(result.value), cError(result.error)
}

func main() {
    if result, err := safeDivide(10, 2); err != nil {
        fmt.Printf("Error: %v\n", err)
    } else {
        fmt.Printf("Result: %f\n", result)
    }
    
    if result, err := safeDivide(10, 0); err != nil {
        fmt.Printf("Error: %v\n", err)
    } else {
        fmt.Printf("Result: %f\n", result)
    }
}
```

## 函数调用最佳实践

### 1. 封装C函数

```go
package mylib

/*
#cgo LDFLAGS: -lmylib
#include <mylib.h>
#include <stdlib.h>
*/
import "C"
import "unsafe"

// 封装C函数为Go友好的API
type MyStruct struct {
    ptr *C.MyStruct
}

func NewMyStruct(value int) *MyStruct {
    return &MyStruct{
        ptr: C.my_struct_new(C.int(value)),
    }
}

func (m *MyStruct) Close() error {
    if m.ptr != nil {
        C.my_struct_free(m.ptr)
        m.ptr = nil
    }
    return nil
}

func (m *MyStruct) GetValue() int {
    return int(C.my_struct_get_value(m.ptr))
}

func (m *MyStruct) SetValue(value int) {
    C.my_struct_set_value(m.ptr, C.int(value))
}
```

### 2. 批量操作减少CGO调用

```go
package main

/*
#include <stdlib.h>

void process_array(int* arr, int len) {
    for (int i = 0; i < len; i++) {
        arr[i] = arr[i] * 2 + 1;
    }
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

// ❌ 不好: 频繁调用CGO
func processItemsBad(items []int) []int {
    results := make([]int, len(items))
    for i, item := range items {
        // 每次都有CGO开销
        results[i] = int(C.process_single(C.int(item)))
    }
    return results
}

// ✅ 好: 批量处理
func processItemsGood(items []int) {
    // 一次CGO调用处理所有数据
    C.process_array(
        (*C.int)(unsafe.Pointer(&items[0])),
        C.int(len(items)),
    )
}

func main() {
    items := []int{1, 2, 3, 4, 5}
    processItemsGood(items)
    fmt.Printf("Processed: %v\n", items)
}
```

## 学习清单

- [ ] 掌握调用简单C函数的方法
- [ ] 熟悉常用C标准库函数的调用
- [ ] 能够定义和调用自定义C函数
- [ ] 理解多返回值的处理方式
- [ ] 掌握可变参数函数的调用方法
- [ ] 学会调用外部C库
- [ ] 掌握C错误到Go错误的转换
- [ ] 了解函数调用的最佳实践

## 参考资料

- 《Go语言圣经》第13章
- [CGO文档](https://go.dev/cmd/cgo/)
- 《C语言程序设计》

## 下一步

接下来学习:
- [内存管理](../内存管理/index.md) - 深入理解CGO内存管理的核心知识
