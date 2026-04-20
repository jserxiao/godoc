# Plan 9汇编语法

> 掌握Plan 9汇编的基本语法规则，理解Go汇编的表达方式

## Plan 9汇编简介

Plan 9汇编是贝尔实验室Plan 9操作系统使用的汇编语法。Go语言继承了这一传统,使用Plan 9汇编作为其汇编语言的基础。

### 为什么叫Plan 9?

```
┌─────────────────────────────────────────────────────────────┐
│                   Plan 9的历史渊源                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1980年代,贝尔实验室                                        │
│  ├── Unix的诞生地                                           │
│  ├── Ken Thompson, Rob Pike, Russ Cox等Go创始人             │
│  └── 开发了Plan 9操作系统                                   │
│                                                             │
│  Plan 9的设计理念:                                          │
│  ├── 一切皆文件                                             │
│  ├── 简洁优雅                                               │
│  └── 跨平台设计                                             │
│                                                             │
│  Plan 9汇编的特点:                                          │
│  ├── 操作码有大小后缀(MOVQ, MOVL等)                         │
│  ├── 操作数顺序: 源, 目标                                   │
│  ├── 支持伪寄存器(SB, FP, SP, PC)                          │
│  └── 适合编译器生成                                         │
│                                                             │
│  Go继承Plan 9汇编的原因:                                    │
│  ├── 创始人来自Bell Labs                                    │
│  ├── 跨平台支持良好                                         │
│  └── 与编译器集成方便                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 基本语法规则

### 指令格式

```
┌─────────────────────────────────────────────────────────────┐
│                   Plan 9汇编指令格式                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  基本格式:                                                  │
│  操作码  源操作数, 目标操作数                                │
│                                                             │
│  示例与解释:                                                │
│  ─────────────────────────────────────────────────────     │
│  MOVQ  $1, AX       // AX = 1 (立即数)                     │
│  MOVQ  BX, AX       // AX = BX (寄存器)                    │
│  MOVQ  (BX), AX     // AX = *BX (内存)                     │
│  MOVQ  8(BX), AX    // AX = *(BX+8) (内存偏移)             │
│  MOVQ  AX, (BX)     // *BX = AX (写入内存)                 │
│                                                             │
│  理解技巧: 把它当作赋值语句                                 │
│  目标操作数 = 源操作数                                      │
│                                                             │
│  与其他汇编的对比:                                          │
│  ─────────────────────────────────────────────────────     │
│  Plan 9:    MOVQ  $1, AX      // 目标在前                  │
│  Intel:     mov   rax, 1      // 目标在后                  │
│  AT&T:      mov   $1, %rax    // 目标在后                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 注释

```asm
// 单行注释
// 以 // 开始，直到行尾

TEXT ·example(SB), NOSPLIT, $0-8
    MOVQ $1, AX    // 这是注释
    RET

/* 
   Go汇编不支持多行注释
   请使用多个单行注释
*/
```

## 数据类型与大小后缀

### 完整的大小后缀表

```
┌─────────────────────────────────────────────────────────────┐
│                   指令大小后缀详解                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  后缀   名称         大小    C类型对应      Go类型对应      │
│  ──────────────────────────────────────────────────────    │
│  B      Byte         1字节   char/uint8    byte/int8       │
│  W      Word         2字节   short/uint16  int16/uint16    │
│  L      Long         4字节   int/uint32    int32/uint32    │
│  Q      Quadword     8字节   long/uint64   int64/uint64    │
│  D      Double       8字节   double        float64         │
│  S      Single       4字节   float         float32         │
│                                                             │
│  使用示例:                                                  │
│  ─────────────────────────────────────────────────────     │
│  MOVB $0xFF, AL        // 移动8位                          │
│  MOVW $0xFFFF, AX      // 移动16位                         │
│  MOVL $0xFFFFFFFF, EAX // 移动32位                         │
│  MOVQ $0x123456789, RAX// 移动64位                         │
│                                                             │
│  运算指令同样有大小后缀:                                    │
│  ─────────────────────────────────────────────────────     │
│  ADDB, ADDW, ADDL, ADDQ   // 加法                          │
│  SUBB, SUBW, SUBL, SUBQ   // 减法                          │
│  IMULB, IMULW, IMULL, IMULQ // 有符号乘法                  │
│                                                             │
│  注意:                                                      │
│  - amd64架构默认使用Q后缀(64位)                            │
│  - arm64架构使用类似的后缀                                  │
│  - 选择正确的后缀可以避免数据截断                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 不同数据类型的操作

```asm
// 字节操作 (8位)
MOVB $65, AL          // AL = 'A' (ASCII码)
MOVB BL, CL           // CL = BL

