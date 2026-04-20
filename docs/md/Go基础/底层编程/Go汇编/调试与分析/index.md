# 调试与分析

> 汇编代码的调试和分析技巧

## 查看编译输出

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

## 反汇编技巧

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

## 性能分析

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

## 常见问题调试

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

## 使用GDB调试

```bash
# 编译时禁用优化
go build -gcflags="-N -l" -o app main.go

# 启动GDB
gdb ./app

# 常用命令
(gdb) break main.main      # 设置断点
(gdb) run                  # 运行程序
(gdb) step                 # 单步执行
(gdb) next                 # 下一步
(gdb) print $rax           # 打印寄存器
(gdb) info registers       # 查看所有寄存器
(gdb) disassemble          # 反汇编当前函数
(gdb) x/10i $pc            # 查看接下来10条指令
```

## 常见错误排查

| 错误现象 | 可能原因 | 解决方法 |
|----------|----------|----------|
| 栈溢出 | 栈帧大小错误 | 检查$framesize设置 |
| 参数错误 | 偏移量计算错误 | 检查FP偏移 |
| 寄存器破坏 | 未保存被调用者保存寄存器 | 保存BP等寄存器 |
| 对齐错误 | 数据未对齐 | 注意对齐要求 |
| SIGBUS | 非法内存访问 | 检查指针和内存访问 |

## 学习要点

- 掌握查看汇编输出的方法
- 学会使用GDB调试汇编代码
- 了解性能分析工具的使用
- 熟悉常见错误的排查方法
