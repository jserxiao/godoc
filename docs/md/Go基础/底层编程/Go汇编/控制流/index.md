# 控制流

> 掌握汇编中的条件判断、循环和跳转，实现复杂的控制逻辑

## 条件跳转

### 比较指令和标志位

```
┌─────────────────────────────────────────────────────────────┐
│                 条件码标志位(Flags)                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CPU状态寄存器中的标志位:                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 标志 │ 名称        │ 含义                           │   │
│  ├──────┼─────────────┼────────────────────────────────┤   │
│  │  CF  │ Carry Flag  │ 进位/借位                      │   │
│  │  ZF  │ Zero Flag   │ 结果为零                       │   │
│  │  SF  │ Sign Flag   │ 结果为负                       │   │
│  │  OF  │ Overflow    │ 有符号溢出                     │   │
│  │  PF  │ Parity      │ 奇偶校验                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  设置标志位的指令:                                          │
│  ├── CMPQ a, b: 比较a和b (计算b-a，设置标志位)            │
│  ├── TESTQ a, b: 测试 (计算a&b，设置标志位)               │
│  ├── ADDQ, SUBQ等算术指令也会设置标志位                    │
│  └── 逻辑指令也会设置标志位                                 │
│                                                             │
│  CMPQ结果与标志位:                                          │
│  ─────────────────────────────────────────────────────     │
│  比较           ZF    SF    OF                             │
│  a < b          0     1    0或1(取决于溢出)                │
│  a = b          1     0     0                              │
│  a > b          0     0    0或1(取决于溢出)                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 条件跳转指令

```
┌─────────────────────────────────────────────────────────────┐
│                  条件跳转指令完整列表                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  相等性测试:                                                │
│  ─────────────────────────────────────────────────────     │
│  JE/JZ   label    相等/零跳转        (ZF=1)                │
│  JNE/JNZ label    不等/非零跳转      (ZF=0)                │
│                                                             │
│  有符号比较(适用于有符号整数):                              │
│  ─────────────────────────────────────────────────────     │
│  JL/JNGE label    小于              (SF≠OF)                │
│  JLE/JNG label    小于等于          (ZF=1 或 SF≠OF)        │
│  JG/JNLE label    大于              (ZF=0 且 SF=OF)        │
│  JGE/JNL label    大于等于          (SF=OF)                │
│                                                             │
│  无符号比较(适用于无符号整数):                              │
│  ─────────────────────────────────────────────────────     │
│  JB/JNAE label    小于(低于)        (CF=1)                │
│  JBE/JNA label    小于等于          (CF=1 或 ZF=1)         │
│  JA/JNBE label    大于(高于)        (CF=0 且 ZF=0)         │
│  JAE/JNB label    大于等于          (CF=0)                │
│                                                             │
│  特殊条件:                                                  │
│  ─────────────────────────────────────────────────────     │
│  JS      label    负数              (SF=1)                │
│  JNS     label    非负              (SF=0)                │
│  JC      label    有进位            (CF=1)                │
│  JNC     label    无进位            (CF=0)                │
│  JO      label    溢出              (OF=1)                │
│  JNO     label    无溢出            (OF=0)                │
│                                                             │
│  记忆技巧:                                                  │
│  ├── E: Equal (相等)                                        │
│  ├── N: Not (不)                                            │
│  ├── G: Greater (大于,有符号)                               │
│  ├── L: Less (小于,有符号)                                  │
│  ├── A: Above (高于,无符号)                                 │
│  ├── B: Below (低于,无符号)                                 │
│  └── S: Sign (符号/负数)                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### if-else实现

