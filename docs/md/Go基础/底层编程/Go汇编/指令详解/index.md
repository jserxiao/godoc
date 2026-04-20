# Go汇编指令详解

> 掌握常用汇编指令是编写汇编代码的基础。本节详细介绍Go汇编中常用的数据移动、算术运算、控制流等指令。

---

## 数据移动指令

### MOV系列指令

```asm
// MOV - 数据移动
// 格式: MOVx src, dst

// 不同大小的移动指令
MOVB  src, dst   // Move Byte (8位)
MOVW  src, dst   // Move Word (16位)
MOVL  src, dst   // Move Long (32位)
MOVQ  src, dst   // Move Quadword (64位)

// 示例
MOVB  $0xFF, AL       // 移动8位立即数
MOVW  $0xFFFF, AX     // 移动16位
MOVL  $0xFFFFFFFF, AX // 移动32位
MOVQ  $0x1234567890ABCDEF, AX  // 移动64位

// 寄存器到内存
MOVQ  AX, 8(SP)       // 将AX存到栈位置
MOVQ  AX, variable(SB) // 将AX存到全局变量

// 内存到寄存器
MOVQ  8(SP), AX       // 从栈位置加载到AX
MOVQ  variable(SB), AX // 从全局变量加载

// 浮点数移动
MOVSD src, dst   // Move Scalar Double (float64)
MOVSS src, dst   // Move Scalar Single (float32)

MOVSD 3.14, X0        // 加载浮点常量
MOVSD val+0(FP), X0   // 从内存加载
MOVSD X0, ret+8(FP)   // 存储浮点数
```

### LEA指令

```asm
// LEA - Load Effective Address 加载有效地址
// 不访问内存，只计算地址

LEAQ addr, dst

// 示例
LEAQ 8(SP), AX    // AX = SP + 8（不访问内存）
LEAQ a+0(FP), BX  // BX = 参数a的地址

// 常用于指针运算
LEAQ (AX)(BX*8), CX  // CX = AX + BX*8
LEAQ 16(AX), DX      // DX = AX + 16

// 多维数组索引
// arr[i][j] 的地址 = base + i*row_size + j*elem_size
LEAQ (AX)(BX*8), CX  // 假设每行8个元素
```

---

## 算术运算指令

### 基本算术

```asm
// ADD - 加法
ADDQ  src, dst    // dst = dst + src
ADDQ  $10, AX     // AX += 10
ADDQ  BX, AX      // AX += BX

// SUB - 减法
SUBQ  src, dst    // dst = dst - src
SUBQ  $5, AX      // AX -= 5
SUBQ  BX, AX      // AX -= BX

// 乘法
IMULQ src, dst    // dst = dst * src (有符号)
MULQ  src         // DX:AX = AX * src (无符号)

// 示例: 乘法
MOVQ  $10, AX
MOVQ  $20, BX
IMULQ BX, AX      // AX = 200

// 除法
IDIVQ src         // AX = AX:DX / src, DX = AX:DX % src (有符号)
DIVQ  src         // AX = AX:DX / src, DX = AX:DX % src (无符号)

// 除法示例
MOVQ  $100, AX    // 被除数
CQ                 // 扩展符号到DX:AX
MOVQ  $7, BX      // 除数
IDIVQ BX          // AX = 14 (商), DX = 2 (余数)

// 自增自减
INCQ  dst         // dst++
DECQ  dst         // dst--

// 取负
NEGQ  dst         // dst = -dst
```

### 位运算

```asm
// AND - 与运算
ANDQ  src, dst    // dst &= src
ANDQ  $0xFF, AX   // AX &= 0xFF (掩码)

// OR - 或运算
ORQ   src, dst    // dst |= src
ORQ   $0x80, AX   // 设置第7位

// XOR - 异或运算
XORQ  src, dst    // dst ^= src
XORQ  AX, AX      // AX = 0 (常用清零方法)

// 移位运算
SHLQ  n, dst      // dst <<= n (左移，无符号)
SHRQ  n, dst      // dst >>= n (右移，无符号，高位填0)
SARQ  n, dst      // dst >>= n (右移，有符号，高位填符号位)

// 示例
MOVQ  $1, AX
SHLQ  $4, AX      // AX = 16 (1 << 4)

MOVQ  $-16, AX
SARQ  $2, AX      // AX = -4 (算术右移保留符号)

// 循环移位
ROLQ  n, dst      // 循环左移
RORQ  n, dst      // 循环右移

// 测试位
TESTQ src, dst    // 计算src & dst，设置标志位，不存储结果
TESTQ $1, AX      // 测试最低位
JZ   even         // 如果为0则跳转
```

---

## 比较与跳转

### 比较指令

```asm
// CMP - 比较
CMPQ  a, b        // 计算b - a，设置标志位

// 常用模式
CMPQ  AX, BX      // 比较AX和BX
JE    equal       // 相等跳转
JL    less        // AX < BX (有符号)
JG    greater     // AX > BX (有符号)

// TEST - 测试
TESTQ src, dst    // 计算src & dst，设置标志位
TESTQ AX, AX      // 测试AX是否为0
JZ    zero        // AX == 0 时跳转
```

### 条件跳转