// 字操作 (16位)
MOVW $1000, AX        // AX = 1000
ADDW $100, AX         // AX += 100

// 长字操作 (32位)
MOVL $0xFFFFFFFF, EAX // EAX = -1 (有符号) 或 4294967295 (无符号)
ADDL EBX, EAX         // EAX += EBX

// 四字操作 (64位) - amd64最常用
MOVQ $123456789, AX   // AX = 123456789
ADDQ BX, AX           // AX += BX

// 浮点数操作
MOVSS $(1.5), X0      // 单精度浮点数
MOVSD $(3.14159), X0  // 双精度浮点数
ADDSD X1, X0          // X0 += X1 (双精度)
```

## 立即数与常量

### 立即数表示法

```asm
// 立即数使用 $ 前缀
MOVQ $0, AX           // AX = 0
MOVQ $1, AX           // AX = 1
MOVQ $-1, AX          // AX = -1

// 十六进制
MOVQ $0xFF, AX        // AX = 255
MOVQ $0xDEADBEEF, AX  // AX = 3735928559

// 二进制 (Go 1.16+)
MOVQ $(1<<10), AX     // AX = 1024

// 字符
MOVQ $'A', AX         // AX = 65

// 地址常量
MOVQ $main·Add(SB), AX // 加载函数地址
```

### 常量定义

```asm
// 使用 = 定义常量(汇编时常量)
N = 10
SIZE = 100

TEXT ·example(SB), NOSPLIT, $0-8
    MOVQ $N, AX         // AX = 10
    MOVQ $SIZE, BX      // BX = 100
    RET

// 使用 DATA 和 GLOBL 定义全局变量
DATA ·myInt+0(SB)/8, $42     // 定义8字节整数，值为42
GLOBL ·myInt(SB), RODATA, $8 // 声明为只读全局变量，8字节
```

## 伪寄存器详解

### 四大伪寄存器

```
┌─────────────────────────────────────────────────────────────┐
│                    Go汇编伪寄存器                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  SB (Static Base) - 静态基址                                │
│  ─────────────────────────────────────────────────────     │
│  作用: 全局符号(函数、变量)的地址                           │
│  用法:                                                      │
│  ├── ·Func(SB)     函数地址                                │
│  ├── ·var(SB)      全局变量地址                            │
│  └── main·Func(SB) 完整限定名                              │
│                                                             │
│  FP (Frame Pointer) - 帧指针                                │
│  ─────────────────────────────────────────────────────     │
│  作用: 访问函数参数和返回值                                 │
│  用法:                                                      │
│  ├── arg+0(FP)     第一个参数                              │
│  ├── arg+8(FP)     第二个参数(假设8字节)                   │
│  └── ret+16(FP)    返回值                                  │
│                                                             │
│  SP (Stack Pointer) - 栈指针                                │
│  ─────────────────────────────────────────────────────     │
│  作用: 访问本地变量和临时空间                               │
│  用法:                                                      │
│  ├── 0(SP)         栈顶                                   │
│  ├── 8(SP)         栈顶+8                                 │
│  └── 使用负偏移访问本地变量                                 │
│  注意: 这里的SP是虚拟的，真实SP需要特殊处理                 │
│                                                             │
│  PC (Program Counter) - 程序计数器                         │
│  ─────────────────────────────────────────────────────     │
│  作用: 当前指令地址(主要用于跳转)                           │
│  用法:                                                      │
│  ├── JMP label     跳转到标签                              │
│  └── PC用于内部实现，较少直接使用                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### SB详解

```asm
// SB用于访问全局符号

// 1. 函数地址
TEXT ·add(SB), NOSPLIT, $0-24
    // 调用另一个函数
    CALL ·otherFunc(SB)
    RET

// 2. 全局变量访问
DATA ·globalVar+0(SB)/8, $100
GLOBL ·globalVar(SB), NOPTR, $8

TEXT ·getGlobal(SB), NOSPLIT, $0-8
    MOVQ ·globalVar(SB), AX   // 读取全局变量
    MOVQ AX, ret+0(FP)
    RET

// 3. 包名限定
TEXT main·init(SB), NOSPLIT, $0-0
    // main包的init函数
    RET

// · 表示当前包，可以省略包名
// ·add(SB) 等价于 currentPackage·add(SB)
```

### FP详解

