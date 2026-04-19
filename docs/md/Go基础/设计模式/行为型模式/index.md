# 行为型模式

> Go语言行为型设计模式

---

## 目录

- [策略模式](#策略模式)
- [观察者模式](#观察者模式)
- [命令模式](#命令模式)
- [责任链模式](#责任链模式)

---

## 策略模式

### 接口定义策略

```go
type SortStrategy interface {
    Sort([]int) []int
}

type BubbleSort struct{}

func (s *BubbleSort) Sort(arr []int) []int {
    // 冒泡排序实现
    return arr
}

type QuickSort struct{}

func (s *QuickSort) Sort(arr []int) []int {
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

// 使用
sorter := &Sorter{strategy: &QuickSort{}}
result := sorter.Sort([]int{3, 1, 2})
```

### 函数式策略

```go
type Strategy func(a, b int) bool

func Sort(arr []int, less Strategy) {
    for i := 0; i < len(arr)-1; i++ {
        for j := i + 1; j < len(arr); j++ {
            if less(arr[j], arr[i]) {
                arr[i], arr[j] = arr[j], arr[i]
            }
        }
    }
}

// 使用
Sort(nums, func(a, b int) bool { return a < b })  // 升序
Sort(nums, func(a, b int) bool { return a > b })  // 降序
```

---

## 观察者模式

### 基本实现

```go
type Observer interface {
    Update(data interface{})
}

type Subject struct {
    observers []Observer
    mu        sync.RWMutex
}

func (s *Subject) Attach(observer Observer) {
    s.mu.Lock()
    s.observers = append(s.observers, observer)
    s.mu.Unlock()
}

func (s *Subject) Detach(observer Observer) {
    s.mu.Lock()
    for i, obs := range s.observers {
        if obs == observer {
            s.observers = append(s.observers[:i], s.observers[i+1:]...)
            break
        }
    }
    s.mu.Unlock()
}

func (s *Subject) Notify(data interface{}) {
    s.mu.RLock()
    for _, observer := range s.observers {
        observer.Update(data)
    }
    s.mu.RUnlock()
}
```

### 使用Channel

```go
type EventEmitter struct {
    subscribers map[string][]chan interface{}
    mu          sync.RWMutex
}

func NewEventEmitter() *EventEmitter {
    return &EventEmitter{
        subscribers: make(map[string][]chan interface{}),
    }
}

func (e *EventEmitter) Subscribe(event string, ch chan interface{}) {
    e.mu.Lock()
    e.subscribers[event] = append(e.subscribers[event], ch)
    e.mu.Unlock()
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

// 使用
emitter := NewEventEmitter()
ch := make(chan interface{}, 1)
emitter.Subscribe("user.created", ch)
emitter.Emit("user.created", user)
```

---

## 命令模式

### 基本实现

```go
type Command interface {
    Execute() error
}

type StartCommand struct {
    receiver *Service
}

func (c *StartCommand) Execute() error {
    return c.receiver.Start()
}

type StopCommand struct {
    receiver *Service
}

func (c *StopCommand) Execute() error {
    return c.receiver.Stop()
}

type Invoker struct {
    commands []Command
}

func (i *Invoker) AddCommand(cmd Command) {
    i.commands = append(i.commands, cmd)
}

func (i *Invoker) ExecuteAll() error {
    for _, cmd := range i.commands {
        if err := cmd.Execute(); err != nil {
            return err
        }
    }
    return nil
}
```

### 支持撤销

```go
type UndoableCommand interface {
    Execute() error
    Undo() error
}

type AddTextCommand struct {
    editor  *Editor
    text    string
    undoPos int
}

func (c *AddTextCommand) Execute() error {
    c.undoPos = len(c.editor.content)
    c.editor.content += c.text
    return nil
}

func (c *AddTextCommand) Undo() error {
    c.editor.content = c.editor.content[:c.undoPos]
    return nil
}
```

---

## 责任链模式

### 基本实现

```go
type Handler interface {
    SetNext(handler Handler) Handler
    Handle(request *Request) error
}

type BaseHandler struct {
    next Handler
}

func (h *BaseHandler) SetNext(handler Handler) Handler {
    h.next = handler
    return handler
}

func (h *BaseHandler) HandleNext(request *Request) error {
    if h.next != nil {
        return h.next.Handle(request)
    }
    return nil
}

// 具体处理器
type AuthHandler struct {
    BaseHandler
}

func (h *AuthHandler) Handle(request *Request) error {
    if !isAuthenticated(request) {
        return errors.New("unauthorized")
    }
    return h.HandleNext(request)
}

type LogHandler struct {
    BaseHandler
}

func (h *LogHandler) Handle(request *Request) error {
    logRequest(request)
    return h.HandleNext(request)
}

// 使用
auth := &AuthHandler{}
log := &LogHandler{}
auth.SetNext(log)

err := auth.Handle(request)
```

### 中间件模式

```go
type Middleware func(Handler) Handler

func Chain(h Handler, middlewares ...Middleware) Handler {
    for i := len(middlewares) - 1; i >= 0; i-- {
        h = middlewares[i](h)
    }
    return h
}

func LoggingMiddleware(next Handler) Handler {
    return HandlerFunc(func(r *Request) error {
        log.Printf("Processing: %v", r)
        return next.Handle(r)
    })
}
```

---

## 学习清单

- [ ] 掌握策略模式
- [ ] 掌握观察者模式
- [ ] 掌握命令模式
- [ ] 掌握责任链模式

---

## 参考资料

- 《设计模式：可复用面向对象软件的基础》