```asm
// Go: func max(a, b int) int {
//     if a > b { return a }
//     return b
// }
TEXT ·max(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    
    CMPQ AX, BX        // 比较a和b
    JG   aGreater      // 如果a > b，跳转
    
    // b >= a
    MOVQ BX, ret+16(FP)
    RET
    
aGreater:
    MOVQ AX, ret+16(FP)
    RET

// 复杂的if-else-if
// Go: func classify(n int) int {
//     if n < 0 { return -1 }
//     else if n == 0 { return 0 }
//     else if n < 10 { return 1 }
//     else { return 2 }
// }
TEXT ·classify(SB), NOSPLIT, $0-16
    MOVQ n+0(FP), AX
    
    // if n < 0
    CMPQ AX, $0
    JL   negative
    
    // else if n == 0
    JE   zero
    
    // else if n < 10
    CMPQ AX, $10
    JL   small
    
    // else
    JMP  large
    
negative:
    MOVQ $-1, ret+8(FP)
    RET
    
zero:
    MOVQ $0, ret+8(FP)
    RET
    
small:
    MOVQ $1, ret+8(FP)
    RET
    
large:
    MOVQ $2, ret+8(FP)
    RET
```

### 无分支优化

```asm
// 使用条件移动指令(CMOV)避免分支预测失败
TEXT ·maxBranchless(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    
    CMPQ AX, BX
    CMOVQGT AX, BX     // 如果AX > BX, BX = AX
    
    MOVQ BX, ret+16(FP)
    RET

// 使用位运算避免分支
// Go: func abs(n int) int
TEXT ·absBranchless(SB), NOSPLIT, $0-16
    MOVQ n+0(FP), AX
    
    // 计算符号掩码
    MOVQ AX, BX
    SARQ $63, BX       // BX = 0 (非负) 或 -1 (负)
    
    // XOR和SUB得到绝对值
    XORQ BX, AX        // AX = n ^ mask
    SUBQ BX, AX        // AX = (n ^ mask) - mask = |n|
    
    MOVQ AX, ret+8(FP)
    RET
```

## 循环实现

### 基本for循环

```asm
// Go: func sum(n int) int {
//     total := 0
//     for i := 1; i <= n; i++ {
//         total += i
//     }
//     return total
// }
TEXT ·sum(SB), NOSPLIT, $16-16
    // $16: 本地变量total
    
    MOVQ $0, 0(SP)     // total = 0
    MOVQ $1, CX        // i = 1
    
loop:
    CMPQ CX, n+0(FP)   // i <= n ?
    JG   done
    
    // total += i
    MOVQ 0(SP), AX
    ADDQ CX, AX
    MOVQ AX, 0(SP)
    
    INCQ CX            // i++
    JMP  loop
    
done:
    MOVQ 0(SP), AX
    MOVQ AX, ret+8(FP)
    RET
```

### while风格循环

```asm
// Go: func countDown(n int) int {
//     for n > 0 { n-- }
//     return n
// }
TEXT ·countDown(SB), NOSPLIT, $0-16
    MOVQ n+0(FP), AX
    
loop:
    TESTQ AX, AX       // n > 0 ?
    JLE   done
    
    DECQ AX            // n--
    JMP   loop
    
done:
    MOVQ AX, ret+8(FP)
    RET
```

### 循环展开优化

```asm
// 未优化的版本
TEXT ·sumSimple(SB), NOSPLIT, $0-16
    MOVQ n+0(FP), CX    // 计数器
    XORQ AX, AX         // sum = 0
    
loop:
    TESTQ CX, CX
    JZ    done
    ADDQ  CX, AX
    DECQ  CX
    JMP   loop
    
done:
    MOVQ AX, ret+8(FP)
    RET

// 循环展开版本(每次迭代处理4个元素)
TEXT ·sumUnrolled(SB), NOSPLIT, $0-16
    MOVQ n+0(FP), CX
    XORQ AX, AX         // sum = 0
    
    // 处理4的倍数部分
    SHRQ $2, CX        // CX = n / 4
    JZ   remainder     // 如果不足4个，跳到余数处理
    
unrollLoop:
    ADDQ CX, AX        // 第1个
    ADDQ CX, AX        // 第2个
    ADDQ CX, AX        // 第3个
    ADDQ CX, AX        // 第4个
    DECQ CX
    JNZ  unrollLoop
    
remainder:
    // 处理余数(省略)
    
    MOVQ AX, ret+8(FP)
    RET
```

