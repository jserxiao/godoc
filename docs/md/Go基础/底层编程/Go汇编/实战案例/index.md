# Go汇编实战案例

> 通过实际案例学习如何编写高效的汇编代码，包括SIMD优化、原子操作、字符串处理等常见场景。

---

## 数学运算优化

### 快速整数运算

```go
// math.go
package main

// 汇编函数声明
func Add(a, b int) int
func Sum(n int) int
func Abs(x int) int

func main() {
    println(Add(10, 20))   // 30
    println(Sum(100))      // 5050
    println(Abs(-42))      // 42
}
```

```asm
// math_amd64.s
#include "textflag.h"

// func Add(a, b int) int
TEXT ·Add(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    ADDQ BX, AX
    MOVQ AX, ret+16(FP)
    RET

// func Sum(n int) int
// 计算 1+2+...+n
TEXT ·Sum(SB), NOSPLIT, $0-16
    MOVQ n+0(FP), CX    // 循环计数
    XORQ AX, AX         // 累加器 = 0
    
loop:
    TESTQ CX, CX
    JZ    done
    ADDQ  CX, AX
    DECQ  CX
    JMP   loop
    
done:
    MOVQ AX, ret+8(FP)
    RET

// 使用公式优化的版本: n*(n+1)/2
TEXT ·SumFast(SB), NOSPLIT, $0-16
    MOVQ n+0(FP), AX
    
    // 计算 n*(n+1)
    MOVQ AX, BX
    INCQ BX
    IMULQ BX, AX
    
    // 除以2
    SHRQ $1, AX
    
    MOVQ AX, ret+8(FP)
    RET

// func Abs(x int) int
TEXT ·Abs(SB), NOSPLIT, $0-16
    MOVQ x+0(FP), AX
    
    // 使用条件移动避免分支
    MOVQ AX, BX
    NEGQ BX           // BX = -AX
    CMPQ AX, $0
    CMOVQLT BX, AX    // 如果AX < 0，AX = BX
    
    MOVQ AX, ret+8(FP)
    RET
```

---

## SIMD向量运算

### 向量加法

```go
// vector.go
package main

import "unsafe"

// 检查CPU是否支持AVX2
func hasAVX2() bool

// 向量加法（普通版本）
func AddVector(a, b, result []float64)

// 向量加法（AVX2优化）
func AddVectorAVX2(a, b, result []float64)

func main() {
    a := make([]float64, 1000)
    b := make([]float64, 1000)
    result := make([]float64, 1000)
    
    // 初始化...
    
    if hasAVX2() {
        AddVectorAVX2(a, b, result)
    } else {
        AddVector(a, b, result)
    }
}
```

```asm
// vector_amd64.s
#include "textflag.h"

// 检查AVX2支持
TEXT ·hasAVX2(SB), NOSPLIT, $0-1
    MOVQ $1, AX
    CPUID              // 检查CPU特性
    ANDQ $(1<<5), CX   // 检查AVX2位
    SETNE ret+0(FP)
    RET

// 普通向量加法
TEXT ·AddVector(SB), NOSPLIT, $0-72
    MOVQ a_data+0(FP), SI
    MOVQ b_data+24(FP), DI
    MOVQ result_data+48(FP), DX
    MOVQ a_len+8(FP), CX
    
loop:
    TESTQ CX, CX
    JZ    done
    
    MOVSD (SI), X0
    MOVSD (DI), X1
    ADDSD X1, X0
    MOVSD X0, (DX)
    
    ADDQ  $8, SI
    ADDQ  $8, DI
    ADDQ  $8, DX
    DECQ  CX
    JMP   loop
    
done:
    RET

// AVX2优化版本 - 一次处理4个float64
TEXT ·AddVectorAVX2(SB), NOSPLIT, $0-72
    MOVQ a_data+0(FP), SI
    MOVQ b_data+24(FP), DI
    MOVQ result_data+48(FP), DX
    MOVQ a_len+8(FP), CX
    
    // 计算可以向量化处理的数量
    MOVQ CX, AX
    SHRQ  $2, AX       // AX = len / 4
    SHLQ  $2, AX
    MOVQ AX, BX        // BX = 可向量化的数量
    SUBQ AX, CX        // CX = 剩余数量
    
vectorLoop:
    TESTQ BX, BX
    JZ    scalarLoop
    
    // 加载4个float64
    VMOVDQU (SI), Y0
    VMOVDQU (DI), Y1
    
    // 向量加法
    VADDPD Y0, Y1, Y2
    
    // 存储结果
    VMOVDQU Y2, (DX)
    
    ADDQ $32, SI       // 4 * 8字节
    ADDQ $32, DI
    ADDQ $32, DX
    DECQ BX
    JMP  vectorLoop
    
scalarLoop:
    TESTQ CX, CX
    JZ    done
    
    MOVSD (SI), X0
    MOVSD (DI), X1
    ADDSD X1, X0
    MOVSD X0, (DX)
    
    ADDQ $8, SI
    ADDQ $8, DI
    ADDQ $8, DX
    DECQ CX
    JMP  scalarLoop
    
done:
    VZEROUPPER
    RET
```

