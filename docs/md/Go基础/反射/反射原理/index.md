# 反射原理

> Go反射底层原理

---

## 目录

- [反射三定律](#反射三定律)
- [Type和Value](#type和value)
- [内存表示](#内存表示)
- [性能考量](#性能考量)

---

## 反射三定律

### 第一定律：从接口值到反射对象

```go
var x int = 42

// 获取Type
t := reflect.TypeOf(x)
fmt.Println(t)  // int

// 获取Value
v := reflect.ValueOf(x)
fmt.Println(v)  // 42
```

### 第二定律：从反射对象到接口值

```go
var x int = 42
v := reflect.ValueOf(x)

// 反射值转接口
i := v.Interface()
fmt.Println(i.(int))  // 42
```

### 第三定律：修改反射对象

```go
var x int = 42

// 必须传指针才能修改
v := reflect.ValueOf(&x).Elem()
v.SetInt(100)
fmt.Println(x)  // 100

// 错误：值不可寻址
// v := reflect.ValueOf(x)
// v.SetInt(100)  // panic
```

---

## Type和Value

### reflect.Type

```go
type Type interface {
    Name() string          // 类型名
    Kind() Kind            // 类型种类
    Size() uintptr         // 大小
    Align() int            // 对齐
    NumField() int         // 字段数（结构体）
    NumMethod() int        // 方法数
    Elem() Type            // 元素类型（指针、切片）
    Key() Type             // 键类型（map）
    // ...
}
```

### reflect.Value

```go
type Value struct {
    typ *rtype    // 类型信息
    ptr unsafe.Pointer  // 数据指针
    flag          // 标志位
}

func (v Value) Kind() Kind
func (v Value) Type() Type
func (v Value) Interface() interface{}
func (v Value) CanSet() bool
func (v Value) Set(x Value)
// ...
```

### Kind类型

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
    // ...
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

---

## 内存表示

### 接口值结构

```
interface{}:
┌────────────────────────────┐
│  type *                   │
├────────────────────────────┤
│  data *                   │
└────────────────────────────┘
    │
    ▼
┌────────────────────────────┐
│  runtime._type            │
│  - size                   │
│  - kind                   │
│  - ...                    │
└────────────────────────────┘
```

### reflect.Value结构

```
reflect.Value:
┌────────────────────────────┐
│  typ *rtype                │
├────────────────────────────┤
│  ptr unsafe.Pointer        │
├────────────────────────────┤
│  flag                      │
│  - 是否可寻址              │
│  - 是否可设置              │
└────────────────────────────┘
```

---

## 性能考量

### 反射开销

```go
// 直接调用：~0.3ns
func AddDirect(a, b int) int {
    return a + b
}

// 反射调用：~300ns
func AddReflect(a, b int) int {
    v := reflect.ValueOf(AddDirect)
    args := []reflect.Value{
        reflect.ValueOf(a),
        reflect.ValueOf(b),
    }
    result := v.Call(args)
    return int(result[0].Int())
}

// 反射比直接调用慢约1000倍
```

### 优化建议

```go
// 缓存反射结果
var (
    fieldTypeCache sync.Map
    methodCache    sync.Map
)

func GetFieldType(t reflect.Type, name string) (reflect.StructField, bool) {
    key := fmt.Sprintf("%s.%s", t.Name(), name)
    if v, ok := fieldTypeCache.Load(key); ok {
        return v.(reflect.StructField), true
    }
    
    f, ok := t.FieldByName(name)
    if ok {
        fieldTypeCache.Store(key, f)
    }
    return f, ok
}
```

---

## 学习清单

- [ ] 理解反射三定律
- [ ] 理解Type和Value结构
- [ ] 理解内存表示
- [ ] 理解性能考量

---

## 参考资料

- [reflect包](https://pkg.go.dev/reflect)
- [Go Blog - Laws of Reflection](https://go.dev/blog/laws-of-reflection)