```
┌─────────────────────────────────────────────────────────────────┐
│                    条件跳转指令                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   有符号比较 (针对CMPQ a, b后的跳转):                          │
│   ────────────────────────────────────                          │
│   JE/JZ    相等/零          (a == b)                           │
│   JNE/JNZ  不等/非零        (a != b)                           │
│   JL/JNGE  小于/不大于等于  (a < b)                            │
│   JLE/JNG  小于等于/不大于  (a <= b)                           │
│   JG/JNLE  大于/不小于等于  (a > b)                            │
│   JGE/JNL  大于等于/不小于  (a >= b)                           │
│                                                                 │
│   无符号比较:                                                   │
│   ────────────                                                  │
│   JB/JNAE  低于/不高于等于  (a < b 无符号)                     │
│   JBE/JNA  低于等于/不高于  (a <= b 无符号)                    │
│   JA/JNBE  高于/不小于等于  (a > b 无符号)                     │
│   JAE/JNB  高于等于/不小于  (a >= b 无符号)                    │
│                                                                 │
│   特殊条件:                                                     │
│   ────────────                                                  │
│   JS        符号位为负                                        │
│   JNS       符号位为正                                        │
│   JC        进位标志置位                                      │
│   JNC       进位标志清除                                      │
│   JO        溢出标志置位                                      │
│   JNO       溢出标志清除                                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 无条件跳转

```asm
// JMP - 无条件跳转
JMP  label        // 跳转到标签
JMP  *AX          // 跳转到AX存放的地址
JMP  func(SB)     // 跳转到函数

// 示例
loop:
    // 循环体
    DECQ CX
    JNZ  loop      // CX不为0时继续循环
    
done:
    RET
```

---

## 栈操作

### PUSH/POP

```asm
// PUSH - 压栈
PUSHQ src         // SP -= 8, *SP = src

// POP - 出栈
POPQ  dst         // dst = *SP, SP += 8

// 示例：保存和恢复寄存器
PUSHQ AX          // 保存AX
PUSHQ BX          // 保存BX

// 使用AX, BX...

POPQ  BX          // 恢复BX
POPQ  AX          // 恢复AX

// PUSHR/POPR (Go汇编特有)
// 批量保存/恢复寄存器
```

---

## 函数调用

### CALL/RET

```asm
// CALL - 调用函数
CALL  func(SB)    // 调用函数func
CALL  *AX         // 调用AX指向的函数
CALL  ·Add(SB)    // 调用当前包的Add函数
CALL  runtime·printint(SB) // 调用runtime函数

// RET - 返回
RET               // 返回到调用者

// 示例：完整的函数调用
TEXT ·callAdd(SB), NOSPLIT, $24-8
    // 准备参数
    MOVQ $10, 8(SP)
    MOVQ $20, 16(SP)
    
    // 调用
    CALL ·Add(SB)
    
    // 获取返回值
    MOVQ 24(SP), AX
    MOVQ AX, ret+0(FP)
    RET
```

---

## 原子操作指令

### LOCK前缀

```asm
// LOCK - 锁定总线，保证原子性

// 原子加法
LOCK; XADDQ src, dst  // 原子交换加，返回旧值

// 示例：原子增加计数器
TEXT ·atomicInc(SB), NOSPLIT, $0-8
    MOVQ ptr+0(FP), BX
    MOVQ $1, AX
    LOCK; XADDQ AX, (BX)  // 原子加1，AX返回旧值
    RET

// 原子比较交换
LOCK; CMPXCHGQ new, dst
// 如果AX == dst，则dst = new，ZF=1
// 否则AX = dst，ZF=0

TEXT ·cas(SB), NOSPLIT, $0-25
    MOVQ ptr+0(FP), DI
    MOVQ old+8(FP), AX
    MOVQ new+16(FP), BX
    LOCK; CMPXCHGQ BX, (DI)
    SETEQ ret+24(FP)  // 设置返回值
    RET

// 原子交换
LOCK; XCHGQ src, dst  // 原子交换

TEXT ·atomicSwap(SB), NOSPLIT, $0-24
    MOVQ ptr+0(FP), BX
    MOVQ new+8(FP), AX
    LOCK; XCHGQ AX, (BX)
    MOVQ AX, ret+16(FP)  // 返回旧值
    RET
```

---

## SIMD指令

### SSE/AVX指令

```asm
// SSE/AVX 向量运算指令

// 加载向量
VMOVDQU src, dst   // 加载未对齐的向量
VMOVDQA src, dst   // 加载对齐的向量

// 向量运算
VADDPD src1, src2, dst  // 向量浮点加法
VMULPD src1, src2, dst  // 向量浮点乘法
VSUBPD src1, src2, dst  // 向量浮点减法

// 示例：向量加法
TEXT ·addVectors(SB), NOSPLIT, $0-72
    MOVQ a_data+0(FP), SI
    MOVQ b_data+24(FP), DI
    MOVQ r_data+48(FP), DX
    
    // 加载4个float64
    VMOVDQU (SI), Y0
    VMOVDQU (DI), Y1
    
    // 向量加法
    VADDPD Y0, Y1, Y2
    
    // 存储结果
    VMOVDQU Y2, (DX)
    
    VZEROUPPER  // 清理YMM寄存器
    RET
```

---

## 小结

```
┌─────────────────────────────────────────────────────────────────┐
│                    常用指令速查                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   数据移动: MOVQ, LEAQ, MOVSD                                   │
│   算术运算: ADDQ, SUBQ, IMULQ, IDIVQ, INCQ, DECQ               │
│   位运算:   ANDQ, ORQ, XORQ, SHLQ, SHRQ, SARQ                  │
│   比较:     CMPQ, TESTQ                                        │
│   跳转:     JMP, JE, JNE, JL, JG, JLE, JGE                     │
│   栈操作:   PUSHQ, POPQ                                        │
│   函数:     CALL, RET                                          │
│   原子:     LOCK; XADDQ, LOCK; CMPXCHGQ                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
