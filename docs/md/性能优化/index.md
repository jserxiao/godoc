# 性能优化

> 本章节介绍Go语言的性能优化技巧

---

## 目录

- [18.1 性能分析基础](#181-性能分析基础)
- [18.2 CPU优化](#182-cpu优化)
- [18.3 内存优化](#183-内存优化)
- [18.4 GC优化](#184-gc优化)
- [18.5 并发优化](#185-并发优化)
- [18.6 I/O优化](#186-io优化)
- [18.7 编译优化](#187-编译优化)
- [18.8 性能调优案例](#188-性能调优案例)

---

## 18.1 性能分析基础

### 学习清单

- [ ] 性能指标（CPU、内存、延迟、吞吐量）
- [ ] 性能基准建立
- [ ] 性能测试方法论
- [ ] 性能分析工具链

### 性能指标

| 指标 | 说明 |
|------|------|
| CPU使用率 | 处理器占用情况 |
| 内存使用 | 内存分配和占用 |
| 延迟（Latency） | 请求响应时间 |
| 吞吐量（Throughput） | 单位时间处理请求数 |
| 错误率 | 请求失败比例 |

### 分析工具

```bash
# pprof
go tool pprof cpu.prof
go tool pprof http://localhost:6060/debug/pprof/profile

# trace
go tool trace trace.out

# 逃逸分析
go build -gcflags="-m"

# 汇编查看
go build -gcflags="-S"
```

---

## 18.2 CPU优化

### 学习清单

- [ ] CPU性能分析
- [ ] 热点函数识别
- [ ] 算法优化
- [ ] 减少计算复杂度
- [ ] 并行计算
- [ ] CGO调用优化

### CPU分析

```go
import "runtime/pprof"

// CPU分析
f, _ := os.Create("cpu.prof")
pprof.StartCPUProfile(f)
defer pprof.StopCPUProfile()

// 热点分析
// go tool pprof -http=:8080 cpu.prof
// 查看 top, list, web
```

### 优化技巧

1. **算法优化**：选择合适的数据结构和算法
2. **减少循环次数**：优化循环逻辑
3. **并行计算**：使用goroutine并行处理
4. **避免重复计算**：缓存计算结果

---

## 18.3 内存优化

### 学习清单

- [ ] 内存分配分析
- [ ] 逃逸分析（go build -gcflags="-m"）
- [ ] 减少内存分配
- [ ] 对象池（sync.Pool）
- [ ] 预分配切片容量
- [ ] 字符串优化
- [ ] 结构体字段对齐
- [ ] 内存复用技巧

### 逃逸分析

```bash
# 查看逃逸分析
go build -gcflags="-m"

# 输出示例
# ./main.go:10:6: moved to heap: x
```

### 内存优化技巧

```go
// 1. 预分配切片容量
s := make([]int, 0, 1000)  // 预分配容量避免多次扩容

// 2. 使用sync.Pool
var pool = sync.Pool{
    New: func() interface{} { return &Object{} },
}
obj := pool.Get().(*Object)
// 使用obj...
pool.Put(obj)

// 3. 字符串优化
// 不好
s := s1 + s2 + s3

// 好
var b strings.Builder
b.WriteString(s1)
b.WriteString(s2)
b.WriteString(s3)
s := b.String()

// 4. 结构体字段对齐
// 调整字段顺序减少内存占用
type Bad struct {
    a bool  // 1 byte + 7 padding
    b int64 // 8 bytes
    c bool  // 1 byte + 7 padding
}  // 总共24 bytes

type Good struct {
    b int64 // 8 bytes
    a bool  // 1 byte
    c bool  // 1 byte + 6 padding
}  // 总共16 bytes
```

---

## 18.4 GC优化

### 学习清单

- [ ] GC工作原理
- [ ] GOGC环境变量
- [ ] GC调优
- [ ] 减少GC压力
- [ ] 内存泄漏检测
- [ ] offheap内存

### GC调优

```bash
# 设置GC百分比（默认100）
GOGC=100 go run main.go

# 禁用GC（不推荐）
GOGC=off go run main.go

# 内存限制（Go 1.19+）
GOMEMLIMIT=1GiB go run main.go
```

### GC监控

```go
// 查看GC统计
var stats debug.GCStats
debug.ReadGCStats(&stats)
fmt.Printf("GC Count: %d\n", stats.NumGC)
fmt.Printf("GC Pause: %v\n", stats.PauseTotal)
```

---

## 18.5 并发优化

### 学习清单

- [ ] Goroutine数量控制
- [ ] Channel缓冲优化
- [ ] 锁优化（减少锁粒度）
- [ ] 无锁编程
- [ ] false sharing问题
- [ ] Goroutine调度优化

### 并发优化技巧

```go
// 1. 控制goroutine数量
sem := make(chan struct{}, runtime.NumCPU())
for i := 0; i < 1000; i++ {
    sem <- struct{}{}
    go func() {
        defer func() { <-sem }()
        // 工作任务
    }()
}

// 2. 减少锁粒度
// 不好：大锁
var mu sync.Mutex
func process() {
    mu.Lock()
    // 大量操作
    mu.Unlock()
}

// 好：分段锁
var shards [16]struct {
    mu sync.Mutex
    m  map[string]int
}

// 3. 使用atomic避免锁
var counter int64
atomic.AddInt64(&counter, 1)  // 无锁

// 4. Channel缓冲
ch := make(chan int, 100)  // 带缓冲减少阻塞
```

---

## 18.6 I/O优化

### 学习清单

- [ ] 文件I/O优化
- [ ] 网络I/O优化
- [ ] 缓冲区大小调优
- [ ] 零拷贝技术
- [ ] 异步I/O

### I/O优化技巧

```go
// 1. 使用bufio
r := bufio.NewReaderSize(file, 64*1024)  // 大缓冲区
w := bufio.NewWriterSize(file, 64*1024)

// 2. 批量读写
buf := make([]byte, 64*1024)
n, _ := file.Read(buf)

// 3. 零拷贝（Linux）
// sendfile系统调用
// io.Copy(dst, src) 内部可能使用零拷贝

// 4. 连接池
var pool = &sync.Pool{
    New: func() interface{} {
        conn, _ := net.Dial("tcp", "localhost:8080")
        return conn
    },
}
```

---

## 18.7 编译优化

### 学习清单

- [ ] 内联优化
- [ ] 逃逸分析优化
- [ ] 死代码消除
- [ ] 编译标志（-ldflags）
- [ ] 二进制文件优化（-ldflags="-s -w"）
- [ ] PGO优化（Go 1.20+）

### 编译优化

```bash
# 减小二进制大小
go build -ldflags="-s -w" main.go

# 进一步压缩
upx main

# 内联优化
go build -gcflags="-l" main.go  # 禁用内联
go build -gcflags="-l=4" main.go  # 更激进的内联

# PGO优化（Go 1.20+）
# 1. 生成profile
go test -cpuprofile=cpu.prof -bench=.
# 2. 使用profile编译
go build -pgo=cpu.prof main.go

# 交叉编译
GOOS=linux GOARCH=amd64 go build
```

---

## 18.8 性能调优案例

### 学习清单

- [ ] JSON序列化优化
- [ ] HTTP服务优化
- [ ] 数据库访问优化
- [ ] 缓存策略优化
- [ ] 连接池优化

### 优化案例

```go
// 1. JSON序列化优化
// 使用json-iterator
import jsoniter "github.com/json-iterator/go"
var json = jsoniter.ConfigCompatibleWithStandardLibrary

// 使用预编译模式
// easyjson、ffjson

// 2. HTTP服务优化
server := &http.Server{
    Addr: ":8080",
    Handler: mux,
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second,
}

// 3. 数据库连接池
db.SetMaxOpenConns(100)
db.SetMaxIdleConns(10)
db.SetConnMaxLifetime(time.Hour)

// 4. 缓存热点数据
var cache sync.Map
func getData(key string) interface{} {
    if v, ok := cache.Load(key); ok {
        return v
    }
    v := fetchFromDB(key)
    cache.Store(key, v)
    return v
}
```

---

## 参考资料

- [pprof文档](https://golang.org/pkg/runtime/pprof/)
- [Go性能优化建议](https://github.com/dgryski/go-perfbook)
- [Go GC指南](https://tip.golang.org/doc/gc-guide)
