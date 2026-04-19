# 结构型模式

> Go语言结构型设计模式

---

## 目录

- [适配器模式](#适配器模式)
- [装饰器模式](#装饰器模式)
- [代理模式](#代理模式)
- [外观模式](#外观模式)

---

## 适配器模式

### 接口适配

```go
// 目标接口
type Target interface {
    Request() string
}

// 被适配对象
type Adaptee struct{}

func (a *Adaptee) SpecificRequest() string {
    return "specific request"
}

// 适配器
type Adapter struct {
    adaptee *Adaptee
}

func NewAdapter(adaptee *Adaptee) *Adapter {
    return &Adapter{adaptee: adaptee}
}

func (a *Adapter) Request() string {
    return a.adaptee.SpecificRequest()
}

// 使用
adaptee := &Adaptee{}
adapter := NewAdapter(adaptee)
fmt.Println(adapter.Request())
```

### 实际应用

```go
// 旧接口
type LegacyLogger struct{}

func (l *LegacyLogger) LogMessage(msg string) {
    fmt.Println("[LEGACY]", msg)
}

// 新接口
type Logger interface {
    Log(level string, msg string)
}

// 适配器
type LoggerAdapter struct {
    legacy *LegacyLogger
}

func (a *LoggerAdapter) Log(level string, msg string) {
    a.legacy.LogMessage(fmt.Sprintf("[%s] %s", level, msg))
}
```

---

## 装饰器模式

### 函数装饰器

```go
type Handler func(w http.ResponseWriter, r *http.Request)

func LoggingDecorator(h Handler) Handler {
    return func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        h(w, r)
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    }
}

func AuthDecorator(h Handler) Handler {
    return func(w http.ResponseWriter, r *http.Request) {
        if !isAuthenticated(r) {
            http.Error(w, "Unauthorized", 401)
            return
        }
        h(w, r)
    }
}

// 使用
handler := LoggingDecorator(AuthDecorator(myHandler))
```

### 接口装饰器

```go
type DataSource interface {
    Read() string
    Write(data string)
}

type FileDataSource struct {
    filename string
}

func (f *FileDataSource) Read() string {
    // 读取文件
    return "data"
}

func (f *FileDataSource) Write(data string) {
    // 写入文件
}

// 加密装饰器
type EncryptedDataSource struct {
    source DataSource
}

func (e *EncryptedDataSource) Read() string {
    data := e.source.Read()
    return decrypt(data)
}

func (e *EncryptedDataSource) Write(data string) {
    e.source.Write(encrypt(data))
}

// 压缩装饰器
type CompressedDataSource struct {
    source DataSource
}

func (c *CompressedDataSource) Read() string {
    data := c.source.Read()
    return decompress(data)
}

func (c *CompressedDataSource) Write(data string) {
    c.source.Write(compress(data))
}

// 使用
var source DataSource = &FileDataSource{filename: "data.txt"}
source = &EncryptedDataSource{source: source}
source = &CompressedDataSource{source: source}
```

---

## 代理模式

### 远程代理

```go
type Service interface {
    GetData(id int) (string, error)
}

type RemoteServiceProxy struct {
    client *http.Client
    baseURL string
}

func (p *RemoteServiceProxy) GetData(id int) (string, error) {
    resp, err := p.client.Get(fmt.Sprintf("%s/data/%d", p.baseURL, id))
    if err != nil {
        return "", err
    }
    defer resp.Body.Close()
    
    data, _ := io.ReadAll(resp.Body)
    return string(data), nil
}
```

### 缓存代理

```go
type CacheProxy struct {
    real   Service
    cache  map[int]string
    mu     sync.RWMutex
}

func NewCacheProxy(real Service) *CacheProxy {
    return &CacheProxy{
        real:  real,
        cache: make(map[int]string),
    }
}

func (p *CacheProxy) GetData(id int) (string, error) {
    // 检查缓存
    p.mu.RLock()
    if data, ok := p.cache[id]; ok {
        p.mu.RUnlock()
        return data, nil
    }
    p.mu.RUnlock()
    
    // 调用真实服务
    data, err := p.real.GetData(id)
    if err != nil {
        return "", err
    }
    
    // 缓存结果
    p.mu.Lock()
    p.cache[id] = data
    p.mu.Unlock()
    
    return data, nil
}
```

---

## 外观模式

### 简化接口

```go
// 子系统
type CPU struct{}

func (c *CPU) Start() { fmt.Println("CPU started") }
func (c *CPU) Execute() { fmt.Println("CPU executing") }

type Memory struct{}

func (m *Memory) Load() { fmt.Println("Memory loading") }

type HardDrive struct{}

func (h *HardDrive) Read() { fmt.Println("HardDrive reading") }

// 外观
type ComputerFacade struct {
    cpu       *CPU
    memory    *Memory
    hardDrive *HardDrive
}

func NewComputer() *ComputerFacade {
    return &ComputerFacade{
        cpu:       &CPU{},
        memory:    &Memory{},
        hardDrive: &HardDrive{},
    }
}

func (c *ComputerFacade) Start() {
    c.cpu.Start()
    c.memory.Load()
    c.hardDrive.Read()
    c.cpu.Execute()
}

// 使用
computer := NewComputer()
computer.Start()
```

---

## 学习清单

- [ ] 掌握适配器模式
- [ ] 掌握装饰器模式
- [ ] 掌握代理模式
- [ ] 掌握外观模式

---

## 参考资料

- 《设计模式：可复用面向对象软件的基础》
