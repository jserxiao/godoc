# 接口

> Go语言的接口：隐式实现、类型断言和多态

---

## 目录

- [7.1 接口声明](./接口声明/index.md)
- [7.2 接口实现](./接口实现/index.md)
- [7.3 接口值](./接口值/index.md)
- [7.4 类型断言](./类型断言/index.md)
- [7.5 常用接口](./常用接口/index.md)

---

## 模块概览

接口是Go语言实现**多态**的核心机制，采用**隐式实现**方式。

### 核心概念

```
接口
├── 接口声明
│   ├── 方法签名
│   ├── 接口组合
│   └── 空接口
├── 接口实现
│   ├── 隐式实现
│   └── 方法集
├── 接口值
│   ├── 动态类型
│   └── 动态值
├── 类型断言
│   ├── 类型转换
│   └── type switch
└── 常用接口
    ├── Stringer
    ├── Reader/Writer
    └── error
```

### 学习目标

- 理解接口的声明语法
- 掌握隐式实现的原理
- 理解接口值的内部结构
- 掌握类型断言和type switch
- 熟悉常用标准接口

---

## 快速参考

### 接口声明

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type ReadWriter interface {
    Reader
    Writer
}
```

### 接口实现

```go
type File struct{}

func (f *File) Read(p []byte) (n int, err error) { ... }
func (f *File) Write(p []byte) (n int, err error) { ... }

// *File 自动实现了 ReadWriter
var rw ReadWriter = &File{}
```

### 类型断言

```go
var i interface{} = "hello"

// 断言
s := i.(string)
s, ok := i.(string)

// type switch
switch v := i.(type) {
case string:
    fmt.Println("string:", v)
case int:
    fmt.Println("int:", v)
}
```

---

## 参考资料

- 《Go语言圣经》第七章
- [Go语言规范 - Interface types](https://go.dev/ref/spec#Interface_types)