```asm
// FP用于访问函数参数和返回值

// 函数签名: func add(a, b int) int
// 内存布局:
// ┌──────────┐
// │   ret    │ FP+16 (返回值，8字节)
// ├──────────┤
// │    b     │ FP+8  (第二个参数，8字节)
// ├──────────┤
// │    a     │ FP+0  (第一个参数，8字节)
// └──────────┘

TEXT ·add(SB), NOSPLIT, $0-24
    // 读取参数(推荐使用命名方式)
    MOVQ a+0(FP), AX    // AX = a
    MOVQ b+8(FP), BX    // BX = b
    
    // 计算
    ADDQ BX, AX
    
    // 写入返回值
    MOVQ AX, ret+16(FP)
    RET

// 多返回值示例
// 函数签名: func divmod(a, b int) (div, mod int)
TEXT ·divmod(SB), NOSPLIT, $0-32
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    
    // 执行除法
    CQ                  // 扩展AX到DX:AX
    IDIVQ BX            // AX = AX/BX, DX = AX%BX
    
    // 写入返回值
    MOVQ AX, div+16(FP)
    MOVQ DX, mod+24(FP)
    RET
```

### SP详解

```asm
// SP用于访问本地变量和临时空间

TEXT ·example(SB), NOSPLIT, $16-8
    // $16 表示在栈上分配16字节本地空间
    // 这16字节通过SP访问
    
    // 保存寄存器
    MOVQ BP, 0(SP)      // 保存旧的BP
    LEAQ 0(SP), BP      // 设置新的BP
    
    // 使用本地变量
    MOVQ $10, 8(SP)     // 本地变量1 = 10
    MOVQ $20, 16(SP)    // 本地变量2 = 20
    
    // 恢复寄存器
    MOVQ 0(SP), BP
    RET

// 注意: 在Go汇编中，SP是虚拟寄存器
// 真实的硬件SP通过特殊语法访问
TEXT ·realSP(SB), NOSPLIT, $0-0
    // 使用硬件SP
    SUBQ $16, SP        // 分配栈空间(使用真实SP)
    MOVQ $42, 0(SP)
    ADDQ $16, SP        // 恢复栈
    RET
```

## 内存寻址模式

### 完整的寻址模式

```
┌─────────────────────────────────────────────────────────────┐
│                   Go汇编寻址模式                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 立即数寻址                                              │
│     MOVQ $1, AX            // AX = 1                       │
│                                                             │
│  2. 寄存器寻址                                              │
│     MOVQ BX, AX            // AX = BX                      │
│                                                             │
│  3. 直接寻址(内存地址)                                      │
│     MOVQ ·var(SB), AX      // AX = var                     │
│                                                             │
│  4. 寄存器间接寻址                                          │
│     MOVQ (BX), AX          // AX = *BX                     │
│                                                             │
│  5. 寄存器偏移寻址                                          │
│     MOVQ 8(BX), AX         // AX = *(BX+8)                 │
│                                                             │
│  6. 基址+索引寻址                                           │
│     MOVQ (BX)(SI*1), AX    // AX = *(BX+SI)                │
│                                                             │
│  7. 基址+索引+偏移                                          │
│     MOVQ 8(BX)(SI*4), AX   // AX = *(BX+SI*4+8)            │
│                                                             │
│  实际应用示例:                                              │
│  ─────────────────────────────────────────────────────     │
│  // 遍历数组                                                │
│  MOVQ $0, SI              // i = 0                         │
│ loop:                                                      │
│  MOVQ (BX)(SI*8), AX      // AX = arr[i]                   │
│  // 处理AX...                                              │
│  INCQ SI                  // i++                           │
│  CMPQ SI, CX              // i < len?                      │
│  JL loop                                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 常用指令详解

### 数据移动指令

```asm
// MOV系列: 数据移动
MOVQ  src, dst    // dst = src (普通移动)
MOVB  src, dst    // 8位移动
MOVW  src, dst    // 16位移动
MOVL  src, dst    // 32位移动

// LEA: 加载有效地址
LEAQ addr, dst    // dst = &addr
LEAQ 8(BX), AX    // AX = BX + 8 (不访问内存)

// 条件移动
CMOVQEQ src, dst  // 如果相等，dst = src
CMOVQNE src, dst  // 如果不等，dst = src
CMOVQGT src, dst  // 如果大于，dst = src

