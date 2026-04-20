# 底层编程

> Go语言的底层编程特性：unsafe包和内存操作
>
> **什么是底层编程？** 底层编程是指直接操作内存、绕过类型系统的编程方式。Go 语言通过 `unsafe` 包提供了这种能力。正常情况下，Go 的类型系统保护你免受内存错误；但在某些场景（如性能优化、与 C 代码交互），需要绕过这些保护。
>
> **为什么叫"unsafe"？** 这个名字是警告——使用 unsafe 包意味着你放弃了 Go 的安全保证：编译器不再检查类型安全、垃圾回收器可能无法正确管理内存。除非你真的需要（如实现高性能库、系统调用），否则应该避免使用 unsafe。记住：unsafe 代码可能在不同 Go 版本间行为不同。

---

## 目录

- [13.1 unsafe](./unsafe/index.md)
- [13.2 内存布局](./内存布局/index.md)
- [13.3 指针运算](./指针运算/index.md)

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
