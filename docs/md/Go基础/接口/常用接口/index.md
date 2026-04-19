# 常用接口

> Go语言标准库中的常用接口

---

## 目录

- [Stringer接口](#stringer接口)
- [error接口](#error接口)
- [Reader/Writer接口](#readerwriter接口)
- [Sort接口](#sort接口)
- [其他常用接口](#其他常用接口)

---

## Stringer接口

### 接口定义

```go
type Stringer interface {
    String() string
}
```

### 实现

```go
type User struct {
    Name string
    Age  int
}

func (u User) String() string {
    return fmt.Sprintf("%s (%d years)", u.Name, u.Age)
}

func main() {
    u := User{Name: "Alice", Age: 30}
    
    // 自动调用 String()
    fmt.Println(u)        // Alice (30 years)
    fmt.Sprintf("%v", u)  // Alice (30 years)
}
```

### 指针接收者

```go
func (u *User) String() string {
    return fmt.Sprintf("%s (%d years)", u.Name, u.Age)
}

func main() {
    u := User{Name: "Alice", Age: 30}
    
    // 指针调用
    fmt.Println(&u)       // Alice (30 years)
    fmt.Println(u)        // {Alice 30}（值调用不会触发）
}
```

---

## error接口

### 接口定义

```go
type error interface {
    Error() string
}
```

### 自定义错误

```go
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("%s: %s", e.Field, e.Message)
}

func validate(name string) error {
    if name == "" {
        return &ValidationError{
            Field:   "name",
            Message: "cannot be empty",
        }
    }
    return nil
}
```

### errors.New 和 fmt.Errorf

```go
import "errors"

// 简单错误
err := errors.New("something went wrong")

// 格式化错误
err := fmt.Errorf("user %s not found", name)

// 包装错误（Go 1.13+）
err := fmt.Errorf("operation failed: %w", originalErr)
```

---

## Reader/Writer接口

### io.Reader

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}
```

### io.Writer

```go
type Writer interface {
    Write(p []byte) (n int, err error)
}
```

### 实现

```go
type ByteCounter struct {
    count int
}

func (c *ByteCounter) Write(p []byte) (int, error) {
    c.count += len(p)
    return len(p), nil
}

func main() {
    var c ByteCounter
    
    // 任何 Writer 都可以写入
    fmt.Fprintf(&c, "hello world")
    
    fmt.Println(c.count)  // 11
}
```

### 组合接口

```go
// io.ReadWriter
type ReadWriter interface {
    Reader
    Writer
}

// io.ReadWriteCloser
type ReadWriteCloser interface {
    Reader
    Writer
    Closer
}
```

---

## Sort接口

### sort.Interface

```go
type Interface interface {
    Len() int
    Less(i, j int) bool
    Swap(i, j int)
}
```

### 实现

```go
type ByLength []string

func (s ByLength) Len() int {
    return len(s)
}

func (s ByLength) Less(i, j int) bool {
    return len(s[i]) < len(s[j])
}

func (s ByLength) Swap(i, j int) {
    s[i], s[j] = s[j], s[i]
}

func main() {
    fruits := ByLength{"peach", "banana", "kiwi"}
    sort.Sort(fruits)
    fmt.Println(fruits)  // [kiwi peach banana]
}
```

### sort.Slice

```go
// 更简单的方式
people := []struct {
    Name string
    Age  int
}{
    {"Alice", 30},
    {"Bob", 25},
    {"Charlie", 35},
}

sort.Slice(people, func(i, j int) bool {
    return people[i].Age < people[j].Age
})
```

---

## 其他常用接口

### io.Closer

```go
type Closer interface {
    Close() error
}

// 使用
func readFile(path string) error {
    f, err := os.Open(path)
    if err != nil {
        return err
    }
    defer f.Close()  // Closer 接口
    
    // ...
    return nil
}
```

### context.Context

```go
type Context interface {
    Deadline() (deadline time.Time, ok bool)
    Done() <-chan struct{}
    Err() error
    Value(key interface{}) interface{}
}

// 使用
func process(ctx context.Context) error {
    select {
    case <-ctx.Done():
        return ctx.Err()
    default:
        // 处理
    }
    return nil
}
```

### http.Handler

```go
type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}

// 实现
type MyHandler struct{}

func (h *MyHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("Hello!"))
}

// 使用
http.Handle("/", &MyHandler{})
```

### fmt.Scanner

```go
type Scanner interface {
    Scan(state ScanState, verb rune) error
}

// 自定义扫描
type Point struct{ X, Y int }

func (p *Point) Scan(state fmt.ScanState, verb rune) error {
    _, err := fmt.Fscanf(state, "(%d,%d)", &p.X, &p.Y)
    return err
}
```

### json.Marshaler/Unmarshaler

```go
type Marshaler interface {
    MarshalJSON() ([]byte, error)
}

type Unmarshaler interface {
    UnmarshalJSON([]byte) error
}

// 自定义 JSON 序列化
type MyTime struct {
    time.Time
}

func (t MyTime) MarshalJSON() ([]byte, error) {
    return []byte(`"` + t.Format("2006-01-02") + `"`), nil
}
```

---

## 学习清单

- [ ] 掌握 Stringer 接口的使用
- [ ] 掌握 error 接口的实现
- [ ] 理解 Reader/Writer 接口
- [ ] 掌握 Sort 接口的实现
- [ ] 了解其他常用接口

---

## 参考资料

- 《Go语言圣经》第七章
- [fmt包文档](https://pkg.go.dev/fmt)
- [io包文档](https://pkg.go.dev/io)
