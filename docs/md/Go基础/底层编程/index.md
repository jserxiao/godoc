# 底层编程

> Go语言的底层编程特性：unsafe包和内存操作

---

## 目录

- [13.1 unsafe](./unsafe/index.md)

---

## 模块概览

Go语言提供了unsafe包来支持底层编程，允许直接操作内存。

### 核心概念

```
底层编程
├── unsafe包
│   ├── unsafe.Pointer
│   ├── unsafe.Sizeof
│   ├── unsafe.Alignof
│   └── unsafe.Offsetof
├── 内存布局
│   ├── 大小端
│   ├── 内存对齐
│   └── 结构体布局
└── 高级用法
    ├── 类型转换
    ├── 直接内存操作
    └── 与C交互
```

### 学习目标

- 理解unsafe.Pointer的用法
- 掌握内存对齐的概念
- 了解unsafe的典型应用场景
- 理解unsafe的风险和注意事项

---

## 快速参考

### unsafe.Pointer

```go
import "unsafe"

var i int = 42
p := unsafe.Pointer(&i)  // 转换为unsafe.Pointer
```

### 内存操作

```go
unsafe.Sizeof(x)     // 大小
unsafe.Alignof(x)    // 对齐
unsafe.Offsetof(x.f) // 字段偏移
```

---

## 参考资料

- 《Go语言圣经》第十三章
- [unsafe包文档](https://pkg.go.dev/unsafe)
