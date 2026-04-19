# 性能分析

> Go程序性能分析与优化

---

## 目录

- [pprof工具](#pprof工具)
- [CPU分析](#cpu分析)
- [内存分析](#内存分析)
- [trace工具](#trace工具)

---

## pprof工具

### 开启pprof

```go
import (
    "net/http"
    _ "net/http/pprof"
)

func main() {
    go func() {
        http.ListenAndServe(":6060", nil)
    }()
    
    // 业务代码...
}
```

### 访问pprof

```bash
# 浏览器访问
http://localhost:6060/debug/pprof/

# 命令行工具
go tool pprof http://localhost:6060/debug/pprof/profile

# 保存profile
curl -o cpu.prof http://localhost:6060/debug/pprof/profile?seconds=30
curl -o mem.prof http://localhost:6060/debug/pprof/heap
```

---

## CPU分析

### 生成CPU profile

```bash
# 方式1：HTTP端点
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# 方式2：测试
go test -cpuprofile=cpu.prof -bench=.

# 方式3：代码
f, _ := os.Create("cpu.prof")
pprof.StartCPUProfile(f)
// ... 需要分析的代码
pprof.StopCPUProfile()
```

### 分析CPU profile

```bash
# 交互模式
go tool pprof cpu.prof

# 常用命令
(pprof) top10      # 显示top 10消耗CPU的函数
(pprof) list main  # 查看main函数的详细分析
(pprof) web        # 生成可视化图表（需要graphviz）
```

### 示例分析

```
(pprof) top10
Showing nodes accounting for 950ms, 95% of 1000ms total
      flat  flat%   sum%        cum   cum%
     400ms 40.00% 40.00%      400ms 40.00%  main.slowFunction
     300ms 30.00% 70.00%      300ms 30.00%  runtime.memmove
     200ms 20.00% 90.00%      200ms 20.00%  main.anotherSlow
      50ms  5.00% 95.00%       50ms  5.00%  runtime.mallocgc
```

---

## 内存分析

### 生成内存profile

```bash
# 方式1：HTTP端点
go tool pprof http://localhost:6060/debug/pprof/heap

# 方式2：测试
go test -memprofile=mem.prof -bench=.

# 方式3：代码
f, _ := os.Create("mem.prof")
runtime.GC()  // 强制GC获取准确数据
pprof.WriteHeapProfile(f)
f.Close()
```

### 分析内存profile

```bash
# 查看内存分配
go tool pprof -alloc_objects mem.prof

# 查看当前内存使用
go tool pprof -inuse_objects mem.prof

# 交互命令
(pprof) top10
(pprof) list functionName
(pprof) web
```

### 内存泄漏排查

```
(pprof) top
Showing nodes accounting for 100MB, 100% of 100MB total
      flat  flat%   sum%        cum   cum%
      80MB 80.00% 80.00%       80MB 80.00%  main.leakingFunction
      10MB 10.00% 90.00%       10MB 10.00%  runtime.malg
```

---

## trace工具

### 生成trace

```go
import (
    "runtime/trace"
    "os"
)

func main() {
    f, _ := os.Create("trace.out")
    defer f.Close()
    
    trace.Start(f)
    defer trace.Stop()
    
    // 业务代码...
}
```

### 分析trace

```bash
# 启动可视化工具
go tool trace trace.out

# 测试时生成trace
go test -trace=trace.out
```

### trace视图

```
trace工具视图：
┌─────────────────────────────────────┐
│ Goroutines                          │
│ ├── G1: main                        │
│ ├── G2: background                  │
│ └── G3: worker                      │
├─────────────────────────────────────┤
│ Network/Syscall                     │
│ ──────────────────────────────────  │
├─────────────────────────────────────┤
│ GC                                  │
│ ────┐    ┌──────┐    ┌────          │
│     └────┘      └────┘              │
├─────────────────────────────────────┤
│ Heap                                │
│     ▲                               │
│    ╱ ╲                              │
│   ╱   ╲                             │
└─────────────────────────────────────┘
```

---

## 学习清单

- [ ] 掌握pprof工具
- [ ] 掌握CPU分析
- [ ] 掌握内存分析
- [ ] 掌握trace工具

---

## 参考资料

- [pprof包](https://pkg.go.dev/runtime/pprof)
- [trace包](https://pkg.go.dev/runtime/trace)
- [Go性能优化](https://go.dev/blog/pprof)
