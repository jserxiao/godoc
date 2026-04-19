# 数据库操作

> Go语言数据库操作：database/sql、GORM、Redis

---

## 目录

- [database/sql](#databasesql)
- [GORM](#gorm)
- [Redis](#redis)
- [连接池](#连接池)

---

## database/sql

### 连接数据库

```go
import (
    "database/sql"
    _ "github.com/go-sql-driver/mysql"
)

func main() {
    dsn := "user:password@tcp(localhost:3306)/dbname?charset=utf8mb4&parseTime=True&loc=Local"
    db, err := sql.Open("mysql", dsn)
    if err != nil {
        log.Fatal(err)
    }
    defer db.Close()
    
    // 测试连接
    if err := db.Ping(); err != nil {
        log.Fatal(err)
    }
}
```

### 查询操作

```go
// 单行查询
var name string
var age int
err := db.QueryRow("SELECT name, age FROM users WHERE id = ?", 1).Scan(&name, &age)
if err == sql.ErrNoRows {
    // 没有找到数据
}

// 多行查询
rows, err := db.Query("SELECT id, name, age FROM users WHERE age > ?", 18)
if err != nil {
    log.Fatal(err)
}
defer rows.Close()

for rows.Next() {
    var id int
    var name string
    var age int
    if err := rows.Scan(&id, &name, &age); err != nil {
        log.Fatal(err)
    }
    fmt.Printf("%d: %s, %d\n", id, name, age)
}
```

### 插入操作

```go
// 插入数据
result, err := db.Exec("INSERT INTO users (name, age) VALUES (?, ?)", "Alice", 30)
if err != nil {
    log.Fatal(err)
}

// 获取插入ID
id, err := result.LastInsertId()
if err != nil {
    log.Fatal(err)
}
fmt.Println("Inserted ID:", id)

// 获取影响行数
rows, _ := result.RowsAffected()
```

### 更新删除

```go
// 更新
result, err := db.Exec("UPDATE users SET age = ? WHERE id = ?", 31, 1)
rows, _ := result.RowsAffected()

// 删除
result, err := db.Exec("DELETE FROM users WHERE id = ?", 1)
rows, _ := result.RowsAffected()
```

### 预处理

```go
// 准备语句
stmt, err := db.Prepare("INSERT INTO users (name, age) VALUES (?, ?)")
if err != nil {
    log.Fatal(err)
}
defer stmt.Close()

// 批量插入
for i := 0; i < 100; i++ {
    stmt.Exec(fmt.Sprintf("User%d", i), 20+i)
}
```

### 事务

```go
// 开始事务
tx, err := db.Begin()
if err != nil {
    log.Fatal(err)
}

// 执行操作
_, err = tx.Exec("UPDATE accounts SET balance = balance - 100 WHERE id = ?", 1)
if err != nil {
    tx.Rollback()
    log.Fatal(err)
}

_, err = tx.Exec("UPDATE accounts SET balance = balance + 100 WHERE id = ?", 2)
if err != nil {
    tx.Rollback()
    log.Fatal(err)
}

// 提交事务
if err := tx.Commit(); err != nil {
    log.Fatal(err)
}
```

---

## GORM

### 安装与连接

```bash
go get -u gorm.io/gorm
go get -u gorm.io/driver/mysql
```

```go
import (
    "gorm.io/gorm"
    "gorm.io/driver/mysql"
)

dsn := "user:password@tcp(localhost:3306)/dbname?charset=utf8mb4&parseTime=True&loc=Local"
db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{})
```

### 模型定义

```go
type User struct {
    ID        uint      `gorm:"primaryKey"`
    Name      string    `gorm:"size:100;not null"`
    Email     string    `gorm:"size:100;uniqueIndex"`
    Age       int       `gorm:"default:18"`
    CreatedAt time.Time
    UpdatedAt time.Time
    DeletedAt gorm.DeletedAt `gorm:"index"` // 软删除
}

// 自定义表名
func (User) TableName() string {
    return "users"
}
```

### CRUD操作

```go
// 创建
user := User{Name: "Alice", Email: "alice@example.com", Age: 30}
result := db.Create(&user)
fmt.Println(user.ID) // 获取插入ID

// 查询单条
var user User
db.First(&user, 1)                 // 根据ID
db.First(&user, "name = ?", "Alice") // 根据条件

// 查询多条
var users []User
db.Find(&users)
db.Where("age > ?", 18).Find(&users)

// 条件查询
db.Where("name = ?", "Alice").First(&user)
db.Where("age BETWEEN ? AND ?", 18, 30).Find(&users)
db.Where("name LIKE ?", "%ali%").Find(&users)
db.Where("name IN ?", []string{"Alice", "Bob"}).Find(&users)

// 更新
db.Model(&user).Update("age", 31)
db.Model(&user).Updates(User{Name: "Bob", Age: 25})
db.Model(&user).Updates(map[string]interface{}{"name": "Bob", "age": 25})

// 删除
db.Delete(&user, 1)
db.Where("age < ?", 18).Delete(&User{})
```

### 关联关系

```go
// 一对一
type User struct {
    ID      uint
    Profile Profile
}

type Profile struct {
    ID     uint
    UserID uint
    Bio    string
}

// 一对多
type User struct {
    ID    uint
    Posts []Post
}

type Post struct {
    ID     uint
    UserID uint
    Title  string
}

// 多对多
type User struct {
    ID    uint
    Roles []Role `gorm:"many2many:user_roles;"`
}

type Role struct {
    ID    uint
    Users []User `gorm:"many2many:user_roles;"`
}
```

### 预加载

```go
// 预加载关联
db.Preload("Posts").Find(&users)

// 嵌套预加载
db.Preload("Posts.Comments").Find(&users)

// 条件预加载
db.Preload("Posts", "status = ?", "published").Find(&users)
```

---

## Redis

### 安装与连接

```bash
go get github.com/redis/go-redis/v9
```

```go
import "github.com/redis/go-redis/v9"

rdb := redis.NewClient(&redis.Options{
    Addr:     "localhost:6379",
    Password: "",
    DB:       0,
})

ctx := context.Background()
```

### 基本操作

```go
ctx := context.Background()

// 字符串
rdb.Set(ctx, "key", "value", 0)
rdb.Set(ctx, "key", "value", time.Hour)
val, _ := rdb.Get(ctx, "key").Result()
rdb.Del(ctx, "key")

// 过期时间
rdb.Expire(ctx, "key", time.Hour)
ttl, _ := rdb.TTL(ctx, "key").Result()

// 自增
rdb.Incr(ctx, "counter")
rdb.IncrBy(ctx, "counter", 10)

// 哈希
rdb.HSet(ctx, "user:1", "name", "Alice", "age", 30)
rdb.HGet(ctx, "user:1", "name")
rdb.HGetAll(ctx, "user:1")
rdb.HDel(ctx, "user:1", "name")

// 列表
rdb.LPush(ctx, "list", "a", "b", "c")
rdb.RPush(ctx, "list", "d")
rdb.LPop(ctx, "list")
rdb.RPop(ctx, "list")
rdb.LRange(ctx, "list", 0, -1)

// 集合
rdb.SAdd(ctx, "set", "a", "b", "c")
rdb.SMembers(ctx, "set")
rdb.SRem(ctx, "set", "a")

// 有序集合
rdb.ZAdd(ctx, "zset", redis.Z{Score: 1, Member: "a"})
rdb.ZRange(ctx, "zset", 0, -1)
```

### Pipeline

```go
pipe := rdb.Pipeline()

pipe.Set(ctx, "key1", "value1", 0)
pipe.Set(ctx, "key2", "value2", 0)
pipe.Get(ctx, "key1")

cmds, _ := pipe.Exec(ctx)
```

### 发布订阅

```go
// 订阅
sub := rdb.Subscribe(ctx, "channel")
ch := sub.Channel()

go func() {
    for msg := range ch {
        fmt.Println(msg.Channel, msg.Payload)
    }
}()

// 发布
rdb.Publish(ctx, "channel", "message")
```

---

## 连接池

### database/sql连接池

```go
db.SetMaxOpenConns(25)      // 最大打开连接数
db.SetMaxIdleConns(10)      // 最大空闲连接数
db.SetConnMaxLifetime(5 * time.Minute)  // 连接最大存活时间
db.SetConnMaxIdleTime(10 * time.Minute) // 空闲连接最大存活时间
```

### GORM连接池

```go
sqlDB, _ := db.DB()
sqlDB.SetMaxOpenConns(25)
sqlDB.SetMaxIdleConns(10)
sqlDB.SetConnMaxLifetime(5 * time.Minute)
```

---

## 学习清单

- [ ] 掌握database/sql的基本操作
- [ ] 掌握GORM的CRUD操作
- [ ] 掌握GORM的关联关系
- [ ] 掌握Redis的基本操作
- [ ] 理解连接池配置

---

## 参考资料

- [database/sql文档](https://pkg.go.dev/database/sql)
- [GORM文档](https://gorm.io/docs/)
- [go-redis文档](https://redis.uptrace.dev/)
