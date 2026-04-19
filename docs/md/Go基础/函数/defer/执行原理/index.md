# defer执行原理

> Go语言defer执行机制详解

---

## 目录

- [defer基础](#defer基础)
- [执行顺序](#执行顺序)
- [参数预计算](#参数预计算)
- [底层实现](#底层实现)
- [性能优化](#性能优化)

---

## defer基础

### 什么是defer

defer用于延迟执行函数调用，通常用于资源清理。

```go
func ReadFile(filename string) error {
    f, err := os.Open(filename)
    if err != nil {
        return err
    }
    defer f.Close()  // 函数返回前执行
    
    // 读取文件...
    return nil
}
```

### 基本用法

```go
func example() {
    defer fmt.Println("1")
    defer fmt.Println("2")
    defer fmt.Println("3")
    
    fmt.Println("main")
}
// 输出: main, 3, 2, 1 (LIFO顺序)
```

---

## 执行顺序

### LIFO原则

```
defer执行顺序：后进先出（栈）

┌─────────────────┐
│ defer func3()   │ ──── 第三执行
├─────────────────┤
│ defer func2()   │ ──── 第二执行
├─────────────────┤
│ defer func1()   │ ──── 第一执行
└─────────────────┘
```

### 执行时机

```go
func example() (result int) {
    defer func() {
        fmt.Println("defer执行")
    }()
    
    fmt.Println("函数体执行")
    return 42  // 1. 返回值赋值 2. defer执行 3. 返回
}
// 输出:
// 函数体执行
// defer执行
// 返回 42
```

### defer与return

```go
func example() (result int) {
    defer func() {
        result++  // 修改命名返回值
    }()
    return 42  // 1. result = 42  2. defer: result++  3. 返回43
}

fmt.Println(example())  // 43
```

---

## 参数预计算

### 参数在defer时计算

```go
func example() {
    x := 1
    defer fmt.Println("x =", x)  // x已计算为1
    
    x = 2
    fmt.Println("x =", x)  // 2
}
// 输出: x = 2, x = 1
```

### 闭包捕获

```go
func example() {
    x := 1
    defer func() {
        fmt.Println("x =", x)  // 捕获x的引用
    }()
    
    x = 2
}
// 输出: x = 2
```

### 循环中的defer

```go
// 错误：所有defer捕获同一个变量
for i := 0; i < 3; i++ {
    defer func() {
        fmt.Println(i)  // 输出: 3, 3, 3
    }()
}

// 正确：传递参数
for i := 0; i < 3; i++ {
    defer func(i int) {
        fmt.Println(i)  // 输出: 2, 1, 0
    }(i)
}
```

---

## 底层实现

### defer结构

```go
// runtime/_defer
type _defer struct {
    siz     int32   // 参数大小
    started bool
    openDefer bool
    sp      uintptr // 栈指针
    pc      uintptr // 程序计数器
    fn      *funcval // 延迟函数
    _panic  *_panic
    link    *_defer // 链表，指向下一个defer
}
```

### defer链表

```
Goroutine:
┌─────────────────┐
│    其他字段     │
├─────────────────┤
│   _defer链表    │
│       │         │
│       ▼         │
│   ┌─────────┐   │
│   │ defer3  │   │
│   └────┬────┘   │
│        ▼        │
│   ┌─────────┐   │
│   │ defer2  │   │
│   └────┬────┘   │
│        ▼        │
│   ┌─────────┐   │
│   │ defer1  │   │
│   └─────────┘   │
└─────────────────┘
```

### 开放编码优化（Go 1.14+）

```
编译时优化：
- 函数内defer数量较少
- defer不在循环中
- 编译器直接生成代码，无需运行时开销

性能提升：
- 无defer结构体分配
- 无链表操作
- 直接在函数返回时调用
```

---

## 性能优化

### 避免循环中defer

```go
// 慢：每个文件都defer
func processFiles(files []string) error {
    for _, f := range files {
        file, err := os.Open(f)
        if err != nil {
            return err
        }
        defer file.Close()  // 累积到函数结束
        // ...
    }
    return nil
}

// 快：使用函数封装
func processFile(filename string) error {
    file, err := os.Open(filename)
    if err != nil {
        return err
    }
    defer file.Close()  // 立即处理
    // ...
    return nil
}

func processFiles(files []string) error {
    for _, f := range files {
        if err := processFile(f); err != nil {
            return err
        }
    }
    return nil
}
```

### 减少defer使用

```go
// 可选：对于简单函数，直接调用
func simple() error {
    f, _ := os.Open("file.txt")
    
    // 如果逻辑简单，可以不用defer
    data, _ := io.ReadAll(f)
    f.Close()
    
    return process(data)
}
```

---

## 学习清单

- [ ] 理解defer执行顺序
- [ ] 理解defer与return的关系
- [ ] 理解参数预计算
- [ ] 理解defer底层实现
- [ ] 掌握defer性能优化

---

## 参考资料

- [defer规范](https://go.dev/ref/spec#Defer_statements)
- [Go defer实现](https://go.dev/src/runtime/panic.go)
