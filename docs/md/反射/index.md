# 反射

> 本章节介绍Go语言的反射机制

---

## 目录

- [12.1 反射概念](#121-反射概念)
- [12.2 reflect.Type](#122-reflecttype)
- [12.3 reflect.Value](#123-reflectvalue)
- [12.4 反射应用](#124-反射应用)
- [12.5 反射性能](#125-反射性能)

---

## 12.1 反射概念

### 学习清单

- [ ] reflect包
- [ ] Type和Value
- [ ] 反射的三大定律
- [ ] 反射的性能影响

### 反射三大定律

1. 从接口值到反射对象（Type和Value）
2. 从反射对象到接口值
3. 要修改反射对象，值必须可设置

```go
import "reflect"

var x float64 = 3.14

// 获取反射对象
v := reflect.ValueOf(x)
t := reflect.TypeOf(x)

fmt.Println("Type:", t)         // float64
fmt.Println("Value:", v)        // 3.14
fmt.Println("Kind:", v.Kind())  // float64
```

---

## 12.2 reflect.Type

### 学习清单

- [ ] 获取类型信息（reflect.TypeOf）
- [ ] 类型遍历
- [ ] 类型判断（Kind）
- [ ] 结构体字段遍历
- [ ] 类型方法遍历

### Type操作

```go
type User struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}

func (u User) Hello() {}

t := reflect.TypeOf(User{})

// 类型信息
fmt.Println(t.Name())     // User
fmt.Println(t.Kind())     // struct

// 遍历字段
for i := 0; i < t.NumField(); i++ {
    f := t.Field(i)
    fmt.Printf("Field: %s, Tag: %s\n", f.Name, f.Tag.Get("json"))
}

// 遍历方法
for i := 0; i < t.NumMethod(); i++ {
    m := t.Method(i)
    fmt.Println("Method:", m.Name)
}
```

---

## 12.3 reflect.Value

### 学习清单

- [ ] 获取值（reflect.ValueOf）
- [ ] 修改值（CanSet、Set）
- [ ] 调用方法（MethodByName）
- [ ] 创建新值（reflect.New）
- [ ] 判断是否为nil
- [ ] 判断是否有效

### Value操作

```go
// 获取值
v := reflect.ValueOf(3.14)
fmt.Println(v.Float())  // 3.14

// 修改值（需要传递指针）
x := 3.14
v := reflect.ValueOf(&x).Elem()
if v.CanSet() {
    v.SetFloat(2.71)
}
fmt.Println(x)  // 2.71

// 调用方法
type Calculator struct{}
func (c Calculator) Add(a, b int) int { return a + b }

c := Calculator{}
v := reflect.ValueOf(c)
result := v.MethodByName("Add").Call([]reflect.Value{
    reflect.ValueOf(1),
    reflect.ValueOf(2),
})
fmt.Println(result[0].Int())  // 3
```

---

## 12.4 反射应用

### 学习清单

- [ ] 结构体标签解析
- [ ] 动态方法调用
- [ ] 序列化/反序列化
- [ ] 依赖注入
- [ ] ORM框架实现
- [ ] 配置解析

### 结构体标签解析

```go
type User struct {
    Name string `json:"name" validate:"required"`
    Age  int    `json:"age" validate:"min=0"`
}

func ParseTag(obj interface{}) {
    t := reflect.TypeOf(obj)
    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        jsonTag := field.Tag.Get("json")
        validateTag := field.Tag.Get("validate")
        fmt.Printf("%s: json=%s, validate=%s\n", 
            field.Name, jsonTag, validateTag)
    }
}
```

---

## 12.5 反射性能

### 学习清单

- [ ] 反射开销分析
- [ ] 反射缓存优化
- [ ] 反射使用建议
- [ ] 避免反射的替代方案

### 性能对比

```go
// 直接访问 - 最快
u.Name = "Alice"

// 反射访问 - 较慢
v := reflect.ValueOf(&u).Elem()
v.FieldByName("Name").SetString("Alice")

// 反射+缓存 - 较快
field, _ := reflect.TypeOf(User{}).FieldByName("Name")
// 缓存field，后续使用
```

### 使用建议

1. 避免在热路径使用反射
2. 缓存反射结果
3. 考虑使用代码生成替代反射
4. 使用接口代替反射实现多态

---

## 参考资料

- 《Go语言圣经》第十二章
- [Go反射定律](https://blog.golang.org/laws-of-reflection)
- [reflect包文档](https://golang.org/pkg/reflect/)
