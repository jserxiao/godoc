# 数据操作

> 学习如何在Go汇编中定义和操作全局变量、字符串、切片和结构体

## 全局变量

### 定义全局变量

```
┌─────────────────────────────────────────────────────────────┐
│                 全局变量定义语法                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  DATA指令: 定义数据                                         │
│  ─────────────────────────────────────────────────────     │
│  DATA symbol+offset(SB)/size, value                         │
│                                                             │
│  symbol: 变量名                                             │
│  offset: 偏移量(用于数组或结构体)                           │
│  size: 数据大小(1, 2, 4, 8字节)                             │
│  value: 初始值                                              │
│                                                             │
│  GLOBL指令: 声明全局变量                                    │
│  ─────────────────────────────────────────────────────     │
│  GLOBL symbol(SB), flags, $size                             │
│                                                             │
│  flags: 变量属性                                            │
│  ├── RODATA: 只读                                           │
│  ├── NOPTR: 不包含指针(GC不需要扫描)                        │
│  ├── DUPOK: 允许重复定义                                    │
│  └── ALIGN: 对齐要求                                        │
│                                                             │
│  size: 总大小                                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 基本类型全局变量

```asm
// 定义整数变量
DATA ·myInt+0(SB)/8, $42         // 初始值为42
GLOBL ·myInt(SB), RODATA, $8     // 只读，8字节

// 定义布尔变量
DATA ·myBool+0(SB)/1, $1         // true = 1
GLOBL ·myBool(SB), RODATA, $1    // 只读，1字节

// 定义浮点数
DATA ·pi+0(SB)/8, $3.141592653589793
GLOBL ·pi(SB), RODATA, $8

// 定义零值变量(未初始化)
GLOBL ·zeroInt(SB), NOPTR, $8    // 自动初始化为0

// Go源码对应:
// var myInt int = 42
// var myBool bool = true
// var pi float64 = 3.141592653589793
// var zeroInt int  // 零值
```

### 数组类型全局变量

```asm
// 定义整数数组
// var arr [5]int = [5]int{1, 2, 3, 4, 5}
DATA ·arr+0(SB)/8, $1
DATA ·arr+8(SB)/8, $2
DATA ·arr+16(SB)/8, $3
DATA ·arr+24(SB)/8, $4
DATA ·arr+32(SB)/8, $5
GLOBL ·arr(SB), RODATA, $40      // 5 * 8 = 40字节

// 访问数组元素
TEXT ·getArrElement(SB), NOSPLIT, $0-16
    MOVQ idx+0(FP), AX           // 索引
    MOVQ ·arr(SB), BX            // 数组地址
    
    // 计算偏移: arr + idx*8
    SHLQ $3, AX                  // AX = idx * 8
    ADDQ BX, AX                  // AX = &arr[idx]
    
    MOVQ (AX), AX                // AX = arr[idx]
    MOVQ AX, ret+8(FP)
    RET

// 定义字节数组
// var bytes [4]byte = [4]byte{'A', 'B', 'C', 'D'}
DATA ·bytes+0(SB)/1, $'A'
DATA ·bytes+1(SB)/1, $'B'
DATA ·bytes+2(SB)/1, $'C'
DATA ·bytes+3(SB)/1, $'D'
GLOBL ·bytes(SB), RODATA, $4
```

### 访问全局变量

```asm
// 读取全局变量
TEXT ·getMyInt(SB), NOSPLIT, $0-8
    MOVQ ·myInt(SB), AX          // 读取
    MOVQ AX, ret+0(FP)
    RET

// 修改全局变量(需要去掉RODATA)
GLOBL ·counter(SB), NOPTR, $8    // 可写
DATA ·counter+0(SB)/8, $0        // 初始值为0

TEXT ·increment(SB), NOSPLIT, $0-8
    MOVQ ·counter(SB), AX        // 读取
    INCQ AX                      // 加1
    MOVQ AX, ·counter(SB)        // 写回
    MOVQ AX, ret+0(FP)
    RET

