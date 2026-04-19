# 常用框架

> Go语言常用Web框架：Gin、Echo、Fiber

---

## 目录

- [Gin框架](#gin框架)
- [Echo框架](#echo框架)
- [Fiber框架](#fiber框架)
- [框架对比](#框架对比)

---

## Gin框架

### 安装与基本使用

```bash
go get -u github.com/gin-gonic/gin
```

```go
package main

import "github.com/gin-gonic/gin"

func main() {
    r := gin.Default()
    
    r.GET("/ping", func(c *gin.Context) {
        c.JSON(200, gin.H{
            "message": "pong",
        })
    })
    
    r.Run(":8080")
}
```

### 路由

```go
r := gin.Default()

// 基本路由
r.GET("/users", getUsers)
r.POST("/users", createUser)
r.PUT("/users/:id", updateUser)
r.DELETE("/users/:id", deleteUser)

// 路由分组
api := r.Group("/api")
{
    api.GET("/users", getUsers)
    api.POST("/users", createUser)
    
    // 嵌套分组
    v1 := api.Group("/v1")
    {
        v1.GET("/users", getUsersV1)
    }
}

// 路径参数
r.GET("/users/:id", func(c *gin.Context) {
    id := c.Param("id")
    c.String(200, "User ID: %s", id)
})

// 查询参数
r.GET("/search", func(c *gin.Context) {
    query := c.Query("q")
    page := c.DefaultQuery("page", "1")
    c.JSON(200, gin.H{"query": query, "page": page})
})
```

### 请求绑定

```go
type User struct {
    Name  string `json:"name" binding:"required"`
    Email string `json:"email" binding:"required,email"`
    Age   int    `json:"age" binding:"gte=0,lte=130"`
}

// JSON绑定
r.POST("/users", func(c *gin.Context) {
    var user User
    if err := c.ShouldBindJSON(&user); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }
    c.JSON(200, user)
})

// 表单绑定
r.POST("/form", func(c *gin.Context) {
    var user User
    if err := c.ShouldBind(&user); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }
    c.JSON(200, user)
})

// URI绑定
r.GET("/users/:id", func(c *gin.Context) {
    var uri struct {
        ID int `uri:"id" binding:"required"`
    }
    if err := c.ShouldBindUri(&uri); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }
    c.JSON(200, gin.H{"id": uri.ID})
})
```

### 中间件

```go
// 全局中间件
r.Use(gin.Logger())
r.Use(gin.Recovery())

// 自定义中间件
func AuthMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        token := c.GetHeader("Authorization")
        if token == "" {
            c.AbortWithStatusJSON(401, gin.H{"error": "unauthorized"})
            return
        }
        
        userID, err := validateToken(token)
        if err != nil {
            c.AbortWithStatusJSON(401, gin.H{"error": "invalid token"})
            return
        }
        
        c.Set("userID", userID)
        c.Next()
    }
}

// 路由组中间件
authorized := r.Group("/")
authorized.Use(AuthMiddleware())
{
    authorized.GET("/profile", getProfile)
}
```

### 响应

```go
// JSON响应
c.JSON(200, gin.H{"message": "success"})
c.JSON(200, user)

// 字符串响应
c.String(200, "Hello, %s", name)

// XML响应
c.XML(200, user)

// 文件响应
c.File("/path/to/file")
c.FileAttachment("/path/to/file", "filename.txt")

// 重定向
c.Redirect(302, "/new-url")

// HTML模板
r.LoadHTMLGlob("templates/*")
c.HTML(200, "index.html", gin.H{"title": "Home"})
```

---

## Echo框架

### 安装与基本使用

```bash
go get github.com/labstack/echo/v4
```

```go
package main

import (
    "github.com/labstack/echo/v4"
    "net/http"
)

func main() {
    e := echo.New()
    
    e.GET("/", func(c echo.Context) error {
        return c.String(http.StatusOK, "Hello, World!")
    })
    
    e.Start(":8080")
}
```

### 路由

```go
e := echo.New()

// 基本路由
e.GET("/users", getUsers)
e.POST("/users", createUser)
e.PUT("/users/:id", updateUser)
e.DELETE("/users/:id", deleteUser)

// 路由分组
api := e.Group("/api")
api.GET("/users", getUsers)

// 路径参数
e.GET("/users/:id", func(c echo.Context) error {
    id := c.Param("id")
    return c.String(http.StatusOK, "User ID: "+id)
})

// 查询参数
e.GET("/search", func(c echo.Context) error {
    query := c.QueryParam("q")
    return c.JSON(http.StatusOK, map[string]string{"query": query})
})
```

### 中间件

```go
import "github.com/labstack/echo/v4/middleware"

// 内置中间件
e.Use(middleware.Logger())
e.Use(middleware.Recover())
e.Use(middleware.CORS())

// 自定义中间件
func AuthMiddleware(next echo.HandlerFunc) echo.HandlerFunc {
    return func(c echo.Context) error {
        token := c.Request().Header.Get("Authorization")
        if token == "" {
            return echo.NewHTTPError(http.StatusUnauthorized, "unauthorized")
        }
        return next(c)
    }
}

e.Use(AuthMiddleware)
```

---

## Fiber框架

### 安装与基本使用

```bash
go get github.com/gofiber/fiber/v2
```

```go
package main

import "github.com/gofiber/fiber/v2"

func main() {
    app := fiber.New()
    
    app.Get("/", func(c *fiber.Ctx) error {
        return c.SendString("Hello, World!")
    })
    
    app.Listen(":3000")
}
```

### 路由

```go
app := fiber.New()

// 基本路由
app.Get("/users", getUsers)
app.Post("/users", createUser)
app.Put("/users/:id", updateUser)
app.Delete("/users/:id", deleteUser)

// 路由分组
api := app.Group("/api")
api.Get("/users", getUsers)

// 路径参数
app.Get("/users/:id", func(c *fiber.Ctx) error {
    id := c.Params("id")
    return c.SendString("User ID: " + id)
})

// 查询参数
app.Get("/search", func(c *fiber.Ctx) error {
    query := c.Query("q")
    return c.JSON(fiber.Map{"query": query})
})
```

### 中间件

```go
import "github.com/gofiber/fiber/v2/middleware"

// 内置中间件
app.Use(middleware.Logger())
app.Use(middleware.Recover())
app.Use(middleware.CORS())

// 自定义中间件
app.Use(func(c *fiber.Ctx) error {
    start := time.Now()
    err := c.Next()
    fmt.Printf("%s %s %v\n", c.Method(), c.Path(), time.Since(start))
    return err
})
```

---

## 框架对比

| 特性 | Gin | Echo | Fiber |
|------|-----|------|-------|
| 性能 | 高 | 高 | 最高 |
| 学习曲线 | 低 | 低 | 低 |
| 生态 | 丰富 | 丰富 | 较丰富 |
| 中间件 | 多 | 多 | 多 |
| 文档 | 完善 | 完善 | 完善 |
| 底层 | net/http | net/http | fasthttp |

### 选择建议

- **Gin**：最流行，生态完善，适合大多数项目
- **Echo**：简洁易用，中间件丰富
- **Fiber**：性能最高，Express风格API

---

## 学习清单

- [ ] 掌握Gin框架的基本使用
- [ ] 掌握Echo框架的基本使用
- [ ] 了解Fiber框架
- [ ] 理解框架的选择标准

---

## 参考资料

- [Gin文档](https://gin-gonic.com/docs/)
- [Echo文档](https://echo.labstack.com/)
- [Fiber文档](https://docs.gofiber.io/)
