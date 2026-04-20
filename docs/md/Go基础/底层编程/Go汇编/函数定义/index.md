# 函数定义与调用

> 掌握Go汇编中函数的定义、参数传递、返回值处理和函数调用

## 函数定义基础

### TEXT指令详解

```
┌─────────────────────────────────────────────────────────────┐
│                    TEXT指令完整语法                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  TEXT symbol(SB), flags, $framesize-argsize                 │
│                                                             │
│  各部分说明:                                                │
│  ─────────────────────────────────────────────────────     │
│  symbol:  函数名                                            │
│           · 表示当前包                                      │
│           例如: ·Add 表示当前包的Add函数                    │
│                                                             │
│  (SB):   Static Base                                        │
│          表示符号地址                                       │
│                                                             │
│  flags:  函数标志                                           │
│          NOSPLIT, WRAPPER, NEEDCTXT等                       │
│                                                             │
│  $framesize: 栈帧大小                                       │
│              本地变量 + 调用其他函数的参数空间               │
│                                                             │
│  -argsize: 参数和返回值总大小                               │
│            所有参数大小 + 所有返回值大小                     │
│                                                             │
│  示例:                                                      │
│  ─────────────────────────────────────────────────────     │
│  // func Add(a, b int) int                                  │
│  // 参数: a(8) + b(8) = 16字节                              │
│  // 返回值: int(8字节)                                      │
│  // 总大小: 24字节                                          │
│  TEXT ·Add(SB), NOSPLIT, $0-24                              │
│      // $0: 没有本地变量                                    │
│      // -24: 参数+返回值共24字节                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 函数标志详解

```
┌─────────────────────────────────────────────────────────────┐
│                    函数标志说明                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  NOSPLIT: 不需要栈分裂检查                                  │
│  ─────────────────────────────────────────────────────     │
│  使用条件:                                                  │
│  ├── 叶子函数(不调用其他函数)                               │
│  ├── 或者栈帧很小且能证明不会溢出                           │
│  └── 避免栈分裂检查的性能开销                               │
│                                                             │
│  WRAPPER: 包装函数                                          │
│  ─────────────────────────────────────────────────────     │
│  用于:                                                      │
│  ├── 包装其他函数的调用                                     │
│  └── 不导致栈分裂                                           │
│                                                             │
│  NEEDCTXT: 需要上下文                                       │
│  ─────────────────────────────────────────────────────     │
│  用于:                                                      │
│  └── 函数使用闭包上下文                                     │
│                                                             │
│  NOFRAME: 不设置帧指针                                      │
│  ─────────────────────────────────────────────────────     │
│  用于:                                                      │
│  └── 叶子函数优化，不设置BP                                 │
│                                                             │
│  ABI0 / ABIInternal: ABI选择                               │
│  ─────────────────────────────────────────────────────     │
│  ABI0:        标准Go ABI                                   │
│  ABIInternal: 内部ABI(可能更快)                            │
│                                                             │
│  示例:                                                      │
│  ─────────────────────────────────────────────────────     │
│  TEXT ·leaf(SB), NOSPLIT, $0-8                              │
│      // 叶子函数，不需要栈分裂                              │
│      MOVQ a+0(FP), AX                                       │
│      ADDQ $1, AX                                            │
│      MOVQ AX, ret+0(FP)                                     │
│      RET                                                    │
│                                                             │
│  TEXT ·wrapper(SB), WRAPPER, $0-16                          │
│      // 包装函数                                            │
│      CALL ·inner(SB)                                        │
│      RET                                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 参数和返回值

### 参数布局

