# 反射基础

> Go语言反射机制详解
>
> **什么是反射？** 反射是程序在运行时检查类型信息和操作值的能力。通常编译器在编译时就知道变量的类型；但有时我们处理的是 `interface{}` 类型，不知道具体是什么——反射就是用来"透视"这个未知类型的。
>
> **反射三定律：** 1) 从接口值到反射对象（`reflect.TypeOf`/`ValueOf`）；2) 从反射对象到接口值（`Interface()`方法）；3) 要修改反射对象，值必须可设置（`CanSet()`）。理解这三条定律是掌握反射的关键。反射有性能开销，不应滥用，但在框架开发中必不可少。

---

## 目录

- [反射概念](#反射概念)
- [reflect.Type](#reflecttype)
- [reflect.Value](#reflectvalue)
- [Kind类型](#kind类型)
- [结构体反射](#结构体反射)
- [修改值](#修改值)
- [调用方法](#调用方法)
- [应用场景](#应用场景)

---

## 反射概念

### 什么是反射

反射允许程序在**运行时**检查类型信息和操作值。

### 三大定律

1. 从接口值到反射对象
2. 从反射对象到接口值
3. 要修改反射对象，值必须可设置

```go
import "reflect"

var x int = 42

// 定律1：接口值 -> 反射对象
v := reflect.ValueOf(x)
t := reflect.TypeOf(x)

// 定律2：反射对象 -> 接口值
i := v.Interface()
val := i.(int)

// 定律3：修改值
v := reflect.ValueOf(&x).Elem()
v.SetInt(100)
```

---

## reflect.Type

### 获取类型

```go
var x int = 42
t := reflect.TypeOf(x)

fmt.Println(t.Name())   // int
fmt.Println(t.Kind())   // int
fmt.Println(t.String()) // int
fmt.Println(t.Size())   // 8
```

### 类型方法

```go
t := reflect.TypeOf(x)

// 类型名称
t.Name()      // 类型名
t.PkgPath()   // 包路径

// 类型种类
t.Kind()      // Kind

// 类型大小
t.Size()      // 字节数
t.Align()     // 对齐
t.Bits()      // 位数（数值类型）

// 方法
t.NumMethod()   // 方法数
t.Method(i)     // 获取方法
t.MethodByName(name) // 按名查找
```

### 指针类型

```go
var x *int
t := reflect.TypeOf(x)

fmt.Println(t.Kind())         // ptr
fmt.Println(t.Elem().Kind())  // int (指向的元素类型)
```

### 切片和数组

```go
var s []int
t := reflect.TypeOf(s)

fmt.Println(t.Kind())         // slice
fmt.Println(t.Elem().Kind())  // int

var a [5]int
t := reflect.TypeOf(a)
fmt.Println(t.Kind())  // array
fmt.Println(t.Len())   // 5
```

### Map类型

```go
var m map[string]int
t := reflect.TypeOf(m)

fmt.Println(t.Kind())         // map
fmt.Println(t.Key().Kind())   // string
fmt.Println(t.Elem().Kind())  // int
```

---

## reflect.Value

### 获取值

```go
var x int = 42
v := reflect.ValueOf(x)

fmt.Println(v.Kind())  // int
fmt.Println(v.Int())   // 42
fmt.Println(v.Type())  // int
```

### 值方法

```go
v := reflect.ValueOf(x)

// 基本值
v.Int()      // int64
v.Float()    // float64
v.String()   // string
v.Bool()     // bool

// 复合值
v.Len()      // 长度（切片、数组、map、string）
v.Cap()      // 容量（切片、数组）
v.Index(i)   // 索引访问
v.MapIndex(key) // map访问

// 类型检查
v.Kind()     // Kind
v.Type()     // Type
v.IsValid()  // 是否有效
v.IsZero()   // 是否零值
v.IsNil()    // 是否nil
v.CanSet()   // 是否可设置
```

### 转换为接口

```go
v := reflect.ValueOf(x)

// 转换为interface{}
i := v.Interface()

// 类型断言
val := i.(int)
```

---

## Kind类型

### Kind枚举

```go
type Kind uint

const (
    Invalid Kind = iota
    Bool
    Int
    Int8
    Int16
    Int32
    Int64
    Uint
    Uint8
    Uint16
    Uint32
    Uint64
    Uintptr
    Float32
    Float64
    Complex64
    Complex128
    Array
    Chan
    Func
    Interface
    Map
    Pointer
    Slice
    String
    Struct
    UnsafePointer
)
```

### 类型判断

```go
func inspect(v interface{}) {
    t := reflect.TypeOf(v)
    
    switch t.Kind() {
    case reflect.Int, reflect.Int64:
        fmt.Println("integer type")
    case reflect.String:
        fmt.Println("string type")
    case reflect.Struct:
        fmt.Println("struct type")
    case reflect.Slice:
        fmt.Println("slice type")
    case reflect.Map:
        fmt.Println("map type")
    }
}
```

---

## 结构体反射

### 遍历字段

```go
type User struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}

func inspectStruct(s interface{}) {
    t := reflect.TypeOf(s)
    v := reflect.ValueOf(s)
    
    // 如果是指针，获取指向的元素
    if t.Kind() == reflect.Ptr {
        t = t.Elem()
        v = v.Elem()
    }
    
    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        value := v.Field(i)
        
        fmt.Printf("Field: %s, Type: %s, Value: %v, Tag: %s\n",
            field.Name,
            field.Type,
            value.Interface(),
            field.Tag.Get("json"))
    }
}
```

### 获取字段

```go
t := reflect.TypeOf(User{})

// 按索引
field, _ := t.FieldByName("Name")

// 按路径嵌套
field := t.FieldByIndex([]int{0, 1})
```

### 结构体标签

```go
type User struct {
    Name string `json:"name" validate:"required"`
    Age  int    `json:"age" validate:"min=0"`
}

func getTags(s interface{}) {
    t := reflect.TypeOf(s)
    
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

## 修改值

### 可设置性

```go
var x int = 42

// 错误：v不可设置
v := reflect.ValueOf(x)
// v.SetInt(100) // panic

// 正确：通过指针
v := reflect.ValueOf(&x).Elem()
v.SetInt(100)  // OK
```

### 修改结构体字段

```go
type User struct {
    Name string
    Age  int
}

func setField(u *User, name string, value interface{}) {
    v := reflect.ValueOf(u).Elem()
    f := v.FieldByName(name)
    
    if f.CanSet() {
        f.Set(reflect.ValueOf(value))
    }
}

// 使用
u := &User{Name: "Alice", Age: 30}
setField(u, "Name", "Bob")
setField(u, "Age", 25)
```

### 创建新值

```go
// 创建切片
slice := reflect.MakeSlice(reflect.TypeOf([]int{}), 0, 10)

// 创建map
m := reflect.MakeMap(reflect.TypeOf(map[string]int{}))

// 创建结构体
t := reflect.TypeOf(User{})
v := reflect.New(t)  // 返回指针
u := v.Elem()        // 获取值
```

---

## 调用方法

### 调用函数

```go
func Add(a, b int) int {
    return a + b
}

func callFunc(f interface{}, args ...interface{}) []reflect.Value {
    v := reflect.ValueOf(f)
    in := make([]reflect.Value, len(args))
    for i, arg := range args {
        in[i] = reflect.ValueOf(arg)
    }
    return v.Call(in)
}

result := callFunc(Add, 1, 2)
fmt.Println(result[0].Int()) // 3
```

### 调用方法

```go
type Calculator struct{}

func (c *Calculator) Add(a, b int) int {
    return a + b
}

func callMethod(obj interface{}, name string, args ...interface{}) []reflect.Value {
    v := reflect.ValueOf(obj)
    m := v.MethodByName(name)
    
    in := make([]reflect.Value, len(args))
    for i, arg := range args {
        in[i] = reflect.ValueOf(arg)
    }
    
    return m.Call(in)
}

calc := &Calculator{}
result := callMethod(calc, "Add", 1, 2)
fmt.Println(result[0].Int()) // 3
```

---

## 应用场景

### 序列化

```go
func StructToMap(obj interface{}) map[string]interface{} {
    result := make(map[string]interface{})
    v := reflect.ValueOf(obj)
    t := v.Type()
    
    for i := 0; i < v.NumField(); i++ {
        field := t.Field(i)
        jsonTag := field.Tag.Get("json")
        if jsonTag == "" {
            jsonTag = field.Name
        }
        result[jsonTag] = v.Field(i).Interface()
    }
    
    return result
}
```

### 深拷贝

```go
func DeepCopy(src interface{}) interface{} {
    v := reflect.ValueOf(src)
    
    switch v.Kind() {
    case reflect.Ptr:
        // 创建新指针
        newPtr := reflect.New(v.Elem().Type())
        copyValue(newPtr.Elem(), v.Elem())
        return newPtr.Interface()
    case reflect.Slice:
        // 创建新切片
        newSlice := reflect.MakeSlice(v.Type(), v.Len(), v.Cap())
        for i := 0; i < v.Len(); i++ {
            copyValue(newSlice.Index(i), v.Index(i))
        }
        return newSlice.Interface()
    // ... 其他类型
    }
    return src
}
```

### 依赖注入

```go
func Inject(target interface{}, fieldName string, value interface{}) {
    v := reflect.ValueOf(target).Elem()
    f := v.FieldByName(fieldName)
    
    if f.IsValid() && f.CanSet() {
        f.Set(reflect.ValueOf(value))
    }
}
```

---

## 学习清单

- [ ] 理解反射三大定律
- [ ] 掌握reflect.Type的使用
- [ ] 掌握reflect.Value的使用
- [ ] 理解Kind类型
- [ ] 掌握结构体反射
- [ ] 掌握修改值的方法
- [ ] 了解反射的应用场景

---

## 参考资料

- 《Go语言圣经》第十二章
- [reflect包文档](https://pkg.go.dev/reflect)
