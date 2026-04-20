# 与Go代码交互

> 汇编函数与Go函数的相互调用

## 从Go调用汇编函数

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

## 从汇编调用Go函数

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

## 导出汇编函数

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

## 调用运行时函数

```asm
// 调用runtime的函数
TEXT ·printInt(SB), NOSPLIT, $16-8
    MOVQ val+0(FP), AX
    MOVQ AX, 8(SP)
    CALL runtime·printint(SB)
    CALL runtime·printnl(SB)
    RET

// 分配内存
TEXT ·allocSlice(SB), NOSPLIT, $32-24
    MOVQ len+0(FP), AX
    MOVQ AX, 8(SP)      // 参数: length
    MOVQ AX, 16(SP)     // 参数: capacity
    CALL runtime·makeslice(SB)
    MOVQ 24(SP), AX     // 返回值: pointer
    MOVQ AX, ret+8(FP)
    RET
```

## Go调用约定

```
┌─────────────────────────────────────────────────────────────┐
│                    Go ABI 调用约定                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  参数传递:                                                  │
│  - 所有参数通过栈传递                                       │
│  - 参数按声明顺序从低地址到高地址排列                       │
│  - 返回值紧跟在参数之后                                     │
│                                                             │
│  栈帧布局:                                                  │
│  ┌─────────────┐                                           │
│  │   返回地址   │                                           │
│  ├─────────────┤                                           │
│  │   参数 N    │  FP+0                                     │
│  │   ...       │                                           │
│  │   参数 1    │                                           │
│  ├─────────────┤                                           │
│  │   返回值    │                                           │
│  ├─────────────┤                                           │
│  │   本地变量  │                                           │
│  │   ...       │  SP                                       │
│  └─────────────┘                                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 学习要点

- 掌握Go和汇编函数的相互调用
- 理解Go调用约定和栈帧布局
- 学会调用运行时函数
- 了解函数导出的方法
