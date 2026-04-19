# 性能分析

> Go语言性能分析工具：pprof、trace、benchmark

---

## 目录

- [pprof工具](#pprof工具)
- [trace工具](#trace工具)
- [benchmark基准测试](#benchmark基准测试)

---

## pprof工具

### 启用pprof

```go
import (
    "net/http"
    _ "net/http/pprof"
)

func main() {
    go func() {
        http.ListenAndServe(":6060", nil)
    }()
    
    // 程序主逻辑
    select {}
}
```

### CPU分析

```bash
# 采集30秒CPU数据
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# 交互模式
(pprof) top10        # 查看 top10
(pprof) list 函数名   # 查看函数代码
(pprof) web          # 生成火焰图

# 命令行模式
go tool pprof -top http://localhost:6060/debug/pprof/profile?seconds=30
go tool pprof -http=:8080 http://localhost:6060/debug/pprof/profile?seconds=30
```

### 内存分析

```bash
# 堆内存分析
go tool pprof http://localhost:6060/debug/pprof/heap

# 分配分析
go tool pprof http://localhost:6060/debug/pprof/allocs

# 查看内存分配
(pprof) top
(pprof) list 函数名
```

### Goroutine分析

```bash
# Goroutine分析
go tool pprof http://localhost:6060/debug/pprof/goroutine

# 查看goroutine数量和状态
(pprof) top
```

### 代码中嵌入pprof

```go
import (
    "os"
    "runtime/pprof"
)

func main() {
    // CPU分析
    f, _ := os.Create("cpu.prof")
    pprof.StartCPUProfile(f)
    defer pprof.StopCPUProfile()
    
    // 程序主逻辑
    
    // 内存分析
    f2, _ := os.Create("mem.prof")
    pprof.WriteHeapProfile(f2)
    f2.Close()
}
```

---

## trace工具

### 启用trace

```go
import (
    "os"
    "runtime/trace"
)

func main() {
    f, _ := os.Create("trace.out")
    trace.Start(f)
    defer trace.Stop()
    
    // 程序主逻辑
}
```

### 分析trace

```bash
# 查看trace
go tool trace trace.out

# 浏览器打开
# View trace: 时间线视图
# Goroutine analysis: Goroutine分析
# Network blocking profile: 网络阻塞分析
# Synchronization blocking profile: 同步阻塞分析
```

### trace分析内容

- **Goroutine调度**：查看goroutine的创建、执行、阻塞
- **GC活动**：查看垃圾回收的时机和耗时
- **系统调用**：查看系统调用的阻塞时间
- **网络事件**：查看网络I/O事件

---

## benchmark基准测试

### 编写Benchmark

```go
// 基准测试
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(1, 2)
    }
}

// 子测试
func BenchmarkProcess(b *testing.B) {
    b.Run("case1", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            processCase1()
        }
    })
    
    b.Run("case2", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            processCase2()
        }
    })
}
```

### 运行Benchmark

```bash
# 运行基准测试
go test -bench=.

# 显示内存分配
go test -bench=. -benchmem

# 运行指定时间
go test -bench=. -benchtime=5s

# 多次运行
go test -bench=. -count=5

# 生成CPU profile
go test -bench=. -cpuprofile=cpu.out

# 生成内存profile
go test -bench=. -memprofile=mem.out
```

### 分析Benchmark结果

```
BenchmarkAdd-8    1000000000    0.256 ns/op    0 B/op    0 allocs/op
                  ↑ 执行次数     ↑ 每次耗时     ↑ 内存分配  ↑ 分配次数
```

### 重置计时器

```go
func BenchmarkProcess(b *testing.B) {
    // 准备数据
    data := makeData()
    
    b.ResetTimer()  // 重置计时器
    
    for i := 0; i < b.N; i++ {
        process(data)
    }
}
```

### 停止/恢复计时

```go
func BenchmarkProcess(b *testing.B) {
    for i := 0; i < b.N; i++ {
        b.StopTimer()
        data := prepareData()
        b.StartTimer()
        
        process(data)
    }
}
```

### 报告内存分配

```go
func BenchmarkProcess(b *testing.B) {
    b.ReportAllocs()
    for i := 0; i < b.N; i++ {
        process()
    }
}
```

---

## 学习清单

- [ ] 掌握pprof的使用
- [ ] 掌握trace的使用
- [ ] 掌握benchmark的编写
- [ ] 能够分析性能瓶颈

---

## 参考资料

- [pprof文档](https://pkg.go.dev/runtime/pprof)
- [trace文档](https://pkg.go.dev/runtime/trace)
- [Go Diagnostics](https://golang.org/doc/diagnostics.html)