```
┌─────────────────────────────────────────────────────────────┐
│                   函数参数内存布局                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  基本规则:                                                  │
│  ├── 参数按声明顺序从低地址到高地址排列                     │
│  ├── 返回值紧跟在参数之后                                   │
│  └── 每个字段都按其大小对齐                                 │
│                                                             │
│  示例1: func add(a, b int) int                              │
│  ┌──────────────────────────────────────┐                  │
│  │ Offset │ Content │ Size │ 名称       │                  │
│  ├────────┼─────────┼──────┼────────────┤                  │
│  │ FP+0   │    a    │ 8    │ a+0(FP)    │                  │
│  │ FP+8   │    b    │ 8    │ b+8(FP)    │                  │
│  │ FP+16  │  return │ 8    │ ret+16(FP) │                  │
│  └────────┴─────────┴──────┴────────────┘                  │
│  总大小: 24字节                                             │
│                                                             │
│  示例2: func divmod(a, b int) (div, mod int)                │
│  ┌──────────────────────────────────────┐                  │
│  │ Offset │ Content │ Size │ 名称       │                  │
│  ├────────┼─────────┼──────┼────────────┤                  │
│  │ FP+0   │    a    │ 8    │ a+0(FP)    │                  │
│  │ FP+8   │    b    │ 8    │ b+8(FP)    │                  │
│  │ FP+16  │   div   │ 8    │ div+16(FP) │                  │
│  │ FP+24  │   mod   │ 8    │ mod+24(FP) │                  │
│  └────────┴─────────┴──────┴────────────┘                  │
│  总大小: 32字节                                             │
│                                                             │
│  示例3: func process(s string, n int) bool                  │
│  // string在Go中是16字节(ptr+len)                           │
│  ┌──────────────────────────────────────┐                  │
│  │ Offset │ Content │ Size │ 名称       │                  │
│  ├────────┼─────────┼──────┼────────────┤                  │
│  │ FP+0   │  s.ptr  │ 8    │ s_ptr+0(FP)│                  │
│  │ FP+8   │  s.len  │ 8    │ s_len+8(FP)│                  │
│  │ FP+16  │    n    │ 8    │ n+16(FP)   │                  │
│  │ FP+24  │  result │ 1    │ ret+24(FP) │                  │
│  └────────┴─────────┴──────┴────────────┘                  │
│  总大小: 32字节(需要填充到8字节对齐)                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 单返回值函数

```asm
// Go: func Add(a, b int) int
TEXT ·Add(SB), NOSPLIT, $0-24
    // 读取参数(推荐使用命名访问)
    MOVQ a+0(FP), AX       // AX = a
    MOVQ b+8(FP), BX       // BX = b
    
    // 计算
    ADDQ BX, AX            // AX = a + b
    
    // 写入返回值
    MOVQ AX, ret+16(FP)    // ret = AX
    
    RET

// 另一种写法(使用偏移量)
TEXT ·Add2(SB), NOSPLIT, $0-24
    MOVQ 0(FP), AX         // 第一个参数
    MOVQ 8(FP), BX         // 第二个参数
    ADDQ BX, AX
    MOVQ AX, 16(FP)        // 返回值
    RET
```

### 多返回值函数

```asm
// Go: func DivMod(a, b int) (div, mod int)
TEXT ·DivMod(SB), NOSPLIT, $0-32
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    
    // 有符号除法
    // IDIVQ: AX = DX:AX / BX, DX = DX:AX % BX
    CQ                     // 扩展AX的符号到DX:AX
    IDIVQ BX               // AX = a / b, DX = a % b
    
    // 写入返回值
    MOVQ AX, div+16(FP)    // div = a / b
    MOVQ DX, mod+24(FP)    // mod = a % b
    
    RET

// Go: func Swap(a, b int) (int, int)
TEXT ·Swap(SB), NOSPLIT, $0-32
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    
    // 交换返回
    MOVQ BX, ret1+16(FP)   // 第一个返回值 = b
    MOVQ AX, ret2+24(FP)   // 第二个返回值 = a
    
    RET
```

### 命名返回值

```asm
// Go: func Split(s string, n int) (left, right string)
TEXT ·Split(SB), NOSPLIT, $0-56
    // 参数: s(16字节) + n(8字节) = 24字节
    // 返回值: left(16字节) + right(16字节) = 32字节
    // 总大小: 56字节
    
    MOVQ s_ptr+0(FP), AX      // s的指针
    MOVQ s_len+8(FP), BX      // s的长度
    MOVQ n+16(FP), CX         // n
    
    // left = s[0:n]
    MOVQ AX, left_ptr+24(FP)  // left.ptr = s.ptr
    MOVQ CX, left_len+32(FP)  // left.len = n
    
    // right = s[n:]
    ADDQ AX, CX               // CX = s.ptr + n
    MOVQ CX, right_ptr+40(FP) // right.ptr = s.ptr + n
    SUBQ n+16(FP), BX         // BX = s.len - n
    MOVQ BX, right_len+48(FP) // right.len = s.len - n
    
    RET
