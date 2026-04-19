# Go运行时与编译原理

> 本章节介绍Go语言的运行时机制和编译原理

---

## 目录

- [21.1 Go运行时](#211-go运行时)
- [21.2 内存管理](#212-内存管理)
- [21.3 垃圾回收](#213-垃圾回收)
- [21.4 编译原理](#214-编译原理)
- [21.5 链接器](#215-链接器)
- [21.6 运行时监控](#216-运行时监控)

---

## 21.1 Go运行时

### 学习清单

- [ ] runtime概述
- [ ] 调度器（Scheduler）
- [ ] GMP模型详解
- [ ] Goroutine调度原理
- [ ] 调度器抢占
- [ ] 系统调用处理
- [ ] 网络轮询器（Netpoller）

### GMP模型

```
G - Goroutine（协程）
M - Machine（操作系统线程）
P - Processor（处理器，逻辑CPU）
```

**调度流程**：
1. P持有一个本地运行队列
2. M从P的队列中获取G执行
3. 当G阻塞时，M释放P
4. 空闲M获取空闲P继续执行

### runtime包常用函数

```go
// 获取goroutine数量
runtime.NumGoroutine()

// 获取CPU数量
runtime.NumCPU()

// 获取内存统计
var m runtime.MemStats
runtime.ReadMemStats(&m)
fmt.Printf("Alloc = %v MB\n", m.Alloc/1024/1024)
fmt.Printf("TotalAlloc = %v MB\n", m.TotalAlloc/1024/1024)
fmt.Printf("Sys = %v MB\n", m.Sys/1024/1024)
fmt.Printf("NumGC = %v\n", m.NumGC)

// 手动触发GC
runtime.GC()

// 设置使用CPU数量
runtime.GOMAXPROCS(4)

// 主动让出CPU
runtime.Gosched()
```

---

## 21.2 内存管理

### 学习清单

- [ ] 内存分配器
- [ ] TCMalloc思想
- [ ] mcache、mcentral、mheap
- [ ] 内存逃逸分析
- [ ] 栈增长
- [ ] 堆栈区别

### 内存分配层级

```
mcache  -> 每个P独有，无锁
mcentral -> 中央缓存，多个P共享
mheap   -> 堆内存，向操作系统申请
```

### TCMalloc思想

1. 小对象（<32KB）从缓存分配
2. 大对象直接从堆分配
3. 多级缓存减少锁竞争

### 逃逸分析

```bash
# 查看逃逸分析
go build -gcflags="-m"

# 常见逃逸情况
// 1. 返回局部变量指针
// 2. 闭包捕获变量
// 3. 接口类型转换
// 4. 大对象
```

### 栈与堆

| 特性 | 栈 | 堆 |
|------|------|------|
| 分配速度 | 快 | 慢 |
| 管理方式 | 编译器自动 | 运行时GC |
| 大小限制 | 较小 | 较大 |
| 生命周期 | 函数返回后释放 | GC回收 |

---

## 21.3 垃圾回收

### 学习清单

- [ ] GC算法概述
- [ ] 三色标记法
- [ ] 写屏障
- [ ] 混合写屏障
- [ ] GC触发条件
- [ ] GC调优参数
- [ ] GC性能监控

### 三色标记法

```
白色 - 未访问对象
灰色 - 已访问，但引用的对象未全部访问
黑色 - 已访问，且引用的对象全部访问
```

**标记流程**：
1. 从根对象开始，标记为灰色
2. 遍历灰色对象，将其引用的白色对象标记为灰色
3. 处理完的灰色对象标记为黑色
4. 重复直到没有灰色对象
5. 清除所有白色对象

### 写屏障

解决并发标记时对象引用变化的问题。

**混合写屏障（Go 1.8+）**：
1. GC开始时，扫描栈上所有对象
2. GC期间，新创建的对象直接标记为黑色
3. 修改引用时，记录旧对象

### GC调优

```go
// 设置GC百分比
// GOGC=100 表示当堆大小增长100%时触发GC
// 默认值100
debug.SetGCPercent(100)

// 设置内存限制（Go 1.19+）
debug.SetMemoryLimit(1 << 30) // 1GB
```

### GC监控

```go
// 查看GC统计
var stats debug.GCStats
debug.ReadGCStats(&stats)
fmt.Printf("NumGC: %d\n", stats.NumGC)
fmt.Printf("PauseTotal: %v\n", stats.PauseTotal)

// 通过runtime/metrics监控
var m metrics.Sample
metrics.Read(m.Samples)
```

---

## 21.4 编译原理

### 学习清单

- [ ] 编译流程概述
- [ ] 词法分析
- [ ] 语法分析
- [ ] 抽象语法树（AST）
- [ ] 类型检查
- [ ] 中间代码生成
- [ ] 中间代码优化
- [ ] 机器码生成
- [ ] 链接过程

### 编译流程

```
源代码
  ↓
词法分析 (Scanner) → Token流
  ↓
语法分析 (Parser) → AST
  ↓
类型检查
  ↓
中间代码生成 (SSA)
  ↓
优化
  ↓
机器码生成
  ↓
链接 → 可执行文件
```

### AST操作

```go
// 解析Go代码为AST
fset := token.NewFileSet()
f, _ := parser.ParseFile(fset, "main.go", nil, parser.ParseComments)

// 遍历AST
ast.Inspect(f, func(n ast.Node) bool {
    switch x := n.(type) {
    case *ast.FuncDecl:
        fmt.Println("Function:", x.Name.Name)
    }
    return true
})
```

---

## 21.5 链接器

### 学习清单

- [ ] 静态链接
- [ ] 动态链接
- [ ] 符号解析
- [ ] 重定位
- [ ] 插件机制

### 链接选项

```bash
# 静态链接
go build -ldflags="-extldflags '-static'"

# 查看符号表
go tool nm myapp

# 查看依赖
ldd myapp  # Linux
otool -L myapp  # macOS
```

### 插件机制

```go
// 使用plugin包
p, _ := plugin.Open("myplugin.so")
f, _ := p.Lookup("MyFunc")
f.(func())()
```

---

## 21.6 运行时监控

### 学习清单

- [ ] pprof集成
- [ ] trace分析
- [ ] runtime/metrics
- [ ] expvar

### runtime/metrics（Go 1.21+）

```go
import "runtime/metrics"

// 获取所有可用指标
samples := []metrics.Sample{
    {Name: "/sched/goroutines:goroutines"},
    {Name: "/gc/heap/allocs:bytes"},
    {Name: "/gc/heap/goals:bytes"},
}

metrics.Read(samples)

for _, s := range samples {
    fmt.Printf("%s: %v\n", s.Name, s.Value)
}
```

### expvar

```go
import "expvar"

// 注册变量
var requests = expvar.NewInt("requests")
requests.Add(1)

// 访问 http://localhost:6060/debug/vars
```

---

## 参考资料

- 《Go语言设计与实现》
- [Go编译器源码](https://github.com/golang/go/tree/master/src/cmd/compile)
- [Go运行时源码](https://github.com/golang/go/tree/master/src/runtime)
- [Go垃圾回收](https://tip.golang.org/doc/gc-guide)
- [Go调度器](https://github.com/golang/go/blob/master/src/runtime/HACKING.md)
