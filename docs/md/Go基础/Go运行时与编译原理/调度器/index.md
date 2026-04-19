# 调度器

> Go语言GMP调度模型

---

## 目录

- [GMP模型](#gmp模型)
- [调度策略](#调度策略)
- [抢占调度](#抢占调度)
- [调度器调优](#调度器调优)

---

## GMP模型

### 核心概念

```
G - Goroutine
├── 用户态协程
├── 初始栈2KB
├── 保存执行状态
└── 独立的PC、SP

M - Machine
├── 操作系统线程
├── 执行G
└── 最多10000个

P - Processor
├── 逻辑处理器
├── 持有运行队列
├── 默认GOMAXPROCS个
└── 持有mcache
```

### 关系图

```
     ┌───┐
     │ P │ ──┬──▶ 本地运行队列(G)
     └───┘  │
       │    └──▶ mcache
       │
       ▼
     ┌───┐     ┌───┐
     │ M │ ──▶ │ G │ (正在执行)
     └───┘     └───┘
       │
       ▼
    系统调用
```

### 全局运行队列

```
全局运行队列
├── 所有P共享
├── 当本地队列为空时获取
└── 需要加锁
```

---

## 调度策略

### 调度流程

```
1. 检查P的本地队列
2. 检查全局队列
3. 网络轮询器
4. 工作窃取
5. 偷取其他P的任务
```

### 工作窃取

```go
// 当P没有可运行的G时
// 从其他P的本地队列偷取一半的G

func stealWork() *G {
    // 随机选择一个P
    // 偷取其本地队列的一半
}
```

### 系统调用

```
系统调用时:
1. M阻塞
2. P解绑
3. P寻找新的M或创建新M
4. 系统调用返回后:
   - 尝试获取空闲P
   - 或将G放回全局队列
```

---

## 抢占调度

### 基于信号的抢占

```
Go 1.14+ 基于信号的异步抢占:

1. 发送SIGURG信号
2. 信号处理器保存上下文
3. 修改PC到调度代码
4. 恢复执行时触发调度
```

### 抢占时机

```
1. GC需要STW时
2. Goroutine运行时间过长
3. 系统调用返回时
4. 函数调用时(检查栈)
```

### 避免长时间占用

```go
// 不推荐：长时间循环
func busyLoop() {
    for {
        // 无函数调用，可能无法被抢占
    }
}

// 推荐：定期让出
func busyLoop() {
    for {
        // 定期调用 Gosched
        runtime.Gosched()
    }
}
```

---

## 调度器调优

### GOMAXPROCS

```go
// 设置P的数量
runtime.GOMAXPROCS(4)

// 默认等于CPU核心数
// CPU密集型：保持默认
// I/O密集型：可以适当增加
```

### 查看调度信息

```go
// 打印调度信息
runtime.Gosched()

// 查看goroutine数量
fmt.Println(runtime.NumGoroutine())

// 查看CPU核心数
fmt.Println(runtime.NumCPU())
```

### 调试环境变量

```bash
# 打印调度信息
GODEBUG=schedtrace=1000 ./app

# 打印详细调度信息
GODEBUG=schedtrace=1000,scheddetail=1 ./app
```

---

## 学习清单

- [ ] 理解GMP模型
- [ ] 理解调度策略
- [ ] 理解抢占调度
- [ ] 掌握调度器调优

---

## 参考资料

- [Go调度器设计](https://go.dev/src/runtime/proc.go)
- [Go调度器](https://go.dev/blog/ismmkeynote)
