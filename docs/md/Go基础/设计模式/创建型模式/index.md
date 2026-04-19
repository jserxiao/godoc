# 创建型模式

> Go语言创建型设计模式

---

## 目录

- [单例模式](#单例模式)
- [工厂模式](#工厂模式)
- [建造者模式](#建造者模式)
- [原型模式](#原型模式)

---

## 单例模式

### sync.Once实现

```go
type Singleton struct {
    data string
}

var (
    instance *Singleton
    once     sync.Once
)

func GetInstance() *Singleton {
    once.Do(func() {
        instance = &Singleton{data: "initialized"}
    })
    return instance
}
```

### 双重检查

```go
var (
    instance *Singleton
    mu       sync.Mutex
)

func GetInstance() *Singleton {
    if instance == nil {
        mu.Lock()
        defer mu.Unlock()
        if instance == nil {
            instance = &Singleton{}
        }
    }
    return instance
}
```

---

## 工厂模式

### 简单工厂

```go
type Animal interface {
    Speak() string
}

type Dog struct{}

func (d *Dog) Speak() string { return "Woof" }

type Cat struct{}

func (c *Cat) Speak() string { return "Meow" }

func NewAnimal(animalType string) Animal {
    switch animalType {
    case "dog":
        return &Dog{}
    case "cat":
        return &Cat{}
    default:
        return nil
    }
}
```

### 工厂方法

```go
type AnimalFactory interface {
    Create() Animal
}

type DogFactory struct{}

func (f *DogFactory) Create() Animal {
    return &Dog{}
}

type CatFactory struct{}

func (f *CatFactory) Create() Animal {
    return &Cat{}
}
```

### 抽象工厂

```go
type GUIFactory interface {
    CreateButton() Button
    CreateCheckbox() Checkbox
}

type Button interface {
    Render()
}

type Checkbox interface {
    Render()
}

// Windows工厂
type WindowsFactory struct{}

func (f *WindowsFactory) CreateButton() Button {
    return &WindowsButton{}
}

func (f *WindowsFactory) CreateCheckbox() Checkbox {
    return &WindowsCheckbox{}
}

// Mac工厂
type MacFactory struct{}

func (f *MacFactory) CreateButton() Button {
    return &MacButton{}
}
```

---

## 建造者模式

### 基本实现

```go
type Request struct {
    Method  string
    URL     string
    Headers map[string]string
    Body    []byte
    Timeout time.Duration
}

type RequestBuilder struct {
    request *Request
}

func NewRequestBuilder() *RequestBuilder {
    return &RequestBuilder{
        request: &Request{
            Headers: make(map[string]string),
        },
    }
}

func (b *RequestBuilder) Method(method string) *RequestBuilder {
    b.request.Method = method
    return b
}

func (b *RequestBuilder) URL(url string) *RequestBuilder {
    b.request.URL = url
    return b
}

func (b *RequestBuilder) Header(key, value string) *RequestBuilder {
    b.request.Headers[key] = value
    return b
}

func (b *RequestBuilder) Body(body []byte) *RequestBuilder {
    b.request.Body = body
    return b
}

func (b *RequestBuilder) Build() *Request {
    return b.request
}

// 使用
req := NewRequestBuilder().
    Method("POST").
    URL("https://example.com").
    Header("Content-Type", "application/json").
    Body([]byte(`{"key":"value"}`)).
    Build()
```

### 使用函数选项

```go
type Server struct {
    host    string
    port    int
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
        timeout: time.Second * 30,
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

---

## 原型模式

### 实现Clone

```go
type Prototype interface {
    Clone() Prototype
}

type Person struct {
    Name string
    Age  int
}

func (p *Person) Clone() *Person {
    return &Person{
        Name: p.Name,
        Age:  p.Age,
    }
}
```

### 深拷贝

```go
type ComplexObject struct {
    Name    string
    Details map[string]string
}

func (c *ComplexObject) Clone() *ComplexObject {
    clone := &ComplexObject{
        Name:    c.Name,
        Details: make(map[string]string),
    }
    
    for k, v := range c.Details {
        clone.Details[k] = v
    }
    
    return clone
}
```

---

## 学习清单

- [ ] 掌握单例模式的实现
- [ ] 掌握工厂模式的应用
- [ ] 掌握建造者模式
- [ ] 理解原型模式

---

## 参考资料

- 《设计模式：可复用面向对象软件的基础》
