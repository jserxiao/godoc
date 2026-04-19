# 字符串底层原理

> Go语言字符串底层实现详解

---

## 目录

- [字符串结构](#字符串结构)
- [内存布局](#内存布局)
- [字符串拼接](#字符串拼接)
- [字符串优化](#字符串优化)

---

## 字符串结构

### string结构体

```go
// runtime/string.go
type stringStruct struct {
    str unsafe.Pointer  // 指向字节数组的指针
    len int             // 字符串长度
}
```

### 字符串特性

```
Go字符串特性：
┌─────────────────────────────────────────┐
│  1. 不可变：创建后不能修改              │
│  2. 只读：底层字节数组只读              │
│  3. UTF-8编码：支持Unicode              │
│  4. 值类型：赋值和传参会复制            │
│  5. 零值：空字符串 ""                   │
└─────────────────────────────────────────┘
```

---

## 内存布局

### 字符串内存结构图解

```
s := "hello"

字符串结构：
┌─────────────────────────────┐
│ str ──────────────┐         │
│ len = 5           │         │
└───────────────────│─────────┘
                    ▼
底层数组（只读）：
┌───┬───┬───┬───┬───┐
│ h │ e │ l │ l │ o │
└───┴───┴───┴───┴───┘
  0   1   2   3   4
```

### 子串共享

```go
s := "hello world"
sub := s[0:5]  // "hello"

// sub和s共享底层数组，但len不同
// 这可能导致内存泄漏

┌─────────────────────────────────────────┐
│              s (len=11)                 │
│  ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐
│  │ h │ e │ l │ l │ o │   │ w │ o │ r │ l │ d │
│  └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘
│      └─────sub (len=5)──────┘            │
└─────────────────────────────────────────┘

// sub仍然引用整个底层数组，即使只需要5字节
```

### UTF-8编码

```go
s := "你好"

// 中文字符在UTF-8中占3字节
// "你" = E4 BD A0
// "好" = E5 A5 BD

fmt.Println(len(s))           // 6 (字节数)
fmt.Println(utf8.RuneCountInString(s))  // 2 (字符数)

// 内存布局：
// ┌───┬───┬───┬───┬───┬───┐
// │E4 │BD │A0 │E5 │A5 │BD │
// └───┴───┴───┴───┴───┴───┘
// └──────你──────┘──────好──────┘
```

---

## 字符串拼接

### 拼接方式对比

```go
// 方式1：+ 操作符
s := "hello" + " " + "world"
// 每次拼接都会创建新字符串

// 方式2：fmt.Sprintf
s := fmt.Sprintf("%s %s", "hello", "world")
// 格式化，性能较差

// 方式3：strings.Join
parts := []string{"hello", "world"}
s := strings.Join(parts, " ")
// 适合已知数量的字符串

// 方式4：strings.Builder（推荐）
var b strings.Builder
b.WriteString("hello")
b.WriteString(" ")
b.WriteString("world")
s := b.String()
// 最灵活，性能好

// 方式5：bytes.Buffer
var buf bytes.Buffer
buf.WriteString("hello")
s := buf.String()
// 类似strings.Builder
```

### 性能对比

```
拼接1000个字符串性能：
┌─────────────────────┬──────────────┐
│ 方法                │ 耗时         │
├─────────────────────┼──────────────┤
│ + 操作符            │ ~1000ms      │
│ fmt.Sprintf         │ ~2000ms      │
│ strings.Join        │ ~10ms        │
│ strings.Builder     │ ~5ms         │
│ bytes.Buffer        │ ~8ms         │
└─────────────────────┴──────────────┘
```

---

## 字符串优化

### 避免不必要的转换

```go
// 慢：频繁转换
func process(s string) []byte {
    return []byte(s)  // 每次调用都分配内存
}

// 快：重用缓存
var bufPool = sync.Pool{
    New: func() interface{} {
        return make([]byte, 1024)
    },
}

func processOptimized(s string) []byte {
    buf := bufPool.Get().([]byte)
    defer bufPool.Put(buf)
    copy(buf, s)
    return buf[:len(s)]
}
```

### 预分配Builder

```go
// 优化：预分配
var b strings.Builder
b.Grow(1000)  // 预分配足够空间

for i := 0; i < 100; i++ {
    b.WriteString("hello")
}
```

### 避免子串泄漏

```go
// 问题：大字符串的小子串
func bad() string {
    large := makeLargeString()  // 1MB
    return large[:10]  // 仍引用整个1MB
}

// 解决：复制
func good() string {
    large := makeLargeString()
    result := string([]byte(large[:10]))
    return result  // 只占10字节
}
```

---

## 学习清单

- [ ] 理解字符串结构
- [ ] 理解内存布局
- [ ] 掌握字符串拼接优化
- [ ] 掌握内存优化技巧

---

## 参考资料

- [runtime/string.go](https://go.dev/src/runtime/string.go)
- [strings包](https://pkg.go.dev/strings)
