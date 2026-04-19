# 命名规范

> Go语言的标识符命名规则和最佳实践

---

## 目录

- [标识符规则](#标识符规则)
- [导出规则](#导出规则)
- [命名约定](#命名约定)
- [命名最佳实践](#命名最佳实践)

---

## 标识符规则

### 基本规则

Go语言标识符必须满足以下条件：

1. 以**字母**或**下划线**开头
2. 后面可以跟**字母、数字、下划线**
3. **区分大小写**
4. 不能是**关键字**

### 有效示例

```go
// 有效标识符
name
Name
userName
_userName
user2
userName2
αβ  // Unicode字母有效
```

### 无效示例

```go
// 无效标识符
2name    // 不能以数字开头
user-name // 不能包含连字符
var      // 不能是关键字
```

### 25个关键字

```go
break    default     func   interface  select
case     defer       go     map        struct
chan     else        goto   package    switch
const    fallthrough if     range      type
continue for         import return     var
```

### 预声明标识符

```go
// 内置类型
bool byte complex64 complex128 error float32 float64
int int8 int16 int32 int64 rune string
uint uint8 uint16 uint32 uint64 uintptr

// 常量
true false iota

// 零值
nil

// 内置函数
append cap close complex copy delete imag len
make new panic print println real recover

// Go 1.21+ 新增
clear max min
```

---

## 导出规则

Go语言通过**首字母大小写**控制可见性：

### 大写开头 = 导出（public）

```go
// 导出的常量
const MaxSize = 100

// 导出的变量
var Config = &config{}

// 导出的类型
type User struct {
    Name string  // 导出字段
    Age  int     // 导出字段
}

// 导出的函数
func GetName() string { ... }

// 导出的方法
func (u *User) GetAge() int { ... }
```

### 小写开头 = 未导出（private）

```go
// 未导出的常量
const maxSize = 100

// 未导出的变量
var config = &config{}

// 未导出的类型
type user struct {
    name string  // 未导出字段
    age  int     // 未导出字段
}

// 未导出的函数
func getName() string { ... }

// 未导出的方法
func (u *user) getAge() int { ... }
```

### 跨包访问规则

```go
// pkg1/user.go
package pkg1

type User struct {
    Name string   // 导出 - 其他包可访问
    age  int      // 未导出 - 仅本包可访问
}

func (u *User) SetAge(age int) {
    u.age = age   // 本包内可访问未导出字段
}

// pkg2/main.go
package pkg2

import "pkg1"

func main() {
    u := pkg1.User{Name: "Alice"}
    u.Name = "Bob"    // OK - 导出字段
    // u.age = 30      // 错误 - 未导出字段
    u.SetAge(30)      // OK - 导出方法
}
```

---

## 命名约定

### 包名

```go
// 好：简短、小写、有意义
package http
package json
package template
package httputil  // 组合词

// 不好
package HttpPackage  // 大写
package http_util    // 下划线
package thehttp      // 冠词
```

### 变量名

```go
// 驼峰命名
userName := "Alice"
maxRetryCount := 3

// 简短名称（局部变量）
for i := 0; i < n; i++ { }
if err != nil { return err }
u := getUser(id)

// 描述性名称（全局变量或重要变量）
var defaultTimeout = 30 * time.Second
var errConnectionRefused = errors.New("connection refused")
```

### 常量名

```go
// 枚举常量
const (
    StatusPending = iota
    StatusRunning
    StatusCompleted
    StatusFailed
)

// 配置常量
const (
    MaxRetryCount    = 3
    DefaultTimeout   = 30 * time.Second
    MaxBufferSize    = 1024 * 1024
)
```

### 类型名

```go
// 结构体：名词，首字母大写
type User struct { ... }
type Request struct { ... }
type ResponseWriter struct { ... }

// 接口：以 -er 结尾
type Reader interface { Read(p []byte) (n int, err error) }
type Writer interface { Write(p []byte) (n int, err error) }
type Closer interface { Close() error }
type ReadWriter interface { Reader; Writer }
```

### 函数/方法名

```go
// 函数：动词或动词短语
func getUser(id int) *User { }
func saveUser(u *User) error { }
func calculateTotal(items []Item) int { }

// 方法：根据行为命名
func (u *User) GetName() string { }      // Getter
func (u *User) SetName(name string) { }  // Setter
func (u *User) IsAdmin() bool { }        // 布尔返回
func (u *User) CanDelete() bool { }      // 权限检查

// 工厂函数：New前缀
func NewUser(name string) *User { }
func NewRequest(url string) *Request { }
```

### 接口方法命名

```go
// 单方法接口：方法名 + er
type Reader interface { Read(p []byte) (n int, err error) }
type Writer interface { Write(p []byte) (n int, err error) }
type Closer interface { Close() error }
type Flusher interface { Flush() error }

// 常见接口方法
type Stringer interface { String() string }
type Marshaler interface { MarshalJSON() ([]byte, error) }
type Unmarshaler interface { UnmarshalJSON([]byte) error }
```

---

## 命名最佳实践

### 1. 简洁但有意义

```go
// 好：短名称适合小作用域
for i := 0; i < n; i++ {
    sum += i
}

// 好：描述性名称适合大作用域
func calculateMonthlyRevenue(transactions []Transaction) float64 {
    var totalRevenue float64
    for _, tx := range transactions {
        totalRevenue += tx.Amount
    }
    return totalRevenue
}

// 不好：过短的名字在大作用域
func process(d []int) int {  // d 是什么？
    var r int               // r 是什么？
    for _, v := range d {
        r += v
    }
    return r
}
```

### 2. 避免冗余

```go
// 不好：冗余
type User struct {
    UserName    string  // User.UserName 冗余
    UserAge     int     // User.UserAge 冗余
    UserAddress string  // User.UserAddress 冗余
}

// 好：简洁
type User struct {
    Name    string
    Age     int
    Address string
}
```

### 3. 布尔类型命名

```go
// 好：Is/Has/Can/Should 前缀
var isReady bool
var hasPermission bool
var canEdit bool
var shouldRetry bool

// 或直接用描述性形容词
var done bool
var valid bool
var enabled bool
```

### 4. 错误变量命名

```go
// 好：err 前缀
var errNotFound = errors.New("not found")
var errPermissionDenied = errors.New("permission denied")

// 或 Err 前缀（导出）
var ErrNotFound = errors.New("not found")
var ErrPermissionDenied = errors.New("permission denied")
```

### 5. 缩写保持一致

```go
// 好：统一缩写
var url string
var httpResponse *http.Response
var xmlData []byte
var jsonString string

// 不好：混用
var URL string
var httpResponse *http.Response
var XMLData []byte
```

### 6. 避免无意义命名

```go
// 不好
var data int
var info string
var temp []string
var result interface{}

// 好
var totalCount int
var errorMessage string
var pendingItems []string
var parsedResponse interface{}
```

---

## 学习清单

- [ ] 掌握标识符命名规则
- [ ] 理解导出与非导出的区别
- [ ] 熟悉各类命名的约定
- [ ] 能够写出命名规范的代码

---

## 参考资料

- [Effective Go - Names](https://go.dev/doc/effective_go#names)
- [Go Code Review Comments - Naming](https://github.com/golang/go/wiki/CodeReviewComments#variable-names)
