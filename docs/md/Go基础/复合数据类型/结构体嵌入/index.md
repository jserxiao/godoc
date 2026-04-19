# 结构体嵌入

> Go语言结构体嵌入与组合

---

## 目录

- [嵌入基础](#嵌入基础)
- [方法提升](#方法提升)
- [嵌入接口](#嵌入接口)
- [组合模式](#组合模式)

---

## 嵌入基础

### 基本语法

```go
type Address struct {
    City    string
    Country string
}

type User struct {
    Name    string
    Address        // 匿名嵌入
}
```

### 字段访问

```go
u := User{
    Name: "Alice",
    Address: Address{
        City:    "Beijing",
        Country: "China",
    },
}

// 直接访问嵌入字段
fmt.Println(u.City)     // Beijing
fmt.Println(u.Country)  // China

// 或通过类型名
fmt.Println(u.Address.City)
```

### 初始化

```go
// 字面量初始化
u := User{
    Name: "Alice",
    Address: Address{
        City: "Beijing",
    },
}

// 使用嵌入语法
u := User{
    Name:    "Alice",
    City:    "Beijing",    // 直接初始化嵌入字段
    Country: "China",
}
```

---

## 方法提升

### 方法继承

```go
type Animal struct {
    Name string
}

func (a *Animal) Speak() {
    fmt.Printf("%s makes a sound\n", a.Name)
}

type Dog struct {
    Animal
    Breed string
}

// Dog自动获得Speak方法
d := Dog{
    Animal: Animal{Name: "Buddy"},
    Breed:  "Golden Retriever",
}
d.Speak()  // Buddy makes a sound
```

### 方法覆盖

```go
type Animal struct {
    Name string
}

func (a *Animal) Speak() {
    fmt.Printf("%s makes a sound\n", a.Name)
}

type Dog struct {
    Animal
}

// 覆盖父类方法
func (d *Dog) Speak() {
    fmt.Printf("%s barks\n", d.Name)
}

d := Dog{Animal: Animal{Name: "Buddy"}}
d.Speak()  // Buddy barks

// 调用嵌入类型的方法
d.Animal.Speak()  // Buddy makes a sound
```

### 方法提升规则

```
1. 嵌入类型的方法被提升到外部类型
2. 外部类型可以覆盖嵌入类型的方法
3. 提升的方法接收者是嵌入类型实例
4. 指针嵌入和值嵌入行为相同
```

---

## 嵌入接口

### 基本用法

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

// 嵌入接口
type ReadWriter struct {
    Reader
    Writer
}
```

### 动态组合

```go
type Server struct {
    storage Storage  // 接口嵌入
}

func NewServer(s Storage) *Server {
    return &Server{storage: s}
}

// 使用
type MemoryStorage struct{}
func (m *MemoryStorage) Save(data string) error { return nil }
func (m *MemoryStorage) Load(id string) (string, error) { return "", nil }

s := NewServer(&MemoryStorage{})
```

---

## 组合模式

### 实际示例

```go
// 基础组件
type Logger struct{}

func (l *Logger) Log(msg string) {
    fmt.Println("[LOG]", msg)
}

// 基础组件
type Cache struct {
    data map[string]string
}

func (c *Cache) Get(key string) (string, bool) {
    v, ok := c.data[key]
    return v, ok
}

func (c *Cache) Set(key, value string) {
    c.data[key] = value
}

// 组合
type Service struct {
    *Logger
    *Cache
}

func NewService() *Service {
    return &Service{
        Logger: &Logger{},
        Cache:  &Cache{data: make(map[string]string)},
    }
}

// 使用
s := NewService()
s.Log("started")        // 提升的方法
s.Set("key", "value")   // 提升的方法
```

### 装饰器模式

```go
type Handler interface {
    ServeHTTP(w http.ResponseWriter, r *http.Request)
}

type LoggingHandler struct {
    Handler
}

func (h *LoggingHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    start := time.Now()
    h.Handler.ServeHTTP(w, r)
    log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
}

// 使用
var h Handler = &LoggingHandler{
    Handler: http.HandlerFunc(handle),
}
```

---

## 注意事项

### 字段冲突

```go
type A struct {
    Name string
}

type B struct {
    Name string  // 同名字段
}

type C struct {
    A
    B
}

c := C{}
// c.Name = "test"  // 编译错误：ambiguous selector
c.A.Name = "test"  // 必须显式指定
c.B.Name = "test2"
```

### 值嵌入vs指针嵌入

```go
// 值嵌入：嵌入类型的副本
type A struct {
    Value int
}
type B struct {
    A
}

// 指针嵌入：共享嵌入类型
type C struct {
    *A
}
```

---

## 学习清单

- [ ] 理解结构体嵌入
- [ ] 掌握方法提升规则
- [ ] 理解接口嵌入
- [ ] 掌握组合模式

---

## 参考资料

- [Go语言规范 - 结构体类型](https://go.dev/ref/spec#Struct_types)