// 原子操作
TEXT ·atomicIncrement(SB), NOSPLIT, $0-8
    MOVQ $1, AX
    LOCK; XADDQ AX, ·counter(SB) // 原子加
    MOVQ AX, ret+0(FP)
    RET
```

## 字符串类型

### Go字符串内存布局

```
┌─────────────────────────────────────────────────────────────┐
│                  Go字符串结构                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go字符串在内存中的表示:                                    │
│  type string struct {                                       │
│      ptr unsafe.Pointer  // 指向字节数组                    │
│      len int             // 长度                            │
│  }                                                          │
│                                                             │
│  内存布局:                                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Offset │ Content │ Description                      │   │
│  ├────────┼─────────┼──────────────────────────────────┤   │
│  │   0    │   ptr   │ 指向实际字符串数据的指针          │   │
│  │   8    │   len   │ 字符串长度                        │   │
│  └────────┴─────────┴──────────────────────────────────┘   │
│                                                             │
│  示例: s := "Hello"                                         │
│  ┌─────────────┐                                          │
│  │ ptr → "Hello" │                                        │
│  │ len = 5     │                                          │
│  └─────────────┘                                          │
│                                                             │
│  重要特点:                                                  │
│  ├── 字符串是不可变的                                       │
│  ├── len是字节数,不是字符数(UTF-8)                         │
│  └── 字符串可能包含任意字节(包括\0)                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 定义字符串

```asm
// 定义字符串数据
DATA ·strData+0(SB)/8, $"Hello, World!"  // 字符串内容
DATA ·strData+13(SB)/1, $0               // null终止符(可选)
GLOBL ·strData(SB), RODATA, $14

// 定义字符串头
DATA ·myStr+0(SB)/8, $·strData(SB)      // ptr = &strData
DATA ·myStr+8(SB)/8, $13                  // len = 13
GLOBL ·myStr(SB), RODATA, $16

// Go源码对应:
// var myStr string = "Hello, World!"
```

### 字符串操作

```asm
// 获取字符串长度
TEXT ·strLen(SB), NOSPLIT, $0-16
    // 参数: s string (16字节)
    // 返回值: len int (8字节)
    
    MOVQ s_len+8(FP), AX    // 直接读取长度
    MOVQ AX, ret+0(FP)
    RET

// 字符串转字节切片
TEXT ·strToBytes(SB), NOSPLIT, $0-32
    // 输入: s string
    // 输出: b []byte
    
    // 复制ptr和len
    MOVQ s_ptr+0(FP), AX
    MOVQ s_len+8(FP), BX
    
    MOVQ AX, b_ptr+0(FP)
    MOVQ BX, b_len+8(FP)
    MOVQ BX, b_cap+16(FP)   // cap = len
    
    RET

// 连接两个字符串
TEXT ·concat(SB), NOSPLIT, $0-48
    // 输入: s1, s2 string
    // 输出: result string
    // 注意: 这个例子假设有预分配的结果缓冲区
    
    MOVQ s1_ptr+0(FP), SI      // s1的数据
    MOVQ s1_len+8(FP), CX      // s1的长度
    MOVQ s2_ptr+16(FB), DI     // s2的数据
    MOVQ s2_len+24(FB), DX     // s2的长度
    
    // 计算总长度
    ADDQ CX, DX                // DX = s1.len + s2.len
    MOVQ DX, result_len+40(FP) // 设置结果长度
    
    // 假设result_ptr已经指向预分配的缓冲区
    MOVQ result_ptr+32(FP), AX // 目标缓冲区
    
    // 复制s1
    // 使用runtime的memmove
    // 实际实现需要调用memmove
    // 这里简化处理
    
    RET
```

## 切片类型

### Go切片内存布局

