# 切片

> Go语言的切片：动态长度的序列类型

---

## 目录

- [切片基础](#切片基础)
- [切片操作](#切片操作)
- [append函数](#append函数)
- [copy函数](#copy函数)
- [切片技巧](#切片技巧)
- [性能优化](#性能优化)

---

## 切片基础

### 切片结构

切片是对底层数组的引用，包含三个部分：

```go
type slice struct {
    ptr unsafe.Pointer  // 底层数组指针
    len int             // 长度
    cap int             // 容量
}
```

### 创建切片

```go
// 字面量
s := []int{1, 2, 3}
s := []int{1, 2, 3, 4: 100}  // [1 2 3 0 100]

// make 函数
s := make([]int, 5)        // len=5, cap=5
s := make([]int, 5, 10)    // len=5, cap=10

// 从数组/切片切取
arr := [5]int{1, 2, 3, 4, 5}
s := arr[1:4]              // [2 3 4]

// nil 切片
var s []int                // nil
```

### 长度和容量

```go
s := make([]int, 3, 10)
fmt.Println(len(s))  // 3
fmt.Println(cap(s))  // 10

// nil 切片
var s []int
fmt.Println(len(s))  // 0
fmt.Println(cap(s))  // 0
fmt.Println(s == nil)  // true

// 空切片
s := []int{}
fmt.Println(len(s))    // 0
fmt.Println(cap(s))    // 0
fmt.Println(s == nil)  // false
```

---

## 切片操作

### 切取语法

```go
s := []int{0, 1, 2, 3, 4, 5}

// 基本切取
s[low]       // 从low到末尾
s[low:high]  // 从low到high-1
s[:high]     // 从开头到high-1
s[low:]      // 从low到末尾
s[:]         // 整个切片

// 扩展表达式（Go 1.2+）
s[low:high:max]  // 限制容量为max-low
s[:3:3]          // len=3, cap=3

// 示例
a := s[1:4]     // [1 2 3], len=3, cap=5
b := s[1:4:4]   // [1 2 3], len=3, cap=3
c := s[:3]      // [0 1 2], len=3, cap=6
d := s[2:]      // [2 3 4 5], len=4, cap=4
```

### 访问和修改

```go
s := []int{1, 2, 3}

// 访问
fmt.Println(s[0])  // 1
fmt.Println(s[1])  // 2

// 修改
s[0] = 100
fmt.Println(s)  // [100 2 3]

// 越界
// s[3]  // panic
```

### 切片共享底层数组

```go
a := []int{1, 2, 3, 4, 5}
b := a[1:3]  // [2 3]

b[0] = 100
fmt.Println(a)  // [1 100 3 4 5]
fmt.Println(b)  // [100 3]

// 避免共享：使用 copy
c := make([]int, len(b))
copy(c, b)
```

---

## append函数

### 基本用法

```go
s := []int{1, 2, 3}

// 添加元素
s = append(s, 4)        // [1 2 3 4]
s = append(s, 5, 6, 7)  // [1 2 3 4 5 6 7]

// 添加切片
t := []int{8, 9}
s = append(s, t...)     // [1 2 3 4 5 6 7 8 9]
```

### 扩容机制

```go
// 扩容规则（简化版）
// 1. 新容量 < 1024：翻倍
// 2. 新容量 >= 1024：增长25%

s := make([]int, 0)
fmt.Println(len(s), cap(s))  // 0 0

for i := 0; i < 5; i++ {
    s = append(s, i)
    fmt.Println(len(s), cap(s))
}
// 1 1
// 2 2
// 3 4
// 4 4
// 5 8
```

### 扩容细节

```go
// 扩容可能导致内存重新分配
s := []int{1, 2, 3}
a := s

s = append(s, 4)  // 可能重新分配

fmt.Println(a)  // [1 2 3] 原底层数组不变
fmt.Println(s)  // [1 2 3 4] 新底层数组
```

### 预分配容量

```go
// 不推荐：多次扩容
var s []int
for i := 0; i < 10000; i++ {
    s = append(s, i)
}

// 推荐：预分配
s := make([]int, 0, 10000)
for i := 0; i < 10000; i++ {
    s = append(s, i)
}
```

---

## copy函数

### 基本用法

```go
src := []int{1, 2, 3}
dst := make([]int, len(src))

n := copy(dst, src)
fmt.Println(dst)  // [1 2 3]
fmt.Println(n)    // 3（复制的元素数量）

// 部分复制
dst := make([]int, 2)
copy(dst, src)
fmt.Println(dst)  // [1 2]

// 目标更大
dst := make([]int, 5)
copy(dst, src)
fmt.Println(dst)  // [1 2 3 0 0]
```

### 删除元素

```go
s := []int{1, 2, 3, 4, 5}
i := 2  // 要删除的索引

// 删除索引 i
s = append(s[:i], s[i+1:]...)
fmt.Println(s)  // [1 2 4 5]

// 保持顺序删除
func delete(s []int, i int) []int {
    copy(s[i:], s[i+1:])
    return s[:len(s)-1]
}
```

### 插入元素

```go
s := []int{1, 2, 4, 5}
i := 2  // 插入位置
x := 3  // 插入值

s = append(s[:i], append([]int{x}, s[i:]...)...)
fmt.Println(s)  // [1 2 3 4 5]

// 更高效的方式
s = append(s, 0)       // 扩容
copy(s[i+1:], s[i:])   // 后移
s[i] = x               // 插入
```

---

## 切片技巧

### 过滤

```go
// 过滤奇数
func filter(s []int, fn func(int) bool) []int {
    result := s[:0]  // 零长度切片，共享底层数组
    for _, v := range s {
        if fn(v) {
            result = append(result, v)
        }
    }
    return result
}

s := []int{1, 2, 3, 4, 5}
even := filter(s, func(v int) bool { return v%2 == 0 })
fmt.Println(even)  // [2 4]
```

### 反转

```go
func reverse(s []int) {
    for i, j := 0, len(s)-1; i < j; i, j = i+1, j-1 {
        s[i], s[j] = s[j], s[i]
    }
}

s := []int{1, 2, 3, 4, 5}
reverse(s)
fmt.Println(s)  // [5 4 3 2 1]
```

### 去重

```go
func unique(s []int) []int {
    seen := make(map[int]bool)
    result := s[:0]
    for _, v := range s {
        if !seen[v] {
            seen[v] = true
            result = append(result, v)
        }
    }
    return result
}

s := []int{1, 2, 2, 3, 3, 3, 4}
fmt.Println(unique(s))  // [1 2 3 4]
```

### 切片栈

```go
// 栈操作
stack := []int{}

// 入栈
stack = append(stack, 1)
stack = append(stack, 2)

// 出栈
x := stack[len(stack)-1]
stack = stack[:len(stack)-1]
fmt.Println(x)  // 2

// 查看栈顶
top := stack[len(stack)-1]
fmt.Println(top)  // 1
```

### 切片队列

```go
// 队列操作
queue := []int{}

// 入队
queue = append(queue, 1)
queue = append(queue, 2)

// 出队
x := queue[0]
queue = queue[1:]
fmt.Println(x)  // 1
```

---

## 性能优化

### 预分配容量

```go
// 避免频繁扩容
s := make([]int, 0, expectedSize)
```

### 避免内存泄漏

```go
// 问题：切片引用可能保留大数组
func process() []int {
    arr := [1000]int{}
    return arr[:10]  // 整个数组可能不被GC
}

// 解决：复制
func process() []int {
    arr := [1000]int{}
    result := make([]int, 10)
    copy(result, arr[:10])
    return result
}
```

### 切片表达式限制容量

```go
s := make([]int, 0, 100)

// 返回的切片可能保留大容量
return s[0:10]  // cap=100

// 限制容量
return s[0:10:10]  // cap=10
```

### 使用 sync.Pool

```go
var pool = sync.Pool{
    New: func() interface{} {
        return make([]byte, 1024)
    },
}

func process() {
    buf := pool.Get().([]byte)
    defer pool.Put(buf)
    // 使用 buf...
}
```

---

## 学习清单

- [ ] 理解切片的结构（指针、长度、容量）
- [ ] 掌握切片的创建方式
- [ ] 掌握 append 和 copy 函数
- [ ] 理解切片的扩容机制
- [ ] 掌握切片常用技巧
- [ ] 了解切片的性能优化

---

## 参考资料

- 《Go语言圣经》第四章
- [Go Slices: usage and internals](https://go.dev/blog/slices)
