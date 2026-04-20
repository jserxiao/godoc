# 并发模式

> Go语言常见并发设计模式
>
> **什么是并发模式？** 并发模式是解决并发问题的"模板"。就像建筑图纸一样，告诉你如何组织 Goroutine 和 Channel 来解决特定问题。这些模式是 Go 社区多年实践总结出来的最佳实践。
>
> **为什么要学习并发模式？** 并发编程比同步编程复杂得多——需要处理资源竞争、同步、取消、超时等问题。使用成熟的并发模式可以避免常见陷阱，写出更健壮的代码。
>
> **初学者提示：** 并发模式是将前面学到的 Goroutine、Channel、Context、同步原语组合使用的最佳实践。建议先掌握基础知识，再来学习这些模式。重点学习 Worker Pool（控制并发数）、Pipeline（数据处理流水线）、Timeout（超时控制）这三个最常用的模式。

---

## 目录

- [Worker Pool模式](#worker-pool模式)
- [Pipeline模式](#pipeline模式)
- [Fan-out/Fan-in模式](#fan-outfan-in模式)
- [Timeout模式](#timeout模式)
- [Cancellation模式](#cancellation模式)
- [ErrGroup模式](#errgroup模式)

---

## Worker Pool模式

> **本节要点：** 理解 Worker Pool 如何控制并发数，避免资源耗尽。
>
> **应用场景：** 需要处理大量任务，但要限制并发数量（如爬虫、数据库写入）。

### 图解

```
                    ┌──────────┐
    Jobs ──────────▶│ Worker 1 │───┐
                    └──────────┘   │
                    ┌──────────┐   │    ┌────────┐
    Jobs ──────────▶│ Worker 2 │───┼───▶│Results│
                    └──────────┘   │    └────────┘
                    ┌──────────┐   │
    Jobs ──────────▶│ Worker 3 │───┘
                    └──────────┘
```

### 实现

```go
type Job struct {
    ID   int
    Data string
}

type Result struct {
    Job    Job
    Result string
}

func Worker(id int, jobs <-chan Job, results chan<- Result) {
    for job := range jobs {
        fmt.Printf("Worker %d: processing job %d\n", id, job.ID)
        results <- Result{
            Job:    job,
            Result: strings.ToUpper(job.Data),
        }
    }
}

func main() {
    const numJobs = 10
    const numWorkers = 3
    
    jobs := make(chan Job, numJobs)
    results := make(chan Result, numJobs)
    
    // 启动worker
    var wg sync.WaitGroup
    for w := 1; w <= numWorkers; w++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            Worker(id, jobs, results)
        }(w)
    }
    
    // 发送任务
    for j := 1; j <= numJobs; j++ {
        jobs <- Job{ID: j, Data: fmt.Sprintf("data-%d", j)}
    }
    close(jobs)
    
    // 等待完成
    go func() {
        wg.Wait()
        close(results)
    }()
    
    // 收集结果
    for result := range results {
        fmt.Printf("Result: %+v\n", result)
    }
}
```

---

## Pipeline模式

> **本节要点：** 理解 Pipeline 如何将复杂任务分解为多个阶段，每个阶段独立处理。
>
> **应用场景：** 数据处理流程，如读取→解析→转换→存储。

### 图解

```
┌──────────┐    ┌──────────┐    ┌──────────┐
│ Stage 1  │───▶│ Stage 2  │───▶│ Stage 3  │
│ (生成)   │    │ (转换)   │    │ (输出)   │
└──────────┘    └──────────┘    └──────────┘
```

### 实现

```go
// Stage 1: 生成数据
func Generate(ctx context.Context, nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for _, n := range nums {
            select {
            case out <- n:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

// Stage 2: 平方
func Square(ctx context.Context, in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            select {
            case out <- n * n:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

// Stage 3: 过滤
func Filter(ctx context.Context, in <-chan int, pred func(int) bool) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            if pred(n) {
                select {
                case out <- n:
                case <-ctx.Done():
                    return
                }
            }
        }
    }()
    return out
}

// 使用
ctx, cancel := context.WithTimeout(context.Background(), time.Second)
defer cancel()

nums := Generate(ctx, 1, 2, 3, 4, 5)
squares := Square(ctx, nums)
evens := Filter(ctx, squares, func(n int) bool { return n > 10 })

for n := range evens {
    fmt.Println(n)
}
```

---

## Fan-out/Fan-in模式

> **本节要点：** 理解 Fan-out（分发）和 Fan-in（收集）如何配合实现并行处理。
>
> **应用场景：** CPU密集型任务，需要并行处理提高速度。

### 图解

```
            ┌──────────┐
        ┌──▶│ Worker 1 │──┐
        │   └──────────┘  │
┌───────┴───┐            ┌─┴───────┐
│   Input   │            │  Merge  │
└───────┬───┘            └─┬───────┘
        │   ┌──────────┐  │
        └──▶│ Worker 2 │──┘
            └──────────┘
```

### Fan-out

```go
// 多个goroutine从同一channel读取
func FanOut(in <-chan int, n int) []<-chan int {
    channels := make([]<-chan int, n)
    for i := 0; i < n; i++ {
        channels[i] = Process(in)
    }
    return channels
}

func Process(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            out <- n * 2
        }
    }()
    return out
}
```

### Fan-in

```go
// 合并多个channel到一个
func FanIn(ctx context.Context, channels ...<-chan int) <-chan int {
    out := make(chan int)
    var wg sync.WaitGroup
    
    for _, ch := range channels {
        wg.Add(1)
        go func(c <-chan int) {
            defer wg.Done()
            for n := range c {
                select {
                case out <- n:
                case <-ctx.Done():
                    return
                }
            }
        }(ch)
    }
    
    go func() {
        wg.Wait()
        close(out)
    }()
    
    return out
}
```

---

## Timeout模式

### 实现

```go
func DoWithTimeout(ctx context.Context, timeout time.Duration, fn func() error) error {
    ctx, cancel := context.WithTimeout(ctx, timeout)
    defer cancel()
    
    errCh := make(chan error, 1)
    go func() {
        errCh <- fn()
    }()
    
    select {
    case err := <-errCh:
        return err
    case <-ctx.Done():
        return ctx.Err()
    }
}

// 使用
err := DoWithTimeout(context.Background(), 5*time.Second, func() error {
    time.Sleep(10 * time.Second)
    return nil
})
// err == context.DeadlineExceeded
```

---

## Cancellation模式

### 实现

```go
func ProcessWithCancellation(ctx context.Context, tasks []Task) error {
    for _, task := range tasks {
        select {
        case <-ctx.Done():
            return ctx.Err()
        default:
            if err := task.Execute(ctx); err != nil {
                return err
            }
        }
    }
    return nil
}

// 使用
ctx, cancel := context.WithCancel(context.Background())
go func() {
    // 某个条件触发取消
    if someCondition {
        cancel()
    }
}()

err := ProcessWithCancellation(ctx, tasks)
```

---

## ErrGroup模式

### 使用errgroup

```go
import "golang.org/x/sync/errgroup"

func ProcessAll(ctx context.Context, urls []string) error {
    g, ctx := errgroup.WithContext(ctx)
    
    for _, url := range urls {
        url := url // 捕获变量
        g.Go(func() error {
            return processURL(ctx, url)
        })
    }
    
    return g.Wait()
}

// 带限制的并发
func ProcessWithLimit(ctx context.Context, urls []string, limit int) error {
    g, ctx := errgroup.WithContext(ctx)
    g.SetLimit(limit)  // 限制并发数
    
    for _, url := range urls {
        url := url
        g.Go(func() error {
            return processURL(ctx, url)
        })
    }
    
    return g.Wait()
}
```

---

## 学习清单

- [ ] 掌握Worker Pool模式
- [ ] 掌握Pipeline模式
- [ ] 掌握Fan-out/Fan-in模式
- [ ] 掌握Timeout模式
- [ ] 掌握ErrGroup的使用

---

## 参考资料

- [Go并发模式](https://go.dev/blog/pipelines)
- [errgroup包](https://pkg.go.dev/golang.org/x/sync/errgroup)
