# 指针接收者

> Go语言指针接收者方法的使用场景和最佳实践

---

## 目录

- [指针接收者语法](#指针接收者语法)
- [修改接收者](#修改接收者)
- [接收者选择](#接收者选择)
- [方法集规则](#方法集规则)

---

## 指针接收者语法

### 基本语法

```go
func (t *Type) MethodName(params) returns {
    // 方法体
}
```

### 示例

```go
type Counter struct {
    value int
}

// 指针接收者
func (c *Counter) Increment() {
    c.value++  // 修改原结构体
}

func (c *Counter) Value() int {
    return c.value
}

func main() {
    c := Counter{value: 0}
    c.Increment()
    fmt.Println(c.Value())  // 1
}
```

---

## 修改接收者

### 值接收者 vs 指针接收者

```go
type Counter struct {
    value int
}

// 值接收者：不修改原结构体
func (c Counter) IncrementValue() {
    c.value++  // 操作副本
}

// 指针接收者：修改原结构体
func (c *Counter) IncrementPointer() {
    c.value++  // 操作原结构体
}

func main() {
    c := Counter{value: 0}
    
    c.IncrementValue()
    fmt.Println(c.value)  // 0
    
    c.IncrementPointer()
    fmt.Println(c.value)  // 1
}
```

### Setter方法

```go
type User struct {
    name string
    age  int
}

func (u *User) SetName(name string) {
    u.name = name
}

func (u *User) SetAge(age int) {
    u.age = age
}

func main() {
    u := User{}
    u.SetName("Alice")
    u.SetAge(30)
    fmt.Println(u)  // {Alice 30}
}
```

---

## 接收者选择

### 使用指针接收者

```go
type User struct {
    Name string
    Age  int
}

// 1. 需要修改接收者
func (u *User) SetName(name string) {
    u.Name = name
}

// 2. 结构体较大，避免复制
type LargeStruct struct {
    data [10000]int
}

func (l *LargeStruct) Process() {
    // 避免复制10000个int
}

// 3. 一致性：某方法用指针，其他也用
func (u *User) GetName() string {
    return u.Name
}

func (u *User) SetName(name string) {
    u.Name = name
}
```

### 使用值接收者

```go
type Point struct {
    X, Y float64
}

// 1. 不需要修改
func (p Point) Distance() float64 {
    return math.Sqrt(p.X*p.X + p.Y*p.Y)
}

// 2. 小结构体
type Size struct {
    Width, Height int
}

func (s Size) Area() int {
    return s.Width * s.Height
}

// 3. 需要不可变性
func (p Point) Add(q Point) Point {
    return Point{X: p.X + q.X, Y: p.Y + q.Y}
}
```

---

## 方法集规则

### 方法集

```go
type User struct {
    Name string
}

func (u User) ValueMethod() {}
func (u *User) PointerMethod() {}

// 方法集：
// User 类型拥有：ValueMethod
// *User 类型拥有：ValueMethod, PointerMethod
```

### 接口实现

```go
type Getter interface {
    GetValue() string
}

type Setter interface {
    SetValue(string)
}

type User struct {
    value string
}

func (u User) GetValue() string {
    return u.value
}

func (u *User) SetValue(v string) {
    u.value = v
}

// User 实现了 Getter
// *User 实现了 Getter 和 Setter

var g Getter = User{}      // OK
var s Setter = &User{}     // OK
// var s Setter = User{}   // 错误：User 未实现 Setter
```

### 自动转换

```go
type User struct {
    Name string
}

func (u User) ValueMethod() {}
func (u *User) PointerMethod() {}

func main() {
    u := User{Name: "Alice"}
    
    // 值类型调用
    u.ValueMethod()     // OK
    u.PointerMethod()   // OK（自动取地址）
    
    // 指针类型调用
    p := &u
    p.ValueMethod()     // OK（自动解引用）
    p.PointerMethod()   // OK
}
```

---

## 学习清单

- [ ] 掌握指针接收者的语法
- [ ] 理解指针接收者修改原结构体
- [ ] 掌握接收者选择标准
- [ ] 理解方法集规则

---

## 参考资料

- 《Go语言圣经》第六章
- [Go语言规范 - Method sets](https://go.dev/ref/spec#Method_sets)
