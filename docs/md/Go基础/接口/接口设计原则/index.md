# 接口设计原则

> Go语言接口设计最佳实践

---

## 目录

- [接口隔离原则](#接口隔离原则)
- [接受接口返回结构体](#接受接口返回结构体)
- [小接口原则](#小接口原则)
- [接口命名规范](#接口命名规范)
- [常见反模式](#常见反模式)

---

## 接口隔离原则

### 问题示例

```go
// 错误：大接口，客户端依赖不需要的方法
type DataStore interface {
    Create(data []byte) error
    Read(id string) ([]byte, error)
    Update(id string, data []byte) error
    Delete(id string) error
    List() ([][]byte, error)
}

// 只需要Read的客户端被迫依赖所有方法
type Reader interface {
    Read(id string) ([]byte, error)
}
```

### 正确做法

```go
// 小接口组合
type Reader interface {
    Read(id string) ([]byte, error)
}

type Writer interface {
    Write(id string, data []byte) error
}

type Deleter interface {
    Delete(id string) error
}

// 组合大接口
type DataStore interface {
    Reader
    Writer
    Deleter
}

// 按需使用
func ProcessData(r Reader) error {
    data, err := r.Read("id")
    // ...
}
```

---

## 接受接口返回结构体

### 原则

```
函数参数：使用接口（灵活性）
函数返回：使用具体类型（清晰性）
```

### 示例

```go
// 正确：参数用接口
func Save(w io.Writer, data []byte) error {
    _, err := w.Write(data)
    return err
}

// 正确：返回具体类型
func NewFileWriter(path string) *FileWriter {
    return &FileWriter{path: path}
}

// 错误：返回接口（暴露实现细节）
func NewWriter(path string) io.Writer {
    return &FileWriter{path: path}
}
```

### 模拟测试

```go
// 定义接口
type UserGetter interface {
    GetUser(id string) (*User, error)
}

// 真实实现
type DBService struct {
    db *sql.DB
}

func (s *DBService) GetUser(id string) (*User, error) {
    // 数据库查询
}

// 模拟实现
type MockService struct{}

func (m *MockService) GetUser(id string) (*User, error) {
    return &User{ID: id, Name: "test"}, nil
}

// 使用
func Process(getter UserGetter) {
    user, _ := getter.GetUser("123")
}
```

---

## 小接口原则

### 单一方法接口

```go
// 标准库示例
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type Stringer interface {
    String() string
}

// 更容易实现和组合
type ReadWriter interface {
    Reader
    Writer
}
```

### 接口大小建议

```
1-3个方法：理想
4-5个方法：可接受
6+个方法：考虑拆分
```

---

## 接口命名规范

### 单方法接口

```go
// -er后缀
type Reader interface { Read(...) }
type Writer interface { Write(...) }
type Closer interface { Close(...) }
type Stringer interface { String() string }
```

### 多方法接口

```go
// 组合接口：组合各接口名
type ReadWriteCloser interface {
    Reader
    Writer
    Closer
}

// 或使用功能性名称
type File interface {
    Read(...) 
    Write(...)
    Close()
}
```

### 避免的命名

```go
// 错误：接口前缀I（C#风格）
type IReader interface { ... }

// 错误：Interface后缀
type ReaderInterface interface { ... }
```

---

## 常见反模式

### 反模式1：接口在实现方定义

```go
// 错误：包作者定义接口
package mypkg

type Client interface {
    DoSomething()
}

type clientImpl struct{}

func NewClient() Client {  // 返回接口
    return &clientImpl{}
}

// 正确：包用户定义接口
package mypkg

type Client struct{}  // 返回结构体

func NewClient() *Client {
    return &Client{}
}

package user

type Doer interface {
    DoSomething()
}
```

### 反模式2：过早抽象

```go
// 错误：只有一个实现就定义接口
type UserSaver interface {
    Save(u *User) error
}

type DBSaver struct{}

// 正确：有多个实现时再抽象
type UserSaver interface {
    Save(u *User) error
}

type DBSaver struct{}
type FileSaver struct{}
type CacheSaver struct{}
```

### 反模式3：空接口滥用

```go
// 错误：使用interface{}丢失类型安全
func Process(data interface{}) {
    switch v := data.(type) {
    case string:
        // ...
    case int:
        // ...
    }
}

// 正确：使用泛型
func Process[T any](data T) {
    // ...
}

// 或使用具体类型
func ProcessString(data string) { }
func ProcessInt(data int) { }
```

---

## 学习清单

- [ ] 理解接口隔离原则
- [ ] 掌握"接受接口返回结构体"
- [ ] 理解小接口原则
- [ ] 掌握接口命名规范
- [ ] 避免常见反模式

---

## 参考资料

- [Effective Go - Interfaces](https://go.dev/doc/effective_go#interfaces)
- [Go Blog - Accept interfaces, return structs](https://mycodesmells.com/post/accept-interfaces-return-structs-in-go)
