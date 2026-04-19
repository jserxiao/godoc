# Web开发

> 本章节介绍Go语言的Web开发，包括HTTP基础、框架和数据库操作

---

## 目录

- [16.1 HTTP基础](#161-http基础)
- [16.2 标准库HTTP服务](#162-标准库http服务)
- [16.3 Gin框架](#163-gin框架)
- [16.4 Echo框架](#164-echo框架)
- [16.5 其他Web框架](#165-其他web框架)
- [16.6 数据库操作](#166-数据库操作)
- [16.7 缓存操作](#167-缓存操作)
- [16.8 WebSocket](#168-websocket)
- [16.9 GraphQL](#169-graphql)

---

## 16.1 HTTP基础

### 学习清单

- [ ] HTTP协议概述
- [ ] HTTP/1.1 vs HTTP/2 vs HTTP/3
- [ ] 请求方法（GET、POST、PUT、DELETE等）
- [ ] 状态码分类
- [ ] 请求头与响应头
- [ ] Cookie与Session
- [ ] HTTPS与TLS
- [ ] WebSocket协议

### HTTP状态码

| 分类 | 范围 | 说明 |
|------|------|------|
| 1xx | 100-199 | 信息响应 |
| 2xx | 200-299 | 成功 |
| 3xx | 300-399 | 重定向 |
| 4xx | 400-499 | 客户端错误 |
| 5xx | 500-599 | 服务端错误 |

---

## 16.2 标准库HTTP服务

### 学习清单

- [ ] http.ListenAndServe
- [ ] http.ListenAndServeTLS
- [ ] http.HandleFunc
- [ ] http.Handle
- [ ] http.Handler接口
- [ ] http.ServeMux路由
- [ ] 中间件模式
- [ ] 请求处理（http.Request）
- [ ] 响应写入（http.ResponseWriter）
- [ ] 文件服务器（http.FileServer）
- [ ] HTTP/2支持

### 基础HTTP服务

```go
// 简单服务
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "Hello!")
})
http.ListenAndServe(":8080", nil)

// 使用ServeMux
mux := http.NewServeMux()
mux.HandleFunc("/", homeHandler)
mux.HandleFunc("/api", apiHandler)
http.ListenAndServe(":8080", mux)

// 文件服务器
http.Handle("/static/", http.StripPrefix("/static/", http.FileServer(http.Dir("./static"))))

// 中间件
func loggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        log.Printf("%s %s", r.Method, r.URL.Path)
        next.ServeHTTP(w, r)
    })
}
```

---

## 16.3 Gin框架

### 学习清单

- [ ] Gin安装与配置
- [ ] 路由（GET、POST、PUT、DELETE）
- [ ] 路由参数与查询参数
- [ ] 路由分组
- [ ] 中间件
- [ ] 请求绑定（JSON、Form、URI）
- [ ] 响应处理（JSON、XML、HTML）
- [ ] 文件上传
- [ ] 静态文件服务
- [ ] HTML模板渲染
- [ ] 自定义验证器
- [ ] Gin性能优势

### Gin示例

```go
r := gin.Default()

// 基本路由
r.GET("/", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "Hello"})
})

// 路由参数
r.GET("/users/:id", func(c *gin.Context) {
    id := c.Param("id")
    c.JSON(200, gin.H{"id": id})
})

// 查询参数
r.GET("/search", func(c *gin.Context) {
    q := c.Query("q")
    c.JSON(200, gin.H{"query": q})
})

// 路由分组
api := r.Group("/api")
api.GET("/users", getUsers)
api.POST("/users", createUser)

// 中间件
r.Use(func(c *gin.Context) {
    log.Println("middleware")
    c.Next()
})

// 请求绑定
type User struct {
    Name string `json:"name" binding:"required"`
    Age  int    `json:"age"`
}
r.POST("/users", func(c *gin.Context) {
    var user User
    if err := c.ShouldBindJSON(&user); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }
    c.JSON(200, user)
})

r.Run(":8080")
```

---

## 16.4 Echo框架

### 学习清单

- [ ] Echo安装与配置
- [ ] 路由
- [ ] 中间件
- [ ] Context上下文
- [ ] 绑定与验证
- [ ] 响应处理
- [ ] WebSocket支持
- [ ] 自动TLS

### Echo示例

```go
e := echo.New()

// 路由
e.GET("/", func(c echo.Context) error {
    return c.String(http.StatusOK, "Hello")
})

// 路由参数
e.GET("/users/:id", func(c echo.Context) error {
    return c.JSON(200, map[string]string{"id": c.Param("id")})
})

// 中间件
e.Use(middleware.Logger())
e.Use(middleware.Recover())

e.Start(":8080")
```

---

## 16.5 其他Web框架

### 学习清单

- [ ] Fiber框架
- [ ] Chi框架
- [ ] httprouter
- [ ] mux

### 框架对比

| 框架 | 特点 |
|------|------|
| Gin | 高性能、丰富的功能、社区活跃 |
| Echo | 高性能、简洁、内置中间件 |
| Fiber | Express风格、极快 |
| Chi | 轻量、兼容标准库 |
| httprouter | 高性能路由器 |

---

## 16.6 数据库操作

### 学习清单

- [ ] database/sql接口
- [ ] database/sql连接池配置
- [ ] database/sql预处理语句
- [ ] database/sql事务
- [ ] GORM安装与配置
- [ ] GORM模型定义
- [ ] GORM CRUD操作
- [ ] GORM关联关系
- [ ] GORM事务
- [ ] GORM钩子
- [ ] GORM迁移
- [ ] sqlx库
- [ ] sqlc代码生成
- [ ] ent ORM

### database/sql

```go
// 连接数据库
db, _ := sql.Open("mysql", "user:password@tcp(localhost:3306)/db")

// 查询
rows, _ := db.Query("SELECT id, name FROM users WHERE age > ?", 18)
defer rows.Close()
for rows.Next() {
    var id int
    var name string
    rows.Scan(&id, &name)
}

// 插入
result, _ := db.Exec("INSERT INTO users (name, age) VALUES (?, ?)", "Alice", 30)
id, _ := result.LastInsertId()

// 事务
tx, _ := db.Begin()
tx.Exec("INSERT INTO users (name) VALUES (?)", "Alice")
tx.Exec("UPDATE stats SET count = count + 1")
tx.Commit()
```

### GORM

```go
type User struct {
    gorm.Model
    Name string `gorm:"size:100"`
    Age  int
}

// 连接
db, _ := gorm.Open(mysql.Open(dsn), &gorm.Config{})

// 自动迁移
db.AutoMigrate(&User{})

// CRUD
db.Create(&User{Name: "Alice", Age: 30})
db.First(&user, 1)
db.Model(&user).Update("Age", 31)
db.Delete(&user, 1)

// 查询
var users []User
db.Where("age > ?", 18).Find(&users)
```

---

## 16.7 缓存操作

### 学习清单

- [ ] go-redis
- [ ] Redis连接配置
- [ ] Redis基本操作
- [ ] Redis Pipeline
- [ ] Redis事务
- [ ] Redis分布式锁
- [ ] Redis Pub/Sub
- [ ] go-cache内存缓存
- [ ] bigcache
- [ ] freecache

### Redis操作

```go
// 连接
rdb := redis.NewClient(&redis.Options{
    Addr: "localhost:6379",
})

// 基本操作
rdb.Set(ctx, "key", "value", 0)
val, _ := rdb.Get(ctx, "key").Result()
rdb.Del(ctx, "key")

// Pipeline
pipe := rdb.Pipeline()
pipe.Set(ctx, "key1", "val1", 0)
pipe.Set(ctx, "key2", "val2", 0)
pipe.Exec(ctx)

// 分布式锁
result, _ := rdb.SetNX(ctx, "lock:resource", "owner", 10*time.Second).Result()
if result {
    // 获取锁成功
}
```

---

## 16.8 WebSocket

### 学习清单

- [ ] gorilla/websocket
- [ ] 连接建立
- [ ] 消息收发
- [ ] 心跳机制
- [ ] 房间管理
- [ ] nhooyr/websocket

### WebSocket示例

```go
var upgrader = websocket.Upgrader{
    CheckOrigin: func(r *http.Request) bool { return true },
}

func handleWebSocket(w http.ResponseWriter, r *http.Request) {
    conn, _ := upgrader.Upgrade(w, r, nil)
    defer conn.Close()
    
    for {
        messageType, message, err := conn.ReadMessage()
        if err != nil {
            break
        }
        conn.WriteMessage(messageType, message)
    }
}
```

---

## 16.9 GraphQL

### 学习清单

- [ ] GraphQL概念
- [ ] graphql-go
- [ ] gqlgen

### GraphQL示例

```go
// gqlgen 配置
// schema.graphql
type Query {
  user(id: ID!): User
}

type User {
  id: ID!
  name: String!
}
```

---

## 参考资料

- [net/http文档](https://golang.org/pkg/net/http/)
- [Gin框架文档](https://gin-gonic.com/docs/)
- [Echo框架文档](https://echo.labstack.com/)
- [GORM文档](https://gorm.io/docs/)
