# 设计模式

> Go语言常用设计模式实现
>
> **什么是设计模式？** 设计模式是软件设计中常见问题的通用解决方案。它们是前辈们总结的"最佳实践"，像是一本"套路手册"。当你遇到某个问题时，查阅手册，找到对应的模式，就能得到一个经过验证的解决方案。常见的设计模式包括单例模式、工厂模式、观察者模式等。
>
> **Go 中设计模式的独特实现：** Go 不是传统的面向对象语言，没有类和继承。因此，Go 实现设计模式的方式与其他语言不同：1) 用函数闭包代替策略模式；2) 用接口组合代替继承体系；3) 用 struct 嵌入代替装饰器模式。Go 更倾向于使用组合而非继承，代码通常更简洁。记住：模式是手段，解决问题才是目的。

---

## 目录

- [19.1 创建型模式](./创建型模式/index.md)
- [19.2 结构型模式](./结构型模式/index.md)
- [19.3 行为型模式](./行为型模式/index.md)

---

## 模块概览

设计模式是软件开发中常用的解决方案模板。Go语言由于其独特的特性（如接口、组合、函数一等公民），实现设计模式的方式与其他面向对象语言有所不同。

### 设计模式分类

```
设计模式
├── 创建型模式
│   ├── 单例模式 (Singleton)
│   ├── 工厂模式 (Factory)
│   │   ├── 简单工厂
│   │   ├── 工厂方法
│   │   └── 抽象工厂
│   ├── 建造者模式 (Builder)
│   └── 原型模式 (Prototype)
├── 结构型模式
│   ├── 适配器模式 (Adapter)
│   ├── 装饰器模式 (Decorator)
│   ├── 代理模式 (Proxy)
│   ├── 外观模式 (Facade)
│   ├── 组合模式 (Composite)
│   └── 桥接模式 (Bridge)
└── 行为型模式
    ├── 策略模式 (Strategy)
    ├── 观察者模式 (Observer)
    ├── 命令模式 (Command)
    ├── 责任链模式 (Chain of Responsibility)
    ├── 状态模式 (State)
    ├── 模板方法模式 (Template Method)
    └── 迭代器模式 (Iterator)
```

### Go语言设计模式特点

```go
// 1. 优先使用组合而非继承
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

// 组合接口
type ReadWriter interface {
    Reader
    Writer
}

// 2. 函数作为一等公民
type Handler func(w http.ResponseWriter, r *http.Request)

// 中间件模式
func Logging(h Handler) Handler {
    return func(w http.ResponseWriter, r *http.Request) {
        log.Printf("Request: %s %s", r.Method, r.URL.Path)
        h(w, r)
    }
}

// 3. 接口隐式实现
type Storer interface {
    Store(data []byte) error
}

// 任何实现了Store方法的类型都实现了Storer接口
type FileStorage struct{}
func (f *FileStorage) Store(data []byte) error { return nil }
```

### 学习目标

- 理解常用设计模式
- 掌握Go语言实现方式
- 理解Go特有的惯用模式
- 能够在实际项目中应用

---

## 快速参考

### 单例模式

```go
// sync.Once实现
var (
    instance *Singleton
    once     sync.Once
)

func GetInstance() *Singleton {
    once.Do(func() {
        instance = &Singleton{}
    })
    return instance
}
```

### 工厂模式

```go
// 简单工厂
func NewStorage(storageType string) Storage {
    switch storageType {
    case "memory":
        return &MemoryStorage{}
    case "file":
        return &FileStorage{}
    default:
        return nil
    }
}
```

### 策略模式

```go
// 函数式策略
type Strategy func(a, b int) bool

func Sort(arr []int, less Strategy) {
    sort.Slice(arr, func(i, j int) bool {
        return less(arr[i], arr[j])
    })
}

// 使用
Sort(nums, func(a, b int) bool { return a < b })  // 升序
```

### 装饰器模式

```go
// 函数装饰器
type Handler func(w http.ResponseWriter, r *http.Request)

func WithLogging(h Handler) Handler {
    return func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        h(w, r)
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    }
}

// 链式调用
handler := WithLogging(WithAuth(myHandler))
```

### 观察者模式

