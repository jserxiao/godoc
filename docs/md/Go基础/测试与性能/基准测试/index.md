# 基准测试

> Go语言的基准测试和性能分析

---

## 目录

- [基准函数](#基准函数)
- [运行基准测试](#运行基准测试)
- [性能比较](#性能比较)
- [性能分析](#性能分析)
- [优化建议](#优化建议)

---

## 基准函数

### 基本语法

```go
// 文件名: xxx_test.go
// 函数名: BenchmarkXxx
// 参数: b *testing.B

func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(1, 2)
    }
}
```

### b.N 说明

- `b.N` 由测试框架自动调整
- 测试运行足够长的时间以获得可靠结果
- 不要修改 b.N

### 重置计时器

```go
func BenchmarkLargeData(b *testing.B) {
    // 准备数据（不计入基准时间）
    data := makeLargeData()
    
    b.ResetTimer()  // 重置计时器
    
    for i := 0; i < b.N; i++ {
        process(data)
    }
}
```

### 停止/恢复计时

```go
func BenchmarkWithSetup(b *testing.B) {
    for i := 0; i < b.N; i++ {
        b.StopTimer()
        data := prepareData()  // 不计入时间
        b.StartTimer()
        
        process(data)
    }
}
```

---

## 运行基准测试

### 基本命令

```bash
# 运行所有基准测试
go test -bench=.

# 运行指定基准测试
go test -bench=BenchmarkAdd

# 运行匹配正则的测试
go test -bench="Add|Sub"

# 运行所有包的基准测试
go test -bench=. ./...
```

### 输出说明

```bash
go test -bench=.

# 输出:
# BenchmarkAdd-8    1000000000    0.256 ns/op
#                    ↑ 执行次数    ↑ 每次操作耗时
```

### 显示内存分配

```bash
go test -bench=. -benchmem

# 输出:
# BenchmarkAdd-8    1000000000    0.256 ns/op    0 B/op    0 allocs/op
#                                                   ↑ 内存分配  ↑ 分配次数
```

### 控制运行时间

```bash
# 运行指定时间
go test -bench=. -benchtime=5s

# 运行指定次数
go test -bench=. -benchtime=1000x

# 多次运行取平均
go test -bench=. -count=5
```

---

## 性能比较

### 比较不同实现

```go
func BenchmarkSliceAppend(b *testing.B) {
    for i := 0; i < b.N; i++ {
        var s []int
        for j := 0; j < 100; j++ {
            s = append(s, j)
        }
    }
}

func BenchmarkSlicePrealloc(b *testing.B) {
    for i := 0; i < b.N; i++ {
        s := make([]int, 0, 100)
        for j := 0; j < 100; j++ {
            s = append(s, j)
        }
    }
}
```

### 子基准测试

```go
func BenchmarkParse(b *testing.B) {
    b.Run("JSON", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            json.Parse(data)
        }
    })
    
    b.Run("XML", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            xml.Parse(data)
        }
    })
}
```

### benchstat工具

```bash
# 安装
go install golang.org/x/perf/cmd/benchstat@latest

# 保存基准结果
go test -bench=. -count=5 > old.txt

# 修改代码后再次运行
go test -bench=. -count=5 > new.txt

# 比较结果
benchstat old.txt new.txt
```

---

## 性能分析

### CPU分析

```bash
# 生成CPU profile
go test -bench=. -cpuprofile=cpu.out

# 分析
go tool pprof cpu.out

# 常用pprof命令
# top10   - 前10个热点
# list 函数名 - 查看函数代码
# web     - 生成可视化图
```

### 内存分析

```bash
# 生成内存profile
go test -bench=. -memprofile=mem.out

# 分析
go tool pprof mem.out

# 查看内存分配
(pprof) top10
(pprof) list 函数名
```

### 在线pprof

```go
import (
    "net/http"
    _ "net/http/pprof"
)

func main() {
    go func() {
        http.ListenAndServe(":6060", nil)
    }()
    // ...
}
```

```bash
# 访问pprof
go tool pprof http://localhost:6060/debug/pprof/profile
go tool pprof http://localhost:6060/debug/pprof/heap
```

### trace分析

```go
import (
    "os"
    "runtime/trace"
)

func main() {
    f, _ := os.Create("trace.out")
    defer f.Close()
    trace.Start(f)
    defer trace.Stop()
    
    // ...
}
```

```bash
# 查看trace
go tool trace trace.out
```

---

## 优化建议

### 常见优化点

```go
// 1. 预分配切片
// 不推荐
var s []int
for i := 0; i < 1000; i++ {
    s = append(s, i)
}

// 推荐
s := make([]int, 0, 1000)
for i := 0; i < 1000; i++ {
    s = append(s, i)
}

// 2. 预分配map
m := make(map[int]int, 1000)

// 3. 使用strings.Builder
var b strings.Builder
b.Grow(100)  // 预分配
for i := 0; i < 10; i++ {
    b.WriteString("hello")
}

// 4. 避免不必要的转换
// 不推荐
s := string(bytes)  // 每次都复制

// 推荐：如果只读，使用[]byte

// 5. 使用sync.Pool复用对象
var pool = sync.Pool{
    New: func() interface{} {
        return &Buffer{}
    },
}
```

### 逃逸分析

```bash
# 查看逃逸分析
go build -gcflags="-m"

# 输出示例
# ./main.go:10:6: moved to heap: x
```

---

## 学习清单

- [ ] 掌握基准函数的编写
- [ ] 掌握运行基准测试的方法
- [ ] 掌握性能比较
- [ ] 掌握pprof性能分析
- [ ] 了解常见优化技巧

---

## 参考资料

- 《Go语言圣经》第十一章
- [testing包文档](https://pkg.go.dev/testing)
- [pprof文档](https://pkg.go.dev/runtime/pprof)
