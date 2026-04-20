# 类型映射

> 深入理解Go与C语言的类型系统，掌握类型转换的精髓

## 为什么类型映射很重要？

CGO的核心挑战之一就是Go和C有完全不同的类型系统。理解类型映射是编写安全、高效CGO代码的基础。

```
┌─────────────────────────────────────────────────────────────┐
│                   Go与C类型系统差异                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go类型系统特点:                                            │
│  ├── 强类型，不允许隐式转换                                 │
│  ├── 所有类型都有明确的大小                                 │
│  ├── 字符串是基本类型(不可变)                               │
│  ├── 切片包含指针、长度、容量                               │
│  └── 指针不能进行算术运算                                   │
│                                                             │
│  C类型系统特点:                                             │
│  ├── 弱类型，允许隐式转换                                   │
│  ├── 类型大小与平台相关                                     │
│  ├── 字符串是字符指针(char*)                                │
│  ├── 数组退化为指针                                         │
│  └── 指针可以自由运算                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 基本数值类型映射

### 完整类型对照表

```
┌─────────────────────────────────────────────────────────────┐
│                   Go与C基本类型映射表                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  C类型                  Go类型(C包中)      大小             │
│  ────────────────────────────────────────────────────────  │
│  char                   C.char             1字节            │
│  signed char            C.schar            1字节            │
│  unsigned char          C.uchar            1字节            │
│  short                  C.short            2字节            │
│  unsigned short         C.ushort           2字节            │
│  int                    C.int              4字节(通常)      │
│  unsigned int           C.uint             4字节(通常)      │
│  long                   C.long             4/8字节*         │
│  unsigned long          C.ulong            4/8字节*         │
│  long long              C.longlong         8字节            │
│  unsigned long long     C.ulonglong        8字节            │
│  float                  C.float            4字节            │
│  double                 C.double           8字节            │
│  void*                  unsafe.Pointer     平台相关         │
│  char*                  *C.char            平台相关         │
│                                                             │
│  *long的大小与平台和编译器相关                              │
│   - Linux/macOS 64位: 8字节                                 │
│   - Windows 64位: 4字节(LLP64模型)                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

> **💡 初学者提示：** 注意 `int` 和 `long` 的大小在不同平台上可能不同。如果需要精确控制大小,建议使用:
> - C: `int32_t`, `int64_t` (from `<stdint.h>`)
> - Go: `int32`, `int64`

### 精确大小类型

```go
package main

/*
#include <stdint.h>

// 使用精确大小的整数类型
int32_t add32(int32_t a, int32_t b) {
    return a + b;
}

int64_t add64(int64_t a, int64_t b) {
    return a + b;
}
*/
import "C"
import "fmt"

func main() {
    // 使用精确大小的类型,跨平台一致
    var a, b int32 = 100, 200
    result := int32(C.add32(C.int32_t(a), C.int32_t(b)))
    fmt.Printf("Result: %d\n", result)
    
    // int64示例
    x, y := int64(1000000), int64(2000000)
    result64 := int64(C.add64(C.int64_t(x), C.int64_t(y)))
    fmt.Printf("Result64: %d\n", result64)
}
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
    // ===== Go → C 转换 =====
    
    // 整数转换
    var goInt int = 42
    cInt := C.int(goInt)          // Go int → C int
    cLong := C.long(goInt)        // Go int → C long
    
    fmt.Printf("Go int: %d, C int: %d, C long: %d\n", goInt, cInt, cLong)
    
    // 浮点数转换
    var goFloat float64 = 3.14159
    cFloat := C.float(goFloat)    // Go float64 → C float (可能损失精度)
    cDouble := C.double(goFloat)  // Go float64 → C double
    
    fmt.Printf("Go float: %f, C float: %f, C double: %f\n", 
        goFloat, cFloat, cDouble)
    
    // ===== C → Go 转换 =====
    
    // 整数转换
    var ci C.int = 100
    goIntFromC := int(ci)         // C int → Go int
    
    fmt.Printf("C int: %d, Go int: %d\n", ci, goIntFromC)
}
```

