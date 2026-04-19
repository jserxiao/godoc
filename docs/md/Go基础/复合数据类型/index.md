# 复合数据类型

> Go语言的复合数据类型：数组、切片、Map、结构体和JSON处理

---

## 目录

- [4.1 数组](./数组/index.md)
- [4.2 切片](./切片/index.md)
- [4.3 Map](./Map/index.md)
- [4.4 结构体](./结构体/index.md)
- [4.5 JSON处理](./JSON/index.md)
- [4.6 文本和HTML模板](./模板/index.md)

---

## 模块概览

Go语言提供了四种复合数据类型，用于组织和管理数据。

### 类型对比

| 类型 | 长度 | 可变性 | 值/引用 | 用途 |
|------|------|--------|---------|------|
| **数组** | 固定 | 元素可变 | 值类型 | 固定大小数据 |
| **切片** | 动态 | 元素可变 | 引用类型 | 动态序列 |
| **Map** | 动态 | 键值可变 | 引用类型 | 键值对存储 |
| **结构体** | 固定 | 字段可变 | 值类型 | 复合数据 |

### 零值

```go
var a [5]int          // [0 0 0 0 0]
var s []int           // nil
var m map[string]int  // nil
var u struct{}        // {}
```

---

## 快速参考

### 创建方式

```go
// 数组
a := [3]int{1, 2, 3}
a := [...]int{1, 2, 3}

// 切片
s := []int{1, 2, 3}
s := make([]int, 5, 10)
s := a[1:3]

// Map
m := map[string]int{"a": 1}
m := make(map[string]int)

// 结构体
u := User{Name: "Alice", Age: 30}
u := &User{Name: "Alice"}
```

### 常用操作

```go
// 切片
len(s), cap(s)
append(s, x)
copy(dst, src)

// Map
len(m)
v, ok := m[key]
delete(m, key)

// 结构体
u.Name
u.Field
```

---

## 参考资料

- 《Go语言圣经》第四章
- [Go语言规范 - Types](https://go.dev/ref/spec#Types)
