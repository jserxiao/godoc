# Go语言基础

> Go语言核心基础知识体系，涵盖从入门到进阶的必备知识点

---

## 📚 模块概览

本章节包含 Go 语言的 14 个核心基础模块，系统性地介绍了 Go 语言的基础语法、并发编程、标准库使用等核心内容。

---

## 📖 模块导航

### 一、语言入门

| 模块 | 说明 | 学习重点 |
|------|------|----------|
| [Go语言概述](./Go语言概述/index.md) | Go语言起源、特性与环境搭建 | 历史背景、工具链、代码规范 |
| [程序结构](./程序结构/index.md) | 命名、声明、变量、作用域 | 标识符规则、变量声明、包管理 |
| [基础数据类型](./基础数据类型/index.md) | 整型、浮点、字符串、常量 | 类型系统、运算、编码 |

### 二、数据结构

| 模块 | 说明 | 学习重点 |
|------|------|----------|
| [复合数据类型](./复合数据类型/index.md) | 数组、切片、Map、结构体 | 切片原理、Map实现、JSON处理 |
| [标准库](./标准库/index.md) | 常用标准库详解 | io、fmt、net、time等 |

### 三、函数与接口

| 模块 | 说明 | 学习重点 |
|------|------|----------|
| [函数](./函数/index.md) | 函数声明、错误处理、闭包 | 多返回值、defer、panic/recover |
| [方法](./方法/index.md) | 方法声明、接收者、封装 | 值/指针接收者、结构体嵌入 |
| [接口](./接口/index.md) | 接口定义、实现、类型断言 | 隐式实现、空接口、接口最佳实践 |

### 四、并发编程

| 模块 | 说明 | 学习重点 |
|------|------|----------|
| [并发编程/Goroutines和Channels](./并发编程/Goroutines和Channels/index.md) | 协程与通道 | GMP模型、Channel操作、并发模式 |
| [并发编程/基于共享变量的并发](./并发编程/基于共享变量的并发/index.md) | 锁与原子操作 | Mutex、RWMutex、atomic、sync.Map |

### 五、高级特性

| 模块 | 说明 | 学习重点 |
|------|------|----------|
| [泛型编程](./泛型编程/index.md) | 泛型函数与类型（Go 1.18+） | 类型参数、类型约束 |
| [反射](./反射/index.md) | 运行时类型信息 | reflect包、Type/Value操作 |
| [底层编程](./底层编程/index.md) | unsafe与CGO | unsafe.Pointer、CGO调用 |

### 六、工程实践

| 模块 | 说明 | 学习重点 |
|------|------|----------|
| [包和工具](./包和工具/index.md) | 包管理与工具链 | go mod、go build等命令 |
| [测试与性能](./测试与性能/index.md) | 单元测试与性能分析 | testing、pprof、benchmark |

---

## 🎯 学习路径建议

### 初级阶段（1-2周）
1. **Go语言概述** → 搭建开发环境，了解Go特性
2. **程序结构** → 掌握变量、类型、包的基本概念
3. **基础数据类型** → 熟悉整型、浮点、字符串操作
4. **复合数据类型** → 掌握切片、Map、结构体使用

### 中级阶段（2-4周）
1. **函数** → 掌握错误处理、defer、闭包
2. **方法与接口** → 理解Go的面向对象特性
3. **并发编程** → 掌握Goroutine和Channel
4. **包和工具** → 熟悉Go模块管理

### 进阶阶段（4周+）
1. **测试与性能** → 编写可测试代码，使用pprof分析
2. **泛型编程** → 使用泛型简化代码
3. **反射** → 理解反射原理与应用场景
4. **底层编程** → 了解unsafe和CGO

---

## 💡 核心知识点速查

### 切片 vs 数组
```go
// 数组 - 固定长度，值类型
arr := [3]int{1, 2, 3}

// 切片 - 动态长度，引用类型
slice := []int{1, 2, 3}
slice = append(slice, 4)  // 可追加元素
```

### 值接收者 vs 指针接收者
```go
// 值接收者 - 不修改原对象
func (p Person) GetName() string

// 指针接收者 - 可修改原对象
func (p *Person) SetName(name string)
```

### Channel 操作
```go
ch := make(chan int)       // 无缓冲
ch := make(chan int, 10)   // 有缓冲

ch <- x   // 发送
x := <-ch // 接收
close(ch) // 关闭
```

### 错误处理
```go
// 创建错误
err := errors.New("error message")
err := fmt.Errorf("failed: %w", err)

// 错误检查
if errors.Is(err, os.ErrNotExist) { }
if errors.As(err, &pathError) { }
```

### 并发模式
```go
// WaitGroup
var wg sync.WaitGroup
wg.Add(1)
go func() {
    defer wg.Done()
    // 工作
}()
wg.Wait()

// Context
ctx, cancel := context.WithTimeout(context.Background(), time.Second)
defer cancel()
```

---

## 📊 知识点统计

| 分类 | 模块数 | 核心知识点数 |
|------|--------|--------------|
| 语言入门 | 3 | ~90 |
| 数据结构 | 2 | ~70 |
| 函数与接口 | 3 | ~75 |
| 并发编程 | 2 | ~55 |
| 高级特性 | 3 | ~60 |
| 工程实践 | 2 | ~60 |
| **总计** | **14** | **~410** |

---

## 📚 推荐学习资源

### 官方资源
- [Go官方文档](https://golang.org/doc/)
- [Go语言之旅](https://tour.golang.org/)
- [Effective Go](https://golang.org/doc/effective_go)
- [Go by Example](https://gobyexample.com/)

### 经典书籍
- 《Go语言圣经》
- 《Go语言实战》
- 《Go语言设计与实现》
- 《Go语言高级编程》

---

> 💡 **提示**：建议按照学习路径循序渐进，每个模块的学习清单可以帮助你跟踪学习进度。