## 字符串类型映射

字符串是CGO中最常见也最容易出错的类型转换。Go字符串和C字符串有本质区别:

```
┌─────────────────────────────────────────────────────────────┐
│                  Go字符串 vs C字符串                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go字符串 (string):                                         │
│  ┌──────────────────────────────────────┐                  │
│  │ type string struct {                 │                  │
│  │     ptr unsafe.Pointer  // 数据指针  │                  │
│  │     len int              // 长度     │                  │
│  │ }                                    │                  │
│  └──────────────────────────────────────┘                  │
│  特点:                                                      │
│  - 长度是字符串的一部分,不需要遍历                          │
│  - 不可变(immutable)                                        │
│  - 可以包含任意字节,包括'\0'                                │
│  - 由GC管理内存                                             │
│                                                             │
│  C字符串 (char*):                                           │
│  ┌──────────────────────────────────────┐                  │
│  │ 字符序列,以null('\0')结尾            │                  │
│  │ "Hello" → 'H''e''l''l''o''\0'        │                  │
│  └──────────────────────────────────────┘                  │
│  特点:                                                      │
│  - 需要遍历才能知道长度(strlen)                              │
│  - 可变                                                      │
│  - 不能包含'\0'(会被截断)                                   │
│  - 需要手动管理内存                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 字符串转换函数详解

```go
package main

