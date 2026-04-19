# 性能优化

> Go语言性能优化：分析工具、内存优化、并发优化

---

## 目录

- [18.1 性能分析](./性能分析/index.md)
- [18.2 内存优化](./内存优化/index.md)
- [18.3 并发优化](./并发优化/index.md)

---

## 模块概览

性能优化是提升程序效率的关键环节。

### 核心概念

```
性能优化
├── 性能分析
│   ├── pprof
│   ├── trace
│   └── benchmark
├── 内存优化
│   ├── 减少分配
│   ├── 对象池
│   └── 内存对齐
└── 并发优化
    ├── Goroutine池
    ├── 减少锁竞争
    └── 无锁编程
```

### 学习目标

- 掌握性能分析工具
- 掌握内存优化技巧
- 掌握并发优化策略

---

## 快速参考

### pprof分析

```bash
# CPU分析
go tool pprof http://localhost:6060/debug/pprof/profile

# 内存分析
go tool pprof http://localhost:6060/debug/pprof/heap
```

### Benchmark

```go
func BenchmarkProcess(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Process()
    }
}
```

---

## 参考资料

- 《Go语言高性能编程》
- [pprof文档](https://pkg.go.dev/runtime/pprof)