```
┌─────────────────────────────────────────────────────────────┐
│                   Go切片结构                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go切片在内存中的表示:                                      │
│  type slice struct {                                        │
│      ptr unsafe.Pointer  // 指向底层数组                    │
│      len int             // 长度                            │
│      cap int             // 容量                            │
│  }                                                          │
│                                                             │
│  内存布局:                                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Offset │ Content │ Description                      │   │
│  ├────────┼─────────┼──────────────────────────────────┤   │
│  │   0    │   ptr   │ 指向底层数组的指针                │   │
│  │   8    │   len   │ 切片长度                          │   │
│  │  16    │   cap   │ 切片容量                          │   │
│  └────────┴─────────┴──────────────────────────────────┘   │
│                                                             │
│  示例: s := make([]int, 5, 10)                              │
│  ┌──────────────┐                                          │
│  │ ptr → array   │                                        │
│  │ len = 5      │                                         │
│  │ cap = 10     │                                         │
│  └──────────────┘                                          │
│                                                             │
│  与字符串的区别:                                            │
│  ├── 切片可修改                                             │
│  ├── 切片有容量概念                                         │
│  └── 切片可能共享底层数组                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 切片操作

```asm
// 获取切片长度和容量
TEXT ·sliceInfo(SB), NOSPLIT, $0-32
    // 输入: s []int
    // 输出: len, cap int
    
    MOVQ s_len+8(FP), AX
    MOVQ s_cap+16(FP), BX
    
    MOVQ AX, len+0(FP)
    MOVQ BX, cap+8(FP)
    RET

// 访问切片元素
TEXT ·getSliceElement(SB), NOSPLIT, $0-32
    // 输入: s []int, idx int
    // 输出: elem int
    
    MOVQ s_ptr+0(FP), BX      // 底层数组指针
    MOVQ idx+24(FP), AX       // 索引
    
    // 边界检查
    CMPQ AX, s_len+8(FP)
    JGE  panic
    
    // 计算地址: ptr + idx*8
    SHLQ $3, AX
    ADDQ BX, AX
    
    MOVQ (AX), AX             // 读取元素
    MOVQ AX, ret+0(FP)
    RET
    
panic:
    // 调用runtime的panic函数
    CALL runtime·panicIndex(SB)
    RET

// 切片切片
TEXT ·subSlice(SB), NOSPLIT, $0-56
    // 输入: s []int, lo, hi int
    // 输出: result []int
    
    MOVQ s_ptr+0(FP), AX      // 原始ptr
    MOVQ s_cap+16(FP), BX     // 原始cap
    MOVQ lo+24(FP), CX        // lo
    MOVQ hi+32(FP), DX        // hi
    
    // 边界检查...省略
    
    // 新ptr = ptr + lo*8
    SHLQ $3, CX
    ADDQ CX, AX
    
    // 新len = hi - lo
    SUBQ lo+24(FP), DX
    
    // 新cap = cap - lo
    MOVQ s_cap+16(FP), BX
    SUBQ lo+24(FP), BX
    
    // 写入结果
    MOVQ AX, ret_ptr+0(FP)
    MOVQ DX, ret_len+8(FP)
    MOVQ BX, ret_cap+16(FP)
    
    RET
```

## 结构体类型

### 结构体内存布局

```
┌─────────────────────────────────────────────────────────────┐
│                 结构体内存布局                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go结构体在内存中的布局:                                    │
│  ├── 字段按声明顺序排列                                     │
│  ├── 每个字段按其大小对齐                                   │
│  ├── 可能有填充字节(padding)                                │
│  └── 整体大小是最大对齐的倍数                               │
│                                                             │
│  示例1: 紧凑结构体                                          │
│  type Point struct {                                        │
│      X int64    // 8字节                                    │
│      Y int64    // 8字节                                    │
│  }                                                          │
│  总大小: 16字节                                             │
│  ┌──────────────────────────────────────┐                  │
│  │  X (8字节)  │  Y (8字节)  │          │                  │
│  └──────────────────────────────────────┘                  │
│                                                             │
│  示例2: 有填充的结构体                                      │
│  type Mixed struct {                                        │
│      A byte     // 1字节                                    │
│      B int64    // 8字节(需要8字节对齐)                     │
│      C byte     // 1字节                                    │
│  }                                                          │
│  总大小: 24字节(不是10字节!)                                │
│  ┌────────────────────────────────────────┐                │
│  │ A(1) │ padding(7) │  B(8)  │ C(1) │ pad(7) │           │
│  └────────────────────────────────────────┘                │
│                                                             │
│  对齐规则:                                                  │
│  ├── 1字节类型: 任意地址                                    │
│  ├── 2字节类型: 2的倍数地址                                 │
│  ├── 4字节类型: 4的倍数地址                                 │
│  ├── 8字节类型: 8的倍数地址                                 │
│  └── 结构体: 最大字段对齐的倍数                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 结构体操作