/*
#include <stdlib.h>
#include <string.h>
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // ===== Go字符串 → C字符串 =====
    
    goStr := "Hello, CGO!"
    
    // 方法1: C.CString - 完全复制
    // 分配C内存，复制Go字符串内容（不包括长度信息）
    // ⚠️ 返回的内存需要手动释放！
    cStr := C.CString(goStr)
    defer C.free(unsafe.Pointer(cStr))  // 必须手动释放!
    fmt.Printf("C string: %s\n", C.GoString(cStr))
    
    // 方法2: C.CBytes - 处理二进制数据
    // 适用于包含'\0'的数据
    goBytes := []byte{72, 101, 108, 108, 111, 0, 87, 111, 114, 108, 100}
    cBytes := C.CBytes(goBytes)
    defer C.free(cBytes)  // 必须手动释放!
    
    // ===== C字符串 → Go字符串 =====
    
    // 方法1: C.GoString - 从null结尾的C字符串创建
    // 复制C字符串内容到Go内存
    goStr1 := C.GoString(cStr)
    fmt.Printf("Go string: %s\n", goStr1)
    
    // 方法2: C.GoStringN - 指定长度
    // 用于处理可能不包含null的字符串
    goStr2 := C.GoStringN(cStr, 5)  // 只取前5个字符
    fmt.Printf("Go string (first 5): %s\n", goStr2)
    
    // 方法3: C.GoBytes - 转换为字节切片
    // 适用于二进制数据
    goBytes2 := C.GoBytes(cBytes, C.int(len(goBytes)))
    fmt.Printf("Go bytes: %v\n", goBytes2)
}
```

### 字符串转换性能分析

```
┌─────────────────────────────────────────────────────────────┐
│                   字符串转换开销分析                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  C.CString:                                                 │
│  ├── 内存分配: malloc(n+1)                                  │
│  ├── 数据复制: O(n)                                         │
│  └── 总开销: O(n) + malloc开销                              │
│                                                             │
│  C.GoString:                                                │
│  ├── 长度计算: strlen(cstr) = O(n)                          │
│  ├── 内存分配: Go堆分配                                     │
│  ├── 数据复制: O(n)                                         │
│  └── 总开销: O(n) + Go堆分配                                │
│                                                             │
│  优化建议:                                                  │
│  1. 避免频繁转换,缓存结果                                   │
│  2. 批量处理减少转换次数                                    │
│  3. 对于只读场景,可以使用unsafe.Pointer直接传递            │
│     (但要注意对象生命周期)                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 字符串转换陷阱

```go
package main

/*
#include <stdlib.h>
#include <string.h>
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // ===== 陷阱1: 忘记释放内存 =====
    // ❌ 错误示例
    func leak() {
        cs := C.CString("leaked")  // 内存泄漏!
        _ = cs
    }
    
    // ✅ 正确做法
    func noLeak() {
        cs := C.CString("not leaked")
        defer C.free(unsafe.Pointer(cs))
        _ = cs
    }
    
    // ===== 陷阱2: 字符串包含'\0' =====
    // ❌ C.CString会在'\0'处截断
    goStr := "Hello\x00World"
    cs := C.CString(goStr)
    defer C.free(unsafe.Pointer(cs))
    
    fmt.Printf("Original: %q (len=%d)\n", goStr, len(goStr))
    fmt.Printf("C string: %q (len=%d)\n", C.GoString(cs), len(C.GoString(cs)))
    // 输出: Original: "Hello\x00World" (len=11)
    //       C string: "Hello" (len=5)  <- 数据丢失!
    
    // ✅ 使用CBytes处理二进制数据
    cBytes := C.CBytes([]byte(goStr))
    defer C.free(cBytes)
    goBytes := C.GoBytes(cBytes, C.int(len(goStr)))
    fmt.Printf("Bytes: %v\n", goBytes)  // 完整数据
}
```

## 数组和切片映射

### Go切片 vs C数组

```
┌─────────────────────────────────────────────────────────────┐
│                   Go切片 vs C数组                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go切片 (slice):                                            │
│  ┌──────────────────────────────────────┐                  │
│  │ type slice struct {                  │                  │
│  │     ptr unsafe.Pointer  // 数据指针  │                  │
│  │     len int              // 长度     │                  │
│  │     cap int              // 容量     │                  │
│  │ }                                    │                  │
│  └──────────────────────────────────────┘                  │
│  特点:                                                      │
│  - 包含长度信息                                              │
│  - 可以动态扩容                                              │
│  - 有边界检查                                                │
│                                                             │
│  C数组:                                                     │
│  ┌──────────────────────────────────────┐                  │
│  │ 连续内存区域,无长度信息              │                  │
│  │ int arr[5] = {1,2,3,4,5};            │                  │
│  │ 或动态分配: int *arr = malloc(...)   │                  │
│  └──────────────────────────────────────┘                  │
│  特点:                                                      │
│  - 需要单独传递长度                                          │
│  - 固定大小(栈)或手动管理(堆)                               │
│  - 无边界检查                                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 数组和切片转换

```go
package main

/*
#include <stdlib.h>
#include <string.h>

// 处理数组的C函数
int sumArray(int* arr, int len) {
    int sum = 0;
    for (int i = 0; i < len; i++) {
        sum += arr[i];
    }
    return sum;
}

// 修改数组的C函数
void doubleArray(int* arr, int len) {
    for (int i = 0; i < len; i++) {
        arr[i] *= 2;
    }
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // ===== Go切片 → C数组 (不复制) =====
    
    // 方法1: 传递切片指针(高效,但要注意生命周期)
    goSlice := []int32{1, 2, 3, 4, 5}
    
    // ⚠️ 注意: C代码不能长期持有这个指针!
    // Go的GC可能移动或回收这个切片
    sum := C.sumArray(
        (*C.int)(unsafe.Pointer(&goSlice[0])),
        C.int(len(goSlice)),
    )
    fmt.Printf("Sum: %d\n", sum)
    
    // 方法2: 复制到C内存(安全)
    cArray := C.malloc(C.size_t(len(goSlice)) * C.size_t(unsafe.Sizeof(goSlice[0])))
    defer C.free(cArray)
    
    // 复制数据
    cSlice := unsafe.Slice((*C.int)(cArray), len(goSlice))
    for i, v := range goSlice {
        cSlice[i] = C.int(v)
    }
    
    // C函数可以修改C内存
    C.doubleArray((*C.int)(cArray), C.int(len(goSlice)))
    
    // 读回修改后的数据
    for i := range cSlice {
        goSlice[i] = int32(cSlice[i])
    }
    fmt.Printf("Doubled slice: %v\n", goSlice)
    
    // ===== C数组 → Go切片 =====
    
    // 方法1: 使用unsafe.Slice (Go 1.17+)
    var cArr [5]C.int = [5]C.int{10, 20, 30, 40, 50}
    goSlice2 := unsafe.Slice(&cArr[0], len(cArr))
    fmt.Printf("Go slice from C array: %v\n", goSlice2)
    
    // 方法2: 使用C.GoBytes (复制数据)
    goBytes := C.GoBytes(unsafe.Pointer(&cArr[0]), C.int(len(cArr)*4))
    fmt.Printf("Go bytes: %v\n", goBytes)
}
```

### 二维数组的处理

```go
package main

/*
#include <stdlib.h>

// 处理二维数组(以一维方式传递)
int sum2D(int* arr, int rows, int cols) {
    int sum = 0;
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            sum += arr[i * cols + j];
        }
    }
    return sum;
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // Go二维切片
    matrix := [][]int32{
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9},
    }
    
    rows := len(matrix)
    cols := len(matrix[0])
    
    // 分配C内存
    cArray := C.malloc(C.size_t(rows * cols) * C.size_t(unsafe.Sizeof(int32(0))))
    defer C.free(cArray)
    
    // 复制数据(展平为一维)
    flatSlice := unsafe.Slice((*C.int)(cArray), rows*cols)
    for i, row := range matrix {
        for j, v := range row {
            flatSlice[i*cols+j] = C.int(v)
        }
    }
    
    // 调用C函数
    sum := C.sum2D((*C.int)(cArray), C.int(rows), C.int(cols))
    fmt.Printf("Sum of matrix: %d\n", sum)
}
```

## 结构体映射

### 基本结构体映射

```go
package main

/*
#include <stdlib.h>
#include <string.h>

// C结构体定义
typedef struct {
    int id;
    char* name;
    double score;
    int age;
} Person;

// 创建Person
Person* newPerson(int id, char* name, double score, int age) {
    Person* p = (Person*)malloc(sizeof(Person));
    p->id = id;
    p->name = strdup(name);  // 复制字符串
    p->score = score;
    p->age = age;
    return p;
}

// 释放Person
void freePerson(Person* p) {
    if (p) {
        free(p->name);
        free(p);
    }
}

// 打印Person
void printPerson(const Person* p) {
    printf("Person{id=%d, name='%s', score=%.1f, age=%d}\n",
           p->id, p->name, p->score, p->age);
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

// Go结构体定义
type Person struct {
    ID    int
    Name  string
    Score float64
    Age   int
}

func main() {
    // ===== Go → C 结构体转换 =====
    
    goPerson := Person{
        ID:    1,
        Name:  "Alice",
        Score: 95.5,
        Age:   25,
    }
    
    // 转换为C结构体
    name := C.CString(goPerson.Name)
    defer C.free(unsafe.Pointer(name))
    
    cPerson := C.newPerson(
        C.int(goPerson.ID),
        name,
        C.double(goPerson.Score),
        C.int(goPerson.Age),
    )
    defer C.freePerson(cPerson)
    
    // 调用C函数
    C.printPerson(cPerson)
    
    // ===== C → Go 结构体转换 =====
    
    // 读取C结构体字段
    goPerson2 := Person{
        ID:    int(cPerson.id),
        Name:  C.GoString(cPerson.name),
        Score: float64(cPerson.score),
        Age:   int(cPerson.age),
    }
    fmt.Printf("Go Person: %+v\n", goPerson2)
}
```

### 结构体对齐问题

```
┌─────────────────────────────────────────────────────────────┐
│                    结构体内存对齐                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go和C的结构体字段对齐规则可能不同!                         │
│                                                             │
│  示例:                                                      │
│  struct Example {                                           │
│      char a;    // 1字节                                    │
│      int b;     // 4字节                                    │
│      char c;    // 1字节                                    │
│  };                                                         │
│                                                             │
│  内存布局(假设64位系统):                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Offset │ 0 │ 1-3 │ 4-7 │ 8 │ 9-15 │                │   │
│  │ Field  │ a │ pad │  b  │ c │ pad  │                │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  sizeof(Example) = 16字节 (不是6字节!)                      │
│                                                             │
│  Go中对应:                                                  │
│  type Example struct {                                      │
│      a byte    // 1字节                                     │
│      b int32   // 4字节                                     │
│      c byte    // 1字节                                     │
│  }                                                          │
│                                                             │
│  ⚠️ Go编译器可能使用不同的对齐策略!                        │
│                                                             │
│  解决方案:                                                  │
│  1. 使用相同的字段顺序                                      │
│  2. 使用pack指令控制对齐                                    │
│  3. 使用C.sizeof获取实际大小                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 处理对齐问题

```go
package main

/*
#include <stddef.h>

// 方法1: 使用pack指令控制对齐
#pragma pack(push, 1)  // 1字节对齐
typedef struct {
    char a;
    int b;
    char c;
} PackedStruct;
#pragma pack(pop)

// 方法2: 手动padding
typedef struct {
    char a;
    char _pad1[3];  // 手动填充
    int b;
    char c;
    char _pad2[3];  // 手动填充
} PaddedStruct;

// 获取结构体大小
size_t getPackedSize() { return sizeof(PackedStruct); }
size_t getPaddedSize() { return sizeof(PaddedStruct); }
*/
import "C"
import "fmt"