```go
// 使用Channel实现
type EventEmitter struct {
    subscribers map[string][]chan interface{}
    mu          sync.RWMutex
}

func (e *EventEmitter) Subscribe(event string) <-chan interface{} {
    ch := make(chan interface{}, 1)
    e.mu.Lock()
    e.subscribers[event] = append(e.subscribers[event], ch)
    e.mu.Unlock()
    return ch
}

func (e *EventEmitter) Emit(event string, data interface{}) {
    e.mu.RLock()
    for _, ch := range e.subscribers[event] {
        select {
        case ch <- data:
        default:
        }
    }
    e.mu.RUnlock()
}
```

---

## Go惯用模式

### 函数选项模式

```go
type Server struct {
    host    string
    port    int
    timeout time.Duration
}

type Option func(*Server)

func WithHost(host string) Option {
    return func(s *Server) { s.host = host }
}

func WithPort(port int) Option {
    return func(s *Server) { s.port = port }
}

func WithTimeout(timeout time.Duration) Option {
    return func(s *Server) { s.timeout = timeout }
}

func NewServer(opts ...Option) *Server {
    s := &Server{
        host:    "localhost",
        port:    8080,
        timeout: 30 * time.Second,
    }
    for _, opt := range opts {
        opt(s)
    }
    return s
}

// 使用
server := NewServer(
    WithPort(9000),
    WithTimeout(time.Minute),
)
```

### 错误处理模式

```go
// 自定义错误类型
type AppError struct {
    Code    int
    Message string
    Cause   error
}

func (e *AppError) Error() string {
    if e.Cause != nil {
        return fmt.Sprintf("[%d] %s: %v", e.Code, e.Message, e.Cause)
    }
    return fmt.Sprintf("[%d] %s", e.Code, e.Message)
}

func (e *AppError) Unwrap() error {
    return e.Cause
}

// 使用
func DoSomething() error {
    if err := doStep1(); err != nil {
        return &AppError{Code: 500, Message: "step1 failed", Cause: err}
    }
    return nil
}
```

### 资源管理模式

```go
// 使用defer管理资源
func ProcessFile(filename string) error {
    f, err := os.Open(filename)
    if err != nil {
        return err
    }
    defer f.Close()
    
    // 处理文件
    return nil
}

// 使用context控制超时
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
```

### 并发模式

```go
// Worker Pool
func WorkerPool(workers int, jobs <-chan Job, results chan<- Result) {
    var wg sync.WaitGroup
    for i := 0; i < workers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for job := range jobs {
                results <- process(job)
            }
        }()
    }
    wg.Wait()
    close(results)
}

// Fan-out/Fan-in
func FanOut(in <-chan int, n int) []<-chan int {
    channels := make([]<-chan int, n)
    for i := 0; i < n; i++ {
        channels[i] = process(in)
    }
    return channels
}
```

---

## 设计原则

### SOLID原则在Go中的应用

```go
// S - 单一职责原则
// 每个类型只负责一件事

// ❌ 违反单一职责
type User struct {
    Name  string
    Email string
}

func (u *User) Save() error        { /* 保存到数据库 */ }
func (u *User) SendEmail() error   { /* 发送邮件 */ }

// ✅ 遵循单一职责
type User struct {
    Name  string
    Email string
}

type UserRepository struct { db *sql.DB }
func (r *UserRepository) Save(u *User) error { /* ... */ }

type EmailService struct { client *smtp.Client }
func (s *EmailService) Send(to, subject, body string) error { /* ... */ }

// O - 开闭原则
// 对扩展开放，对修改关闭

type DiscountStrategy interface {
    Calculate(price float64) float64
}

type RegularDiscount struct{}
func (d *RegularDiscount) Calculate(price float64) float64 {
    return price * 0.9
}

type PremiumDiscount struct{}
func (d *PremiumDiscount) Calculate(price float64) float64 {
    return price * 0.8
}

// D - 依赖倒置原则
// 依赖抽象而非具体实现

type Notifier interface {
    Notify(message string) error
}

type UserService struct {
    notifier Notifier  // 依赖接口
}

func (s *UserService) DoSomething() error {
    return s.notifier.Notify("done")
}
```

---

## 学习清单

- [ ] 掌握单例模式的实现
- [ ] 掌握工厂模式的应用
- [ ] 掌握建造者模式
- [ ] 掌握策略模式
- [ ] 掌握观察者模式
- [ ] 掌握装饰器模式
- [ ] 理解Go惯用模式
- [ ] 理解SOLID原则

---

## 参考资料

- 《设计模式：可复用面向对象软件的基础》
- 《Go语言设计模式》
- [Go Design Patterns](https://github.com/tmrts/go-patterns)
- [Effective Go](https://go.dev/doc/effective_go)
