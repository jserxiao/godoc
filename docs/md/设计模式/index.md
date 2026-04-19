# 设计模式

> 本章节介绍Go语言中常用的设计模式

---

## 目录

- [19.1 创建型模式](#191-创建型模式)
- [19.2 结构型模式](#192-结构型模式)
- [19.3 行为型模式](#193-行为型模式)
- [19.4 并发模式](#194-并发模式)
- [19.5 Go惯用模式](#195-go惯用模式)

---

## 19.1 创建型模式

### 学习清单

- [ ] 单例模式（Singleton）
- [ ] 工厂方法模式（Factory Method）
- [ ] 抽象工厂模式（Abstract Factory）
- [ ] 建造者模式（Builder）
- [ ] 原型模式（Prototype）
- [ ] 对象池模式（Object Pool）

### 单例模式

```go
type singleton struct{}

var instance *singleton
var once sync.Once

func GetInstance() *singleton {
    once.Do(func() {
        instance = &singleton{}
    })
    return instance
}
```

### 工厂模式

```go
type Animal interface {
    Speak() string
}

type Dog struct{}
func (d Dog) Speak() string { return "Woof" }

type Cat struct{}
func (c Cat) Speak() string { return "Meow" }

func NewAnimal(animalType string) Animal {
    switch animalType {
    case "dog":
        return Dog{}
    case "cat":
        return Cat{}
    default:
        return nil
    }
}
```

### 建造者模式

```go
type Request struct {
    Method  string
    URL     string
    Headers map[string]string
    Body    []byte
}

type RequestBuilder struct {
    request *Request
}

func NewRequestBuilder() *RequestBuilder {
    return &RequestBuilder{request: &Request{
        Headers: make(map[string]string),
    }}
}

func (b *RequestBuilder) Method(method string) *RequestBuilder {
    b.request.Method = method
    return b
}

func (b *RequestBuilder) URL(url string) *RequestBuilder {
    b.request.URL = url
    return b
}

func (b *RequestBuilder) Build() *Request {
    return b.request
}

// 使用
req := NewRequestBuilder().
    Method("GET").
    URL("https://example.com").
    Build()
```

---

## 19.2 结构型模式

### 学习清单

- [ ] 适配器模式（Adapter）
- [ ] 装饰器模式（Decorator）
- [ ] 代理模式（Proxy）
- [ ] 外观模式（Facade）
- [ ] 桥接模式（Bridge）
- [ ] 组合模式（Composite）
- [ ] 享元模式（Flyweight）

### 适配器模式

```go
type Printer interface {
    Print(string) string
}

type LegacyPrinter struct{}

func (l *LegacyPrinter) PrintString(s string) string {
    return "Legacy: " + s
}

type PrinterAdapter struct {
    legacyPrinter *LegacyPrinter
}

func (a *PrinterAdapter) Print(s string) string {
    return a.legacyPrinter.PrintString(s)
}
```

### 装饰器模式

```go
type Handler func(http.ResponseWriter, *http.Request)

func LoggingDecorator(h Handler) Handler {
    return func(w http.ResponseWriter, r *http.Request) {
        log.Printf("Request: %s %s", r.Method, r.URL.Path)
        h(w, r)
    }
}

func AuthDecorator(h Handler) Handler {
    return func(w http.ResponseWriter, r *http.Request) {
        if r.Header.Get("Authorization") == "" {
            http.Error(w, "Unauthorized", http.StatusUnauthorized)
            return
        }
        h(w, r)
    }
}

// 使用
handler := LoggingDecorator(AuthDecorator(myHandler))
```

### 代理模式

```go
type Service interface {
    Do() string
}

type RealService struct{}

func (s *RealService) Do() string {
    return "real"
}

type ProxyService struct {
    real *RealService
}

func (p *ProxyService) Do() string {
    // 可以添加缓存、权限检查等
    if p.real == nil {
        p.real = &RealService{}
    }
    return p.real.Do()
}
```

---

## 19.3 行为型模式

### 学习清单

- [ ] 策略模式（Strategy）
- [ ] 观察者模式（Observer）
- [ ] 命令模式（Command）
- [ ] 责任链模式（Chain of Responsibility）
- [ ] 迭代器模式（Iterator）
- [ ] 模板方法模式（Template Method）
- [ ] 状态模式（State）
- [ ] 备忘录模式（Memento）
- [ ] 中介者模式（Mediator）
- [ ] 访问者模式（Visitor）
- [ ] 解释器模式（Interpreter）

### 策略模式

```go
type SortStrategy interface {
    Sort([]int) []int
}

type BubbleSort struct{}

func (s BubbleSort) Sort(arr []int) []int {
    // 冒泡排序实现
    return arr
}

type QuickSort struct{}

func (s QuickSort) Sort(arr []int) []int {
    // 快速排序实现
    return arr
}

type Sorter struct {
    strategy SortStrategy
}

func (s *Sorter) SetStrategy(strategy SortStrategy) {
    s.strategy = strategy
}

func (s *Sorter) Sort(arr []int) []int {
    return s.strategy.Sort(arr)
}
```

### 观察者模式

```go
type Observer interface {
    Update(data interface{})
}

type Subject struct {
    observers []Observer
}

func (s *Subject) Attach(o Observer) {
    s.observers = append(s.observers, o)
}

func (s *Subject) Notify(data interface{}) {
    for _, o := range s.observers {
        o.Update(data)
    }
}
```

### 责任链模式

```go
type Handler interface {
    Handle(request string) bool
    SetNext(Handler)
}

type BaseHandler struct {
    next Handler
}

func (h *BaseHandler) SetNext(next Handler) {
    h.next = next
}

func (h *BaseHandler) HandleNext(request string) bool {
    if h.next != nil {
        return h.next.Handle(request)
    }
    return false
}

// 具体处理器
type AuthHandler struct {
    BaseHandler
}

func (h *AuthHandler) Handle(request string) bool {
    if !isAuthenticated(request) {
        return false
    }
    return h.HandleNext(request)
}
```

---

## 19.4 并发模式

### 学习清单

- [ ] 生产者-消费者
- [ ] 工作池
- [ ] 扇出扇入
- [ ] 管道
- [ ] 取消
- [ ] 超时
- [ ] 心跳

### 工作池模式

```go
func worker(id int, jobs <-chan int, results chan<- int) {
    for j := range jobs {
        results <- j * 2
    }
}

func main() {
    jobs := make(chan int, 100)
    results := make(chan int, 100)
    
    // 启动worker
    for w := 1; w <= 3; w++ {
        go worker(w, jobs, results)
    }
    
    // 发送任务
    for j := 1; j <= 5; j++ {
        jobs <- j
    }
    close(jobs)
    
    // 收集结果
    for r := 1; r <= 5; r++ {
        fmt.Println(<-results)
    }
}
```

---

## 19.5 Go惯用模式

### 学习清单

- [ ] 函数选项模式（Functional Options）
- [ ] 错误处理模式
- [ ] 中间件模式
- [ ] 依赖注入
- [ ] 接口隔离

### 函数选项模式

```go
type Server struct {
    host string
    port int
    timeout time.Duration
}

type Option func(*Server)

func WithHost(host string) Option {
    return func(s *Server) {
        s.host = host
    }
}

func WithPort(port int) Option {
    return func(s *Server) {
        s.port = port
    }
}

func WithTimeout(timeout time.Duration) Option {
    return func(s *Server) {
        s.timeout = timeout
    }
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
    WithHost("0.0.0.0"),
    WithPort(9090),
    WithTimeout(60*time.Second),
)
```

### 中间件模式

```go
type Middleware func(http.Handler) http.Handler

func Chain(h http.Handler, middlewares ...Middleware) http.Handler {
    for i := len(middlewares) - 1; i >= 0; i-- {
        h = middlewares[i](h)
    }
    return h
}

func LoggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        log.Printf("Request: %s %s", r.Method, r.URL.Path)
        next.ServeHTTP(w, r)
    })
}

// 使用
handler := Chain(myHandler, LoggingMiddleware, AuthMiddleware)
```

---

## 参考资料

- 《Go语言实战》设计模式章节
- [Go设计模式](https://github.com/tmrts/go-patterns)
- [Go语言设计模式](https://refactoring.guru/design-patterns/go)
