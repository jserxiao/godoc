# 函数

> Go语言的函数：声明、参数、返回值、错误处理和闭包

---

## 目录

- [5.1 函数声明](./函数声明/index.md)
- [5.2 递归](./递归/index.md)
- [5.3 多返回值](./多返回值/index.md)
- [5.4 错误处理](./错误处理/index.md)
- [5.5 匿名函数与闭包](./匿名函数与闭包/index.md)
- [5.6 defer](./defer/index.md)
- [5.7 panic与recover](./panic与recover/index.md)

---

## 模块概览

函数是Go语言的基本构建块，支持多返回值、闭包、defer等特性。

### 核心概念

```
函数
├── 函数声明
│   ├── 参数
│   ├── 返回值
│   └── 函数类型
├── 错误处理
│   ├── error接口
│   └── 自定义错误
├── 控制流程
│   ├── defer
│   ├── panic
│   └── recover
└── 高级特性
    ├── 闭包
    ├── 递归
    └── 函数值
```

### 学习目标

- 掌握函数声明和调用
- 理解多返回值和命名返回值
- 掌握Go的错误处理模式
- 理解闭包和函数值
- 掌握defer的使用场景

---

## 快速参考

### 函数声明

```go
func name(params) (returns) { body }

func add(a, b int) int {
    return a + b
}

func div(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}
```

### defer

```go
func process() error {
    f, err := os.Open("file.txt")
    if err != nil {
        return err
    }
    defer f.Close()
    // ...
    return nil
}
```

### 错误处理

```go
result, err := someFunction()
if err != nil {
    return fmt.Errorf("operation failed: %w", err)
}
```

---

## 参考资料

- 《Go语言圣经》第五章
- [Go语言规范 - Function declarations](https://go.dev/ref/spec#Function_declarations)
