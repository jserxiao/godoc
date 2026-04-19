# 内存优化

> Go语言内存优化技巧

---

## 目录

- [内存分配](#内存分配)
- [减少分配](#减少分配)
- [对象池](#对象池)
- [逃逸分析](#逃逸分析)
- [内存对齐](#内存对齐)

---

## 内存分配

### Go内存模型

```
栈内存：函数局部变量，自动回收
堆内存：需要GC回收

逃逸分析决定变量在栈还是堆
```

### 查看逃逸分析

```bash
go build -gcflags="-m"

# 输出示例
./main.go:10:6: moved to heap: x
./main.go:15:6: &x escapes to heap
```

---

## 减少分配

### 预分配切片

```go
// 不推荐：多次扩容
var s []int
for i := 0; i < 1000; i++ {
    s = append(s, i)
}

// 推荐：预分配容量
s := make([]int, 0, 1000)
for i := 0; i < 1000; i++ {
    s = append(s, i)
}

// 预分配长度
s := make([]int, 1000)
for i := 0; i < 1000; i++ {
    s[i] = i
}
```

### 预分配Map

```go
// 不推荐
m := make(map[int]int)
for i := 0; i < 1000; i++ {
    m[i] = i
}

// 推荐：预分配大小
m := make(map[int]int, 1000)
for i := 0; i < 1000; i++ {
    m[i] = i
}
```

### 使用strings.Builder

```go
// 不推荐：多次分配
var s string
for i := 0; i < 100; i++ {
    s += "hello"
}

// 推荐：使用Builder
var b strings.Builder
b.Grow(500)  // 预分配
for i := 0; i < 100; i++ {
    b.WriteString("hello")
}
s := b.String()
```

### 避免不必要的转换

```go
// []byte和string转换会复制

// 不推荐：多次转换
func process(s string) []byte {
    return []byte(s)  // 复制
}

// 如果只读，可以使用unsafe（谨慎使用）
func unsafeStringToBytes(s string) []byte {
    return unsafe.Slice(unsafe.StringData(s), len(s))
}
```

---

## 对象池

### sync.Pool

```go
var bufferPool = sync.Pool{
    New: func() interface{} {
        return new(bytes.Buffer)
    },
}

func process(data []byte) {
    buf := bufferPool.Get().(*bytes.Buffer)
    defer func() {
        buf.Reset()
        bufferPool.Put(buf)
    }()
    
    buf.Write(data)
    // 使用buf处理...
}
```

### 对象池注意事项

```go
// 1. 对象可能被回收
// 2. 对象可能被其他goroutine修改
// 3. 放回前需要重置状态

var pool = sync.Pool{
    New: func() interface{} {
        return &Buffer{data: make([]byte, 1024)}
    },
}

func usePool() {
    buf := pool.Get().(*Buffer)
    defer func() {
        buf.Reset()  // 重置状态
        pool.Put(buf)
    }()
    
    // 使用buf
}
```

---

## 逃逸分析

### 常见逃逸情况

```go
// 1. 返回局部变量指针
func escape() *int {
    x := 1
    return &x  // x逃逸
}

// 2. 存储在全局变量
var global *int

func escape() {
    x := 1
    global = &x  // x逃逸
}

// 3. 发送到channel
func escape(ch chan *int) {
    x := 1
    ch <- &x  // x逃逸
}

// 4. 闭包捕获
func escape() func() int {
    x := 1
    return func() int { return x }  // x逃逸
}

// 5. 接口转换
func escape(x interface{}) {
    // 接口类型可能导致逃逸
}
```

### 减少逃逸

```go
// 使用值类型
type Point struct {
    X, Y int
}

// 不推荐：返回指针
func NewPoint(x, y int) *Point {
    return &Point{X: x, Y: y}
}

// 推荐：返回值（小对象）
func NewPoint(x, y int) Point {
    return Point{X: x, Y: y}
}
```

---

## 内存对齐

### 结构体对齐

```go
// 不推荐：未优化对齐
type Bad struct {
    a bool   // 1 byte + 7 padding
    b int64  // 8 bytes
    c bool   // 1 byte + 7 padding
}
// 总大小: 24 bytes

// 推荐：优化对齐
type Good struct {
    b int64  // 8 bytes
    a bool   // 1 byte
    c bool   // 1 byte + 6 padding
}
// 总大小: 16 bytes
```

### 查看对齐

```go
import "unsafe"

fmt.Println(unsafe.Sizeof(Bad{}))   // 24
fmt.Println(unsafe.Sizeof(Good{}))  // 16
fmt.Println(unsafe.Alignof(Bad{}))  // 8
```

### 使用工具检查

```bash
# 安装工具
go install honnef.co/go/tools/cmd/structlayout@latest

# 查看结构体布局
structlayout . Point
```

---

## 学习清单

- [ ] 理解Go内存模型
- [ ] 掌握减少内存分配的技巧
- [ ] 掌握sync.Pool的使用
- [ ] 理解逃逸分析
- [ ] 掌握结构体对齐优化

---

## 参考资料

- [Go内存分配器](https://go.dev/src/runtime/malloc.go)
- [逃逸分析](https://go.dev/doc/faq#stack_or_heap)
