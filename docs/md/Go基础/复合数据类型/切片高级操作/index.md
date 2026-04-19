# 切片高级操作

> Go语言切片高级技巧和原理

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
