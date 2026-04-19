# 内存布局

> Go语言内存布局与对齐

---

## 目录

- [内存对齐](#内存对齐)
- [结构体布局](#结构体布局)
- [内存优化](#内存优化)
- [逃逸分析](#逃逸分析)

---

## 内存对齐

### 为什么需要内存对齐

```
CPU访问对齐内存更快：
- 32位CPU：4字节对齐
- 64位CPU：8字节对齐

不对齐可能导致：
- 性能下降
- 某些架构崩溃
```

### 对齐规则

```go
// 使用unsafe.Sizeof和unsafe.Alignof
type MyStruct struct {
    a byte   // 1 byte
    b int64  // 8 bytes
    c byte   // 1 byte
}

func main() {
    var s MyStruct
    fmt.Println("Size:", unsafe.Sizeof(s))     // 24
    fmt.Println("Align:", unsafe.Alignof(s))   // 8
}
```

### 内存布局图解

```
MyStruct在内存中的布局：

字段a: 1 byte
┌───┐
│ a │
└───┘

填充: 7 bytes (为了对齐b)
┌───────────────────────┐
│ padding (7 bytes)     │
└───────────────────────┘

字段b: 8 bytes
┌────────────────────────────────────────┐
│ b (8 bytes)                            │
└────────────────────────────────────────┘

字段c: 1 byte
┌───┐
│ c │
└───┘

填充: 7 bytes (结构体对齐)
┌───────────────────────┐
│ padding (7 bytes)     │
└───────────────────────┘

总大小: 1 + 7 + 8 + 1 + 7 = 24 bytes
```

---

## 结构体布局

### 布局优化

```go
// 未优化: 32 bytes
type Unoptimized struct {
    a byte   // 1 + 7 padding
    b int64  // 8
    c byte   // 1 + 7 padding
    d int64  // 8
}

// 优化后: 24 bytes
type Optimized struct {
    b int64  // 8
    d int64  // 8
    a byte   // 1
    c byte   // 1 + 6 padding
}
```

### 使用工具分析

```bash
# 使用fieldalignment工具
go install golang.org/x/tools/go/analysis/passes/fieldalignment/cmd/fieldalignment@latest

# 检查
fieldalignment ./...

# 自动修复
fieldalignment -fix ./...
```

### offset计算

```go
type Example struct {
    a byte
    b int64
    c int32
}

func main() {
    var e Example
    
    // 获取字段偏移
    fmt.Println("a offset:", unsafe.Offsetof(e.a))  // 0
    fmt.Println("b offset:", unsafe.Offsetof(e.b))  // 8
    fmt.Println("c offset:", unsafe.Offsetof(e.c))  // 16
    
    // 结构体大小
    fmt.Println("size:", unsafe.Sizeof(e))  // 24
}
```

---

## 内存优化

### 指针优化

```go
// 大结构体使用指针
type Large struct {
    data [1024]byte
}

// 值传递会复制整个数组
func ProcessValue(l Large) {}

// 指针传递只复制指针
func ProcessPointer(l *Large) {}
```

### 切片优化

```go
// 预分配容量避免扩容
s := make([]int, 0, 1000)  // 预分配

// 避免切片引用大数组
func bad() []int {
    big := make([]int, 1000000)
    return big[:10]  // 仍引用整个大数组
}

func good() []int {
    big := make([]int, 1000000)
    result := make([]int, 10)
    copy(result, big[:10])
    return result  // 只保留小切片
}
```

---

## 逃逸分析

### 什么是逃逸

```
逃逸：变量从栈逃逸到堆

逃逸原因：
1. 返回局部变量指针
2. 存储到全局变量
3. 闭包捕获
4. 接口转换
5. 大对象
```

### 分析命令

```bash
# 查看逃逸分析
go build -gcflags='-m' main.go
```

### 示例

```go
// 不逃逸：在栈上分配
func noEscape() int {
    x := 42
    return x
}

// 逃逸：返回指针，在堆上分配
func escape() *int {
    x := 42
    return &x
}

// 逃逸：存储到全局
var global *int
func escapeGlobal() {
    x := 42
    global = &x
}
```

### 分析输出

```
$ go build -gcflags='-m' main.go

./main.go:8:6: can inline noEscape
./main.go:14:6: moved to heap: x  // 逃逸
./main.go:20:2: moved to heap: x  // 逃逸
```

---

## 学习清单

- [ ] 理解内存对齐
- [ ] 理解结构体布局
- [ ] 掌握内存优化技巧
- [ ] 理解逃逸分析

---

## 参考资料

- [unsafe包](https://pkg.go.dev/unsafe)
- [Go内存模型](https://go.dev/ref/mem)
