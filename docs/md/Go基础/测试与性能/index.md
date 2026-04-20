# 测试与性能

> Go语言的测试框架、基准测试与性能优化
>
> **为什么测试很重要？** 测试是保证代码质量的关键手段。编写测试可以帮助你：1) 验证代码行为符合预期；2) 防止回归（修改代码后破坏原有功能）；3) 文档代码用法（测试就是最好的示例）。Go 语言内置测试框架，无需引入第三方库，降低了测试的门槛。
>
> **Go 测试的特点：** Go 的测试设计简洁实用：1) 测试文件以 `_test.go` 结尾，与被测代码放在一起；2) 测试函数以 `Test` 开头，参数是 `*testing.T`；3) 没有断言库，用 `if` 判断 + `t.Error` 报错；4) 内置基准测试和性能分析工具。这种"约定优于配置"的设计让测试变得简单。

---

## 目录

- [11.1 单元测试](./单元测试/index.md)
- [11.2 表驱动测试](./表驱动测试/index.md)
- [11.3 Mock测试](./Mock测试/index.md)
- [11.4 基准测试](./基准测试/index.md)
- [11.5 性能分析](./性能分析/index.md)

---

## 模块概览

> **本节要点：** 理解 Go 测试框架的核心设计——约定优于配置，无需第三方库。

Go语言内置了强大的测试框架，无需额外依赖即可进行专业的测试和性能分析。

### 核心概念

> **Go 内置测试框架**，无需额外依赖即可进行专业的测试和性能分析。

**测试文件约定：**

```
┌─────────────────────────────────────────────────────────────┐
│                    Go 测试文件结构                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   项目目录:                                                 │
│   myapp/                                                    │
│   ├── calc.go           # 业务代码                         │
│   ├── calc_test.go      # 测试文件（同一目录）             │
│   ├── utils.go                                            │
│   ├── utils_test.go                                       │
│   └── README.md                                           │
│                                                             │
│   测试文件命名规则:                                         │
│   - 文件名必须以 _test.go 结尾                             │
│   - 测试函数必须以 Test 开头                               │
│   - 基准测试必须以 Benchmark 开头                          │
│   - 示例函数必须以 Example 开头                            │
│                                                             │
│   测试函数签名:                                             │
│   func TestXxx(t *testing.T)     # 单元测试                │
│   func BenchmarkXxx(b *testing.B) # 基准测试               │
│   func ExampleXxx()              # 示例测试                │
│                                                             │
│   运行测试:                                                 │
│   go test              # 运行当前包的所有测试              │
│   go test -v           # 详细输出                          │
│   go test ./...        # 运行所有包的测试                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```
测试与性能
├── 单元测试
│   ├── 测试函数 (TestXxx)
│   ├── 测试断言
│   ├── 测试组织
│   └── 测试辅助函数
├── 表驱动测试
│   ├── 测试表设计
│   ├── 子测试
│   └── 并行测试
├── Mock测试
│   ├── 接口Mock
│   ├── 依赖注入
│   └── Mock框架
├── 基准测试
│   ├── 基准函数 (BenchmarkXxx)
│   ├── 性能比较
│   ├── 内存分配分析
│   └── 并行基准测试
└── 性能分析
    ├── CPU分析 (pprof)
    ├── 内存分析
    ├── goroutine分析
    └── 火焰图
```

### 学习目标

- 掌握单元测试的编写方法
- 掌握表驱动测试的设计模式
- 了解Mock测试技术
- 掌握基准测试的使用
- 熟练使用pprof进行性能分析

---

## 快速参考

### 单元测试

```go
// calc_test.go
package calc

import "testing"

func TestAdd(t *testing.T) {
    result := Add(1, 2)
    if result != 3 {
        t.Errorf("Add(1, 2) = %d; want 3", result)
    }
}

// 子测试
func TestOperations(t *testing.T) {
    t.Run("Add", func(t *testing.T) {
        if Add(1, 2) != 3 {
            t.Error("add failed")
        }
    })
    
    t.Run("Subtract", func(t *testing.T) {
        if Subtract(3, 2) != 1 {
            t.Error("subtract failed")
        }
    })
}
```

### 表驱动测试

```go
func TestAddTable(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positive", 1, 2, 3},
        {"negative", -1, -2, -3},
        {"zero", 0, 0, 0},
        {"mixed", -1, 1, 0},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Add(tt.a, tt.b)
            if result != tt.expected {
                t.Errorf("Add(%d, %d) = %d; want %d",
                    tt.a, tt.b, result, tt.expected)
            }
        })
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

// 并行基准测试
func BenchmarkAddParallel(b *testing.B) {
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            Add(1, 2)
        }
    })
}
```

### 运行测试命令

```bash
# 运行所有测试
go test

# 详细输出
go test -v

# 运行特定测试
go test -run TestAdd

# 测试覆盖率
go test -cover
go test -coverprofile=coverage.out
go tool cover -html=coverage.out

# 基准测试
go test -bench=.
go test -bench=. -benchmem

# 性能分析
go test -cpuprofile=cpu.prof -bench=.
go test -memprofile=mem.prof -bench=.

# 使用pprof分析
go tool pprof cpu.prof
```

---

## 测试工具速查

### testing包常用函数

```go
// 测试控制
t.Error(args...)      // 记录错误，继续执行
t.Fatal(args...)      // 记录错误，停止测试
t.Skip(args...)       // 跳过当前测试
t.SkipNow()           // 立即跳过
t.Parallel()          // 标记为并行测试

// 日志输出
t.Log(args...)        // 记录日志（-v时显示）
t.Logf(format, args...)  // 格式化日志

// 子测试
t.Run(name, func(t *testing.T))

// 清理
t.Cleanup(func())
```

### benchmark常用函数

```go
// 重置计时器
b.ResetTimer()

// 暂停/恢复计时
b.StopTimer()
b.StartTimer()

// 报告内存分配
b.ReportAllocs()

// 设置字节处理量
b.SetBytes(n int64)

// 并行测试
b.RunParallel(func(pb *testing.PB))
b.SetParallelism(p int)
```

---

## 参考资料

- 《Go语言圣经》第十一章
- [testing包文档](https://pkg.go.dev/testing)
- [Go测试指南](https://go.dev/doc/tutorial/add-a-test)
- [pprof文档](https://pkg.go.dev/runtime/pprof)
- [go test命令](https://pkg.go.dev/cmd/go#hdr-Testing_flags)