```asm
// 定义结构体变量
// type Point struct { X, Y int64 }
DATA ·pointX+0(SB)/8, $10
DATA ·pointY+8(SB)/8, $20
GLOBL ·point(SB), RODATA, $16

// 访问结构体字段
TEXT ·getPoint(SB), NOSPLIT, $0-24
    // 输入: p Point
    // 输出: x, y int64
    
    MOVQ p+0(FP), AX      // p.X
    MOVQ p+8(FP), BX      // p.Y
    
    MOVQ AX, x+16(FP)
    MOVQ BX, y+24(FP)
    RET

// 通过指针访问结构体
TEXT ·getPointPtr(SB), NOSPLIT, $0-24
    // 输入: p *Point
    // 输出: x, y int64
    
    MOVQ p+0(FP), BX      // BX = &p
    
    MOVQ 0(BX), AX        // p.X
    MOVQ 8(BX), BX        // p.Y
    
    MOVQ AX, x+8(FP)
    MOVQ BX, y+16(FP)
    RET

// 修改结构体字段
TEXT ·setPoint(SB), NOSPLIT, $0-24
    // 输入: p *Point, x, y int64
    
    MOVQ p+0(FP), BX      // BX = &p
    MOVQ x+8(FP), AX      // x值
    MOVQ y+16(FP), CX     // y值
    
    MOVQ AX, 0(BX)        // p.X = x
    MOVQ CX, 8(BX)        // p.Y = y
    
    RET

// 嵌套结构体
// type Rect struct {
//     Min, Max Point
// }
TEXT ·getRect(SB), NOSPLIT, $0-64
    // 输入: r Rect
    // Rect布局:
    // 0-15:  Min Point
    // 16-31: Max Point
    
    // Min.X, Min.Y
    MOVQ r+0(FP), AX
    MOVQ r+8(FP), BX
    
    // Max.X, Max.Y
    MOVQ r+16(FP), CX
    MOVQ r+24(FP), DX
    
    // ... 使用字段
    RET
```

## 指针类型

### 指针操作

```asm
// 解引用指针
TEXT ·deref(SB), NOSPLIT, $0-16
    // 输入: p *int64
    // 输出: value int64
    
    MOVQ p+0(FP), BX      // BX = p
    MOVQ (BX), AX         // AX = *p
    MOVQ AX, ret+8(FP)
    RET

// 通过指针修改值
TEXT ·setPtr(SB), NOSPLIT, $0-16
    // 输入: p *int64, value int64
    
    MOVQ p+0(FP), BX      // BX = p
    MOVQ value+8(FP), AX  // AX = value
    MOVQ AX, (BX)         // *p = value
    RET

// 指针算术(使用unsafe)
TEXT ·ptrAdd(SB), NOSPLIT, $0-24
    // 输入: p *int64, offset int
    // 输出: result *int64
    
    MOVQ p+0(FP), AX
    MOVQ offset+8(FP), BX
    
    // 计算新指针: p + offset*sizeof(int64)
    SHLQ $3, BX           // BX = offset * 8
    ADDQ BX, AX           // AX = p + offset*8
    
    MOVQ AX, ret+16(FP)
    RET
```

## 学习清单

- [ ] 掌握全局变量的定义和访问方法
- [ ] 理解字符串的内存布局
- [ ] 掌握切片的结构和操作
- [ ] 理解结构体的内存对齐
- [ ] 能够正确访问结构体字段
- [ ] 掌握指针的基本操作
- [ ] 了解类型大小和对齐的重要性

## 参考资料

- [Go汇编指南](https://go.dev/doc/asm)
- 《Go语言底层原理剖析》

## 下一步

接下来学习:
- [控制流](../控制流/index.md) - 学习条件判断、循环和跳转