func main() {
    fmt.Printf("Packed size: %d\n", C.getPackedSize())  // 6
    fmt.Printf("Padded size: %d\n", C.getPaddedSize())  // 16
    
    // 在Go中对应定义
    type PackedStruct struct {
        a C.char
        b C.int
        c C.char
    }
    
    // 使用unsafe.Sizeof检查大小
    fmt.Printf("Go PackedStruct size: %d\n", 
        unsafe.Sizeof(PackedStruct{}))
}
```

## 指针类型映射

### 指针基本概念

```
┌─────────────────────────────────────────────────────────────┐
│                    Go与C指针差异                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go指针:                                                    │
│  ├── 安全性: 不能进行算术运算                               │
│  ├── 类型安全: 不同类型的指针不能互相转换                   │
│  ├── nil检查: 访问nil指针会panic                           │
│  └── GC管理: 对象由GC自动回收                               │
│                                                             │
│  C指针:                                                     │
│  ├── 灵活性: 可以自由进行算术运算                           │
│  ├── 类型转换: 可以强制转换                                 │
│  ├── 无检查: 访问NULL指针导致段错误                         │
│  └── 手动管理: 需要手动malloc/free                          │
│                                                             │
│  CGO中的映射:                                               │
│  ├── void* → unsafe.Pointer                                │
│  ├── int* → *C.int                                         │
│  ├── char* → *C.char                                       │
│  └── 结构体指针 → *C.structName                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 指针转换示例

