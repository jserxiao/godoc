# 测试与性能

> Go语言的测试框架和性能优化

---

## 目录

- [11.1 单元测试](./单元测试/index.md)
- [11.2 基准测试](./基准测试/index.md)

---

## 模块概览

Go语言内置了强大的测试框架，无需额外依赖。

### 核心概念

```
测试与性能
├── 单元测试
│   ├── 测试函数
│   ├── 表驱动测试
│   ├── 测试覆盖率
│   └── Mock技术
├── 基准测试
│   ├── 基准函数
│   ├── 性能比较
│   └── 性能分析
└── 其他测试
    ├── Example测试
    ├── Fuzzing测试
    └── 集成测试
```

### 学习目标

- 掌握单元测试的编写
- 掌握基准测试的使用
- 了解测试覆盖率分析
- 了解性能分析工具

---

## 快速参考

### 单元测试

```go
func TestAdd(t *testing.T) {
    result := Add(1, 2)
    if result != 3 {
        t.Errorf("Add(1, 2) = %d; want 3", result)
    }
}
```

### 基准测试

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(1, 2)
    }
}
```

### 运行测试

```bash
go test
go test -v
go test -cover
go test -bench=.
```

---

## 参考资料

- 《Go语言圣经》第十一章
- [testing包文档](https://pkg.go.dev/testing)