// 示例
TEXT ·max(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    
    CMPQ AX, BX
    CMOVQGT AX, BX    // 如果AX > BX, BX = AX
    
    MOVQ BX, ret+16(FP)
    RET
```

### 算术运算指令

```asm
// 加法
ADDQ src, dst    // dst += src
ADCQ src, dst    // dst += src + CF (带进位)

// 减法
SUBQ src, dst    // dst -= src
SBBQ src, dst    // dst -= src + CF (带借位)

// 乘法
IMULQ src, dst   // dst *= src (有符号)
MULQ src         // DX:AX = AX * src (无符号)

// 除法
IDIVQ src        // AX = DX:AX / src, DX = DX:AX % src (有符号)
DIVQ src         // AX = DX:AX / src, DX = DX:AX % src (无符号)

// 自增自减
INCQ dst         // dst++
DECQ dst         // dst--

// 取负
NEGQ dst         // dst = -dst

// 示例: 乘法
TEXT ·mul(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    IMULQ BX, AX           // AX = a * b
    MOVQ AX, ret+16(FP)
    RET
```

### 逻辑运算指令

```asm
// 与
ANDQ src, dst    // dst &= src
ANDQ $0xFF, AX   // AX &= 0xFF (掩码)

// 或
ORQ src, dst     // dst |= src
ORQ $1, AX       // AX |= 1 (设置位)

// 异或
XORQ src, dst    // dst ^= src
XORQ AX, AX      // AX = 0 (常用技巧)

// 非
NOTQ dst         // dst = ~dst

// 测试(设置标志位但不修改值)
TESTQ src, dst   // 计算src & dst，设置标志位
TESTQ AX, AX     // 测试AX是否为0

// 位操作
SHLQ n, dst      // dst <<= n (左移)
SHRQ n, dst      // dst >>= n (无符号右移)
SARQ n, dst      // dst >>= n (有符号右移)

// 示例: 位操作
TEXT ·power2(SB), NOSPLIT, $0-16
    MOVQ n+0(FP), AX
    MOVQ $1, BX
    SHLQ AX, BX           // BX = 1 << n = 2^n
    MOVQ BX, ret+8(FP)
    RET
```

### 比较与跳转指令

```asm
// 比较
CMPQ a, b        // 比较a和b，设置标志位

// 无条件跳转
JMP label        // 跳转到label
JMP *AX          // 跳转到AX存储的地址

// 条件跳转(根据CMP结果)
JE  label        // 相等 (a == b)
JNE label        // 不等 (a != b)
JL  label        // 小于 (a < b, 有符号)
JLE label        // 小于等于 (a <= b, 有符号)
JG  label        // 大于 (a > b, 有符号)
JGE label        // 大于等于 (a >= b, 有符号)
JB  label        // 小于 (a < b, 无符号)
JBE label        // 小于等于 (a <= b, 无符号)
JA  label        // 大于 (a > b, 无符号)
JAE label        // 大于等于 (a >= b, 无符号)

// 特殊条件跳转
JZ  label        // 零标志 (ZF=1)
JNZ label        // 非零 (ZF=0)
JS  label        // 负数 (SF=1)
JNS label        // 非负 (SF=0)

// 示例: 条件判断
TEXT ·max(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    
    CMPQ AX, BX
    JG  a_greater
    
    // b >= a
    MOVQ BX, ret+16(FP)
    RET
    
a_greater:
    MOVQ AX, ret+16(FP)
    RET
```

## 栈操作指令

```asm
// PUSH/POP (使用真实SP)
PUSHQ src        // SP -= 8; *SP = src
POPQ  dst        // dst = *SP; SP += 8

// 函数调用
CALL func(SB)    // 调用函数
RET              // 返回

// 示例
TEXT ·callOther(SB), NOSPLIT, $0-0
    // 保存寄存器
    PUSHQ BX
    PUSHQ SI
    
    // 调用函数
    CALL ·otherFunc(SB)
    
    // 恢复寄存器
    POPQ SI
    POPQ BX
    RET
```

## 学习清单

- [ ] 理解Plan 9汇编的历史背景
- [ ] 掌握指令格式和操作数顺序
- [ ] 熟悉大小后缀的使用
- [ ] 理解四个伪寄存器的作用
- [ ] 掌握各种寻址模式
- [ ] 熟悉常用指令的用法
- [ ] 能够编写简单的汇编代码

## 参考资料

- [Plan 9汇编手册](https://9p.io/sys/doc/asm.html)
- [Go汇编指南](https://go.dev/doc/asm)
- 《Go语言底层原理剖析》

## 下一步

接下来学习:
- [寄存器使用约定](../寄存器约定/index.md) - 理解寄存器的使用规则