```go
package main

/*
#include <stdlib.h>
#include <string.h>

void* allocate(size_t size) {
    return malloc(size);
}

void deallocate(void* ptr) {
    free(ptr);
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // ===== unsafe.Pointer的使用 =====
    
    // 分配C内存
    ptr := C.allocate(100)
    defer C.deallocate(ptr)
    
    // 转换为具体类型的指针
    intPtr := (*C.int)(ptr)
    
    // 使用转换后的指针
    *intPtr = C.int(42)
    fmt.Printf("Value: %d\n", *intPtr)
    
    // ===== 指针算术(使用unsafe) =====
    
    // Go不支持指针算术,但可以通过unsafe实现
    // 获取第二个int的位置
    intPtr2 := (*C.int)(unsafe.Pointer(uintptr(ptr) + unsafe.Sizeof(C.int(0))))
    *intPtr2 = C.int(100)
    
    fmt.Printf("Second value: %d\n", *intPtr2)
    
    // ===== 使用unsafe.Slice创建切片 =====
    
    // 创建一个包含10个int的切片视图
    slice := unsafe.Slice((*C.int)(ptr), 10)
    slice[0] = 1
    slice[1] = 2
    slice[2] = 3
    
    fmt.Printf("Slice: %v\n", slice[:3])
}
```

