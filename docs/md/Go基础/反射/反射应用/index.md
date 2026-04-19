# 反射应用

> Go反射实际应用场景

---

## 目录

- [序列化/反序列化](#序列化反序列化)
- [结构体操作](#结构体操作)
- [依赖注入](#依赖注入)
- [ORM实现](#orm实现)

---

## 序列化/反序列化

### 简单JSON编码器

```go
func MarshalJSON(v interface{}) ([]byte, error) {
    val := reflect.ValueOf(v)
    
    switch val.Kind() {
    case reflect.String:
        return []byte(`"` + val.String() + `"`), nil
    case reflect.Int, reflect.Int64:
        return []byte(fmt.Sprintf("%d", val.Int())), nil
    case reflect.Bool:
        if val.Bool() {
            return []byte("true"), nil
        }
        return []byte("false"), nil
    case reflect.Struct:
        return marshalStruct(val)
    case reflect.Slice:
        return marshalSlice(val)
    default:
        return nil, fmt.Errorf("unsupported type: %s", val.Kind())
    }
}

func marshalStruct(val reflect.Value) ([]byte, error) {
    var result []byte
    result = append(result, '{')
    
    typ := val.Type()
    for i := 0; i < val.NumField(); i++ {
        if i > 0 {
            result = append(result, ',')
        }
        
        field := typ.Field(i)
        jsonTag := field.Tag.Get("json")
        if jsonTag == "" {
            jsonTag = field.Name
        }
        
        result = append(result, `"`+jsonTag+`":`...)
        
        fieldVal := val.Field(i)
        fieldBytes, err := MarshalJSON(fieldVal.Interface())
        if err != nil {
            return nil, err
        }
        result = append(result, fieldBytes...)
    }
    
    result = append(result, '}')
    return result, nil
}
```

---

## 结构体操作

### 字段复制

```go
func CopyStruct(dst, src interface{}) error {
    dstVal := reflect.ValueOf(dst).Elem()
    srcVal := reflect.ValueOf(src).Elem()
    
    if dstVal.Kind() != reflect.Struct || srcVal.Kind() != reflect.Struct {
        return errors.New("both must be structs")
    }
    
    srcType := srcVal.Type()
    for i := 0; i < srcType.NumField(); i++ {
        field := srcType.Field(i)
        dstField := dstVal.FieldByName(field.Name)
        
        if dstField.IsValid() && dstField.CanSet() {
            srcField := srcVal.Field(i)
            if dstField.Type() == srcField.Type() {
                dstField.Set(srcField)
            }
        }
    }
    
    return nil
}
```

### 结构体映射

```go
func MapToStruct(m map[string]interface{}, out interface{}) error {
    val := reflect.ValueOf(out).Elem()
    typ := val.Type()
    
    for i := 0; i < typ.NumField(); i++ {
        field := typ.Field(i)
        
        jsonTag := field.Tag.Get("json")
        if jsonTag == "" {
            jsonTag = field.Name
        }
        
        if v, ok := m[jsonTag]; ok {
            fieldVal := val.Field(i)
            if fieldVal.CanSet() {
                fieldVal.Set(reflect.ValueOf(v))
            }
        }
    }
    
    return nil
}
```

---

## 依赖注入

### 简单DI容器

```go
type Container struct {
    services map[reflect.Type]interface{}
}

func NewContainer() *Container {
    return &Container{
        services: make(map[reflect.Type]interface{}),
    }
}

func (c *Container) Register(service interface{}) {
    typ := reflect.TypeOf(service).Elem()
    c.services[typ] = service
}

func (c *Container) Resolve(target interface{}) error {
    targetVal := reflect.ValueOf(target).Elem()
    targetTyp := targetVal.Type()
    
    if service, ok := c.services[targetTyp]; ok {
        targetVal.Set(reflect.ValueOf(service))
        return nil
    }
    
    return fmt.Errorf("service not found: %s", targetTyp)
}

// 使用
type Database struct{}
type UserService struct {
    DB *Database
}

container := NewContainer()
container.Register(&Database{})

var db *Database
container.Resolve(&db)
```

---

## ORM实现

### 简单查询构造器

```go
type QueryBuilder struct {
    table  string
    fields []string
    where  string
    args   []interface{}
}

func (q *QueryBuilder) Select(fields ...string) *QueryBuilder {
    q.fields = fields
    return q
}

func (q *QueryBuilder) From(table string) *QueryBuilder {
    q.table = table
    return q
}

func (q *QueryBuilder) Where(cond string, args ...interface{}) *QueryBuilder {
    q.where = cond
    q.args = args
    return q
}

func (q *QueryBuilder) Scan(dest interface{}) error {
    // 构建SQL
    sql := fmt.Sprintf("SELECT %s FROM %s WHERE %s",
        strings.Join(q.fields, ", "), q.table, q.where)
    
    // 执行查询...
    // 使用反射填充结果
    
    return nil
}

// 使用反射填充
func scanRow(rows *sql.Rows, dest interface{}) error {
    val := reflect.ValueOf(dest).Elem()
    typ := val.Type()
    
    columns, _ := rows.Columns()
    values := make([]interface{}, len(columns))
    
    for i, col := range columns {
        for j := 0; j < typ.NumField(); j++ {
            field := typ.Field(j)
            dbTag := field.Tag.Get("db")
            if dbTag == col {
                values[i] = val.Field(j).Addr().Interface()
                break
            }
        }
    }
    
    return rows.Scan(values...)
}
```

---

## 学习清单

- [ ] 掌握序列化应用
- [ ] 掌握结构体操作
- [ ] 理解依赖注入
- [ ] 理解ORM实现

---

## 参考资料

- [reflect包](https://pkg.go.dev/reflect)