```

## 本地变量

### 栈帧布局

```
┌─────────────────────────────────────────────────────────────┐
│                  带本地变量的栈帧布局                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  TEXT ·func(SB), NOSPLIT, $framesize-argsize               │
│                                                             │
│  栈帧结构:                                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │           高地址                                    │   │
│  │  ┌───────────────────────────────────────────────┐ │   │
│  │  │              返回地址                         │ │   │
│  │  ├───────────────────────────────────────────────┤ │   │
│  │  │              参数/返回值 ← FP                 │ │   │
│  │  │                ...                            │ │   │
│  │  ├───────────────────────────────────────────────┤ │   │
│  │  │              本地变量                         │ │   │
│  │  │                ...        ← SP                │ │   │
│  │  └───────────────────────────────────────────────┘ │   │
│  │           低地址                                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  本地变量通过SP访问:                                        │
│  ├── 第一个本地变量: 0(SP)                                  │
│  ├── 第二个本地变量: 8(SP)                                  │
│  └── 以此类推                                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 本地变量示例

```asm
// Go: func sumToN(n int) int
// 使用本地变量存储累加结果
TEXT ·sumToN(SB), NOSPLIT, $16-16
    // $16: 本地变量空间
    // -16: 参数(8) + 返回值(8) = 16
    
    // 初始化本地变量
    MOVQ $0, 0(SP)        // sum = 0
    MOVQ n+0(FP), CX      // CX = n (计数器)
    
loop:
    TESTQ CX, CX          // 测试 CX == 0
    JZ    done            // 如果为0，跳到done
    
    // sum += CX
    MOVQ 0(SP), AX        // AX = sum
    ADDQ CX, AX           // AX = sum + CX
    MOVQ AX, 0(SP)        // sum = AX
    
    DECQ CX               // CX--
    JMP  loop
    
done:
    // 返回结果
    MOVQ 0(SP), AX        // AX = sum
    MOVQ AX, ret+8(FP)    // ret = sum
    RET

// 使用多个本地变量
TEXT ·complex(SB), NOSPLIT, $32-8
    // $32: 4个本地变量，每个8字节
    
    MOVQ a+0(FP), AX
    
    // 本地变量1
    MOVQ AX, 0(SP)        // var1 = a
    ADDQ $10, AX
    MOVQ AX, 8(SP)        // var2 = a + 10
    
    // 本地变量3和4
    MOVQ $100, 16(SP)     // var3 = 100
    MOVQ $200, 24(SP)     // var4 = 200
    
    // 使用本地变量计算...
    MOVQ 0(SP), AX
    ADDQ 8(SP), AX
    ADDQ 16(SP), AX
    ADDQ 24(SP), AX
    
    MOVQ AX, ret+0(FP)
    RET
```

## 函数调用

### 调用其他函数

```
┌─────────────────────────────────────────────────────────────┐
│                  函数调用规则                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  调用Go函数的步骤:                                          │
│  ─────────────────────────────────────────────────────     │
│  1. 计算需要的栈空间                                        │
│  2. 分配参数空间                                            │
│  3. 准备参数                                                │
│  4. 调用函数                                                │
│  5. 获取返回值                                              │
│  6. 清理栈                                                  │
│                                                             │
│  重要规则:                                                  │
│  ├── 调用其他函数需要设置合适的framesize                    │
│  ├── 参数放在调用者的栈顶                                   │
│  ├── 返回值也在调用者的栈上                                 │
│  └── 调用会破坏调用者保存寄存器                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 调用示例

```asm
// 调用无参无返回值函数
TEXT ·callVoid(SB), NOSPLIT, $0-0
    CALL ·voidFunc(SB)
    RET

// 调用带参数的函数
// Go: func callAdd() int { return Add(1, 2) }
TEXT ·callAdd(SB), NOSPLIT, $24-8
    // $24: 为Add的参数分配空间(2*8=16) + 对齐(8)
    // -8: 返回值大小
    
    // 准备参数(在栈顶)
    MOVQ $1, 0(SP)        // 第一个参数: 1
    MOVQ $2, 8(SP)        // 第二个参数: 2
    
    // 调用Add函数
    CALL ·Add(SB)
    
    // 获取返回值(返回值在栈顶)
    MOVQ 16(SP), AX       // AX = Add的返回值
    MOVQ AX, ret+0(FP)    // 写入我们的返回值
    
    RET

