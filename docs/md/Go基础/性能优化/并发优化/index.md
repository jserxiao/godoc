# 并发优化

> Go语言并发性能优化技巧

---

## 目录

- [Goroutine池](#goroutine池)
- [减少锁竞争](#减少锁竞争)
- [无锁编程](#无锁编程)
- [Channel优化](#channel优化)

---

## Goroutine池

### 为什么需要Goroutine池

```go
// 不推荐：无限制创建goroutine
for i := 0; i < 1000000; i++ {
    go process(task)
}

// 问题：
// 1. 大量goroutine消耗内存
// 2. 调度器压力大
// 3. GC压力大
```

### 简单Worker池

```go
type WorkerPool struct {
    tasks chan Task
    wg    sync.WaitGroup
}

func NewWorkerPool(numWorkers int) *WorkerPool {
    p := &WorkerPool{
        tasks: make(chan Task, 100),
    }
    
    p.wg.Add(numWorkers)
    for i := 0; i < numWorkers; i++ {
        go p.worker()
    }
    
    return p
}

func (p *WorkerPool) worker() {
    defer p.wg.Done()
    for task := range p.tasks {
        process(task)
    }
}

func (p *WorkerPool) Submit(task Task) {
    p.tasks <- task
}

func (p *WorkerPool) Close() {
    close(p.tasks)
    p.wg.Wait()
}
```

### ants库

```go
import "github.com/panjf2000/ants/v2"

func main() {
    // 创建池
    pool, _ := ants.NewPoolWithFunc(100, func(i interface{}) {
        task := i.(Task)
        process(task)
    })
    defer pool.Release()
    
    // 提交任务
    for _, task := range tasks {
        pool.Invoke(task)
    }
}
```

---

## 减少锁竞争

### 减少锁粒度

```go
// 不推荐：大粒度锁
type Cache struct {
    mu    sync.Mutex
    items map[string]int
}

func (c *Cache) Get(key string) int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.items[key]
}

// 推荐：分片锁
type ShardedCache struct {
    shards [16]struct {
        mu    sync.Mutex
        items map[string]int
    }
}

func (c *ShardedCache) getShard(key string) int {
    hash := fnv32(key)
    return int(hash % 16)
}

func (c *ShardedCache) Get(key string) int {
    shard := c.getShard(key)
    c.shards[shard].mu.Lock()
    defer c.shards[shard].mu.Unlock()
    return c.shards[shard].items[key]
}
```

### 使用RWMutex

```go
// 读多写少场景使用RWMutex
type Cache struct {
    mu    sync.RWMutex
    items map[string]int
}

func (c *Cache) Get(key string) int {
    c.mu.RLock()  // 读锁，允许并发读
    defer c.mu.RUnlock()
    return c.items[key]
}

func (c *Cache) Set(key string, value int) {
    c.mu.Lock()  // 写锁
    defer c.mu.Unlock()
    c.items[key] = value
}
```

### 避免锁内I/O

```go
// 不推荐：锁内有I/O
func (c *Cache) Process(key string) {
    c.mu.Lock()
    defer c.mu.Unlock()
    
    data := c.items[key]
    writeToFile(data)  // I/O操作
}

// 推荐：锁外I/O
func (c *Cache) Process(key string) {
    var data int
    c.mu.Lock()
    data = c.items[key]
    c.mu.Unlock()
    
    writeToFile(data)  // 锁外I/O
}
```

---

## 无锁编程

### atomic包

```go
import "sync/atomic"

type Counter struct {
    value int64
}

func (c *Counter) Add(delta int64) {
    atomic.AddInt64(&c.value, delta)
}

func (c *Counter) Get() int64 {
    return atomic.LoadInt64(&c.value)
}
```

### atomic.Value

```go
type Config struct {
    Timeout time.Duration
    MaxConn int
}

var config atomic.Value

func init() {
    config.Store(&Config{Timeout: time.Second, MaxConn: 100})
}

func GetConfig() *Config {
    return config.Load().(*Config)
}

func UpdateConfig(c *Config) {
    config.Store(c)
}
```

### CompareAndSwap

```go
type Once struct {
    done uint32
}

func (o *Once) Do(f func()) {
    if atomic.LoadUint32(&o.done) == 0 {
        if atomic.CompareAndSwapUint32(&o.done, 0, 1) {
            f()
        }
    }
}
```

---

## Channel优化

### 缓冲Channel

```go
// 无缓冲：同步，可能阻塞
ch := make(chan int)

// 有缓冲：异步，减少阻塞
ch := make(chan int, 100)
```

### 避免空select

```go
// 不推荐：空select浪费CPU
select {}

// 推荐：使用阻塞
<-done
```

### 非阻塞操作

```go
select {
case ch <- data:
    // 发送成功
default:
    // 缓冲区满，丢弃或处理
}
```

### 关闭Channel

```go
// 推荐模式：由发送者关闭
func producer(ch chan<- int) {
    defer close(ch)
    for i := 0; i < 10; i++ {
        ch <- i
    }
}

// 接收者检查关闭
for v := range ch {
    fmt.Println(v)
}

// 或使用ok模式
for {
    v, ok := <-ch
    if !ok {
        break
    }
    fmt.Println(v)
}
```

---

## 学习清单

- [ ] 掌握Goroutine池的使用
- [ ] 掌握减少锁竞争的技巧
- [ ] 掌握atomic无锁编程
- [ ] 掌握Channel优化方法

---

## 参考资料

- [sync包文档](https://pkg.go.dev/sync)
- [atomic包文档](https://pkg.go.dev/sync/atomic)
- [ants库](https://github.com/panjf2000/ants)