## 枚举和常量映射

### C枚举的映射

```go
package main

/*
// C枚举定义
typedef enum {
    RED = 0,
    GREEN = 1,
    BLUE = 2
} Color;

// 使用枚举的函数
const char* getColorName(Color c) {
    switch(c) {
        case RED: return "Red";
        case GREEN: return "Green";
        case BLUE: return "Blue";
        default: return "Unknown";
    }
}
*/
import "C"
import "fmt"

// Go中对应的常量定义
const (
    ColorRed   = C.RED
    ColorGreen = C.GREEN
    ColorBlue  = C.BLUE
)

func main() {
    // 使用枚举
    color := C.RED
    name := C.getColorName(color)
    fmt.Printf("Color name: %s\n", C.GoString(name))
    
    // 使用Go常量
    goColor := ColorGreen
    name2 := C.getColorName(C.Color(goColor))
    fmt.Printf("Color name: %s\n", C.GoString(name2))
}
```

### C宏的映射

```go
package main

/*
#include <stdlib.h>

// C宏定义
#define MAX_SIZE 100
#define PI 3.14159
#define SQUARE(x) ((x) * (x))

// 将宏转换为常量或函数
int getMaxSize() { return MAX_SIZE; }
double getPi() { return PI; }
int square(int x) { return SQUARE(x); }
*/
import "C"
import "fmt"

func main() {
    // 不能直接访问C宏,需要通过函数
    maxSize := C.getMaxSize()
    pi := float64(C.getPi())
    squared := C.square(5)
    
    fmt.Printf("MAX_SIZE: %d\n", maxSize)
    fmt.Printf("PI: %f\n", pi)
    fmt.Printf("SQUARE(5): %d\n", squared)
}
```

## 类型映射最佳实践

### 1. 使用辅助函数简化转换

```go
package main

/*
#include <stdlib.h>
#include <string.h>
*/
import "C"
import (
    "fmt"
    "unsafe"
)

// 辅助函数: Go字符串 → C字符串(自动管理内存)
func withCString(s string, fn func(*C.char)) {
    cs := C.CString(s)
    defer C.free(unsafe.Pointer(cs))
    fn(cs)
}

// 辅助函数: C字符串 → Go字符串
func goString(cs *C.char) string {
    if cs == nil {
        return ""
    }
    return C.GoString(cs)
}

// 辅助函数: Go字节切片 → C指针
func withCBytes(b []byte, fn func(unsafe.Pointer)) {
    cb := C.CBytes(b)
    defer C.free(cb)
    fn(cb)
}

func main() {
    // 使用辅助函数
    withCString("Hello", func(cs *C.char) {
        fmt.Printf("C string: %s\n", goString(cs))
    })
}
```

### 2. 定义类型别名提高可读性

```go
package main

/*
#include <stdint.h>

typedef int64_t ObjectId;
typedef uint32_t Flags;
*/
import "C"

// Go中的类型别名
type ObjectId = int64
type Flags = uint32

// 转换函数
func objectIdToC(id ObjectId) C.ObjectId {
    return C.ObjectId(id)
}

func objectIdFromC(id C.ObjectId) ObjectId {
    return ObjectId(id)
}
```

## 学习清单

- [ ] 理解Go和C类型系统的核心差异
- [ ] 掌握基本数值类型的映射关系
- [ ] 熟悉字符串转换函数及其注意事项
- [ ] 理解数组和切片的转换方法
- [ ] 掌握结构体映射和对齐问题
- [ ] 了解指针在CGO中的使用
- [ ] 学会处理C枚举和宏
- [ ] 掌握类型映射的最佳实践

## 参考资料

- 《Go语言圣经》第13章
- [CGO文档 - 类型映射](https://go.dev/cmd/cgo/#hdr-Type_mappings)
- 《Go语言底层原理剖析》第6章
- [unsafe包文档](https://pkg.go.dev/unsafe)

## 下一步

接下来学习:
- [函数调用](../函数调用/index.md) - 学习如何调用各种C函数
