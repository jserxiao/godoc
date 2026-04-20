# 数据编码

> Go语言的数据编码：JSON、XML、二进制等格式处理

---

## 目录

- [JSON编解码](#json编解码)
- [XML编解码](#xml编解码)
- [二进制编解码](#二进制编解码)
- [Gob编解码](#gob编解码)
- [Base64编码](#base64编码)
- [实战案例](#实战案例)

---

## JSON编解码

### 基本编解码

```go
import "encoding/json"

type User struct {
    Name  string `json:"name"`
    Age   int    `json:"age"`
    Email string `json:"email,omitempty"`  // 空值时省略
    Roles []string `json:"roles"`
}

// 编码（结构体 -> JSON）
user := User{Name: "Alice", Age: 30}
data, err := json.Marshal(user)
// {"name":"Alice","age":30,"roles":null}

// 格式化编码
data, err := json.MarshalIndent(user, "", "  ")
/*
{
  "name": "Alice",
  "age": 30,
  "roles": null
}
*/

// 解码（JSON -> 结构体）
var user2 User
err := json.Unmarshal([]byte(`{"name":"Bob","age":25}`), &user2)
```

### 结构体标签

```go
type Person struct {
    // 基本标签
    Name string `json:"name"`              // 重命名字段
    
    // omitempty - 空值时省略
    Age  int    `json:"age,omitempty"`
    
    // - 忽略字段
    Password string `json:"-"`
    
    // string - 数字作为字符串
    ID int64 `json:"id,string"`
    
    // 嵌套结构体
    Address Address `json:"address"`
    
    // 指针（null）
    Phone *string `json:"phone"`
    
    // 原始JSON
    Raw json.RawMessage `json:"raw"`
}
```

### 流式编解码

```go
// 编码到Writer
user := User{Name: "Alice", Age: 30}
json.NewEncoder(w).Encode(user)

// 从Reader解码
var user User
json.NewDecoder(r).Decode(&user)

// 示例：HTTP响应
func handler(w http.ResponseWriter, r *http.Request) {
    var req Request
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, err.Error(), http.StatusBadRequest)
        return
    }
    
    resp := process(req)
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(resp)
}
```

### 处理未知结构

```go
// 使用map
var m map[string]interface{}
json.Unmarshal(data, &m)
name := m["name"].(string)

// 使用json.RawMessage延迟解析
type Request struct {
    Type string          `json:"type"`
    Data json.RawMessage `json:"data"`
}

var req Request
json.Unmarshal(data, &req)

switch req.Type {
case "user":
    var user User
    json.Unmarshal(req.Data, &user)
case "order":
    var order Order
    json.Unmarshal(req.Data, &order)
}
```

### 自定义编解码

```go
// 实现MarshalJSON
type Time time.Time

func (t Time) MarshalJSON() ([]byte, error) {
    formatted := time.Time(t).Format("2006-01-02")
    return json.Marshal(formatted)
}

func (t *Time) UnmarshalJSON(data []byte) error {
    var s string
    if err := json.Unmarshal(data, &s); err != nil {
        return err
    }
    
    parsed, err := time.Parse("2006-01-02", s)
    if err != nil {
        return err
    }
    
    *t = Time(parsed)
    return nil
}
```

---

## XML编解码

### 基本编解码

```go
import "encoding/xml"

type Person struct {
    XMLName xml.Name `xml:"person"`
    Name    string   `xml:"name"`
    Age     int      `xml:"age"`
    Email   string   `xml:"email,omitempty"`
}

// 编码
person := Person{Name: "Alice", Age: 30}
data, _ := xml.Marshal(person)
// <person><name>Alice</name><age>30</age></person>

data, _ = xml.MarshalIndent(person, "", "  ")

// 解码
var p Person
xml.Unmarshal(data, &p)
```

### XML标签

```go
type Record struct {
    XMLName  xml.Name `xml:"record"`
    ID       int      `xml:"id,attr"`          // 属性
    Name     string   `xml:"name"`             // 元素
    Inner    string   `xml:",innerxml"`        // 内部XML
    Comment  string   `xml:",comment"`         // 注释
    Children []Child  `xml:"child"`            // 列表
    Value    string   `xml:"value>inner"`      // 嵌套路径
    Any      string   `xml:",any"`             // 任意元素
    Chardata string   `xml:",chardata"`        // 字符数据
}

type Child struct {
    Name string `xml:"name,attr"`
    Value string `xml:",chardata"`
}
```

### XML流式处理

```go
// 编码到Writer
xml.NewEncoder(w).Encode(person)

// 从Reader解码
var p Person
xml.NewDecoder(r).Decode(&p)

// 流式读取大XML
func parseLargeXML(r io.Reader) error {
    decoder := xml.NewDecoder(r)
    
    for {
        token, err := decoder.Token()
        if err == io.EOF {
            break
        }
        if err != nil {
            return err
        }
        
        switch t := token.(type) {
        case xml.StartElement:
            // 处理开始元素
            fmt.Printf("Start: %s\n", t.Name.Local)
        case xml.EndElement:
            // 处理结束元素
            fmt.Printf("End: %s\n", t.Name.Local)
        case xml.CharData:
            // 处理字符数据
            fmt.Printf("Data: %s\n", string(t))
        }
    }
    return nil
}
```

---

## 二进制编解码

### binary包

```go
import "encoding/binary"

// 大端序写入
buf := make([]byte, 4)
binary.BigEndian.PutUint32(buf, 12345)

// 大端序读取
n := binary.BigEndian.Uint32(buf)

// 小端序
binary.LittleEndian.PutUint32(buf, 12345)
n = binary.LittleEndian.Uint32(buf)

// 写入到Writer
var i int32 = 12345
binary.Write(w, binary.BigEndian, &i)

// 从Reader读取
var j int32
binary.Read(r, binary.BigEndian, &j)

// 结构体编解码
type Header struct {
    Magic   uint32
    Version uint16
    Length  uint16
}

var h Header
binary.Read(r, binary.BigEndian, &h)
binary.Write(w, binary.BigEndian, &h)
```

### 协议示例

```go
// 定义协议消息
type Message struct {
    Header Header
    Body   []byte
}

type Header struct {
    Magic   uint32 // 4 bytes
    Version uint16 // 2 bytes
    Type    uint16 // 2 bytes
    Length  uint32 // 4 bytes
}

func (m *Message) Encode() ([]byte, error) {
    buf := new(bytes.Buffer)
    
    m.Header.Length = uint32(len(m.Body))
    
    if err := binary.Write(buf, binary.BigEndian, &m.Header); err != nil {
        return nil, err
    }
    
    if _, err := buf.Write(m.Body); err != nil {
        return nil, err
    }
    
    return buf.Bytes(), nil
}

func DecodeMessage(r io.Reader) (*Message, error) {
    var header Header
    if err := binary.Read(r, binary.BigEndian, &header); err != nil {
        return nil, err
    }
    
    body := make([]byte, header.Length)
    if _, err := io.ReadFull(r, body); err != nil {
        return nil, err
    }
    
    return &Message{Header: header, Body: body}, nil
}
```

---

## Gob编解码

### 基本用法

```go
import "encoding/gob"

type Person struct {
    Name string
    Age  int
}

// 编码
var buf bytes.Buffer
encoder := gob.NewEncoder(&buf)
person := Person{Name: "Alice", Age: 30}
encoder.Encode(person)

// 解码
var person2 Person
decoder := gob.NewDecoder(&buf)
decoder.Decode(&person2)
```

### Gob特点

- Go特有格式，跨语言不可用
- 支持所有Go类型，包括复杂类型
- 自包含类型信息
- 比JSON更紧凑、更高效

### 注册类型

```go
// 注册接口实现
gob.Register(&User{})
gob.Register(&Order{})

// 编码接口类型
type Payload interface {
    Type() string
}

func sendPayload(w io.Writer, p Payload) error {
    return gob.NewEncoder(w).Encode(&p)
}
```

---

## Base64编码

### 标准Base64

```go
import "encoding/base64"

// 编码
data := []byte("hello world")
encoded := base64.StdEncoding.EncodeToString(data)
// aGVsbG8gd29ybGQ=

// 解码
decoded, err := base64.StdEncoding.DecodeString(encoded)

// 流式编码
encoder := base64.NewEncoder(base64.StdEncoding, w)
encoder.Write(data)
encoder.Close()

// 流式解码
decoder := base64.NewDecoder(base64.StdEncoding, r)
io.Copy(w, decoder)
```

### URL安全的Base64

```go
// URL安全编码（+ -> -, / -> _）
encoded := base64.URLEncoding.EncodeToString(data)

// 解码
decoded, err := base64.URLEncoding.DecodeString(encoded)

// 无填充
encoded = base64.RawURLEncoding.EncodeToString(data)
decoded, _ = base64.RawURLEncoding.DecodeString(encoded)
```

---

## 实战案例

### 配置文件处理

```go
type Config struct {
    Server struct {
        Host string `json:"host"`
        Port int    `json:"port"`
    } `json:"server"`
    Database struct {
        Host     string `json:"host"`
        Port     int    `json:"port"`
        Name     string `json:"name"`
        User     string `json:"user"`
        Password string `json:"password"`
    } `json:"database"`
}

func LoadConfig(path string) (*Config, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, err
    }
    
    var config Config
    if err := json.Unmarshal(data, &config); err != nil {
        return nil, err
    }
    
    return &config, nil
}

func SaveConfig(path string, config *Config) error {
    data, err := json.MarshalIndent(config, "", "  ")
    if err != nil {
        return err
    }
    
    return os.WriteFile(path, data, 0644)
}
```

### API响应处理

```go
type Response struct {
    Code    int         `json:"code"`
    Message string      `json:"message"`
    Data    interface{} `json:"data,omitempty"`
}

func writeJSON(w http.ResponseWriter, code int, data interface{}) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(code)
    json.NewEncoder(w).Encode(Response{
        Code:    code,
        Message: "success",
        Data:    data,
    })
}

func writeError(w http.ResponseWriter, code int, message string) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(code)
    json.NewEncoder(w).Encode(Response{
        Code:    code,
        Message: message,
    })
}
```

### 二进制协议实现

```go
// TLV编码 (Type-Length-Value)
const (
    TypeString = 1
    TypeInt    = 2
    TypeBytes  = 3
)

func WriteTLV(w io.Writer, typ uint8, value []byte) error {
    // Type: 1 byte
    if err := binary.Write(w, binary.BigEndian, typ); err != nil {
        return err
    }
    
    // Length: 4 bytes
    length := uint32(len(value))
    if err := binary.Write(w, binary.BigEndian, length); err != nil {
        return err
    }
    
    // Value
    _, err := w.Write(value)
    return err
}

func ReadTLV(r io.Reader) (typ uint8, value []byte, err error) {
    // Type
    if err = binary.Read(r, binary.BigEndian, &typ); err != nil {
        return
    }
    
    // Length
    var length uint32
    if err = binary.Read(r, binary.BigEndian, &length); err != nil {
        return
    }
    
    // Value
    value = make([]byte, length)
    _, err = io.ReadFull(r, value)
    return
}
```

---

## 学习清单

- [ ] 掌握JSON的结构体标签
- [ ] 掌握JSON的流式编解码
- [ ] 理解JSON的自定义编解码
- [ ] 掌握XML的基本编解码
- [ ] 掌握二进制编解码
- [ ] 掌握Base64编解码

---

## 参考资料

- [encoding/json包文档](https://pkg.go.dev/encoding/json)
- [encoding/xml包文档](https://pkg.go.dev/encoding/xml)
- [encoding/binary包文档](https://pkg.go.dev/encoding/binary)
- [JSON and Go](https://go.dev/blog/json)