### 遍历数组

```asm
// Go: func sumArray(arr []int) int
TEXT ·sumArray(SB), NOSPLIT, $16-32
    MOVQ arr_ptr+0(FP), BX  // 数组指针
    MOVQ arr_len+8(FP), CX  // 数组长度
    
    XORQ AX, AX             // sum = 0
    XORQ SI, SI             // i = 0
    
loop:
    CMPQ SI, CX             // i < len ?
    JGE  done
    
    // sum += arr[i]
    MOVQ (BX)(SI*8), DX     // DX = arr[i]
    ADDQ DX, AX
    
    INCQ SI                 // i++
    JMP  loop
    
done:
    MOVQ AX, ret+24(FP)
    RET
```

## switch实现

### 跳转表实现

```asm
// Go: func switchInt(n int) int
TEXT ·switchInt(SB), NOSPLIT, $0-16
    MOVQ n+0(FP), AX
    
    // 检查范围
    CMPQ AX, $0
    JE   case0
    CMPQ AX, $1
    JE   case1
    CMPQ AX, $2
    JE   case2
    CMPQ AX, $3
    JE   case3
    JMP  default
    
case0:
    MOVQ $10, ret+8(FP)
    RET
case1:
    MOVQ $20, ret+8(FP)
    RET
case2:
    MOVQ $30, ret+8(FP)
    RET
case3:
    MOVQ $40, ret+8(FP)
    RET
default:
    MOVQ $-1, ret+8(FP)
    RET

// 使用跳转表(适合大量case)
TEXT ·switchJumpTable(SB), NOSPLIT, $0-16
    MOVQ n+0(FP), AX
    
    // 边界检查
    CMPQ AX, $0
    JL   default
    CMPQ AX, $3
    JG   default
    
    // 使用跳转表
    LEAQ jumpTable(SB), BX
    MOVQ (BX)(AX*8), CX    // 获取跳转地址
    JMP  CX
    
jumpTable:
    QUAD case0            // 跳转表
    QUAD case1
    QUAD case2
    QUAD case3

case0:
    MOVQ $10, ret+8(FP)
    RET
case1:
    MOVQ $20, ret+8(FP)
    RET
case2:
    MOVQ $30, ret+8(FP)
    RET
case3:
    MOVQ $40, ret+8(FP)
    RET
default:
    MOVQ $-1, ret+8(FP)
    RET
```

## 无条件跳转

```asm
// JMP: 无条件跳转
JMP label              // 跳转到标签
JMP *AX                // 跳转到AX存储的地址

// 示例: 实现状态机
TEXT ·stateMachine(SB), NOSPLIT, $0-16
    MOVQ state+0(FP), AX
    
    CMPQ AX, $0
    JE   state0
    CMPQ AX, $1
    JE   state1
    JMP  done
    
state0:
    // 处理状态0
    MOVQ $1, AX         // 下一状态
    JMP  continue
    
state1:
    // 处理状态1
    MOVQ $2, AX         // 下一状态
    JMP  continue
    
continue:
    // 继续处理...
    
done:
    RET
```

## 学习清单

- [ ] 理解标志位的作用
- [ ] 掌握比较指令的使用
- [ ] 熟悉所有条件跳转指令
- [ ] 能够实现if-else逻辑
- [ ] 掌握循环的实现方法
- [ ] 了解无分支优化技巧
- [ ] 能够实现switch逻辑
- [ ] 理解跳转表的使用

## 参考资料

- [Go汇编指南](https://go.dev/doc/asm)
- 《深入理解计算机系统》

## 下一步

接下来学习:
- [与Go代码交互](../与Go代码交互/index.md) - 学习汇编与Go的交互
