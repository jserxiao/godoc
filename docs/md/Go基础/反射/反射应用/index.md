# 反射应用

> Go反射在实际项目中的应用场景与实践

---

## 目录

- [序列化与反序列化](#序列化与反序列化)
- [结构体映射与转换](#结构体映射与转换)
- [依赖注入框架](#依赖注入框架)
- [ORM框架原理](#orm框架原理)
- [配置解析](#配置解析)
- [验证框架](#验证框架)
- [RPC框架实现](#rpc框架实现)
- [插件系统](#插件系统)
- [最佳实践与陷阱](#最佳实践与陷阱)

---

## 序列化与反序列化

### 简易JSON编码器

```go
package jsonenc

import (
    "bytes"
    "fmt"
    "reflect"
    "strconv"
    "strings"
)

// Encoder 简易JSON编码器
type Encoder struct {
    buf bytes.Buffer
}

func Marshal(v interface{}) ([]byte, error) {
    e := &Encoder{}
    if err := e.encode(reflect.ValueOf(v)); err != nil {
        return nil, err
    }
    return e.buf.Bytes(), nil
}

func (e *Encoder) encode(v reflect.Value) error {
    // 处理nil
    if !v.IsValid() {
        e.buf.WriteString("null")
        return nil
    }

    // 处理指针
    if v.Kind() == reflect.Ptr {
        if v.IsNil() {
            e.buf.WriteString("null")
            return nil
        }
        v = v.Elem()
    }

    switch v.Kind() {
    case reflect.Bool:
        if v.Bool() {
            e.buf.WriteString("true")
        } else {
            e.buf.WriteString("false")
        }
    case reflect.Int, reflect.Int8, reflect.Int16, reflect.Int32, reflect.Int64:
        e.buf.WriteString(strconv.FormatInt(v.Int(), 10))
    case reflect.Uint, reflect.Uint8, reflect.Uint16, reflect.Uint32, reflect.Uint64:
        e.buf.WriteString(strconv.FormatUint(v.Uint(), 10))
    case reflect.Float32, reflect.Float64:
        e.buf.WriteString(strconv.FormatFloat(v.Float(), 'f', -1, 64))
    case reflect.String:
        e.buf.WriteString(strconv.Quote(v.String()))
    case reflect.Array, reflect.Slice:
        return e.encodeArray(v)
    case reflect.Map:
        return e.encodeMap(v)
    case reflect.Struct:
        return e.encodeStruct(v)
    case reflect.Interface:
        if v.IsNil() {
            e.buf.WriteString("null")
            return nil
        }
        return e.encode(v.Elem())
    default:
        return fmt.Errorf("unsupported type: %s", v.Kind())
    }
    return nil
}

func (e *Encoder) encodeArray(v reflect.Value) error {
    e.buf.WriteByte('[')
    for i := 0; i < v.Len(); i++ {
        if i > 0 {
            e.buf.WriteByte(',')
        }
        if err := e.encode(v.Index(i)); err != nil {
            return err
        }
    }
    e.buf.WriteByte(']')
    return nil
}

func (e *Encoder) encodeMap(v reflect.Value) error {
    e.buf.WriteByte('{')
    iter := v.MapRange()
    first := true
    for iter.Next() {
        if !first {
            e.buf.WriteByte(',')
        }
        first = false
        
        key := iter.Key()
        if key.Kind() != reflect.String {
            return fmt.Errorf("map key must be string")
        }
        e.buf.WriteString(strconv.Quote(key.String()))
        e.buf.WriteByte(':')
        
        if err := e.encode(iter.Value()); err != nil {
            return err
        }
    }
    e.buf.WriteByte('}')
    return nil
}

func (e *Encoder) encodeStruct(v reflect.Value) error {
    t := v.Type()
    e.buf.WriteByte('{')
    
    first := true
    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        
        // 跳过未导出字段
        if field.PkgPath != "" {
            continue
        }
        
        // 解析json标签
        name := field.Name
        if tag := field.Tag.Get("json"); tag != "" {
            if tag == "-" {
                continue
            }
            parts := strings.Split(tag, ",")
            if parts[0] != "" {
                name = parts[0]
            }
        }
        
        if !first {
            e.buf.WriteByte(',')
        }
        first = false
        
        e.buf.WriteString(strconv.Quote(name))
        e.buf.WriteByte(':')
        
        if err := e.encode(v.Field(i)); err != nil {
            return err
        }
    }
    
    e.buf.WriteByte('}')
    return nil
}
```

### 简易JSON解码器

```go
package jsondec

import (
    "encoding/json"
    "reflect"
    "fmt"
    "strings"
)

// Unmarshal 使用反射解码JSON
func Unmarshal(data []byte, v interface{}) error {
    rv := reflect.ValueOf(v)
    if rv.Kind() != reflect.Ptr || rv.IsNil() {
        return fmt.Errorf("non-pointer or nil passed to Unmarshal")
    }
    
    // 解析JSON为通用结构
    var raw interface{}
    if err := json.Unmarshal(data, &raw); err != nil {
        return err
    }
    
    return setValue(rv.Elem(), raw)
}

func setValue(target reflect.Value, source interface{}) error {
    if source == nil {
        if target.CanSet() {
            target.Set(reflect.Zero(target.Type()))
        }
        return nil
    }
    
    sv := reflect.ValueOf(source)
    
    // 类型匹配
    if sv.Type().ConvertibleTo(target.Type()) {
        target.Set(sv.Convert(target.Type()))
        return nil
    }
    
    switch target.Kind() {
    case reflect.Ptr:
        if target.IsNil() {
            target.Set(reflect.New(target.Type().Elem()))
        }
        return setValue(target.Elem(), source)
        
    case reflect.Struct:
        if m, ok := source.(map[string]interface{}); ok {
            return setStruct(target, m)
        }
        
    case reflect.Slice:
        if arr, ok := source.([]interface{}); ok {
            return setSlice(target, arr)
        }
        
    case reflect.Map:
        if m, ok := source.(map[string]interface{}); ok {
            return setMap(target, m)
        }
    }
    
    return fmt.Errorf("cannot set %T to %s", source, target.Type())
}

func setStruct(target reflect.Value, m map[string]interface{}) error {
    t := target.Type()
    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        if field.PkgPath != "" {
            continue
        }
        
        name := field.Name
        if tag := field.Tag.Get("json"); tag != "" {
            parts := strings.Split(tag, ",")
            if parts[0] != "" && parts[0] != "-" {
                name = parts[0]
            }
        }
        
        if val, ok := m[name]; ok {
            if err := setValue(target.Field(i), val); err != nil {
                return fmt.Errorf("field %s: %v", name, err)
            }
        }
    }
    return nil
}

func setSlice(target reflect.Value, arr []interface{}) error {
    slice := reflect.MakeSlice(target.Type(), len(arr), len(arr))
    for i, v := range arr {
        if err := setValue(slice.Index(i), v); err != nil {
            return fmt.Errorf("index %d: %v", i, err)
        }
    }
    target.Set(slice)
    return nil
}

func setMap(target reflect.Value, m map[string]interface{}) error {
    mapType := target.Type()
    newMap := reflect.MakeMap(mapType)
    
    for k, v := range m {
        key := reflect.ValueOf(k).Convert(mapType.Key())
        val := reflect.New(mapType.Elem()).Elem()
        if err := setValue(val, v); err != nil {
            return fmt.Errorf("key %s: %v", k, err)
        }
        newMap.SetMapIndex(key, val)
    }
    
    target.Set(newMap)
    return nil
}
```

---

## 结构体映射与转换

### 通用结构体复制

```go
package structcopy

import (
    "reflect"
    "sync"
    "fmt"
)

// Copier 结构体复制器
type Copier struct {
    fieldCache sync.Map  // 缓存字段映射关系
}

// Copy 复制同名字段
func (c *Copier) Copy(dst, src interface{}) error {
    dstVal := reflect.ValueOf(dst)
    srcVal := reflect.ValueOf(src)
    
    // dst必须是指针
    if dstVal.Kind() != reflect.Ptr {
        return fmt.Errorf("dst must be a pointer")
    }
    dstVal = dstVal.Elem()
    
    // src可以是值或指针
    if srcVal.Kind() == reflect.Ptr {
        srcVal = srcVal.Elem()
    }
    
    if dstVal.Kind() != reflect.Struct || srcVal.Kind() != reflect.Struct {
        return fmt.Errorf("both dst and src must be structs")
    }
    
    // 获取或创建字段映射
    mapping := c.getFieldMapping(dstVal.Type(), srcVal.Type())
    
    // 复制字段
    for srcIdx, dstIdx := range mapping {
        dstField := dstVal.Field(dstIdx)
        srcField := srcVal.Field(srcIdx)
        
        if !dstField.CanSet() {
            continue
        }
        
        // 类型转换
        if err := convertValue(dstField, srcField); err != nil {
            return fmt.Errorf("field %d: %v", dstIdx, err)
        }
    }
    
    return nil
}

// fieldMapping 源字段索引 -> 目标字段索引
type fieldMapping map[int]int

func (c *Copier) getFieldMapping(dstType, srcType reflect.Type) fieldMapping {
    key := dstType.String() + "<-" + srcType.String()
    
    if v, ok := c.fieldCache.Load(key); ok {
        return v.(fieldMapping)
    }
    
    mapping := make(fieldMapping)
    
    for i := 0; i < srcType.NumField(); i++ {
        srcField := srcType.Field(i)
        dstField, ok := dstType.FieldByName(srcField.Name)
        if !ok {
            continue
        }
        
        if isTypeCompatible(dstField.Type, srcField.Type) {
            mapping[i] = dstField.Index[0]
        }
    }
    
    c.fieldCache.Store(key, mapping)
    return mapping
}

func isTypeCompatible(dst, src reflect.Type) bool {
    if dst == src {
        return true
    }
    if src.ConvertibleTo(dst) {
        return true
    }
    if dst.Kind() == reflect.Ptr && src.Kind() == reflect.Ptr {
        return isTypeCompatible(dst.Elem(), src.Elem())
    }
    return false
}

func convertValue(dst, src reflect.Value) error {
    dstType := dst.Type()
    srcType := src.Type()
    
    if srcType.ConvertibleTo(dstType) {
        dst.Set(src.Convert(dstType))
        return nil
    }
    
    if dstType.Kind() == reflect.Ptr {
        if dst.IsNil() {
            dst.Set(reflect.New(dstType.Elem()))
        }
        return convertValue(dst.Elem(), src)
    }
    
    if srcType.Kind() == reflect.Ptr {
        if src.IsNil() {
            return nil
        }
        return convertValue(dst, src.Elem())
    }
    
    return fmt.Errorf("cannot convert %s to %s", srcType, dstType)
}
```

### Map与Struct互转

```go
// StructToMap 结构体转map
func StructToMap(obj interface{}, tagName string) map[string]interface{} {
    result := make(map[string]interface{})
    v := reflect.ValueOf(obj)
    t := v.Type()
    
    if v.Kind() == reflect.Ptr {
        v = v.Elem()
        t = t.Elem()
    }
    
    if tagName == "" {
        tagName = "json"
    }
    
    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        if field.PkgPath != "" {
            continue
        }
        
        name := field.Name
        if tag := field.Tag.Get(tagName); tag != "" {
            parts := strings.Split(tag, ",")
            if parts[0] != "" && parts[0] != "-" {
                name = parts[0]
            } else if parts[0] == "-" {
                continue
            }
        }
        
        fieldValue := v.Field(i)
        
        // 处理嵌套结构体
        if fieldValue.Kind() == reflect.Struct && field.Anonymous {
            nested := StructToMap(fieldValue.Interface(), tagName)
            for k, v := range nested {
                result[k] = v
            }
        } else {
            result[name] = fieldValue.Interface()
        }
    }
    
    return result
}

// MapToStruct map转结构体
func MapToStruct(m map[string]interface{}, out interface{}, tagName string) error {
    v := reflect.ValueOf(out)
    if v.Kind() != reflect.Ptr || v.IsNil() {
        return fmt.Errorf("out must be a non-nil pointer")
    }
    
    v = v.Elem()
    t := v.Type()
    
    if tagName == "" {
        tagName = "json"
    }
    
    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        if field.PkgPath != "" {
            continue
        }
        
        name := field.Name
        if tag := field.Tag.Get(tagName); tag != "" {
            parts := strings.Split(tag, ",")
            if parts[0] != "" {
                name = parts[0]
            }
        }
        
        if val, ok := m[name]; ok {
            fieldVal := v.Field(i)
            if fieldVal.CanSet() {
                if err := setFieldValue(fieldVal, val); err != nil {
                    return fmt.Errorf("field %s: %v", name, err)
                }
            }
        }
    }
    
    return nil
}

func setFieldValue(field reflect.Value, value interface{}) error {
    if value == nil {
        field.Set(reflect.Zero(field.Type()))
        return nil
    }
    
    val := reflect.ValueOf(value)
    
    if val.Type().ConvertibleTo(field.Type()) {
        field.Set(val.Convert(field.Type()))
        return nil
    }
    
    if field.Kind() == reflect.Ptr {
        if field.IsNil() {
            field.Set(reflect.New(field.Type().Elem()))
        }
        return setFieldValue(field.Elem(), value)
    }
    
    return fmt.Errorf("cannot set %T to %s", value, field.Type())
}
```

---

## 依赖注入框架

### 简单DI容器实现

```go
package di

import (
    "reflect"
    "sync"
    "fmt"
)

// Container 依赖注入容器
type Container struct {
    mu       sync.RWMutex
    services map[reflect.Type]*serviceInfo
}

type serviceInfo struct {
    value       reflect.Value
    resolved    bool
    builder     interface{}
    isSingleton bool
}

func NewContainer() *Container {
    return &Container{
        services: make(map[reflect.Type]*serviceInfo),
    }
}

// Register 注册服务实例
func (c *Container) Register(instance interface{}) {
    c.mu.Lock()
    defer c.mu.Unlock()
    
    typ := reflect.TypeOf(instance)
    c.services[typ] = &serviceInfo{
        value:       reflect.ValueOf(instance),
        resolved:    true,
        isSingleton: true,
    }
}

// RegisterFactory 注册工厂函数
func (c *Container) RegisterFactory(factory interface{}, singleton bool) {
    c.mu.Lock()
    defer c.mu.Unlock()
    
    ft := reflect.TypeOf(factory)
    if ft.Kind() != reflect.Func {
        panic("factory must be a function")
    }
    
    if ft.NumOut() != 1 && ft.NumOut() != 2 {
        panic("factory must return one value or (value, error)")
    }
    
    returnType := ft.Out(0)
    c.services[returnType] = &serviceInfo{
        builder:     factory,
        isSingleton: singleton,
        resolved:    false,
    }
}

// Resolve 解析依赖
func (c *Container) Resolve(target interface{}) error {
    targetVal := reflect.ValueOf(target)
    if targetVal.Kind() != reflect.Ptr || targetVal.IsNil() {
        return fmt.Errorf("target must be a non-nil pointer")
    }
    
    targetVal = targetVal.Elem()
    targetTyp := targetVal.Type()
    
    instance, err := c.resolveType(targetTyp)
    if err != nil {
        return err
    }
    
    targetVal.Set(instance)
    return nil
}

func (c *Container) resolveType(typ reflect.Type) (reflect.Value, error) {
    c.mu.RLock()
    info, ok := c.services[typ]
    c.mu.RUnlock()
    
    if !ok {
        return reflect.Value{}, fmt.Errorf("service not found: %s", typ)
    }
    
    if info.resolved && info.isSingleton {
        return info.value, nil
    }
    
    if info.builder != nil {
        instance, err := c.buildFromFactory(info.builder)
        if err != nil {
            return reflect.Value{}, err
        }
        
        if info.isSingleton {
            c.mu.Lock()
            info.value = instance
            info.resolved = true
            c.mu.Unlock()
        }
        
        return instance, nil
    }
    
    return info.value, nil
}

func (c *Container) buildFromFactory(factory interface{}) (reflect.Value, error) {
    fv := reflect.ValueOf(factory)
    ft := fv.Type()
    
    args := make([]reflect.Value, ft.NumIn())
    for i := 0; i < ft.NumIn(); i++ {
        argType := ft.In(i)
        arg, err := c.resolveType(argType)
        if err != nil {
            return reflect.Value{}, fmt.Errorf("resolve argument %d: %v", i, err)
        }
        args[i] = arg
    }
    
    results := fv.Call(args)
    
    if len(results) == 2 && !results[1].IsNil() {
        return reflect.Value{}, results[1].Interface().(error)
    }
    
    return results[0], nil
}

// Inject 自动注入结构体字段
func (c *Container) Inject(instance interface{}) error {
    v := reflect.ValueOf(instance)
    if v.Kind() != reflect.Ptr {
        return fmt.Errorf("instance must be a pointer")
    }
    v = v.Elem()
    
    if v.Kind() != reflect.Struct {
        return fmt.Errorf("instance must point to a struct")
    }
    
    t := v.Type()
    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        
        if tag := field.Tag.Get("inject"); tag == "-" {
            continue
        }
        
        fv := v.Field(i)
        if !fv.CanSet() {
            continue
        }
        
        if !fv.IsZero() {
            continue
        }
        
        dep, err := c.resolveType(field.Type)
        if err != nil {
            if field.Tag.Get("inject") == "optional" {
                continue
            }
            return fmt.Errorf("field %s: %v", field.Name, err)
        }
        
        fv.Set(dep)
    }
    
    return nil
}
```

### DI使用示例

```go
package main

type Database struct {
    DSN string
}

func NewDatabase() *Database {
    return &Database{DSN: "postgres://localhost:5432/mydb"}
}

type UserRepository struct {
    DB *Database `inject:""`
}

func NewUserRepository(db *Database) *UserRepository {
    return &UserRepository{DB: db}
}

type UserService struct {
    Repo *UserRepository `inject:""`
}

func main() {
    container := di.NewContainer()
    
    // 方式1：直接注册实例
    container.Register(NewDatabase())
    
    // 方式2：注册工厂函数
    container.RegisterFactory(NewUserRepository, true)
    
    // 解析服务
    var repo *UserRepository
    if err := container.Resolve(&repo); err != nil {
        panic(err)
    }
    
    // 自动注入
    service := &UserService{}
    if err := container.Inject(service); err != nil {
        panic(err)
    }
    
    fmt.Printf("service.Repo.DB.DSN: %s\n", service.Repo.DB.DSN)
}
```

---

## ORM框架原理

### 简易ORM实现

```go
package orm

import (
    "database/sql"
    "fmt"
    "reflect"
    "strings"
    "sync"
)

// ORM 简易ORM
type ORM struct {
    db      *sql.DB
    dialect Dialect
}

type Dialect interface {
    Quote(name string) string
    Placeholder(index int) string
}

// PostgreSQL 方言
type PostgresDialect struct{}

func (d *PostgresDialect) Quote(name string) string {
    return `"` + name + `"`
}

func (d *PostgresDialect) Placeholder(index int) string {
    return fmt.Sprintf("$%d", index)
}

// MySQL 方言
type MySQLDialect struct{}

func (d *MySQLDialect) Quote(name string) string {
    return "`" + name + "`"
}

func (d *MySQLDialect) Placeholder(index int) string {
    return "?"
}

type ModelMetadata struct {
    TableName string
    Fields    []FieldInfo
    PK        *FieldInfo
}

type FieldInfo struct {
    Name   string
    Column string
    Type   reflect.Type
    IsPK   bool
    IsAuto bool
}

var modelCache sync.Map

// Register 注册模型
func Register(model interface{}, tableName string) error {
    t := reflect.TypeOf(model)
    if t.Kind() == reflect.Ptr {
        t = t.Elem()
    }
    
    if t.Kind() != reflect.Struct {
        return fmt.Errorf("model must be a struct")
    }
    
    meta := &ModelMetadata{
        TableName: tableName,
        Fields:    make([]FieldInfo, 0, t.NumField()),
    }
    
    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        if field.PkgPath != "" {
            continue
        }
        
        info := FieldInfo{
            Name: field.Name,
            Type: field.Type,
        }
        
        dbTag := field.Tag.Get("db")
        if dbTag == "-" {
            continue
        }
        
        parts := strings.Split(dbTag, ",")
        if parts[0] != "" {
            info.Column = parts[0]
        } else {
            info.Column = toSnakeCase(field.Name)
        }
        
        for _, opt := range parts[1:] {
            switch strings.TrimSpace(opt) {
            case "pk":
                info.IsPK = true
                meta.PK = &info
            case "auto":
                info.IsAuto = true
            }
        }
        
        meta.Fields = append(meta.Fields, info)
    }
    
    modelCache.Store(t, meta)
    return nil
}

// QueryBuilder 查询构造器
type QueryBuilder struct {
    orm     *ORM
    meta    *ModelMetadata
    columns []string
    where   []string
    args    []interface{}
    orderBy string
    limit   int
    offset  int
}

func (orm *ORM) Model(model interface{}) *QueryBuilder {
    t := reflect.TypeOf(model)
    if t.Kind() == reflect.Ptr {
        t = t.Elem()
    }
    
    meta, ok := modelCache.Load(t)
    if !ok {
        panic(fmt.Sprintf("model not registered: %s", t))
    }
    
    return &QueryBuilder{
        orm:  orm,
        meta: meta.(*ModelMetadata),
    }
}

func (q *QueryBuilder) Select(columns ...string) *QueryBuilder {
    if len(columns) == 0 {
        for _, f := range q.meta.Fields {
            q.columns = append(q.columns, f.Column)
        }
    } else {
        q.columns = columns
    }
    return q
}

func (q *QueryBuilder) Where(condition string, args ...interface{}) *QueryBuilder {
    q.where = append(q.where, condition)
    q.args = append(q.args, args...)
    return q
}

func (q *QueryBuilder) OrderBy(order string) *QueryBuilder {
    q.orderBy = order
    return q
}

func (q *QueryBuilder) Limit(limit int) *QueryBuilder {
    q.limit = limit
    return q
}

func (q *QueryBuilder) Offset(offset int) *QueryBuilder {
    q.offset = offset
    return q
}

// Find 查询多条记录
func (q *QueryBuilder) Find(dest interface{}) error {
    destVal := reflect.ValueOf(dest)
    if destVal.Kind() != reflect.Ptr || destVal.Elem().Kind() != reflect.Slice {
        return fmt.Errorf("dest must be a pointer to slice")
    }
    
    sliceVal := destVal.Elem()
    elemType := sliceVal.Type().Elem()
    if elemType.Kind() == reflect.Ptr {
        elemType = elemType.Elem()
    }
    
    sql := q.buildSelectSQL()
    
    rows, err := q.orm.db.Query(sql, q.args...)
    if err != nil {
        return err
    }
    defer rows.Close()
    
    for rows.Next() {
        elem := reflect.New(elemType).Elem()
        
        if err := q.scanRow(rows, elem); err != nil {
            return err
        }
        
        if sliceVal.Type().Elem().Kind() == reflect.Ptr {
            sliceVal.Set(reflect.Append(sliceVal, elem.Addr()))
        } else {
            sliceVal.Set(reflect.Append(sliceVal, elem))
        }
    }
    
    return nil
}

// First 查询单条记录
func (q *QueryBuilder) First(dest interface{}) error {
    q.Limit(1)
    
    sql := q.buildSelectSQL()
    
    rows, err := q.orm.db.Query(sql, q.args...)
    if err != nil {
        return err
    }
    defer rows.Close()
    
    if !rows.Next() {
        return sql.ErrNoRows
    }
    
    destVal := reflect.ValueOf(dest).Elem()
    return q.scanRow(rows, destVal)
}

func (q *QueryBuilder) buildSelectSQL() string {
    var sb strings.Builder
    
    sb.WriteString("SELECT ")
    for i, col := range q.columns {
        if i > 0 {
            sb.WriteString(", ")
        }
        sb.WriteString(q.orm.dialect.Quote(col))
    }
    
    sb.WriteString(" FROM ")
    sb.WriteString(q.orm.dialect.Quote(q.meta.TableName))
    
    if len(q.where) > 0 {
        sb.WriteString(" WHERE ")
        sb.WriteString(strings.Join(q.where, " AND "))
    }
    
    if q.orderBy != "" {
        sb.WriteString(" ORDER BY ")
        sb.WriteString(q.orderBy)
    }
    
    if q.limit > 0 {
        sb.WriteString(fmt.Sprintf(" LIMIT %d", q.limit))
    }
    
    if q.offset > 0 {
        sb.WriteString(fmt.Sprintf(" OFFSET %d", q.offset))
    }
    
    return sb.String()
}

func (q *QueryBuilder) scanRow(rows *sql.Rows, dest reflect.Value) error {
    columns, err := rows.Columns()
    if err != nil {
        return err
    }
    
    values := make([]interface{}, len(columns))
    for i, col := range columns {
        field, ok := q.findField(col)
        if !ok {
            var dummy interface{}
            values[i] = &dummy
            continue
        }
        
        fv := dest.FieldByName(field.Name)
        if !fv.IsValid() {
            var dummy interface{}
            values[i] = &dummy
            continue
        }
        
        values[i] = fv.Addr().Interface()
    }
    
    return rows.Scan(values...)
}

func (q *QueryBuilder) findField(column string) (*FieldInfo, bool) {
    for i := range q.meta.Fields {
        if q.meta.Fields[i].Column == column {
            return &q.meta.Fields[i], true
        }
    }
    return nil, false
}

// Insert 插入记录
func (q *QueryBuilder) Insert(model interface{}) (int64, error) {
    v := reflect.ValueOf(model)
    if v.Kind() == reflect.Ptr {
        v = v.Elem()
    }
    
    var columns []string
    var placeholders []string
    var values []interface{}
    
    for _, field := range q.meta.Fields {
        if field.IsAuto {
            continue
        }
        
        columns = append(columns, q.orm.dialect.Quote(field.Column))
        placeholders = append(placeholders, q.orm.dialect.Placeholder(len(values)+1))
        
        fv := v.FieldByName(field.Name)
        values = append(values, fv.Interface())
    }
    
    sql := fmt.Sprintf(
        "INSERT INTO %s (%s) VALUES (%s) RETURNING %s",
        q.orm.dialect.Quote(q.meta.TableName),
        strings.Join(columns, ", "),
        strings.Join(placeholders, ", "),
        q.orm.dialect.Quote(q.meta.PK.Column),
    )
    
    var id int64
    err := q.orm.db.QueryRow(sql, values...).Scan(&id)
    return id, err
}

// Update 更新记录
func (q *QueryBuilder) Update(model interface{}) error {
    v := reflect.ValueOf(model)
    if v.Kind() == reflect.Ptr {
        v = v.Elem()
    }
    
    var sets []string
    var values []interface{}
    var pkValue interface{}
    
    for _, field := range q.meta.Fields {
        fv := v.FieldByName(field.Name)
        
        if field.IsPK {
            pkValue = fv.Interface()
            continue
        }
        
        if field.IsAuto {
            continue
        }
        
        sets = append(sets, fmt.Sprintf("%s = %s",
            q.orm.dialect.Quote(field.Column),
            q.orm.dialect.Placeholder(len(values)+1)))
        values = append(values, fv.Interface())
    }
    
    values = append(values, pkValue)
    
    sql := fmt.Sprintf(
        "UPDATE %s SET %s WHERE %s = %s",
        q.orm.dialect.Quote(q.meta.TableName),
        strings.Join(sets, ", "),
        q.orm.dialect.Quote(q.meta.PK.Column),
        q.orm.dialect.Placeholder(len(values)),
    )
    
    _, err := q.orm.db.Exec(sql, values...)
    return err
}

// Delete 删除记录
func (q *QueryBuilder) Delete() error {
    sql := fmt.Sprintf(
        "DELETE FROM %s WHERE %s = %s",
        q.orm.dialect.Quote(q.meta.TableName),
        q.orm.dialect.Quote(q.meta.PK.Column),
        q.orm.dialect.Placeholder(1),
    )
    
    _, err := q.orm.db.Exec(sql, q.args...)
    return err
}

func toSnakeCase(s string) string {
    var result []rune
    for i, r := range s {
        if i > 0 && r >= 'A' && r <= 'Z' {
            result = append(result, '_')
        }
        result = append(result, r)
    }
    return strings.ToLower(string(result))
}
```

### ORM使用示例

```go
type User struct {
    ID       int64  `db:"id,pk,auto"`
    Username string `db:"username"`
    Email    string `db:"email"`
    Age      int    `db:"age"`
}

func main() {
    db, _ := sql.Open("postgres", "postgres://...")
    orm := &ORM{db: db, dialect: &PostgresDialect{}}
    
    // 注册模型
    Register(User{}, "users")
    
    // 查询
    var users []User
    orm.Model(User{}).Select().Where("age > ?", 18).Find(&users)
    
    // 单条查询
    var user User
    orm.Model(User{}).Where("id = ?", 1).First(&user)
    
    // 插入
    newUser := User{Username: "alice", Email: "alice@example.com", Age: 25}
    id, _ := orm.Model(newUser).Insert(&newUser)
    
    // 更新
    user.Age = 26
    orm.Model(user).Update(&user)
    
    // 删除
    orm.Model(User{}).Where("id = ?", id).Delete()
}
```

---

## 配置解析

### 环境变量解析器

```go
package config

import (
    "os"
    "reflect"
    "strconv"
    "strings"
    "fmt"
)

// ParseFromEnv 从环境变量解析配置
func ParseFromEnv(prefix string, cfg interface{}) error {
    v := reflect.ValueOf(cfg)
    if v.Kind() != reflect.Ptr || v.IsNil() {
        return fmt.Errorf("cfg must be a non-nil pointer")
    }
    
    v = v.Elem()
    t := v.Type()
    
    if t.Kind() != reflect.Struct {
        return fmt.Errorf("cfg must point to a struct")
    }
    
    return parseStruct(prefix, v, t)
}

func parseStruct(prefix string, v reflect.Value, t reflect.Type) error {
    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        fv := v.Field(i)
        
        if field.PkgPath != "" {
            continue
        }
        
        envName := getEnvName(prefix, field)
        
        // 嵌套结构体
        if fv.Kind() == reflect.Struct && field.Anonymous {
            if err := parseStruct(prefix, fv, fv.Type()); err != nil {
                return err
            }
            continue
        }
        
        // 从环境变量读取
        if value, exists := os.LookupEnv(envName); exists {
            if err := setFieldValueFromString(fv, value); err != nil {
                return fmt.Errorf("field %s: %v", field.Name, err)
            }
        }
        
        // 检查默认值
        if fv.IsZero() {
            if def := field.Tag.Get("default"); def != "" {
                if err := setFieldValueFromString(fv, def); err != nil {
                    return fmt.Errorf("field %s default: %v", field.Name, err)
                }
            }
        }
    }
    
    return nil
}

func getEnvName(prefix string, field reflect.StructField) string {
    if env := field.Tag.Get("env"); env != "" {
        if env == "-" {
            return ""
        }
        return env
    }
    
    name := field.Name
    if prefix != "" {
        name = prefix + "_" + name
    }
    return toEnvName(name)
}

func toEnvName(s string) string {
    var result []rune
    for i, r := range s {
        if i > 0 && r >= 'A' && r <= 'Z' {
            result = append(result, '_')
        }
        result = append(result, r)
    }
    return strings.ToUpper(string(result))
}

func setFieldValueFromString(fv reflect.Value, value string) error {
    if !fv.CanSet() {
        return nil
    }
    
    // 处理指针
    if fv.Kind() == reflect.Ptr {
        if fv.IsNil() {
            fv.Set(reflect.New(fv.Type().Elem()))
        }
        fv = fv.Elem()
    }
    
    switch fv.Kind() {
    case reflect.String:
        fv.SetString(value)
        
    case reflect.Bool:
        b, err := strconv.ParseBool(value)
        if err != nil {
            return err
        }
        fv.SetBool(b)
        
    case reflect.Int, reflect.Int8, reflect.Int16, reflect.Int32, reflect.Int64:
        i, err := strconv.ParseInt(value, 10, 64)
        if err != nil {
            return err
        }
        fv.SetInt(i)
        
    case reflect.Uint, reflect.Uint8, reflect.Uint16, reflect.Uint32, reflect.Uint64:
        u, err := strconv.ParseUint(value, 10, 64)
        if err != nil {
            return err
        }
        fv.SetUint(u)
        
    case reflect.Float32, reflect.Float64:
        f, err := strconv.ParseFloat(value, 64)
        if err != nil {
            return err
        }
        fv.SetFloat(f)
        
    case reflect.Slice:
        return parseSlice(fv, value)
        
    default:
        return fmt.Errorf("unsupported type: %s", fv.Kind())
    }
    
    return nil
}

func parseSlice(fv reflect.Value, value string) error {
    parts := strings.Split(value, ",")
    slice := reflect.MakeSlice(fv.Type(), len(parts), len(parts))
    
    for i, part := range parts {
        part = strings.TrimSpace(part)
        if err := setFieldValueFromString(slice.Index(i), part); err != nil {
            return fmt.Errorf("index %d: %v", i, err)
        }
    }
    
    fv.Set(slice)
    return nil
}
```

### 配置解析示例

```go
type DatabaseConfig struct {
    Host     string `env:"DB_HOST" default:"localhost"`
    Port     int    `env:"DB_PORT" default:"5432"`
    User     string `env:"DB_USER" default:"postgres"`
    Password string `env:"DB_PASSWORD"`
    Database string `env:"DB_NAME"`
}

type ServerConfig struct {
    Host string `env:"SERVER_HOST" default:"0.0.0.0"`
    Port int    `env:"SERVER_PORT" default:"8080"`
}

type Config struct {
    Database DatabaseConfig
    Server   ServerConfig
}

func main() {
    // 设置环境变量
    os.Setenv("APP_DB_HOST", "db.example.com")
    os.Setenv("APP_DB_PORT", "5433")
    os.Setenv("APP_SERVER_PORT", "9000")
    
    var cfg Config
    if err := config.ParseFromEnv("APP", &cfg); err != nil {
        panic(err)
    }
    
    fmt.Printf("Database: %s:%d\n", cfg.Database.Host, cfg.Database.Port)
    fmt.Printf("Server: %s:%d\n", cfg.Server.Host, cfg.Server.Port)
}
```

---

## 验证框架

### 结构体验证器

```go
package validator

import (
    "reflect"
    "regexp"
    "strconv"
    "strings"
    "fmt"
)

type Validator struct {
    rules map[string]Rule
}

type Rule func(value reflect.Value, param string) error

type ValidationError struct {
    Field   string
    Message string
}

func (e ValidationError) Error() string {
    return e.Field + ": " + e.Message
}

func New() *Validator {
    v := &Validator{
        rules: make(map[string]Rule),
    }
    
    // 内置规则
    v.Register("required", requiredRule)
    v.Register("min", minRule)
    v.Register("max", maxRule)
    v.Register("email", emailRule)
    v.Register("url", urlRule)
    v.Register("regex", regexRule)
    v.Register("oneof", oneOfRule)
    
    return v
}

func (v *Validator) Register(name string, rule Rule) {
    v.rules[name] = rule
}

func (v *Validator) Validate(s interface{}) error {
    val := reflect.ValueOf(s)
    if val.Kind() == reflect.Ptr {
        val = val.Elem()
    }
    
    if val.Kind() != reflect.Struct {
        return fmt.Errorf("input must be a struct")
    }
    
    typ := val.Type()
    var errors []ValidationError
    
    for i := 0; i < typ.NumField(); i++ {
        field := typ.Field(i)
        fieldValue := val.Field(i)
        
        tag := field.Tag.Get("validate")
        if tag == "" {
            continue
        }
        
        rules := parseValidateTag(tag)
        for _, rule := range rules {
            if err := v.applyRule(field.Name, fieldValue, rule); err != nil {
                errors = append(errors, *err)
            }
        }
    }
    
    if len(errors) > 0 {
        return ValidationErrors{errors}
    }
    
    return nil
}

type ValidationErrors struct {
    Errors []ValidationError
}

func (e ValidationErrors) Error() string {
    var msgs []string
    for _, err := range e.Errors {
        msgs = append(msgs, err.Error())
    }
    return strings.Join(msgs, "; ")
}

type validateRule struct {
    name  string
    param string
}

func parseValidateTag(tag string) []validateRule {
    var rules []validateRule
    
    parts := strings.Split(tag, ",")
    for _, part := range parts {
        part = strings.TrimSpace(part)
        
        kv := strings.SplitN(part, "=", 2)
        rule := validateRule{name: kv[0]}
        if len(kv) == 2 {
            rule.param = kv[1]
        }
        rules = append(rules, rule)
    }
    
    return rules
}

func (v *Validator) applyRule(fieldName string, value reflect.Value, rule validateRule) *ValidationError {
    r, ok := v.rules[rule.name]
    if !ok {
        return &ValidationError{
            Field:   fieldName,
            Message: fmt.Sprintf("unknown rule: %s", rule.name),
        }
    }
    
    if err := r(value, rule.param); err != nil {
        return &ValidationError{
            Field:   fieldName,
            Message: err.Error(),
        }
    }
    
    return nil
}

// 内置规则实现

func requiredRule(value reflect.Value, _ string) error {
    if isZero(value) {
        return fmt.Errorf("is required")
    }
    return nil
}

func minRule(value reflect.Value, param string) error {
    min, err := strconv.Atoi(param)
    if err != nil {
        return err
    }
    
    switch value.Kind() {
    case reflect.String:
        if len(value.String()) < min {
            return fmt.Errorf("must be at least %d characters", min)
        }
    case reflect.Int, reflect.Int8, reflect.Int16, reflect.Int32, reflect.Int64:
        if value.Int() < int64(min) {
            return fmt.Errorf("must be at least %d", min)
        }
    case reflect.Slice, reflect.Array:
        if value.Len() < min {
            return fmt.Errorf("must have at least %d elements", min)
        }
    }
    
    return nil
}

func maxRule(value reflect.Value, param string) error {
    max, err := strconv.Atoi(param)
    if err != nil {
        return err
    }
    
    switch value.Kind() {
    case reflect.String:
        if len(value.String()) > max {
            return fmt.Errorf("must be at most %d characters", max)
        }
    case reflect.Int, reflect.Int8, reflect.Int16, reflect.Int32, reflect.Int64:
        if value.Int() > int64(max) {
            return fmt.Errorf("must be at most %d", max)
        }
    case reflect.Slice, reflect.Array:
        if value.Len() > max {
            return fmt.Errorf("must have at most %d elements", max)
        }
    }
    
    return nil
}

var emailRegex = regexp.MustCompile(`^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`)

func emailRule(value reflect.Value, _ string) error {
    if value.Kind() != reflect.String {
        return fmt.Errorf("must be a string")
    }
    
    if !emailRegex.MatchString(value.String()) {
        return fmt.Errorf("must be a valid email")
    }
    
    return nil
}

func urlRule(value reflect.Value, _ string) error {
    if value.Kind() != reflect.String {
        return fmt.Errorf("must be a string")
    }
    
    s := value.String()
    if !strings.HasPrefix(s, "http://") && !strings.HasPrefix(s, "https://") {
        return fmt.Errorf("must be a valid URL")
    }
    
    return nil
}

func regexRule(value reflect.Value, param string) error {
    if value.Kind() != reflect.String {
        return fmt.Errorf("must be a string")
    }
    
    re, err := regexp.Compile(param)
    if err != nil {
        return err
    }
    
    if !re.MatchString(value.String()) {
        return fmt.Errorf("must match pattern %s", param)
    }
    
    return nil
}

func oneOfRule(value reflect.Value, param string) error {
    options := strings.Split(param, "|")
    str := fmt.Sprintf("%v", value.Interface())
    
    for _, opt := range options {
        if str == opt {
            return nil
        }
    }
    
    return fmt.Errorf("must be one of %s", param)
}

func isZero(v reflect.Value) bool {
    switch v.Kind() {
    case reflect.Ptr, reflect.Interface:
        return v.IsNil()
    case reflect.Slice, reflect.Map:
        return v.IsNil() || v.Len() == 0
    default:
        return v.IsZero()
    }
}
```

### 验证器使用示例

```go
type RegisterRequest struct {
    Username string `validate:"required,min=3,max=20"`
    Email    string `validate:"required,email"`
    Password string `validate:"required,min=8,regex=^[a-zA-Z0-9!@#$%^&*]+$"`
    Age      int    `validate:"min=18,max=120"`
    Role     string `validate:"oneof=user|admin|guest"`
}

func main() {
    v := validator.New()
    
    req := RegisterRequest{
        Username: "alice",
        Email:    "invalid-email",
        Password: "123",
        Age:      15,
        Role:     "superuser",
    }
    
    if err := v.Validate(req); err != nil {
        fmt.Println("Validation errors:")
        for _, e := range err.(validator.ValidationErrors).Errors {
            fmt.Printf("  - %s\n", e.Error())
        }
    }
    
    // 输出：
    // Validation errors:
    //   - Email: must be a valid email
    //   - Password: must be at least 8 characters
    //   - Age: must be at least 18
    //   - Role: must be one of user|admin|guest
}
```

---

## RPC框架实现

### 简易RPC服务

```go
package rpc

import (
    "encoding/json"
    "net"
    "reflect"
    "fmt"
)

// Server RPC服务端
type Server struct {
    services map[string]*serviceInfo
}

type serviceInfo struct {
    rcvr     reflect.Value
    methods  map[string]*methodInfo
}

type methodInfo struct {
    method    reflect.Method
    argType   reflect.Type
    replyType reflect.Type
}

func NewServer() *Server {
    return &Server{
        services: make(map[string]*serviceInfo),
    }
}

// Register 注册服务
func (s *Server) Register(name string, rcvr interface{}) error {
    t := reflect.TypeOf(rcvr)
    v := reflect.ValueOf(rcvr)
    
    info := &serviceInfo{
        rcvr:    v,
        methods: make(map[string]*methodInfo),
    }
    
    // 遍历方法
    for i := 0; i < t.NumMethod(); i++ {
        m := t.Method(i)
        mt := m.Type
        
        // 检查方法签名: func(ctx, args, *reply) error
        if mt.NumIn() != 3 || mt.NumOut() != 1 {
            continue
        }
        
        if mt.In(2).Kind() != reflect.Ptr {
            continue
        }
        
        if mt.Out(0) != reflect.TypeOf((*error)(nil)).Elem() {
            continue
        }
        
        info.methods[m.Name] = &methodInfo{
            method:    m,
            argType:   mt.In(1),
            replyType: mt.In(2).Elem(),
        }
    }
    
    s.services[name] = info
    return nil
}

// Serve 启动服务
func (s *Server) Serve(lis net.Listener) error {
    for {
        conn, err := lis.Accept()
        if err != nil {
            return err
        }
        
        go s.handleConn(conn)
    }
}

func (s *Server) handleConn(conn net.Conn) {
    defer conn.Close()
    
    dec := json.NewDecoder(conn)
    enc := json.NewEncoder(conn)
    
    for {
        var req Request
        if err := dec.Decode(&req); err != nil {
            return
        }
        
        resp := s.handleRequest(&req)
        enc.Encode(resp)
    }
}

type Request struct {
    Service string
    Method  string
    Args    json.RawMessage
}

type Response struct {
    Reply interface{}
    Error string
}

func (s *Server) handleRequest(req *Request) *Response {
    resp := &Response{}
    
    svc, ok := s.services[req.Service]
    if !ok {
        resp.Error = fmt.Sprintf("service not found: %s", req.Service)
        return resp
    }
    
    method, ok := svc.methods[req.Method]
    if !ok {
        resp.Error = fmt.Sprintf("method not found: %s", req.Method)
        return resp
    }
    
    // 解析参数
    arg := reflect.New(method.argType).Interface()
    if err := json.Unmarshal(req.Args, arg); err != nil {
        resp.Error = err.Error()
        return resp
    }
    
    // 准备返回值
    reply := reflect.New(method.replyType)
    
    // 调用方法
    results := method.method.Func.Call([]reflect.Value{
        svc.rcvr,
        reflect.ValueOf(arg).Elem(),
        reply,
    })
    
    if err := results[0].Interface(); err != nil {
        resp.Error = err.(error).Error()
        return resp
    }
    
    resp.Reply = reply.Elem().Interface()
    return resp
}

// Client RPC客户端
type Client struct {
    conn net.Conn
    enc  *json.Encoder
    dec  *json.Decoder
}

func NewClient(addr string) (*Client, error) {
    conn, err := net.Dial("tcp", addr)
    if err != nil {
        return nil, err
    }
    
    return &Client{
        conn: conn,
        enc:  json.NewEncoder(conn),
        dec:  json.NewDecoder(conn),
    }, nil
}

func (c *Client) Call(service, method string, args, reply interface{}) error {
    argsData, err := json.Marshal(args)
    if err != nil {
        return err
    }
    
    req := &Request{
        Service: service,
        Method:  method,
        Args:    argsData,
    }
    
    if err := c.enc.Encode(req); err != nil {
        return err
    }
    
    var resp Response
    if err := c.dec.Decode(&resp); err != nil {
        return err
    }
    
    if resp.Error != "" {
        return fmt.Errorf(resp.Error)
    }
    
    // 将reply值写入reply参数
    replyData, err := json.Marshal(resp.Reply)
    if err != nil {
        return err
    }
    
    return json.Unmarshal(replyData, reply)
}

func (c *Client) Close() error {
    return c.conn.Close()
}
```

### RPC使用示例

```go
// 服务定义
type ArithService struct{}

type Args struct {
    A, B int
}

func (s *ArithService) Add(args Args, reply *int) error {
    *reply = args.A + args.B
    return nil
}

func (s *ArithService) Multiply(args Args, reply *int) error {
    *reply = args.A * args.B
    return nil
}

// 服务端
func server() {
    s := rpc.NewServer()
    s.Register("Arith", &ArithService{})
    
    lis, _ := net.Listen("tcp", ":8080")
    s.Serve(lis)
}

// 客户端
func client() {
    c, _ := rpc.NewClient("localhost:8080")
    defer c.Close()
    
    var reply int
    c.Call("Arith", "Add", Args{A: 5, B: 3}, &reply)
    fmt.Printf("5 + 3 = %d\n", reply)  // 8
    
    c.Call("Arith", "Multiply", Args{A: 5, B: 3}, &reply)
    fmt.Printf("5 * 3 = %d\n", reply)  // 15
}
```

---

## 插件系统

### 基于反射的插件加载

```go
package plugin

import (
    "fmt"
    "plugin"
    "reflect"
    "sync"
)

// Manager 插件管理器
type Manager struct {
    mu      sync.RWMutex
    plugins map[string]*PluginInfo
}

type PluginInfo struct {
    Name    string
    Version string
    Instance interface{}
    Methods map[string]reflect.Method
}

func NewManager() *Manager {
    return &Manager{
        plugins: make(map[string]*PluginInfo),
    }
}

// Load 加载.so插件
func (m *Manager) Load(path string) error {
    p, err := plugin.Open(path)
    if err != nil {
        return fmt.Errorf("open plugin: %v", err)
    }
    
    // 查找插件信息符号
    nameSym, err := p.Lookup("Name")
    if err != nil {
        return fmt.Errorf("lookup Name: %v", err)
    }
    
    versionSym, err := p.Lookup("Version")
    if err != nil {
        return fmt.Errorf("lookup Version: %v", err)
    }
    
    instanceSym, err := p.Lookup("Instance")
    if err != nil {
        return fmt.Errorf("lookup Instance: %v", err)
    }
    
    name := *nameSym.(*string)
    version := *versionSym.(*string)
    instance := instanceSym
    
    // 收集方法信息
    t := reflect.TypeOf(instance)
    methods := make(map[string]reflect.Method)
    for i := 0; i < t.NumMethod(); i++ {
        m := t.Method(i)
        methods[m.Name] = m
    }
    
    info := &PluginInfo{
        Name:     name,
        Version:  version,
        Instance: instance,
        Methods:  methods,
    }
    
    m.mu.Lock()
    m.plugins[name] = info
    m.mu.Unlock()
    
    return nil
}

// Call 调用插件方法
func (m *Manager) Call(pluginName, methodName string, args ...interface{}) ([]interface{}, error) {
    m.mu.RLock()
    info, ok := m.plugins[pluginName]
    m.mu.RUnlock()
    
    if !ok {
        return nil, fmt.Errorf("plugin not found: %s", pluginName)
    }
    
    method, ok := info.Methods[methodName]
    if !ok {
        return nil, fmt.Errorf("method not found: %s", methodName)
    }
    
    // 准备参数
    in := make([]reflect.Value, len(args)+1)
    in[0] = reflect.ValueOf(info.Instance)
    for i, arg := range args {
        in[i+1] = reflect.ValueOf(arg)
    }
    
    // 调用方法
    out := method.Func.Call(in)
    
    // 转换返回值
    result := make([]interface{}, len(out))
    for i, v := range out {
        result[i] = v.Interface()
    }
    
    return result, nil
}

// List 列出所有插件
func (m *Manager) List() []PluginInfo {
    m.mu.RLock()
    defer m.mu.RUnlock()
    
    result := make([]PluginInfo, 0, len(m.plugins))
    for _, info := range m.plugins {
        result = append(result, *info)
    }
    return result
}
```

### 插件接口定义

```go
// 插件必须导出的符号
package main

// 插件信息
var Name = "calculator"
var Version = "1.0.0"

// 插件实例
var Instance = &CalculatorPlugin{}

// 插件实现
type CalculatorPlugin struct{}

func (p *CalculatorPlugin) Add(a, b int) int {
    return a + b
}

func (p *CalculatorPlugin) Subtract(a, b int) int {
    return a - b
}

func (p *CalculatorPlugin) Multiply(a, b int) int {
    return a * b
}
```

### 插件系统使用

```go
func main() {
    mgr := plugin.NewManager()
    
    // 加载插件
    if err := mgr.Load("./plugins/calculator.so"); err != nil {
        panic(err)
    }
    
    // 列出插件
    for _, p := range mgr.List() {
        fmt.Printf("Plugin: %s v%s\n", p.Name, p.Version)
        fmt.Printf("Methods: ")
        for name := range p.Methods {
            fmt.Printf("%s ", name)
        }
        fmt.Println()
    }
    
    // 调用插件方法
    result, err := mgr.Call("calculator", "Add", 5, 3)
    if err != nil {
        panic(err)
    }
    fmt.Printf("5 + 3 = %d\n", result[0])
}
```

---

## 最佳实践与陷阱

### 性能优化建议

```go
// 1. 缓存反射结果
var (
    typeCache  sync.Map
    fieldCache sync.Map
)

func getCachedType(t reflect.Type) *CachedType {
    if v, ok := typeCache.Load(t); ok {
        return v.(*CachedType)
    }
    
    ct := &CachedType{
        Name:   t.Name(),
        Kind:   t.Kind(),
        Fields: extractFields(t),
    }
    
    typeCache.Store(t, ct)
    return ct
}

// 2. 避免频繁的Interface()调用
// 差
for i := 0; i < 10000; i++ {
    val := reflect.ValueOf(x).Interface().(int)
}

// 好
v := reflect.ValueOf(x)
for i := 0; i < 10000; i++ {
    val := v.Int()  // 直接使用类型特定的方法
}

// 3. 批量操作优于单次操作
// 差
for _, item := range items {
    reflect.ValueOf(&item).Elem().FieldByName("Status").SetString("done")
}

// 好
typ := reflect.TypeOf(items[0])
field, _ := typ.FieldByName("Status")
for i := range items {
    reflect.ValueOf(&items[i]).Elem().FieldByIndex(field.Index).SetString("done")
}

// 4. 使用代码生成替代热路径反射
//go:generate stringer -type=Status
```

### 常见陷阱

```go
// 陷阱1：未导出字段
type User struct {
    name string  // 未导出，无法通过反射设置
}

func trap1() {
    u := User{name: "Alice"}
    v := reflect.ValueOf(&u).Elem()
    f := v.FieldByName("name")
    
    fmt.Println(f.CanSet())  // false
    fmt.Println(f.CanAddr()) // true
    
    // f.SetString("Bob")  // panic
}

// 陷阱2：值传递导致不可修改
func trap2() {
    x := 42
    v := reflect.ValueOf(x)  // 值传递
    // v.SetInt(100)  // panic: reflect: call of reflect.Value.SetInt on unaddressable value
    
    v = reflect.ValueOf(&x).Elem()  // 正确：指针传递
    v.SetInt(100)
}

// 陷阱3：类型不匹配
func trap3() {
    var x int64 = 42
    v := reflect.ValueOf(x)
    
    // t := v.Int()  // 正确：返回int64
    
    // var y int = int(v.Int())  // 需要显式转换
    
    // 错误：尝试用错误的类型设置
    // v.SetString("hello")  // panic
}

// 陷阱4：nil接口 vs nil指针
func trap4() {
    var p *int
    var i interface{} = p
    
    fmt.Println(p == nil)        // true
    fmt.Println(i == nil)        // false! 接口有类型信息
    
    v := reflect.ValueOf(i)
    fmt.Println(v.IsNil())       // true
    fmt.Println(v.IsValid())     // true
}

// 陷阱5：切片容量 vs 长度
func trap5() {
    s := make([]int, 0, 10)
    v := reflect.ValueOf(&s).Elem()
    
    fmt.Println(v.Len())  // 0
    fmt.Println(v.Cap())  // 10
    
    // 错误：访问超出长度的索引
    // v.Index(0).SetInt(1)  // panic
    
    // 正确：先扩展长度
    v.Set(reflect.Append(v, reflect.ValueOf(1)))
    fmt.Println(v.Len())  // 1
}

// 陷阱6：Map元素不可寻址
func trap6() {
    m := map[string]int{"a": 1}
    v := reflect.ValueOf(m)
    
    elem := v.MapIndex(reflect.ValueOf("a"))
    fmt.Println(elem.CanAddr())  // false
    
    // 不能直接修改map元素
    // elem.SetInt(2)  // panic
    
    // 正确方式
    v.SetMapIndex(reflect.ValueOf("a"), reflect.ValueOf(2))
}
```

### 安全使用反射

```go
// 安全的反射工具函数
func SafeSetField(obj interface{}, name string, value interface{}) error {
    v := reflect.ValueOf(obj)
    if v.Kind() != reflect.Ptr {
        return fmt.Errorf("obj must be a pointer")
    }
    
    v = v.Elem()
    if v.Kind() != reflect.Struct {
        return fmt.Errorf("obj must point to a struct")
    }
    
    f := v.FieldByName(name)
    if !f.IsValid() {
        return fmt.Errorf("field not found: %s", name)
    }
    
    if !f.CanSet() {
        return fmt.Errorf("field cannot be set: %s", name)
    }
    
    val := reflect.ValueOf(value)
    if !val.Type().ConvertibleTo(f.Type()) {
        return fmt.Errorf("cannot convert %T to %s", value, f.Type())
    }
    
    f.Set(val.Convert(f.Type()))
    return nil
}

// 安全的方法调用
func SafeCallMethod(obj interface{}, name string, args ...interface{}) ([]interface{}, error) {
    v := reflect.ValueOf(obj)
    m := v.MethodByName(name)
    
    if !m.IsValid() {
        return nil, fmt.Errorf("method not found: %s", name)
    }
    
    mt := m.Type()
    if len(args) != mt.NumIn() {
        return nil, fmt.Errorf("wrong number of arguments: want %d, got %d",
            mt.NumIn(), len(args))
    }
    
    in := make([]reflect.Value, len(args))
    for i, arg := range args {
        argVal := reflect.ValueOf(arg)
        argType := mt.In(i)
        
        if !argVal.Type().ConvertibleTo(argType) {
            return nil, fmt.Errorf("argument %d: cannot convert %T to %s",
                i, arg, argType)
        }
        
        in[i] = argVal.Convert(argType)
    }
    
    out := m.Call(in)
    result := make([]interface{}, len(out))
    for i, o := range out {
        result[i] = o.Interface()
    }
    
    return result, nil
}
```

---

## 学习清单

- [ ] 实现一个简易JSON序列化/反序列化器
- [ ] 实现结构体Map互转工具
- [ ] 理解并实现简易依赖注入容器
- [ ] 理解ORM框架的反射原理
- [ ] 实现配置解析器
- [ ] 实现结构体验证框架
- [ ] 理解RPC框架的反射应用
- [ ] 了解插件系统的实现方式
- [ ] 掌握反射的最佳实践和常见陷阱

---

## 参考资料

- 《Go语言圣经》第十二章
- [reflect包文档](https://pkg.go.dev/reflect)
- [Go Blog - Laws of Reflection](https://go.dev/blog/laws-of-reflection)
- [GORM源码](https://github.com/go-gorm/gorm)
- [Wire依赖注入](https://github.com/google/wire)
- [go-playground/validator](https://github.com/go-playground/validator)
