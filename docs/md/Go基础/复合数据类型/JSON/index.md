# JSON处理

> Go语言的JSON编解码：encoding/json包

---

## 目录

- [JSON基础](#json基础)
- [结构体标签](#结构体标签)
- [编解码选项](#编解码选项)
- [自定义编解码](#自定义编解码)
- [流式处理](#流式处理)
- [第三方库](#第三方库)

---

## JSON基础

### 基本类型映射

| Go类型 | JSON类型 |
|--------|----------|
| `bool` | boolean |
| `string` | string |
| `int*, uint*, float*` | number |
| `[]T` | array |
| `map[string]T` | object |
| `nil` | null |
| `time.Time` | string (RFC3339) |

### 序列化（Marshal）

```go
import "encoding/json"

type User struct {
    Name string
    Age  int
}

u := User{Name: "Alice", Age: 30}

// 序列化为字节切片
data, err := json.Marshal(u)
if err != nil {
    panic(err)
}
fmt.Println(string(data))  // {"Name":"Alice","Age":30}

// 格式化输出
data, _ = json.MarshalIndent(u, "", "  ")
fmt.Println(string(data))
// {
//   "Name": "Alice",
//   "Age": 30
// }
```

### 反序列化（Unmarshal）

```go
data := []byte(`{"Name":"Alice","Age":30}`)

var u User
err := json.Unmarshal(data, &u)
if err != nil {
    panic(err)
}
fmt.Println(u.Name, u.Age)  // Alice 30
```

### Map和切片

```go
// Map
data := []byte(`{"a":1,"b":2}`)
var m map[string]int
json.Unmarshal(data, &m)
fmt.Println(m)  // map[a:1 b:2]

// 切片
data = []byte(`[1,2,3]`)
var arr []int
json.Unmarshal(data, &arr)
fmt.Println(arr)  // [1 2 3]

// interface{}
data = []byte(`{"a":1}`)
var v interface{}
json.Unmarshal(data, &v)
m := v.(map[string]interface{})
fmt.Println(m["a"])  // 1
```

---

## 结构体标签

### 常用标签

```go
type User struct {
    ID     int    `json:"id"`
    Name   string `json:"name"`
    Age    int    `json:"age,omitempty"`
    Email  string `json:"email,omitempty"`
    Pass   string `json:"-"`           // 忽略
    Secret string `json:",omitempty"`  // 使用字段名
    Field  string `json:",string"`     // 作为字符串编码
}
```

### omitempty

```go
type Data struct {
    A string `json:"a,omitempty"`  // 空值时省略
    B string `json:"b"`            // 空值显示为 ""
}

d := Data{A: "", B: ""}
data, _ := json.Marshal(d)
fmt.Println(string(data))  // {"b":""}
```

### string标签

```go
type Numbers struct {
    ID int `json:"id,string"`  // 作为字符串编码
}

n := Numbers{ID: 123}
data, _ := json.Marshal(n)
fmt.Println(string(data))  // {"id":"123"}
```

### 嵌套结构体

```go
type Address struct {
    City    string `json:"city"`
    Country string `json:"country"`
}

type User struct {
    Name    string  `json:"name"`
    Address Address `json:"address"`
}

u := User{
    Name: "Alice",
    Address: Address{City: "Beijing", Country: "China"},
}
data, _ := json.Marshal(u)
// {"name":"Alice","address":{"city":"Beijing","country":"China"}}

// 内联嵌套
type UserInline struct {
    Name    string `json:"name"`
    Address `json:",inline"`  // 字段提升到上层
}
```

---

## 编解码选项

### 忽略未知字段

```go
type User struct {
    Name string `json:"name"`
}

data := []byte(`{"name":"Alice","age":30}`)

var u User
decoder := json.NewDecoder(bytes.NewReader(data))
decoder.DisallowUnknownFields()  // 禁止未知字段
err := decoder.Decode(&u)  // 报错：unknown field "age"
```

### 使用数字

```go
data := []byte(`{"value":12345678901234567890}`)

// 默认：float64 可能丢失精度
var m map[string]interface{}
json.Unmarshal(data, &m)
fmt.Printf("%v\n", m["value"])  // 1.2345678901234568e+19

// 使用 json.Number
decoder := json.NewDecoder(bytes.NewReader(data))
decoder.UseNumber()
var m2 map[string]interface{}
decoder.Decode(&m2)
fmt.Println(m2["value"].(json.Number).String())  // 12345678901234567890
```

---

## 自定义编解码

### 实现 Marshaler 接口

```go
type Person struct {
    Name string
    Age  int
}

func (p Person) MarshalJSON() ([]byte, error) {
    type Alias Person
    return json.Marshal(&struct {
        Alias
        Age string `json:"age"`
    }{
        Alias: Alias(p),
        Age:   fmt.Sprintf("%d years", p.Age),
    })
}

p := Person{Name: "Alice", Age: 30}
data, _ := json.Marshal(p)
// {"Name":"Alice","age":"30 years"}
```

### 实现 Unmarshaler 接口

```go
func (p *Person) UnmarshalJSON(data []byte) error {
    type Alias Person
    aux := &struct {
        Age string `json:"age"`
        *Alias
    }{
        Alias: (*Alias)(p),
    }
    if err := json.Unmarshal(data, &aux); err != nil {
        return err
    }
    
    // 解析 "30 years" 格式
    var age int
    fmt.Sscanf(aux.Age, "%d years", &age)
    p.Age = age
    return nil
}
```

### 自定义时间格式

```go
type MyTime struct {
    time.Time
}

const timeFormat = "2006-01-02"

func (t MyTime) MarshalJSON() ([]byte, error) {
    return []byte(`"` + t.Format(timeFormat) + `"`), nil
}

func (t *MyTime) UnmarshalJSON(data []byte) error {
    str := strings.Trim(string(data), `"`)
    parsed, err := time.Parse(timeFormat, str)
    if err != nil {
        return err
    }
    t.Time = parsed
    return nil
}
```

---

## 流式处理

### Encoder/Decoder

```go
import (
    "encoding/json"
    "os"
)

type User struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}

// 写入文件
func writeJSON(filename string, users []User) error {
    f, err := os.Create(filename)
    if err != nil {
        return err
    }
    defer f.Close()
    
    encoder := json.NewEncoder(f)
    encoder.SetIndent("", "  ")
    return encoder.Encode(users)
}

// 读取文件
func readJSON(filename string) ([]User, error) {
    f, err := os.Open(filename)
    if err != nil {
        return nil, err
    }
    defer f.Close()
    
    var users []User
    decoder := json.NewDecoder(f)
    err = decoder.Decode(&users)
    return users, err
}
```

### 处理多个JSON对象

```go
// 处理JSON Lines格式
func processJSONLines(r io.Reader) error {
    decoder := json.NewDecoder(r)
    for {
        var v map[string]interface{}
        if err := decoder.Decode(&v); err == io.EOF {
            break
        } else if err != nil {
            return err
        }
        // 处理 v
    }
    return nil
}
```

---

## 第三方库

### json-iterator/go

```go
import jsoniter "github.com/json-iterator/go"

var json = jsoniter.ConfigCompatibleWithStandardLibrary

// API与标准库兼容
data, _ := json.Marshal(v)
json.Unmarshal(data, &v)

// 更快的速度
// 更灵活的配置
```

### 其他库

| 库 | 特点 |
|-----|------|
| `encoding/json` | 标准库，稳定 |
| `json-iterator/go` | 高性能，兼容标准库 |
| `goccy/go-json` | 更高性能 |
| `bytedance/sonic` | 字节跳动开源，极高性能 |
| `tidwall/gjson` | 快速JSON查询 |
| `tidwall/sjson` | 快速JSON修改 |

---

## 学习清单

- [ ] 掌握Marshal和Unmarshal基本用法
- [ ] 理解结构体标签的作用
- [ ] 掌握omitempty和string标签
- [ ] 实现自定义编解码
- [ ] 掌握Encoder/Decoder流式处理
- [ ] 了解第三方JSON库

---

## 参考资料

- 《Go语言圣经》第四章
- [encoding/json包文档](https://pkg.go.dev/encoding/json)