---

## 原子操作

### 原子计数器

```go
// atomic.go
package main

// 原子增加
func AtomicAdd(ptr *int64, delta int64) int64

// 原子交换
func AtomicSwap(ptr *int64, new int64) int64

// 比较并交换
func AtomicCAS(ptr *int64, old, new int64) bool

func main() {
    var counter int64
    
    old := AtomicAdd(&counter, 1)
    println("old:", old, "new:", counter)
    
    swapped := AtomicSwap(&counter, 100)
    println("swapped:", swapped, "new:", counter)
    
    success := AtomicCAS(&counter, 100, 200)
    println("CAS success:", success, "new:", counter)
}
```

```asm
// atomic_amd64.s
#include "textflag.h"

// func AtomicAdd(ptr *int64, delta int64) int64
// 返回旧值
TEXT ·AtomicAdd(SB), NOSPLIT, $0-24
    MOVQ ptr+0(FP), BX
    MOVQ delta+8(FP), AX
    LOCK; XADDQ AX, (BX)    // 原子加，AX返回旧值
    MOVQ AX, ret+16(FP)
    RET

// func AtomicSwap(ptr *int64, new int64) int64
// 返回旧值
TEXT ·AtomicSwap(SB), NOSPLIT, $0-24
    MOVQ ptr+0(FP), BX
    MOVQ new+8(FP), AX
    LOCK; XCHGQ AX, (BX)    // 原子交换
    MOVQ AX, ret+16(FP)
    RET

// func AtomicCAS(ptr *int64, old, new int64) bool
TEXT ·AtomicCAS(SB), NOSPLIT, $0-25
    MOVQ ptr+0(FP), DI
    MOVQ old+8(FP), AX      // AX = 期望值
    MOVQ new+16(FP), BX     // BX = 新值
    LOCK; CMPXCHGQ BX, (DI) // 比较(AX vs *ptr)并交换
    SETEQ ret+24(FP)        // 设置返回值
    RET
```

---

## 字符串处理

### 快速字符串比较

```go
// string.go
package main

// 快速字符串比较
func FastCompare(a, b string) int

// 字符串哈希
func StringHash(s string) uint64

func main() {
    println(FastCompare("hello", "world"))  // -1
    println(FastCompare("abc", "abc"))      // 0
    println(FastCompare("world", "hello"))  // 1
}
```

```asm
// string_amd64.s
#include "textflag.h"

// func FastCompare(a, b string) int
// 返回: -1 if a < b, 0 if a == b, 1 if a > b
TEXT ·FastCompare(SB), NOSPLIT, $0-40
    MOVQ a_data+0(FP), SI
    MOVQ a_len+8(FP), CX
    MOVQ b_data+16(FP), DI
    MOVQ b_len+24(FP), DX
    
    // 比较长度
    CMPQ CX, DX
    JL   aShorter
    JG   bShorter
    
    // 长度相等，比较内容
    // CX = min(len(a), len(b))
compareLoop:
    TESTQ CX, CX
    JZ    equal
    
    MOVBQZX (SI), AX
    MOVBQZX (DI), BX
    CMPQ AX, BX
    JL   aLess
    JG   aGreater
    
    INCQ SI
    INCQ DI
    DECQ CX
    JMP  compareLoop
    
equal:
    XORQ AX, AX
    MOVQ AX, ret+32(FP)
    RET
    
aShorter:
    // a更短，可能前缀相同
    JMP compareLoop
    
bShorter:
    // b更短
    MOVQ CX, R8         // 保存min length
    MOVQ DX, CX         // CX = b的长度
    JMP compareLoop
    
aLess:
    MOVQ $-1, AX
    MOVQ AX, ret+32(FP)
    RET
    
aGreater:
    MOVQ $1, AX
    MOVQ AX, ret+32(FP)
    RET

// func StringHash(s string) uint64
TEXT ·StringHash(SB), NOSPLIT, $0-24
    MOVQ s_data+0(FP), SI
    MOVQ s_len+8(FP), CX
    
    XORQ AX, AX         // 哈希值
    MOVQ $1099511628211, BX  // FNV质数
    
hashLoop:
    TESTQ CX, CX
    JZ    done
    
    XORQ (SI), AX
    IMULQ BX, AX
    
    INCQ SI
    DECQ CX
    JMP  hashLoop
    
done:
    MOVQ AX, ret+16(FP)
    RET
```