// 调用带多个返回值的函数
// Go: func callDivMod() (int, int) { return DivMod(17, 5) }
TEXT ·callDivMod(SB), NOSPLIT, $32-16
    // 准备参数
    MOVQ $17, 0(SP)       // a = 17
    MOVQ $5, 8(SP)        // b = 5
    
    // 调用
    CALL ·DivMod(SB)
    
    // 获取返回值
    MOVQ 16(SP), AX       // div
    MOVQ 24(SP), BX       // mod
    
    // 写入我们的返回值
    MOVQ AX, ret1+0(FP)
    MOVQ BX, ret2+8(FP)
    
    RET
```

### 尾调用优化

```asm
// 尾调用: 函数的最后一步是调用另一个函数
// 可以优化为跳转，节省栈空间

// 普通调用
TEXT ·normalCall(SB), NOSPLIT, $16-8
    MOVQ a+0(FP), AX
    MOVQ AX, 0(SP)        // 准备参数
    CALL ·otherFunc(SB)   // 调用
    MOVQ 8(SP), AX        // 获取返回值
    MOVQ AX, ret+0(FP)
    RET

// 尾调用优化
TEXT ·tailCall(SB), NOSPLIT, $0-8
    // 直接跳转，不需要额外的栈帧
    // otherFunc的返回值直接成为我们的返回值
    JMP ·otherFunc(SB)
```

## 递归函数

### 递归示例

```asm
// Go: func factorial(n int) int
TEXT ·factorial(SB), NOSPLIT, $16-16
    MOVQ n+0(FP), AX
    
    // 基准情况: n <= 1
    CMPQ AX, $1
    JLE  base
    
    // 递归: n * factorial(n-1)
    // 保存n
    MOVQ AX, 0(SP)        // 本地变量: 保存n
    
    // 准备参数 n-1
    DECQ AX
    MOVQ AX, 0(SP)        // 注意: 这会覆盖刚才保存的n
    
    // 需要重新计算framesize来支持递归调用
    // 实际上应该用更大的framesize
    
    CALL ·factorial(SB)
    
    // 获取返回值
    MOVQ 8(SP), AX        // AX = factorial(n-1)
    
    // 恢复n并计算 n * result
    MOVQ n+0(FP), BX      // BX = n
    IMULQ BX, AX          // AX = n * factorial(n-1)
    
    MOVQ AX, ret+8(FP)
    RET
    
base:
    MOVQ $1, ret+8(FP)
    RET

// 正确的递归实现
TEXT ·factorial2(SB), $24-16
    // $24: 保存n(8) + 调用参数空间(16)
    
    MOVQ n+0(FP), AX
    CMPQ AX, $1
    JLE  base
    
    // 保存n到本地变量
    MOVQ AX, 0(SP)
    
    // 准备递归调用参数
    MOVQ AX, 8(SP)        // 参数空间
    DECQ 8(SP)            // n-1
    
    CALL ·factorial2(SB)
    
    // 结果在16(SP)
    MOVQ 16(SP), AX
    MOVQ 0(SP), BX        // 恢复n
    IMULQ BX, AX
    
    MOVQ AX, ret+8(FP)
    RET
    
base:
    MOVQ $1, ret+8(FP)
    RET
```

## 学习清单

- [ ] 掌握TEXT指令的语法和参数
- [ ] 理解函数标志的含义和使用场景
- [ ] 能够正确计算参数和返回值的大小
- [ ] 掌握单返回值和多返回值函数的写法
- [ ] 理解本地变量的存储和访问方式
- [ ] 掌握函数调用的完整流程
- [ ] 了解尾调用优化
- [ ] 能够实现递归函数

## 参考资料

- [Go汇编指南](https://go.dev/doc/asm)
- 《Go语言底层原理剖析》

## 下一步

接下来学习:
- [数据操作](../数据操作/index.md) - 学习全局变量、字符串和结构体的操作
