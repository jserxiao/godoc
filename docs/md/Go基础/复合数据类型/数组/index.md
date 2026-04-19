# 数组

> Go语言的数组：固定长度的同类型元素序列

---

## 目录

- [数组声明](#数组声明)
- [数组操作](#数组操作)
- [数组遍历](#数组遍历)
- [数组比较](#数组比较)
- [多维数组](#多维数组)
- [数组与切片](#数组与切片)

---

## 数组声明

### 基本语法

```go
var arr [n]T          // 声明长度为n的数组
var arr = [n]T{...}   // 声明并初始化
arr := [n]T{...}      // 短声明
arr := [...]T{...}    // 自动推断长度
```

### 声明方式

```go
// 零值初始化
var a [5]int          // [0 0 0 0 0]

// 指定长度初始化
b := [3]int{1, 2, 3}  // [1 2 3]

// 自动推断长度
c := [...]int{1, 2, 3, 4, 5}  // [1 2 3 4 5]

// 指定索引初始化
d := [5]int{1: 10, 3: 30}     // [0 10 0 30 0]

// 混合初始化
e := [5]int{1, 2, 4: 100}     // [1 2 0 0 100]
```

### 数组类型

```go
// 数组长度是类型的一部分
var a [3]int
var b [5]int

// a = b  // 错误：类型不同 [3]int != [5]int

// 不同长度是不同类型
func process(arr [5]int) { }  // 只接受 [5]int
```

---

## 数组操作

### 访问元素

```go
arr := [5]int{1, 2, 3, 4, 5}

// 索引访问
fmt.Println(arr[0])   // 1
fmt.Println(arr[4])   // 5

// 修改元素
arr[0] = 100
fmt.Println(arr)      // [100 2 3 4 5]

// 越界检查（编译时或运行时）
// arr[5]  // panic: index out of range
```

### 长度

```go
arr := [5]int{1, 2, 3, 4, 5}
fmt.Println(len(arr))  // 5
```

### 数组是值类型

```go
// 数组赋值是复制
a := [3]int{1, 2, 3}
b := a          // 复制整个数组
b[0] = 100
fmt.Println(a)  // [1 2 3] 未改变
fmt.Println(b)  // [100 2 3]

// 函数参数也是复制
func modify(arr [3]int) {
    arr[0] = 100
}
modify(a)
fmt.Println(a)  // [1 2 3] 未改变
```

### 指针数组

```go
// 传递数组指针避免复制
func modify(arr *[3]int) {
    arr[0] = 100
}

a := [3]int{1, 2, 3}
modify(&a)
fmt.Println(a)  // [100 2 3] 已改变

// 或使用切片（推荐）
func modifySlice(s []int) {
    s[0] = 100
}
```

---

## 数组遍历

### for 循环

```go
arr := [5]int{1, 2, 3, 4, 5}

// 索引遍历
for i := 0; i < len(arr); i++ {
    fmt.Println(i, arr[i])
}

// range 遍历
for i, v := range arr {
    fmt.Println(i, v)
}

// 忽略索引
for _, v := range arr {
    fmt.Println(v)
}

// 忽略值
for i := range arr {
    fmt.Println(i)
}
```

### range 遍历细节

```go
// range 返回的是副本
arr := [3]int{1, 2, 3}
for _, v := range arr {
    v *= 2  // 不影响原数组
}
fmt.Println(arr)  // [1 2 3]

// 需要修改时使用索引
for i := range arr {
    arr[i] *= 2
}
fmt.Println(arr)  // [2 4 6]
```

---

## 数组比较

### 可比较性

```go
// 数组元素类型可比较，则数组可比较
a := [3]int{1, 2, 3}
b := [3]int{1, 2, 3}
c := [3]int{1, 2, 4}

fmt.Println(a == b)  // true
fmt.Println(a == c)  // false
fmt.Println(a != c)  // true
```

### 不可比较类型

```go
// 元素类型不可比较时，数组不可比较
var a [3][]int
var b [3][]int
// a == b  // 错误：无效操作

// 使用 reflect.DeepEqual
import "reflect"
fmt.Println(reflect.DeepEqual(a, b))  // true
```

---

## 多维数组

### 声明与初始化

```go
// 二维数组
var matrix [3][4]int

// 初始化
matrix := [3][4]int{
    {1, 2, 3, 4},
    {5, 6, 7, 8},
    {9, 10, 11, 12},
}

// 自动推断外层
matrix := [...][4]int{
    {1, 2, 3, 4},
    {5, 6, 7, 8},
}
```

### 遍历

```go
matrix := [2][3]int{
    {1, 2, 3},
    {4, 5, 6},
}

for i := 0; i < len(matrix); i++ {
    for j := 0; j < len(matrix[i]); j++ {
        fmt.Printf("%d ", matrix[i][j])
    }
    fmt.Println()
}

// 使用 range
for i, row := range matrix {
    for j, v := range row {
        fmt.Printf("[%d][%d]=%d ", i, j, v)
    }
}
```

---

## 数组与切片

### 数组转切片

```go
arr := [5]int{1, 2, 3, 4, 5}

// 切片操作
s := arr[:]      // [1 2 3 4 5]
s := arr[1:4]    // [2 3 4]
s := arr[:3]     // [1 2 3]
s := arr[2:]     // [3 4 5]
```

### 切片影响原数组

```go
arr := [5]int{1, 2, 3, 4, 5}
s := arr[1:4]
s[0] = 100
fmt.Println(arr)  // [1 100 3 4 5]
fmt.Println(s)    // [100 3 4]
```

### 数组 vs 切片选择

```go
// 使用数组：
// - 长度固定且已知
// - 需要值语义
// - 内存布局确定

// 使用切片：
// - 长度动态
// - 函数参数传递
// - 大多数情况
```

---

## 学习清单

- [ ] 掌握数组的声明和初始化
- [ ] 理解数组长度是类型的一部分
- [ ] 理解数组是值类型
- [ ] 掌握数组遍历方式
- [ ] 理解数组的可比较性
- [ ] 掌握多维数组
- [ ] 理解数组与切片的关系

---

## 参考资料

- 《Go语言圣经》第四章
- [Go语言规范 - Array types](https://go.dev/ref/spec#Array_types)
