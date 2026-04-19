# 垃圾回收

> Go语言垃圾回收机制

---

## 目录

- [GC算法](#gc算法)
- [三色标记](#三色标记)
- [写屏障](#写屏障)
- [GC调优](#gc调优)

---

## GC算法

### 演进历史

```
Go GC演进:
├── Go 1.3: 标记-清除 (STW)
├── Go 1.5: 三色并发标记
├── Go 1.8: 混合写屏障
└── Go 1.19: 软内存限制
```

### 设计目标

```
1. 低延迟: STW时间尽可能短
2. 并发执行: GC与用户代码并发
3. 简单高效: 无需用户干预
```

---

## 三色标记

### 三色不变性

```
白色: 未被标记的对象
灰色: 已标记，但其引用的对象未标记
黑色: 已标记，且其引用的对象都已标记
```

### 标记流程

```
1. 初始: 所有对象白色
2. 标记根对象: 根对象变灰色
3. 并发标记:
   - 取出灰色对象
   - 标记其引用为灰色
   - 该对象变黑色
4. 结束: 白色对象为垃圾
```

### 图解

```
初始状态:
[白色] [白色] [白色]

标记根:
[灰色] [白色] [白色]

并发标记:
[黑色] -> [灰色] -> [白色]

完成:
[黑色] [黑色] [白色(垃圾)]
```

---

## 写屏障

### 为什么需要写屏障

```
并发标记时，用户代码可能修改引用:
1. A(黑) -> B(白)
2. 用户代码: A.s = nil
3. 用户代码: C(灰) -> B
结果: B丢失（即使被引用）

问题: 黑色对象引用白色对象
```

### 混合写屏障

```go
// Go 1.8+ 混合写屏障
// 写入A.s = B时:
1. 标记B为灰色（Dijkstra写屏障）
2. 标记原A.s为灰色（Yuasa写屏障）

// 伪代码
func writeBarrier(slot *unsafe.Pointer, new unsafe.Pointer) {
    shade(new)           // 新对象标记灰色
    shade(*slot)         // 原对象标记灰色
    *slot = new
}
```

---

## GC调优

### GC百分比

```go
// GOGC环境变量
// 默认100，表示堆增长100%时触发GC

// 设置更大的值，减少GC频率，增加内存使用
GOGC=200 ./app

// 禁用GC（不推荐）
GOGC=off ./app
```

### 内存限制（Go 1.19+）

```go
// 设置软内存限制
import "runtime/debug"

debug.SetMemoryLimit(1 * 1024 * 1024 * 1024) // 1GB

// 或使用环境变量
// GOMEMLIMIT=1GiB ./app
```

### GC触发条件

```
1. 堆内存达到阈值
   - 上次GC后堆大小 * (1 + GOGC/100)

2. 定时触发
   - 2分钟未GC则强制触发

3. 手动触发
   - runtime.GC()
```

### 监控GC

```go
// 读取GC统计
var stats debug.GCStats
debug.ReadGCStats(&stats)

fmt.Println("GC次数:", stats.NumGC)
fmt.Println("GC总耗时:", stats.PauseTotal)

// 使用trace分析
f, _ := os.Create("trace.out")
trace.Start(f)
// ... 程序运行
trace.Stop()

// 查看
go tool trace trace.out
```

### 优化建议

```go
// 1. 减少堆分配
// 使用值类型代替指针类型

// 2. 使用对象池
var pool = sync.Pool{
    New: func() interface{} { return &Object{} },
}

// 3. 避免逃逸
// 让对象在栈上分配

// 4. 控制slice和map容量
s := make([]int, 0, 1000)  // 预分配

// 5. 使用strings.Builder
var b strings.Builder
b.Grow(1000)
```

---

## 学习清单

- [ ] 理解三色标记算法
- [ ] 理解写屏障机制
- [ ] 掌握GC调优方法
- [ ] 能够分析GC性能

---

## 参考资料

- [Go垃圾回收](https://go.dev/blog/ismmkeynote)
- [GC Pacer设计](https://go.dev/src/runtime/mgc.go)
