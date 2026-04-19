# Web开发

> Go语言的Web开发：HTTP服务、路由、中间件和数据库操作

---

## 目录

- [16.1 HTTP基础](./HTTP基础/index.md)
- [16.2 路由与中间件](./路由与中间件/index.md)
- [16.3 常用框架](./常用框架/index.md)
- [16.4 数据库操作](./数据库操作/index.md)

---

## 模块概览

Go语言非常适合Web开发，标准库`net/http`提供了完整的HTTP服务支持。

### 核心概念

```
Web开发
├── HTTP基础
│   ├── HTTP协议
│   ├── 请求处理
│   └── 响应构建
├── 路由与中间件
│   ├── 路由设计
│   ├── 中间件模式
│   └── 请求上下文
├── 常用框架
│   ├── Gin
│   ├── Echo
│   └── Fiber
└── 数据库操作
    ├── database/sql
    ├── GORM
    └── Redis
```

### 学习目标

- 掌握HTTP服务端开发
- 掌握路由和中间件设计
- 熟悉常用Web框架
- 掌握数据库操作

---

## 快速参考

### HTTP服务

```go
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("Hello, World!"))
})
http.ListenAndServe(":8080", nil)
```

### Gin框架

```go
r := gin.Default()
r.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "pong"})
})
r.Run(":8080")
```

---

## 参考资料

- 《Go语言实战》
- 《Go Web编程》
- [Gin框架文档](https://gin-gonic.com/docs/)
