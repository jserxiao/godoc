# JSON处理

> Go语言的JSON编解码：encoding/json包
>
> **什么是 JSON？** JSON（JavaScript Object Notation）是一种轻量级的数据交换格式，易于人阅读和编写，也易于机器解析和生成。它广泛用于 Web API 响应、配置文件、数据存储等场景。JSON 只有三种结构：对象（键值对）、数组（有序列表）、值（字符串、数字、布尔值、null）。
>
> **Go 处理 JSON 的方式：** Go 的 `encoding/json` 包提供了两个核心函数：`Marshal`（Go 值 → JSON 字符串）和 `Unmarshal`（JSON 字符串 → Go 值）。Go 结构体通过标签（tag）控制 JSON 字段的名称和行为，这是一种优雅的设计——既保持类型安全，又灵活支持不同的 JSON 格式。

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

### 核心概念图解

```
┌─────────────────────────────────────────────────────────────┐
│                    JSON 与 Go 互转                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Go 值                JSON 编码             JSON 字符串    │
│   ┌─────────┐         ┌─────────┐          ┌─────────┐     │
│   │ struct  │ ──────▶ │ Marshal │ ──────▶  │ string  │     │
│   └─────────┘         └─────────┘          └─────────┘     │
│                                                             │
│   JSON 字符串          JSON 解码             Go 值          │
│   ┌─────────┐         ┌──────────┐         ┌─────────┐     │
│   │ string  │ ──────▶ │ Unmarshal│ ──────▶ │ struct  │     │
│   └─────────┘         └──────────┘         └─────────┘     │
│                                                             │
│   关键概念：                                                │
│   • 序列化 = Go 值 → JSON 字符串
│   • 反序列化 = JSON 字符串 → Go 值
│   • 结构体标签控制字段映射
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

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

> **要点说明**：`json.Marshal` 将 Go 值转换为 JSON 字节切片。转换规则自动进行：结构体字段名作为 JSON 键（默认首字母大写），切片转为数组，map 转为对象。使用 `json.MarshalIndent` 可以生成格式化的 JSON，便于调试和阅读。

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

> **要点说明**：`json.Unmarshal` 将 JSON 字节切片解析到 Go 值。注意必须传递指针（`&u`），否则无法修改目标变量。如果 JSON 中有 Go 结构体不存在的字段，会自动忽略；如果 Go 结构体有 JSON 中不存在的字段，会保持零值。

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

> **要点说明**：结构体标签（Struct Tag）是字段声明后的元数据，用反引号包裹。`json:"name"` 指定 JSON 字段名，`json:"-"` 表示忽略该字段，`json:",omitempty"` 表示零值时省略。这是 Go 特有的设计——通过元信息而非代码来控制行为。

### 标签作用图解

```
┌─────────────────────────────────────────────────────────────┐
│                    结构体标签示意图                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   type User struct {                                        │
│       ID    int    `json:"id"`              // 重命名       │
│       Name  string `json:"name,omitempty"` // 重命名+省略空值│
│       Email string `json:"email,omitempty"`                 │
│       Pass  string `json:"-"`               // 完全忽略     │
│       Secret string `json:",omitempty"`    // 使用字段名    │
│   }                                                         │
│                                                             │
│   编码结果映射：                                             │
│   ┌───────────────┐       ┌───────────────────────┐        │
│   │ Go 结构体      │       │ JSON 对象              │        │
│   ├───────────────┤       ├───────────────────────┤        │
│   │ ID: 123       │ ───▶  │ "id": 123            │        │
│   │ Name: "Alice" │ ───▶  │ "name": "Alice"      │        │
│   │ Email: ""     │ ───▶  │ (省略，因为空值)       │        │
│   │ Pass: "xxx"   │ ───▶  │ (不出现，被忽略)       │        │
│   └───────────────┘       └───────────────────────┘        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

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

> **要点说明**：当默认的编解码行为不满足需求时，可以实现 `json.Marshaler` 和 `json.Unmarshaler` 接口来自定义行为。常见场景：自定义时间格式、敏感信息脱敏、特殊类型转换。接口方法定义后，`json.Marshal/Unmarshal` 会自动调用它们。

### 自定义编解码流程

```
┌─────────────────────────────────────────────────────────────┐
│                   自定义编解码接口                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   json.Marshaler 接口（自定义序列化）：                      │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ type Marshaler interface {                          │  │
│   │     MarshalJSON() ([]byte, error)                   │  │
│   │ }                                                   │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   json.Unmarshaler 接口（自定义反序列化）：                  │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ type Unmarshaler interface {                        │  │
│   │     UnmarshalJSON([]byte) error                     │  │
│   │ }                                                   │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   调用时机：                                                 │
│   json.Marshal(v) ──▶ 检查 v 是否实现 MarshalJSON()        │
│                       └─▶ 是：调用 v.MarshalJSON()          │
│                       └─▶ 否：使用默认编码                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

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
