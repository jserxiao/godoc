# 性能分析

> CGO调用的性能开销与优化策略

## CGO调用开销

```
┌─────────────────────────────────────────────────────────────┐
│                    CGO调用开销分析                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Go调用Go函数: ~1-5 纳秒                                   │
│  Go调用C函数:  ~50-100 纳秒                                │
│                                                             │
│  开销来源:                                                  │
│  1. 栈切换 (Go栈 → C栈)                                    │
│  2. 参数转换 (Go类型 → C类型)                              │
│  3. GC处理 (确保Go指针在C调用期间有效)                     │
│  4. 返回值转换                                             │
│                                                             │
│  优化建议:                                                  │
│  ├── 批量处理，减少调用次数                                │
│  ├── 避免频繁的类型转换                                    │
│  ├── 在C端完成更多工作                                     │
│  └── 缓存CGO结果                                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 性能测试示例

```go
package main

import (
    "fmt"
    "testing"
)

/*
#include <stdint.h>

// 简单C函数
int64_t addC(int64_t a, int64_t b) {
    return a + b;
}
*/
import "C"

// Go版本
func addGo(a, b int64) int64 {
    return a + b
}

func BenchmarkGoCall(b *testing.B) {
    for i := 0; i < b.N; i++ {
        _ = addGo(1, 2)
    }
}

func BenchmarkCGOCall(b *testing.B) {
    for i := 0; i < b.N; i++ {
        _ = C.addC(1, 2)
    }
}

func main() {
    // 运行基准测试
    result := testing.Benchmark(BenchmarkGoCall)
    fmt.Printf("Go call: %s\n", result)
    
    result = testing.Benchmark(BenchmarkCGOCall)
    fmt.Printf("CGO call: %s\n", result)
}
```

## 优化策略

### 批量处理

```go
// ❌ 低效：频繁调用CGO
func processItems(items []int) []int {
    results := make([]int, len(items))
    for i, item := range items {
        results[i] = int(C.processItem(C.int(item)))  // 每次都有CGO开销
    }
    return results
}

// ✅ 高效：批量处理
func processItemsBatch(items []int) []int {
    results := make([]int, len(items))
    cItems := make([]C.int, len(items))
    cResults := make([]C.int, len(items))
    
    // 一次性转换
    for i, item := range items {
        cItems[i] = C.int(item)
    }
    
    // 一次CGO调用处理所有数据
    C.processItemsBatch(&cItems[0], &cResults[0], C.int(len(items)))
    
    for i := range cResults {
        results[i] = int(cResults[i])
    }
    return results
}
```

### 减少类型转换

```go
// ❌ 频繁转换字符串
func badExample() {
    for i := 0; i < 1000; i++ {
        cs := C.CString(fmt.Sprintf("item-%d", i))  // 每次都分配C内存
        defer C.free(unsafe.Pointer(cs))
        C.processString(cs)
    }
}

// ✅ 预分配或重用
func goodExample() {
    // 使用固定缓冲区
    buf := make([]byte, 256)
    for i := 0; i < 1000; i++ {
        n := snprintf((*C.char)(unsafe.Pointer(&buf[0])), 256, "item-%d", i)
        C.processString((*C.char)(unsafe.Pointer(&buf[0])))
    }
}
```

### 内存池

```go
// 使用sync.Pool缓存C内存
var cStringPool = sync.Pool{
    New: func() interface{} {
        return C.malloc(256)
    },
}

func processWithPool(s string) {
    ptr := cStringPool.Get().(unsafe.Pointer)
    defer cStringPool.Put(ptr)
    
    // 使用ptr...
}
```

## 学习要点

- 理解CGO调用的性能开销来源
- 掌握批量处理优化技巧
- 了解内存管理和类型转换优化
- 学会使用性能测试工具分析瓶颈