---

## 内存操作

### 快速内存复制

```go
// mem.go
package main

// 快速内存复制
func FastCopy(dst, src []byte) int

// 内存清零
func FastZero(dst []byte)

func main() {
    src := []byte("hello world")
    dst := make([]byte, len(src))
    
    n := FastCopy(dst, src)
    println("copied:", n)
}
```

```asm
// mem_amd64.s
#include "textflag.h"

// func FastCopy(dst, src []byte) int
TEXT ·FastCopy(SB), NOSPLIT, $0-56
    MOVQ dst_data+0(FP), DI
    MOVQ src_data+24(FP), SI
    MOVQ src_len+32(FP), CX
    
    // 保存返回值
    MOVQ CX, AX
    
    // 大块使用向量复制
    MOVQ CX, DX
    SHRQ $5, DX         // 32字节块数量
    SHLQ $5, DX
    SUBQ DX, CX         // 剩余字节
    
vectorCopy:
    TESTQ DX, DX
    JZ    byteCopy
    
    VMOVDQU (SI), Y0
    VMOVDQU Y0, (DI)
    
    ADDQ $32, SI
    ADDQ $32, DI
    SUBQ $32, DX
    JMP  vectorCopy
    
byteCopy:
    TESTQ CX, CX
    JZ    done
    
    MOVB (SI), BX
    MOVB BX, (DI)
    
    INCQ SI
    INCQ DI
    DECQ CX
    JMP  byteCopy
    
done:
    VZEROUPPER
    MOVQ AX, ret+48(FP)
    RET

// func FastZero(dst []byte)
TEXT ·FastZero(SB), NOSPLIT, $0-24
    MOVQ dst_data+0(FP), DI
    MOVQ dst_len+8(FP), CX
    
    // 使用VPXOR快速清零
    VPXOR Y0, Y0, Y0    // Y0 = 0
    
vectorZero:
    CMPQ CX, $32
    JB   byteZero
    
    VMOVDQU Y0, (DI)
    ADDQ $32, DI
    SUBQ $32, CX
    JMP  vectorZero
    
byteZero:
    TESTQ CX, CX
    JZ    done
    
    MOVB $0, (DI)
    INCQ DI
    DECQ CX
    JMP  byteZero
    
done:
    VZEROUPPER
    RET
```

---

## 小结

```
┌─────────────────────────────────────────────────────────────────┐
│                    实战案例要点                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                    性能优化                               │ │
│  ├───────────────────────────────────────────────────────────┤ │
│  │ • 使用SIMD指令处理批量数据                               │ │
│  │ • 避免分支预测失败（使用CMOV等）                         │ │
│  │ • 展开循环减少开销                                       │ │
│  │ • 考虑缓存友好性                                         │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                    原子操作                               │ │
│  ├───────────────────────────────────────────────────────────┤ │
│  │ • 使用LOCK前缀保证原子性                                 │ │
│  │ • XADD用于原子增减                                       │ │
│  │ • CMPXCHG用于CAS操作                                    │ │
│  │ • XCHG用于原子交换                                       │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                    注意事项                               │ │
│  ├───────────────────────────────────────────────────────────┤ │
│  │ • 检查CPU特性再使用高级指令                              │ │
│  │ • 使用VZEROUPPER清理YMM寄存器                            │ │
│  │ • 正确处理边界条件                                       │ │
│  │ • 保持与Go ABI兼容                                       │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
