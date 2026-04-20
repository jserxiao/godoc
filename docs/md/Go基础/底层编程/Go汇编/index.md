# Go汇编

> Go语言的汇编语言：Plan 9汇编详解
>
> **什么是Go汇编？** Go汇编是一种基于Plan 9汇编语法的低级语言，用于编写与Go程序链接的汇编代码。它不是真正的机器汇编，而是一种"符号汇编"——Go编译器会将它转换为特定CPU架构的真实机器码。
>
> **为什么需要汇编？** 1) 极致性能优化（热点函数手写汇编）；2) 使用特定CPU指令（如SIMD）；3) 实现Go无法表达的操作；4) 理解Go运行时实现。大部分Go程序员不需要写汇编，但理解汇编有助于深入理解Go底层。
>
> **初学者提示：** 学习Go汇编的目的是"读懂"而非"写出"。阅读标准库和运行时的汇编实现，能帮助你理解Go的底层原理。真正需要手写汇编的场景非常罕见。

---

## 目录

- [汇编基础概念](./汇编基础概念/index.md)
- [Plan 9汇编语法](./Plan9汇编语法/index.md)
- [寄存器使用约定](./寄存器约定/index.md)
- [函数定义与调用](./函数定义/index.md)
- [数据操作](./数据操作/index.md)
- [控制流](./控制流/index.md)
- [与Go代码交互](./与Go代码交互/index.md)
- [指令详解](./指令详解/index.md)
- [实际应用案例](./实战案例/index.md)
- [调试与分析](./调试与分析/index.md)

---

## 汇编基础概念

### Go汇编的角色

```
┌─────────────────────────────────────────────────────────────┐
│                    Go汇编在编译中的位置                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go源码 (*.go)                                              │
│       │                                                     │
│       ▼                                                     │
│  Go编译器 ─────────────────────┐                            │
│       │                        │                            │
│       ▼                        ▼                            │
│  SSA中间表示           Go汇编源码 (*.s)                     │
│       │                        │                            │
│       ▼                        ▼                            │
│  机器码生成 ◄─────────── 汇编器                              │
│       │                        │                            │
│       └────────────┬───────────┘                            │
│                    ▼                                        │
│              链接器                                         │
│                    │                                        │
│                    ▼                                        │
│              可执行文件                                     │
│                                                             │
│  Go汇编特点：                                               │
│  - 不是真正的机器汇编                                       │
│  - 是Go编译器的"符号汇编"                                   │
│  - 编译器做寄存器分配和指令选择                              │
│  - 支持多种架构（amd64, arm64等）                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 查看Go生成的汇编

```bash
# 查看Go函数的汇编输出
go build -gcflags="-S" main.go 2>&1 | grep -A 20 "funcName"

# 或使用go tool objdump
go build -o app main.go
go tool objdump -s main.main app

# 或使用go tool compile
go tool compile -S main.go > main.s
```

### Go汇编示例

```go
// add.go
package main

func Add(a, b int) int {
    return a + b
}

