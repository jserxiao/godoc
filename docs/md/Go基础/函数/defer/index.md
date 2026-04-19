# defer

> Go语言defer延迟执行

---

## 目录

- [基本用法](#基本用法)
- [执行时机](#执行时机)
- [常见场景](#常见场景)
- [注意事项](#注意事项)
- [执行原理](./执行原理/index.md)

---

## 基本用法

### 语法

```go
defer 函数调用
```

### 示例

```go
func main() {
    defer fmt.Println("world")
    fmt.Println("hello")
}
// 输出: hello, world
```

### 多个defer

```go
func main() {
    defer fmt.Println("1")
    defer fmt.Println("2")
    defer fmt.Println("3")
}
// 输出: 3, 2, 1 (LIFO)
```

---

## 执行时机

### 函数返回前

```go
func example() {
    fmt.Println("开始")
    defer fmt.Println("defer")
    fmt.Println("结束")
}
// 输出: 开始, 结束, defer
```

### 与return的关系

```go
func example() (result int) {
    defer func() {
        result++  // 在return后执行
    }()
    return 42  // 1. result=42  2. defer执行  3. 返回
}
// 返回 43
```

---

## 常见场景

### 资源释放

```go
func ReadFile(path string) error {
    f, err := os.Open(path)
    if err != nil {
        return err
    }
    defer f.Close()
    
    // 使用f...
    return nil
}
```

### 解锁

```go
var mu sync.Mutex

func process() {
    mu.Lock()
    defer mu.Unlock()
    
    // 临界区代码
}
```

### 追踪

```go
func trace(name string) func() {
    start := time.Now()
    fmt.Printf("进入 %s\n", name)
    return func() {
        fmt.Printf("退出 %s, 耗时 %v\n", name, time.Since(start))
    }
}

func example() {
    defer trace("example")()
    // ...
}
```

### 错误处理

```go
func doSomething() (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("panic: %v", r)
        }
    }()
    
    // 可能panic的代码
    return nil
}
```

---

## 注意事项

### 参数预计算

```go
x := 1
defer fmt.Println(x)  // x在此时计算
x = 2
// 输出: 1
```

### 闭包捕获

```go
x := 1
defer func() {
    fmt.Println(x)  // 捕获引用
}()
x = 2
// 输出: 2
```

### 循环中的问题

```go
// 问题：所有defer共享变量
for i := 0; i < 3; i++ {
    defer func() {
        fmt.Println(i)  // 3, 3, 3
    }()
}

// 解决：传参
for i := 0; i < 3; i++ {
    defer func(i int) {
        fmt.Println(i)  // 2, 1, 0
    }(i)
}
```

---

## 学习清单

- [ ] 掌握defer基本用法
- [ ] 理解defer执行时机
- [ ] 掌握defer常见场景
- [ ] 理解defer注意事项
- [ ] [理解defer执行原理](./执行原理/index.md)

---

## 参考资料

- [defer规范](https://go.dev/ref/spec#Defer_statements)
