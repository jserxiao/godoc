# 测试与性能

> 本章节介绍Go语言的测试框架和性能分析工具

---

## 目录

- [11.1 单元测试](#111-单元测试)
- [11.2 测试技巧](#112-测试技巧)
- [11.3 基准测试](#113-基准测试)
- [11.4 示例测试](#114-示例测试)
- [11.5 模糊测试](#115-模糊测试)
- [11.6 性能分析](#116-性能分析)

---

## 11.1 单元测试

### 学习清单

- [ ] testing包
- [ ] Test函数命名规范
- [ ] 测试文件命名（_test.go）
- [ ] 测试运行（go test）
- [ ] 测试跳过（t.Skip）
- [ ] 测试并行（t.Parallel）
- [ ] 测试清理（t.Cleanup）

### 基础测试

```go
// math_test.go
package mypackage

import "testing"

func TestAdd(t *testing.T) {
    result := Add(2, 3)
    if result != 5 {
        t.Errorf("Add(2, 3) = %d; want 5", result)
    }
}

// 运行测试
// go test
// go test -v
// go test -run TestAdd
```

### 测试清理

```go
func TestWithCleanup(t *testing.T) {
    // 创建临时文件
    f, err := os.CreateTemp("", "test")
    if err != nil {
        t.Fatal(err)
    }
    
    // 注册清理函数
    t.Cleanup(func() {
        os.Remove(f.Name())
    })
    
    // 测试代码...
}
```

---

## 11.2 测试技巧

### 学习清单

- [ ] 表驱动测试（Table-Driven Tests）
- [ ] 子测试（t.Run）
- [ ] 测试覆盖率（go test -cover）
- [ ] 测试辅助函数
- [ ] Mock与Stub
- [ ] testify测试框架
- [ ] gomock
- [ ] testify/suite
- [ ] Golden文件测试

### 表驱动测试

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positive", 2, 3, 5},
        {"negative", -1, -1, -2},
        {"zero", 0, 0, 0},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Add(tt.a, tt.b)
            if result != tt.expected {
                t.Errorf("got %d, want %d", result, tt.expected)
            }
        })
    }
}
```

### testify框架

```go
import (
    "testing"
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"
)

func TestWithTestify(t *testing.T) {
    // assert - 失败继续执行
    assert.Equal(t, 5, Add(2, 3))
    
    // require - 失败立即停止
    require.NotNil(t, obj)
}
```

---

## 11.3 基准测试

### 学习清单

- [ ] Benchmark函数
- [ ] 基准测试运行（go test -bench）
- [ ] benchstat比较工具
- [ ] 性能比较
- [ ] 内存分配统计（-benchmem）

### 基准测试

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(1, 2)
    }
}

// 运行基准测试
// go test -bench=.
// go test -bench=. -benchmem
// go test -bench=. -benchtime=10s
```

### benchstat

```bash
# 保存基准测试结果
go test -bench=. -count=5 > old.txt

# 优化代码后再次运行
go test -bench=. -count=5 > new.txt

# 比较
benchstat old.txt new.txt
```

---

## 11.4 示例测试

### 学习清单

- [ ] Example函数
- [ ] 示例文档生成
- [ ] 示例测试验证
- [ ] Output注释

### 示例测试

```go
func ExampleAdd() {
    fmt.Println(Add(1, 2))
    // Output: 3
}

// 带后缀的示例
func ExampleAdd_negative() {
    fmt.Println(Add(-1, -2))
    // Output: -3
}
```

---

## 11.5 模糊测试

### 学习清单

- [ ] Fuzz函数（Go 1.18+）
- [ ] 模糊测试运行
- [ ] 模糊测试语料库
- [ ] testing.F

### 模糊测试

```go
func FuzzAdd(f *testing.F) {
    // 添加种子语料
    f.Add(1, 2)
    f.Add(-1, -2)
    
    f.Fuzz(func(t *testing.T, a, b int) {
        result := Add(a, b)
        // 验证结果
        if result-a != b {
            t.Errorf("invalid result")
        }
    })
}

// 运行
// go test -fuzz=FuzzAdd
```

---

## 11.6 性能分析

### 学习清单

- [ ] pprof工具
- [ ] CPU分析（go tool pprof）
- [ ] 内存分析
- [ ] goroutine分析
- [ ] heap分析
- [ ] block分析
- [ ] mutex分析
- [ ] trace工具
- [ ] 火焰图生成
- [ ] net/http/pprof

### pprof使用

```go
import (
    "runtime/pprof"
    "os"
)

// CPU分析
f, _ := os.Create("cpu.prof")
pprof.StartCPUProfile(f)
defer pprof.StopCPUProfile()

// 内存分析
f, _ := os.Create("mem.prof")
pprof.WriteHeapProfile(f)
f.Close()
```

### 命令行分析

```bash
# 生成CPU分析
go test -cpuprofile=cpu.prof -bench=.

# 查看分析
go tool pprof cpu.prof

# 常用命令（在pprof交互中）
# top10    - 查看 top 10
# list Add - 查看函数详情
# web      - 生成火焰图
```

### HTTP pprof

```go
import _ "net/http/pprof"

func main() {
    go func() {
        http.ListenAndServe(":6060", nil)
    }()
    
    // 主程序...
}

// 访问分析
// http://localhost:6060/debug/pprof/
```

---

## 参考资料

- 《Go语言圣经》第十一章
- [Go测试官方文档](https://golang.org/pkg/testing/)
- [pprof文档](https://golang.org/pkg/runtime/pprof/)
