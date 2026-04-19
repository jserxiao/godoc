# 反射

> Go语言的反射机制：运行时类型检查和操作

---

## 目录

- [12.1 反射基础](./反射基础/index.md)

---

## 模块概览

反射是Go语言的高级特性，允许程序在运行时检查类型信息和操作值。

### 核心概念

```
反射
├── reflect包
│   ├── reflect.Type
│   ├── reflect.Value
│   └── reflect.Kind
├── 类型检查
│   ├── 获取类型
│   ├── 类型判断
│   └── 遍历字段
├── 值操作
│   ├── 获取值
│   ├── 修改值
│   └── 调用方法
└── 应用场景
    ├── 序列化
    ├── ORM
    └── 依赖注入
```

### 学习目标

- 理解反射的原理
- 掌握Type和Value的使用
- 了解反射的应用场景
- 理解反射的性能代价

---

## 快速参考

### 获取类型和值

```go
import "reflect"

t := reflect.TypeOf(x)
v := reflect.ValueOf(x)
```

### 修改值

```go
v := reflect.ValueOf(&x).Elem()
v.SetInt(42)
```

### 遍历结构体字段

```go
t := reflect.TypeOf(s)
for i := 0; i < t.NumField(); i++ {
    field := t.Field(i)
    // ...
}
```

---

## 参考资料

- 《Go语言圣经》第十二章
- [reflect包文档](https://pkg.go.dev/reflect)
