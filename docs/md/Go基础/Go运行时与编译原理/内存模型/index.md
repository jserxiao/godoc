# 内存模型

> Go语言内存分配和模型

---

## 目录

- [内存分配器](#内存分配器)
- [栈与堆](#栈与堆)
- [逃逸分析](#逃逸分析)

---

## 内存分配器

### Tcmalloc设计

Go的内存分配器基于Tcmalloc设计：

```
内存分配层次：
├── mcache    // P本地缓存
├── mcentral  // 中央缓存
└── mheap     // 堆内存
```

### 内存结构

```
Heap Arena (64MB on 64-bit)
├── Span (8KB)
│   ├── mspan
│   └── 多个对象
└── ...

对象大小分类：
├── Tiny (< 16B, 无指针)
├── Small (16B - 32KB)
└── Large (> 32KB)
```

### 分配流程

```go
// 小对象分配
// 1. 从P的mcache获取
// 2. 如果mcache没有，从mcentral获取
// 3. 如果mcentral没有，从mheap获取

// 大对象分配
// 直接从mheap分配
```

---

## 栈与堆

### 栈内存

```go
// 栈分配
func foo() {
    x := 42      // 栈上分配
    arr := [3]int{1, 2, 3}  // 栈上分配
}

// 栈特点
// - 自动管理
// - 函数返回时释放
// - 比堆分配更快
```

### 栈增长

```
Go栈初始大小: 2KB
增长策略: 连续栈增长
- 分配新栈(2倍大小)
- 复制旧栈数据
- 更新指针
```

### 堆内存

```go
// 堆分配
func bar() *int {
    x := 42
    return &x  // x逃逸到堆
}

// 堆特点
// - 由GC管理
// - 需要逃逸分析
// - 分配和回收成本更高
```

---

## 逃逸分析

### 逃逸原因

```go
// 1. 返回局部变量指针
func escape1() *int {
    x := 1
    return &x  // x逃逸
}

// 2. 发送到channel
func escape2() {
    ch := make(chan *int)
    x := 1
    ch <- &x  // x逃逸
}

// 3. 存储在全局变量
var global *int

func escape3() {
    x := 1
    global = &x  // x逃逸
}

// 4. 闭包捕获
func escape4() func() int {
    x := 1
    return func() int { return x }  // x逃逸
}

// 5. 接口转换
func escape5(x interface{}) {
    // 接口类型可能导致逃逸
}
```

### 查看逃逸分析

```bash
go build -gcflags="-m"

# 输出示例
./main.go:10:6: moved to heap: x
./main.go:15:6: &x escapes to heap
```

### 减少逃逸

```go
// 不推荐
func process() *Result {
    result := &Result{}  // 堆分配
    // ...
    return result
}

// 推荐
func process(result *Result) {
    // 在调用者栈上分配
    // ...
}

// 或使用值类型
func process() Result {
    return Result{}  // 栈分配（如果足够小）
}
```

---

## 学习清单

- [ ] 理解内存分配器设计
- [ ] 理解栈和堆的区别
- [ ] 理解逃逸分析
- [ ] 能够优化内存分配

---

## 参考资料

- [Go内存分配器](https://go.dev/src/runtime/malloc.go)
- [逃逸分析](https://go.dev/doc/faq#stack_or_heap)
