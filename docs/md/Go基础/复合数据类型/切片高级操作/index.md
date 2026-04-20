# 切片高级操作

> Go语言切片高级技巧和原理
>
> **本节要点：** 深入理解切片的底层结构（ptr/len/cap），掌握扩容机制、切片表达式、内存泄漏防范和性能优化技巧。这是写出高效、安全 Go 代码的关键。
>
> **初学者提示：** 切片是最常用的数据结构，理解其原理很重要。关键点：1）切片是对底层数组的引用视图；2）append 可能导致重新分配；3）切片共享可能导致意外修改；4）预分配容量可以提升性能。

---

## 切片核心原理图解

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        切片底层结构详解                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   切片结构体（24字节，在栈上分配）：                                          │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  type slice struct {                                                │   │
│   │      ptr unsafe.Pointer  // 8字节：指向底层数组的指针               │   │
│   │      len int             // 8字节：切片长度（元素数量）             │   │
│   │      cap int             // 8字节：切片容量（最大可扩展长度）        │   │
│   │  }                                                                  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│   示例：s := make([]int, 3, 5)                                              │
│                                                                             │
│   切片结构（栈）:                 底层数组（堆）:                           │
│   ┌─────────────────┐            ┌───┬───┬───┬───┬───┐                    │
│   │ ptr ───────────────────────▶ │ 0 │ 0 │ 0 │ ? │ ? │                    │
│   │ len = 3         │            └───┴───┴───┴───┴───┘                    │
│   │ cap = 5         │              ↑       ↑       ↑                      │
│   └─────────────────┘              │       │       └── cap 边界           │
│                                    │       └── len 边界                   │
│                                    └── ptr 指向的位置                     │
│                                                                             │
│   关键理解：                                                                 │
│   • len 决定了可以访问的元素范围（s[0] 到 s[len-1]）                        │
│   • cap 决定了 append 何时触发扩容                                          │
│   • 多个切片可以共享同一个底层数组                                          │
│   • 切片传递只复制 24 字节的结构体，不复制底层数组                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 目录

- [切片原理](#切片原理)
- [切片表达式](#切片表达式)
- [内存优化](#内存优化)
- [性能优化](#性能优化)

---

## 切片原理

### 切片结构

```go
// runtime/slice.go
type slice struct {
    ptr unsafe.Pointer  // 指向底层数组
    len int             // 长度
    cap int             // 容量
}
```

### 内存布局图解

```
slice := make([]int, 3, 5)

底层数组:
┌───┬───┬───┬───┬───┐
│ 0 │ 0 │ 0 │ ? │ ? │
└───┴───┴───┴───┴───┘
  ↑           ↑
  │           └─── cap=5
  └─────────────── len=3

slice结构:
┌─────────────────┐
│ ptr ────────────────▶ 数组首地址
│ len = 3         │
│ cap = 5         │
└─────────────────┘
```

### 扩容机制

```go
// 扩容规则（简化版）
func growslice(oldLen, oldCap, num int) (newCap int) {
    newCap = oldCap
    doublecap := newCap + newCap
    if num > doublecap {
        newCap = num
    } else {
        if oldLen < 1024 {
            newCap = doublecap
        } else {
            // 1.25倍增长
            for newCap < num {
                newCap += newCap / 4
            }
        }
    }
    return
}
```

---

## 切片表达式

### 简单切片表达式

```go
a := [5]int{1, 2, 3, 4, 5}

// a[low:high]
s := a[1:4]  // [2, 3, 4]

// a[low:high:max]
s := a[1:4:4]  // len=3, cap=3 (限制容量)
```

### 完整切片表达式

```go
// a[low:high:max]
// len = high - low
// cap = max - low

a := [5]int{1, 2, 3, 4, 5}

s := a[1:3:3]  // len=2, cap=2
// s = [2, 3]

// 限制容量避免共享底层数组
```

### 切片共享问题

```go
// 问题：切片共享底层数组
original := []int{1, 2, 3, 4, 5}
part := original[1:3]  // [2, 3]

part[0] = 99
fmt.Println(original)  // [1, 99, 3, 4, 5] ← 被修改

// 解决：使用完整切片表达式限制容量
original := []int{1, 2, 3, 4, 5}
part := original[1:3:3]  // cap=2

part = append(part, 100)  // 触发扩容，不共享
fmt.Println(original)     // [1, 2, 3, 4, 5] ← 不受影响
```

---

## 内存优化

### 切片泄漏问题

```go
// 泄漏：大切片保留小部分数据
func leak() []int {
    big := make([]int, 1000000)
    return big[:10]  // 仍然引用整个大数组
}

// 解决：复制
func noLeak() []int {
    big := make([]int, 1000000)
    result := make([]int, 10)
    copy(result, big[:10])
    return result  // 只保留小数组
}
```

### 字符串与切片

```go
// 字符串转[]byte会复制
s := "hello"
b := []byte(s)  // 复制

// 优化：使用strings.Builder
var sb strings.Builder
sb.WriteString("hello")
b := sb.Bytes()  // 零复制

// 不安全转换（谨慎使用）
func unsafeBytes(s string) []byte {
    return unsafe.Slice(unsafe.StringData(s), len(s))
}
```

---

## 性能优化

### 预分配容量

```go
// 慢：多次扩容
var result []int
for i := 0; i < 10000; i++ {
    result = append(result, i)
}

// 快：预分配
result := make([]int, 0, 10000)
for i := 0; i < 10000; i++ {
    result = append(result, i)
}
```

### 避免频繁切片

```go
// 慢：每次都创建新切片
for i := 0; i < len(slice); i++ {
    process(slice[i:i+1])
}

// 快：传递索引
for i := range slice {
    process(slice, i)
}
```

### 批量操作

```go
// 慢：逐个append
result := make([]int, 0)
for i := 0; i < n; i++ {
    result = append(result, compute(i))
}

// 快：批量append
result := make([]int, n)
for i := 0; i < n; i++ {
    result[i] = compute(i)
}
```

---

## 学习清单

- [ ] 理解切片底层结构
- [ ] 理解扩容机制
- [ ] 掌握切片表达式
- [ ] 掌握内存优化技巧
- [ ] 掌握性能优化技巧

---

## 参考资料

- [Go切片](https://go.dev/blog/slices)
- [runtime/slice.go](https://go.dev/src/runtime/slice.go)
