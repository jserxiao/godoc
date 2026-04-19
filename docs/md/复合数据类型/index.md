# 复合数据类型

> 本章节介绍Go语言的复合数据类型，包括数组、切片、映射、结构体、JSON和模板

---

## 目录

- [4.1 数组](#41-数组)
- [4.2 切片](#42-切片slice)
- [4.3 映射](#43-映射map)
- [4.4 结构体](#44-结构体)
- [4.5 JSON](#45-json)
- [4.6 文本和HTML模板](#46-文本和html模板)
- [4.7 XML](#47-xml)

---

## 4.1 数组

### 学习清单

- [ ] 数组声明与初始化
- [ ] 数组遍历（for、for-range）
- [ ] 数组的值语义
- [ ] 数组比较
- [ ] 多维数组
- [ ] 数组作为函数参数
- [ ] 数组底层实现

### 数组示例

```go
// 声明与初始化
var arr1 [5]int
arr2 := [5]int{1, 2, 3, 4, 5}
arr3 := [...]int{1, 2, 3}  // 自动推断长度

// 遍历
for i := 0; i < len(arr); i++ {
    fmt.Println(arr[i])
}

for i, v := range arr {
    fmt.Printf("%d: %d\n", i, v)
}
```

---

## 4.2 切片（Slice）

### 学习清单

- [ ] 切片概念与结构（指针、长度、容量）
- [ ] 切片创建（make、字面量、从数组）
- [ ] append操作与扩容机制
- [ ] copy操作
- [ ] 切片技巧（删除、插入、翻转）
- [ ] 切片与数组的区别
- [ ] 切片表达式（简单切片、完整切片）
- [ ] 切片底层实现
- [ ] 内存逃逸分析

### 切片结构

```go
type slice struct {
    ptr unsafe.Pointer  // 底层数组指针
    len int             // 长度
    cap int             // 容量
}
```

### 切片操作

```go
// 创建
s1 := make([]int, 5)      // len=5, cap=5
s2 := make([]int, 5, 10)  // len=5, cap=10
s3 := []int{1, 2, 3}

// append
s = append(s, 1)
s = append(s, 2, 3, 4)
s = append(s, anotherSlice...)

// copy
dst := make([]int, len(src))
copy(dst, src)

// 删除元素
s = append(s[:i], s[i+1:]...)  // 删除索引i

// 切片表达式
arr := [5]int{1, 2, 3, 4, 5}
s1 := arr[1:3]    // [2, 3]
s2 := arr[1:3:5]  // len=2, cap=4
```

---

## 4.3 映射（Map）

### 学习清单

- [ ] Map声明与初始化
- [ ] Map操作（增删改查）
- [ ] Map遍历（随机顺序）
- [ ] Map的零值与nil
- [ ] Map的键类型限制（可比较）
- [ ] Map底层实现（哈希表）
- [ ] Map性能考量
- [ ] 并发安全Map（sync.Map）

### Map操作

```go
// 声明与初始化
var m1 map[string]int
m2 := make(map[string]int)
m3 := map[string]int{"a": 1, "b": 2}

// 操作
m["key"] = "value"    // 添加/更新
v := m["key"]         // 获取
delete(m, "key")      // 删除

// 检查键是否存在
v, ok := m["key"]
if ok {
    // 键存在
}

// 遍历
for k, v := range m {
    fmt.Printf("%s: %d\n", k, v)
}
```

---

## 4.4 结构体

### 学习清单

- [ ] 结构体定义
- [ ] 结构体初始化
- [ ] 结构体嵌套
- [ ] 匿名字段
- [ ] 结构体标签（Tag）
- [ ] 结构体方法
- [ ] 结构体比较
- [ ] 结构体深拷贝与浅拷贝
- [ ] 空结构体（struct{}）的用途

### 结构体示例

```go
type Person struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}

// 初始化
p1 := Person{Name: "Alice", Age: 30}
p2 := new(Person)  // 返回指针

// 匿名字段（嵌入）
type Employee struct {
    Person      // 匿名嵌入
    Position string
}

e := Employee{
    Person:   Person{Name: "Bob", Age: 25},
    Position: "Engineer",
}
```

---

## 4.5 JSON

### 学习清单

- [ ] JSON序列化（json.Marshal）
- [ ] JSON反序列化（json.Unmarshal）
- [ ] 结构体标签与JSON映射
- [ ] 自定义JSON处理（MarshalJSON/UnmarshalJSON）
- [ ] json.RawMessage延迟解析
- [ ] JSON流式处理（json.Encoder/Decoder）
- [ ] 第三方JSON库（jsoniter、gjson）

### JSON操作

```go
type User struct {
    Name  string `json:"name"`
    Age   int    `json:"age"`
    Email string `json:"email,omitempty"`
}

// 序列化
user := User{Name: "Alice", Age: 30}
data, _ := json.Marshal(user)
// {"name":"Alice","age":30}

// 反序列化
var u User
json.Unmarshal(data, &u)

// 流式处理
enc := json.NewEncoder(w)
enc.Encode(user)

dec := json.NewDecoder(r)
dec.Decode(&user)
```

---

## 4.6 文本和HTML模板

### 学习清单

- [ ] text/template包
- [ ] html/template包（自动转义）
- [ ] 模板语法（变量、条件、循环）
- [ ] 自定义模板函数
- [ ] 模板嵌套与继承
- [ ] 模板缓存

### 模板示例

```go
// 模板定义
const tpl = `Hello, {{.Name}}!
{{- if .Adult }}
You are an adult.
{{- end }}
Items:
{{range .Items}}
- {{.}}
{{end}}`

// 执行模板
t := template.Must(template.New("test").Parse(tpl))
data := struct {
    Name  string
    Adult bool
    Items []string
}{
    Name:  "Alice",
    Adult: true,
    Items: []string{"A", "B", "C"},
}
t.Execute(os.Stdout, data)
```

---

## 4.7 XML

### 学习清单

- [ ] XML序列化（xml.Marshal）
- [ ] XML反序列化（xml.Unmarshal）
- [ ] 结构体标签与XML映射
- [ ] XML属性处理

### XML示例

```go
type Person struct {
    XMLName xml.Name `xml:"person"`
    Name    string   `xml:"name"`
    Age     int      `xml:"age"`
}

// 序列化
p := Person{Name: "Alice", Age: 30}
data, _ := xml.Marshal(p)

// 反序列化
var p2 Person
xml.Unmarshal(data, &p2)
```

---

## 参考资料

- 《Go语言圣经》第四章
- [Go by Example - JSON](https://gobyexample.com/json)
