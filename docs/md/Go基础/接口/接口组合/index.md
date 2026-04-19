# 接口组合

> Go语言接口组合与嵌入

---

## 目录

- [接口嵌入](#接口嵌入)
- [组合模式](#组合模式)
- [标准库示例](#标准库示例)

---

## 接口嵌入

### 基本语法

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

// 组合接口
type ReadWriter interface {
    Reader  // 嵌入Reader
    Writer  // 嵌入Writer
}
```

### 实现规则

```go
// 实现ReadWriter需要同时实现Reader和Writer
type File struct{}

func (f *File) Read(p []byte) (n int, err error) {
    // 实现
}

func (f *File) Write(p []byte) (n int, err error) {
    // 实现
}

// File实现了ReadWriter
var rw ReadWriter = &File{}
```

---

## 组合模式

### 分层组合

```
io包接口层次：
                 ┌─────────┐
                 │ Reader  │
                 └────┬────┘
                      │
    ┌─────────────────┼─────────────────┐
    │                 │                 │
┌───┴───┐       ┌─────┴─────┐     ┌─────┴─────┐
│Closer │       │WriterTo   │     │ReaderAt   │
└───┬───┘       └───────────┘     └───────────┘
    │
┌───┴───────┐
│ReadCloser │
└───────────┘
```

### 实际应用

```go
// 定义基础接口
type Serializer interface {
    Serialize() ([]byte, error)
}

type Deserializer interface {
    Deserialize(data []byte) error
}

type Validator interface {
    Validate() error
}

// 组合接口
type Serializable interface {
    Serializer
    Deserializer
}

type ValidatableSerializable interface {
    Serializable
    Validator
}

// 实现
type User struct {
    Name string
    Age  int
}

func (u *User) Serialize() ([]byte, error) {
    return json.Marshal(u)
}

func (u *User) Deserialize(data []byte) error {
    return json.Unmarshal(data, u)
}

func (u *User) Validate() error {
    if u.Name == "" {
        return errors.New("name required")
    }
    return nil
}
```

---

## 标准库示例

### io包接口

```go
// 基础接口
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type Closer interface {
    Close() error
}

type Seeker interface {
    Seek(offset int64, whence int) (int64, error)
}

// 组合接口
type ReadWriter interface {
    Reader
    Writer
}

type ReadCloser interface {
    Reader
    Closer
}

type WriteCloser interface {
    Writer
    Closer
}

type ReadWriteCloser interface {
    Reader
    Writer
    Closer
}

type ReadSeeker interface {
    Reader
    Seeker
}

type WriteSeeker interface {
    Writer
    Seeker
}

type ReadWriteSeeker interface {
    Reader
    Writer
    Seeker
}
```

### 使用示例

```go
func ReadAll(r io.Reader) ([]byte, error) {
    return io.ReadAll(r)
}

func Copy(dst io.Writer, src io.Reader) (written int64, err error) {
    return io.Copy(dst, src)
}

func ReadFile(path string) ([]byte, error) {
    f, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer f.Close()  // f实现了ReadCloser
    
    return io.ReadAll(f)
}
```

---

## 学习清单

- [ ] 理解接口嵌入
- [ ] 掌握组合模式
- [ ] 熟悉标准库接口组合

---

## 参考资料

- [io包](https://pkg.go.dev/io)
