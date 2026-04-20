# 方法组合

> Go语言的结构体嵌入和方法提升
>
> **什么是方法组合？** Go 没有继承，但通过"结构体嵌入"可以实现类似继承的效果。嵌入的结构体的方法会被"提升"到外层结构体，可以直接调用。
>
> **组合 vs 继承：** 传统继承是"is-a"关系（狗是动物），Go 的组合是"has-a"关系（员工有一个人的属性）。组合更灵活，避免了继承层次过深的问题。
>
> **初学者提示：** 方法组合是 Go 实现代码复用的重要方式。理解"方法提升"规则：外层结构体可以直接调用内层结构体的方法，就像这些方法是外层自己定义的一样。如果外层定义了同名方法，外层方法优先（类似"重写"）。

---

## 目录

- [结构体嵌入](#结构体嵌入)
- [方法提升](#方法提升)
- [方法重写](#方法重写)
- [组合模式](#组合模式)

---

## 结构体嵌入

### 匿名嵌入

```go
type Person struct {
    Name string
    Age  int
}

func (p Person) Introduce() string {
    return fmt.Sprintf("I'm %s, %d years old", p.Name, p.Age)
}

type Employee struct {
    Person      // 匿名嵌入
    Department string
}

func main() {
    e := Employee{
        Person:     Person{Name: "Alice", Age: 30},
        Department: "Engineering",
    }
    
    // 访问嵌入字段
    fmt.Println(e.Name)       // Alice（直接访问）
    fmt.Println(e.Person.Name) // Alice（通过字段访问）
}
```

### 指针嵌入

```go
type Person struct {
    Name string
    Age  int
}

type Employee struct {
    *Person     // 指针嵌入
    Department string
}

func main() {
    e := Employee{
        Person:     &Person{Name: "Alice", Age: 30},
        Department: "Engineering",
    }
    
    fmt.Println(e.Name)
}
```

---

## 方法提升

### 自动继承方法

```go
type Person struct {
    Name string
    Age  int
}

func (p Person) Introduce() string {
    return fmt.Sprintf("I'm %s", p.Name)
}

type Employee struct {
    Person
    Department string
}

func main() {
    e := Employee{
        Person:     Person{Name: "Alice", Age: 30},
        Department: "Engineering",
    }
    
    // 方法提升：可直接调用嵌入类型的方法
    fmt.Println(e.Introduce())      // I'm Alice
    fmt.Println(e.Person.Introduce()) // I'm Alice
}
```

### 多层嵌入

```go
type A struct {
    Name string
}

func (a A) MethodA() {
    fmt.Println("A:", a.Name)
}

type B struct {
    A
    Value int
}

func (b B) MethodB() {
    fmt.Println("B:", b.Value)
}

type C struct {
    B
    Extra string
}

func main() {
    c := C{
        B: B{
            A:     A{Name: "test"},
            Value: 100,
        },
        Extra: "extra",
    }
    
    c.MethodA()  // A: test
    c.MethodB()  // B: 100
}
```

### 方法提升规则

```go
// 1. 外层类型可以访问内层类型的方法
// 2. 如果外层类型有同名方法，优先使用外层
// 3. 如果嵌入多个同名字段，需要显式指定
```

---

## 方法重写

### 覆盖嵌入方法

```go
type Person struct {
    Name string
    Age  int
}

func (p Person) Introduce() string {
    return fmt.Sprintf("Person: %s", p.Name)
}

type Employee struct {
    Person
    Department string
}

// 重写方法
func (e Employee) Introduce() string {
    return fmt.Sprintf("Employee: %s from %s", e.Name, e.Department)
}

func main() {
    e := Employee{
        Person:     Person{Name: "Alice", Age: 30},
        Department: "Engineering",
    }
    
    fmt.Println(e.Introduce())       // Employee: Alice from Engineering
    fmt.Println(e.Person.Introduce()) // Person: Alice
}
```

### 扩展嵌入方法

```go
type Logger struct{}

func (l Logger) Log(msg string) {
    fmt.Println("[LOG]", msg)
}

type Service struct {
    Logger
    Name string
}

func (s Service) Log(msg string) {
    s.Logger.Log(s.Name + ": " + msg)  // 调用嵌入方法
}

func main() {
    s := Service{Name: "MyService"}
    s.Log("started")  // [LOG] MyService: started
}
```

---

## 组合模式

### 接口组合

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type ReadWriter interface {
    Reader
    Writer
}
```

### 结构体组合

```go
type Reader struct{}

func (r *Reader) Read(p []byte) (n int, err error) {
    return 0, nil
}

type Writer struct{}

func (w *Writer) Write(p []byte) (n int, err error) {
    return 0, nil
}

type ReadWriter struct {
    *Reader
    *Writer
}

func NewReadWriter() *ReadWriter {
    return &ReadWriter{
        Reader: &Reader{},
        Writer: &Writer{},
    }
}
```

### 实际应用

```go
type Database struct {
    Connection string
}

func (db *Database) Query(sql string) error {
    fmt.Printf("Querying: %s\n", sql)
    return nil
}

type Cache struct {
    Data map[string]string
}

func (c *Cache) Get(key string) (string, bool) {
    v, ok := c.Data[key]
    return v, ok
}

func (c *Cache) Set(key, value string) {
    c.Data[key] = value
}

type UserRepository struct {
    *Database
    *Cache
}

func NewUserRepository() *UserRepository {
    return &UserRepository{
        Database: &Database{Connection: "mysql"},
        Cache:    &Cache{Data: make(map[string]string)},
    }
}

func main() {
    repo := NewUserRepository()
    repo.Query("SELECT * FROM users")  // Database方法
    repo.Set("user:1", "Alice")          // Cache方法
}
```

---

## 学习清单

- [ ] 理解结构体嵌入
- [ ] 掌握方法提升规则
- [ ] 掌握方法重写
- [ ] 掌握组合模式的应用

---

## 参考资料

- 《Go语言圣经》第六章
