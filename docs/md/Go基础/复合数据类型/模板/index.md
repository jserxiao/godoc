# 文本和HTML模板

> Go语言的模板引擎：text/template和html/template
>
> **什么是模板？** 模板是一种"数据+格式=输出"的技术。想象一个填空游戏：有一段固定文字，中间留了几个空白位置，你填入不同的内容，就得到不同的结果。模板就是这样——把动态数据填充到固定格式中，生成最终的文本（如 HTML 页面、邮件内容、配置文件）。
>
> **Go 模板的特点：** Go 有两个模板包：`text/template` 用于普通文本，`html/template` 用于 HTML（自动防 XSS 攻击）。模板语法用双花括号 `{{.}}` 标记，点号 `.` 代表当前数据。模板比字符串拼接更安全、更清晰，特别适合生成动态网页。

---

## 目录

- [模板基础](#模板基础)
- [模板语法](#模板语法)
- [模板函数](#模板函数)
- [条件与循环](#条件与循环)
- [HTML模板](#html模板)
- [模板继承](#模板继承)

---

## 模板基础

### 模板工作原理

```
┌─────────────────────────────────────────────────────────────┐
│                    模板工作原理                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   模板字符串                     数据                        │
│   ┌─────────────────────┐     ┌─────────────────┐         │
│   │ Hello, {{.Name}}!   │  +  │ {Name: "Alice"} │         │
│   └─────────────────────┘     └─────────────────┘         │
│              │                           │                  │
│              └───────────┬───────────────┘                  │
│                          ▼                                  │
│                    ┌───────────┐                           │
│                    │   Execute  │                           │
│                    └───────────┘                           │
│                          │                                  │
│                          ▼                                  │
│                   ┌───────────────┐                        │
│                   │ Hello, Alice! │                        │
│                   └───────────────┘                        │
│                     最终输出                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### text/template

```go
import "text/template"

type User struct {
    Name string
    Age  int
}

// 解析模板
tmpl, err := template.New("test").Parse("Hello, {{.Name}}!")
if err != nil {
    panic(err)
}

// 执行模板
u := User{Name: "Alice", Age: 30}
err = tmpl.Execute(os.Stdout, u)
// 输出: Hello, Alice!
```

### 从文件加载

```go
// 项目结构
// templates/
//   user.tmpl

// 解析文件
tmpl, err := template.ParseFiles("templates/user.tmpl")

// 解析目录下所有文件
tmpl, err := template.ParseGlob("templates/*.tmpl")

// 执行
err = tmpl.ExecuteTemplate(os.Stdout, "user.tmpl", data)
```

---

## 模板语法

> **要点说明**：模板语法是 Go 模板的核心。`{{.}}` 是最基本的结构——点号代表当前上下文数据。可以通过 `{{.Field}}` 访问字段，`{{.Method}}` 调用方法。变量用 `{{$name := .Value}}` 定义。管道符 `|` 可以链式处理数据，如 `{{.Name | upper | printf "Hello %s"}}`。

### 模板语法结构图

```
┌─────────────────────────────────────────────────────────────┐
│                    模板语法结构                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   基本语法：                                                 │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ {{.}}          → 整个数据对象                       │  │
│   │ {{.Name}}      → 访问字段                           │  │
│   │ {{.Method}}    → 调用方法                           │  │
│   │ {{.User.Age}}  → 嵌套访问                           │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   变量定义：                                                 │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ {{$x := 42}}   → 定义数字变量                       │  │
│   │ {{$name := .Name}} → 定义变量保存字段值              │  │
│   │ {{$x}}          → 使用变量                          │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   管道操作：                                                 │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ {{.Name | printf "%s"}}  → 格式化输出              │  │
│   │ {{.Name | len}}           → 获取长度               │  │
│   │ {{. | json}}              → 转为 JSON              │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   条件和循环：                                               │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ {{if .Active}}...{{end}}       → 条件判断           │  │
│   │ {{range .Items}}...{{end}}     → 循环遍历           │  │
│   │ {{with .User}}...{{end}}       → 改变上下文         │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 点号（.）

```go
// . 表示当前数据
{{.}}        // 整个数据
{{.Name}}    // 字段访问
{{.Method}}  // 方法调用

// 嵌套访问
{{.User.Address.City}}
```

### 变量

```go
// 定义变量
{{$x := 42}}
{{$name := .Name}}

// 使用变量
{{$x}}
{{$name}}

// with块内变量
{{with .User}}
    Name: {{.Name}}  // . 是 User
    Age: {{.Age}}
{{end}}
```

### 管道

```go
// 管道操作
{{.Name | printf "%s"}}
{{.Name | len}}
{{. | printf "%#v"}}

// 链式管道
{{.Name | printf "%s" | len}}
```

---

## 模板函数

### 内置函数

| 函数 | 说明 |
|------|------|
| `and` | 逻辑与 |
| `or` | 逻辑或 |
| `not` | 逻辑非 |
| `eq` | 等于 |
| `ne` | 不等于 |
| `lt` | 小于 |
| `le` | 小于等于 |
| `gt` | 大于 |
| `ge` | 大于等于 |
| `len` | 长度 |
| `index` | 索引访问 |
| `slice` | 切片 |
| `printf` | 格式化 |
| `print` | 打印 |
| `println` | 打印换行 |
| `html` | HTML转义 |
| `js` | JS转义 |
| `call` | 调用函数 |

### 自定义函数

```go
funcs := template.FuncMap{
    "upper": strings.ToUpper,
    "lower": strings.ToLower,
    "add":   func(a, b int) int { return a + b },
}

tmpl, err := template.New("test").Funcs(funcs).Parse(
    `{{.Name | upper}}`,
)
```

### 使用自定义函数

```go
type Data struct {
    Name string
}

funcs := template.FuncMap{
    "greet": func(name string) string {
        return "Hello, " + name + "!"
    },
}

tmpl := template.Must(
    template.New("test").Funcs(funcs).Parse(`{{.Name | greet}}`),
)

tmpl.Execute(os.Stdout, Data{Name: "Alice"})
// 输出: Hello, Alice!
```

---

## 条件与循环

### if 条件

```go
// if
{{if .Active}}
    Active user
{{end}}

// if-else
{{if .Active}}
    Active
{{else}}
    Inactive
{{end}}

// if-else if
{{if eq .Status "active"}}
    Active
{{else if eq .Status "pending"}}
    Pending
{{else}}
    Unknown
{{end}}

// 条件判断函数
{{if eq .Name "Alice"}}    // ==
{{if ne .Name "Bob"}}      // !=
{{if lt .Age 18}}          // <
{{if le .Age 18}}          // <=
{{if gt .Age 18}}          // >
{{if ge .Age 18}}          // >=
```

### range 循环

```go
// 遍历切片
{{range .Items}}
    {{.Name}}: {{.Price}}
{{end}}

// 带索引
{{range $i, $v := .Items}}
    {{$i}}: {{$v.Name}}
{{end}}

// 空 else
{{range .Items}}
    {{.Name}}
{{else}}
    No items
{{end}}

// 遍历 map
{{range $key, $value := .Map}}
    {{$key}}: {{$value}}
{{end}}
```

### with 块

```go
// with 改变当前点
{{with .User}}
    Name: {{.Name}}
    Age: {{.Age}}
{{end}}

// with + else
{{with .User}}
    Name: {{.Name}}
{{else}}
    No user
{{end}}
```

---

## HTML模板

### html/template

```go
import "html/template"

// 自动HTML转义
tmpl, _ := template.New("test").Parse(
    `<div>{{.Content}}</div>`,
)

data := struct {
    Content string
}{
    Content: "<script>alert('xss')</script>",
}

tmpl.Execute(os.Stdout, data)
// 输出: <div>&lt;script&gt;alert(&#39;xss&#39;)&lt;/script&gt;</div>
```

### 转义规则

| 上下文 | 转义方式 |
|--------|----------|
| HTML文本 | HTML实体编码 |
| HTML属性 | HTML实体编码 |
| JavaScript | JS字符串编码 |
| CSS | CSS编码 |
| URL | URL编码 |

### 禁用转义

```go
// 使用 template.HTML 类型
type Data struct {
    Content template.HTML
}

data := Data{
    Content: template.HTML("<b>bold</b>"),
}
// <b>bold</b> 不转义
```

### 安全类型

```go
template.HTML     // HTML内容
template.JS       // JavaScript
template.CSS      // CSS
template.URL      // URL
template.HTMLAttr // HTML属性
```

---

## 模板继承

### define 和 template

```go
// base.tmpl
{{define "base"}}
<html>
<head><title>{{.Title}}</title></head>
<body>
    {{template "content" .}}
</body>
</html>
{{end}}

// page.tmpl
{{define "content"}}
<h1>{{.Heading}}</h1>
<p>{{.Body}}</p>
{{end}}

// 使用
tmpl := template.Must(template.ParseFiles("base.tmpl", "page.tmpl"))
tmpl.ExecuteTemplate(os.Stdout, "base", data)
```

### block（Go 1.6+）

```go
// base.tmpl
{{define "base"}}
<html>
<body>
    {{block "content" .}}
    Default content
    {{end}}
</body>
</html>
{{end}}

// page.tmpl
{{define "content"}}
Custom content
{{end}}
```

### 模板组合

```go
// 布局模板
const layout = `{{template "header" .}}
{{template "content" .}}
{{template "footer" .}}`

// 解析多个模板
tmpl := template.New("layout")
template.Must(tmpl.Parse(layout))
template.Must(tmpl.ParseFiles("header.tmpl", "content.tmpl", "footer.tmpl"))

// 执行
tmpl.Execute(os.Stdout, data)
```

---

## 学习清单

- [ ] 掌握模板的基本语法
- [ ] 理解点号和变量
- [ ] 掌握自定义函数
- [ ] 掌握条件和循环
- [ ] 理解HTML模板的自动转义
- [ ] 掌握模板继承

---

## 参考资料

- 《Go语言圣经》第四章
- [text/template包文档](https://pkg.go.dev/text/template)
- [html/template包文档](https://pkg.go.dev/html/template)