func main() {
    result := Add(1, 2)
    println(result)
}
```

```asm
// add_amd64.s (对应架构的汇编文件)
TEXT ·Add(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX    // 读取参数a
    MOVQ b+8(FP), BX    // 读取参数b
    ADDQ BX, AX         // AX = AX + BX
    MOVQ AX, ret+16(FP) // 写入返回值
    RET                 // 返回
```

---

## Plan 9汇编语法

### 基本语法规则

```
┌─────────────────────────────────────────────────────────────┐
│                    Plan 9汇编语法                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  指令格式:                                                  │
│  操作码  源操作数, 目标操作数                                │
│                                                             │
│  示例:                                                      │
│  MOVQ  $1, AX      // AX = 1                               │
│  ADDQ  BX, AX      // AX = AX + BX                         │
│  MOVQ  AX, 8(SP)   // *(SP+8) = AX                         │
│                                                             │
│  注释: 以 // 开始                                           │
│                                                             │
│  常量前缀:                                                  │
│  $    立即数 (如 $1, $0xFF)                                 │
│  ·    当前包的符号 (如 ·Add)                                │
│                                                             │
│  伪寄存器:                                                  │
│  SB   Static Base - 静态基址（全局符号）                    │
│  SP   Stack Pointer - 栈指针                                │
│  FP   Frame Pointer - 帧指针（函数参数和返回值）            │
│  PC   Program Counter - 程序计数器                         │
│                                                             │
│  操作数大小后缀:                                            │
│  B    Byte (1字节)                                         │
│  W    Word (2字节)                                         │
│  L    Long (4字节)                                         │
│  Q    Quadword (8字节)                                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 指令大小后缀

```asm
// amd64架构
MOVB    // Move Byte (8位)
MOVW    // Move Word (16位)
MOVL    // Move Long (32位)
MOVQ    // Move Quadword (64位)

// 示例
MOVB $0xFF, AL       // 移动8位
MOVW $0xFFFF, AX     // 移动16位
MOVL $0xFFFFFFFF, EAX // 移动32位
MOVQ $0xFFFFFFFFFFFFFFFF, RAX // 移动64位

// 运算指令同样有大小后缀
ADDB, ADDW, ADDL, ADDQ
SUBB, SUBW, SUBL, SUBQ
```

### 常用指令分类

```
┌─────────────────────────────────────────────────────────────┐
│                     常用汇编指令                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  数据移动:                                                  │
│  MOVQ  src, dst    // dst = src                            │
│  LEAQ  addr, dst   // dst = addr（加载有效地址）           │
│                                                             │
│  算术运算:                                                  │
│  ADDQ  src, dst    // dst += src                           │
│  SUBQ  src, dst    // dst -= src                           │
│  IMULQ src, dst    // dst *= src                           │
│  IDIVQ src         // AX = AX / src, DX = AX % src         │
│  INCQ  dst         // dst++                                │
│  DECQ  dst         // dst--                                │
│  NEGQ  dst         // dst = -dst                           │
│                                                             │
│  位运算:                                                    │
│  ANDQ  src, dst    // dst &= src                           │
│  ORQ   src, dst    // dst |= src                           │
│  XORQ  src, dst    // dst ^= src                           │
│  SHLQ  n, dst      // dst <<= n                            │
│  SHRQ  n, dst      // dst >>= n (无符号)                   │
│  SARQ  n, dst      // dst >>= n (有符号)                   │
│                                                             │
│  比较与跳转:                                                │
│  CMPQ  a, b        // 比较a和b，设置标志位                  │
│  JMP   label       // 无条件跳转                            │
│  JE/JZ label       // 相等/零时跳转                         │
│  JNE/JNZ label     // 不等/非零时跳转                       │
│  JL/JLE label      // 小于/小于等于                        │
│  JG/JGE label      // 大于/大于等于                        │
│                                                             │
│  栈操作:                                                    │
│  PUSHQ src        // SP -= 8, *SP = src                    │
│  POPQ  dst        // dst = *SP, SP += 8                    │
│                                                             │
│  函数调用:                                                  │
│  CALL  func       // 调用函数                               │
│  RET              // 返回                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 寄存器使用约定

### amd64寄存器

```
┌─────────────────────────────────────────────────────────────┐
│                    amd64 寄存器约定                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  通用寄存器:                                                │
│  AX, BX, CX, DX    // 通用，函数返回值在AX                  │
│  SI, DI, BP, SP    // 源索引、目标索引、基址、栈指针        │
│  R8-R15            // 额外通用寄存器                        │
│                                                             │
│  Go汇编中的伪寄存器:                                        │
│  SB   Static Base  // 全局符号基址                         │
│  FP   Frame Pointer // 函数帧指针                          │
│  SP   Stack Pointer // 栈指针（虚拟）                       │
│  PC   Program Counter // 程序计数器                        │
│                                                             │
│  Go汇编中的真实寄存器:                                      │
│  AX, BX, CX, DX, SI, DI, BP, R8-R15                        │
│                                                             │
│  注意：                                                     │
│  - SP在Go汇编中是虚拟寄存器，指向函数栈帧顶部              │
│  - 真实的硬件SP通过偏移访问                                 │
│  - BP用于帧指针，函数返回后恢复                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 寄存器使用约定

```asm
// Go函数调用约定 (amd64)
// 参数通过栈传递
// 返回值通过栈返回
// AX寄存器用于返回值（某些情况）

// 函数调用时寄存器保存规则:
// - 调用者保存: AX, BX, CX, DX, SI, DI, R8-R11
// - 被调用者保存: BP, R12-R15
// - SP总是恢复

TEXT ·example(SB), NOSPLIT, $0-16
    // 可以自由使用 AX, BX, CX, DX
    // 如果需要使用 BP，必须保存和恢复
    MOVQ BP, -8(SP)    // 保存 BP
    LEAQ -8(SP), BP    // 设置新的 BP
    
    // 函数体
    
    MOVQ 8(BP), BP     // 恢复 BP
    RET
```

### arm64寄存器

```asm
// arm64架构的Go汇编使用不同的寄存器名

// 通用寄存器: R0-R30
// R0  = 函数返回值
// R19-R28 = 被调用者保存
// R29 = 帧指针 (FP)
// R30 = 链接寄存器 (LR)

// 伪寄存器: SB, FP, SP, PC (与amd64相同)

// 示例
TEXT ·Add(SB), NOSPLIT, $0-24
    MOVD a+0(FP), R0
    MOVD b+8(FP), R1
    ADD  R1, R0
    MOVD R0, ret+16(FP)
    RET
```

---

## 函数定义与调用

### 函数声明语法

```asm
// 语法
TEXT symbol(SB), flags, $framesize-argsize

// symbol: 函数名，·表示当前包
// SB: Static Base，表示符号地址
// flags: 函数标志
// framesize: 栈帧大小（本地变量 + 调用其他函数的参数）
// argsize: 参数和返回值总大小

// 示例
TEXT ·Add(SB), NOSPLIT, $0-24
    // NOSPLIT: 不需要栈分裂检查（函数不调用其他函数或栈帧很小）
    // $0: 栈帧大小为0
    // -24: 参数和返回值共24字节 (2*8 参数 + 1*8 返回值)
```

### 函数标志

```
┌─────────────────────────────────────────────────────────────┐
│                     函数标志说明                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  NOSPLIT     不需要栈分裂检查                               │
│              - 函数不调用其他函数，或                        │
│              - 栈帧很小且能证明不会溢出                      │
│              - 叶子函数通常使用                              │
│                                                             │
│ WRAPPER     包装函数，不导致栈分裂                          │
│              - 用于包装调用                                  │
│                                                             │
│  NEEDCTXT   需要上下文                                      │
│              - 函数使用闭包上下文                            │
│                                                             │
│  TLSBSS     在TLS中分配                                     │
│              - 用于线程本地存储                              │
│                                                             │
│  NOFRAME    不设置帧指针                                    │
│              - 叶子函数优化                                  │
│                                                             │
│  ABI0       使用Go ABI (默认)                              │
│  ABIInternal 使用内部ABI                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 参数访问

```asm
// 函数签名: func Add(a, b int) int
// 参数布局:
// a: FP+0  (8字节)
// b: FP+8  (8字节)
// ret: FP+16 (8字节)

TEXT ·Add(SB), NOSPLIT, $0-24
    // 使用命名参数访问
    MOVQ a+0(FP), AX    // AX = a
    MOVQ b+8(FP), BX    // BX = b
    ADDQ BX, AX         // AX = a + b
    MOVQ AX, ret+16(FP) // 返回值 = AX
    RET

// 另一种写法（使用中间变量）
TEXT ·Add(SB), NOSPLIT, $0-24
    MOVQ (FP), AX       // AX = 第一个参数 a
    MOVQ 8(FP), BX      // BX = 第二个参数 b
    ADDQ BX, AX
    MOVQ AX, 16(FP)     // 返回值
    RET
```

### 多返回值

```asm
// 函数签名: func DivMod(a, b int) (div, mod int)
// 布局:
// a:      FP+0  (8字节)
// b:      FP+8  (8字节)
// div:    FP+16 (8字节)
// mod:    FP+24 (8字节)
// 总大小: 32字节

TEXT ·DivMod(SB), NOSPLIT, $0-32
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    CQ                  // 扩展符号，DX:AX = AX
    IDIVQ BX            // AX = AX / BX, DX = AX % BX
    MOVQ AX, div+16(FP)
    MOVQ DX, mod+24(FP)
    RET
```

### 调用其他函数

```asm
// 调用Go函数
TEXT ·callOther(SB), NOSPLIT, $16-8
    // 准备参数
    MOVQ $1, 8(SP)      // 参数1
    MOVQ $2, 16(SP)     // 参数2
    
    // 调用函数
    CALL ·Add(SB)
    
    // 获取返回值（返回值在栈顶）
    MOVQ 24(SP), AX
    
    // 使用返回值
    MOVQ AX, ret+0(FP)
    RET

// 调用需要栈分裂检查的函数
TEXT ·callWithSplit(SB), $32-8
    // 栈分裂检查会自动插入
    MOVQ $1, 8(SP)
    CALL ·someFunction(SB)
    MOVQ 16(SP), AX
    MOVQ AX, ret+0(FP)
    RET
```

---

## 数据操作

### 全局变量

```asm
// Go: var myVar int
// 汇编中声明
DATA ·myVar+0(SB)/8, $42    // 初始值 42
GLOBL ·myVar(SB), RODATA, $8 // 只读，8字节

// 读写全局变量
TEXT ·getMyVar(SB), NOSPLIT, $0-8
    MOVQ ·myVar(SB), AX
    MOVQ AX, ret+0(FP)
    RET

TEXT ·setMyVar(SB), NOSPLIT, $0-8
    MOVQ val+0(FP), AX
    MOVQ AX, ·myVar(SB)
    RET
```

### 字符串和切片

```asm
// Go字符串结构: {ptr, len}
// Go切片结构: {ptr, len, cap}

// 定义字符串
DATA ·strData+0(SB)/8, $"hello"  // 字符串数据
DATA ·strData+5(SB)/1, $0        // null终止符
GLOBL ·strData(SB), RODATA, $6

DATA ·strPtr+0(SB)/8, $·strData(SB)
DATA ·strLen+8(SB)/8, $5
GLOBL ·myStr(SB), NOPTR, $16     // 字符串头：ptr + len

// 返回字符串
TEXT ·getStr(SB), NOSPLIT, $0-16
    MOVQ ·strPtr(SB), AX
    MOVQ AX, ptr+0(FP)
    MOVQ ·strLen(SB), AX
    MOVQ AX, len+8(FP)
    RET
```

### 结构体

```asm
// Go: type Point struct { X, Y int }
// 大小: 16字节

// 访问结构体字段
TEXT ·getX(SB), NOSPLIT, $0-24
    // 参数: p Point (16字节)
    MOVQ p+0(FP), AX   // p.X
    MOVQ p+8(FP), BX   // p.Y
    ADDQ BX, AX
    MOVQ AX, ret+16(FP)
    RET

// 返回结构体
TEXT ·newPoint(SB), NOSPLIT, $0-24
    MOVQ $1, ret+0(FP)  // X = 1
    MOVQ $2, ret+8(FP)  // Y = 2
    RET
```

---

## 控制流

### 条件跳转

```asm
// if-else 示例
// Go: func max(a, b int) int
TEXT ·max(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    
    CMPQ AX, BX        // 比较 a 和 b
    JGT   aGreater     // a > b 跳转
    
    // b >= a
    MOVQ BX, ret+16(FP)
    RET
    
aGreater:
    MOVQ AX, ret+16(FP)
    RET

// 使用条件移动（无分支，更快）
TEXT ·maxBranchless(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    
    CMPQ AX, BX
    CMOVQGT AX, BX     // 如果 AX > BX，BX = AX
    
    MOVQ BX, ret+16(FP)
    RET
```

### 循环

```asm
// for 循环示例
// Go: func sum(n int) int
TEXT ·sum(SB), NOSPLIT, $0-16
    MOVQ n+0(FP), CX    // CX = n (计数器)
    XORQ AX, AX         // AX = 0 (累加器)
    
loop:
    TESTQ CX, CX        // 测试 CX == 0
    JZ    done          // 如果为0，跳出
    
    ADDQ CX, AX         // AX += CX
    DECQ CX             // CX--
    JMP   loop
    
done:
    MOVQ AX, ret+8(FP)
    RET

// 另一种循环写法
TEXT ·sum2(SB), NOSPLIT, $0-16
    MOVQ n+0(FP), CX
    XORQ AX, AX
    
    INCQ CX             // 先加1，配合DECQ
loop:
    DECQ CX
    JZ    done
    ADDQ CX, AX
    JMP   loop
    
done:
    MOVQ AX, ret+8(FP)
    RET
```

### Switch

```asm
// switch 示例 (使用跳转表)
TEXT ·switchDemo(SB), NOSPLIT, $0-16
    MOVQ val+0(FP), AX
    
    CMPQ AX, $0
    JE    case0
    CMPQ AX, $1
    JE    case1
    CMPQ AX, $2
    JE    case2
    JMP   default
    
case0:
    MOVQ $10, ret+8(FP)
    RET
case1:
    MOVQ $20, ret+8(FP)
    RET
case2:
    MOVQ $30, ret+8(FP)
    RET
default:
    MOVQ $-1, ret+8(FP)
    RET
```

---

## 与Go代码交互

### 从Go调用汇编函数

```go
// add.go
package main

// 声明汇编函数（无函数体）
func Add(a, b int) int
func Mul(a, b int) int

func main() {
    println(Add(1, 2))  // 3
    println(Mul(3, 4))  // 12
}
```

```asm
// add_amd64.s
#include "textflag.h"

TEXT ·Add(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    ADDQ BX, AX
    MOVQ AX, ret+16(FP)
    RET

TEXT ·Mul(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    IMULQ BX, AX
    MOVQ AX, ret+16(FP)
    RET
```

### 从汇编调用Go函数

```asm
// 调用Go函数需要遵守Go ABI
TEXT ·callGoFunc(SB), NOSPLIT, $16-8
    // 准备参数
    MOVQ $10, 8(SP)
    MOVQ $20, 16(SP)
    
    // 调用Go函数
    CALL ·Add(SB)
    
    // 获取返回值
    MOVQ 24(SP), AX
    MOVQ AX, ret+0(FP)
    RET
```

### 导出汇编函数

```asm
// 导出给C调用的函数
TEXT ·ExportedFunc(SB), NOSPLIT, $0
    // 函数实现
    RET

// 在Go中使用 //export 注释
```

```go
// export.go
package main

import "C"

//export ExportedFunc
func ExportedFunc() {
    // Go实现
}
```

---

## 实际应用案例

### SIMD优化示例

```asm
// 使用AVX2进行向量加法
// 需要检查CPU是否支持AVX2

#include "textflag.h"

// func addVectorsAVX2(a, b, result []float64)
// 使用AVX2一次处理4个float64
TEXT ·addVectorsAVX2(SB), NOSPLIT, $0-72
    MOVQ a_data+0(FP), SI
    MOVQ b_data+24(FP), DI
    MOVQ result_data+48(FP), DX
    MOVQ a_len+8(FP), CX
    SHRQ $2, CX          // CX = len / 4
    
loop:
    TESTQ CX, CX
    JZ    done
    
    VMOVDQU (SI), Y0     // 加载4个float64
    VMOVDQU (DI), Y1
    VADDPD  Y0, Y1, Y2   // 向量加法
    VMOVDQU Y2, (DX)     // 存储结果
    
    ADDQ $32, SI         // 移动指针 (4 * 8字节)
    ADDQ $32, DI
    ADDQ $32, DX
    DECQ CX
    JMP  loop
    
done:
    VZEROUPPER           // 清理YMM寄存器
    RET
```

### 原子操作

```asm
// 原子加法
TEXT ·atomicAdd(SB), NOSPLIT, $0-16
    MOVQ ptr+0(FP), BX
    MOVQ delta+8(FP), AX
    LOCK; XADDQ AX, (BX)  // 原子加法，AX返回旧值
    ADDQ AX, BX           // 计算新值
    MOVQ BX, ret+0(FP)
    RET

// 比较并交换
TEXT ·cas(SB), NOSPLIT, $0-17
    MOVQ ptr+0(FP), DI
    MOVQ old+8(FP), AX
    MOVQ new+16(FP), BX
    LOCK; CMPXCHGQ BX, (DI)
    SETEQ ret+24(FP)      // 设置返回值
    RET
```

### 快速哈希

```asm
// 简单的哈希函数
TEXT ·hash(SB), NOSPLIT, $0-32
    MOVQ data+0(FP), SI    // 数据指针
    MOVQ len+8(FP), CX     // 数据长度
    MOVQ $0, AX            // 初始哈希值
    
loop:
    TESTQ CX, CX
    JZ    done
    
    MOVBQZX (SI), BX       // 读取一个字节
    IMULQ $31, AX
    ADDQ BX, AX
    
    INCQ SI
    DECQ CX
    JMP  loop
    
done:
    MOVQ AX, ret+16(FP)
    RET
```

---

## 调试与分析

### 查看编译输出

```bash
# 查看Go源码编译后的汇编
go build -gcflags="-S" -o /dev/null main.go 2>&1 | less

# 查看特定函数
go build -gcflags="-S" -o /dev/null main.go 2>&1 | grep -A 50 "main.add"

# 使用objdump查看可执行文件
go build -o app main.go
go tool objdump -s main app

# 使用go tool compile
go tool compile -S main.go
```

### 反汇编技巧

```bash
# 生成汇编文件
go tool compile -S main.go > main.s

# 查看符号表
go tool nm app

# 查看特定符号
go tool nm app | grep main

# 使用GDB调试
go build -gcflags="-N -l" -o app main.go
gdb ./app
(gdb) break main.main
(gdb) run
(gdb) disassemble
```

### 性能分析

```bash
# 使用pprof分析
go test -bench=. -cpuprofile=cpu.prof
go tool pprof cpu.prof

# 查看汇编级别的热点
(pprof) weblist funcName

# 使用perf (Linux)
perf record ./app
perf report
```

### 常见问题调试

```asm
// 调试技巧：使用打印

// 方法1：调用Go的print
TEXT ·debug(SB), NOSPLIT, $16-8
    MOVQ val+0(FP), AX
    
    // 打印值
    MOVQ AX, 8(SP)
    CALL runtime·printint(SB)
    CALL runtime·printnl(SB)
    
    RET

// 方法2：设置断点
TEXT ·debug(SB), NOSPLIT, $0-8
    MOVQ val+0(FP), AX
    NOP  // 在这里设置断点
    RET
```

---

## 学习清单

- [ ] 理解Go汇编在编译流程中的位置
- [ ] 掌握Plan 9汇编的基本语法
- [ ] 理解伪寄存器(SB, FP, SP, PC)的含义
- [ ] 掌握函数定义和参数访问
- [ ] 理解寄存器使用约定
- [ ] 掌握基本的控制流实现
- [ ] 能够读懂标准库的汇编代码
- [ ] 了解SIMD等高级优化技术

---

## 参考资料

- 《Go语言圣经》第十三章
- [Go汇编指南](https://go.dev/doc/asm)
- [Plan 9汇编手册](https://9p.io/sys/doc/asm.html)
- [Go内部机制](https://github.com/teh-cmc/go-internals)
- [Go标准库汇编代码](https://go.dev/src/runtime/)
