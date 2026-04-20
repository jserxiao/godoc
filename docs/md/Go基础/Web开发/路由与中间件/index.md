# 路由与中间件

> Go语言Web开发中的路由设计和中间件模式
>
> **什么是路由？** 路由是把 HTTP 请求（如 GET /users/123）映射到处理函数的机制。就像快递分拣：根据地址把包裹送到对应的站点。好的路由设计让 API 清晰易用，符合 RESTful 规范：GET 获取、POST 创建、PUT 更新、DELETE 删除。
>
> **什么是中间件？** 中间件是请求处理的"中间环节"，可以在请求到达处理函数前后执行操作。比如：日志记录、身份认证、错误恢复、限流等。中间件可以链式组合，形成处理管道。这种模式让代码更模块化、可复用。

---

## 目录

- [路由基础](#路由基础)
- [ServeMux路由](#servemux路由)
- [中间件模式](#中间件模式)
- [常用中间件](#常用中间件)
- [请求上下文](#请求上下文)

---

## 路由基础

### RESTful 路由设计图解

```
┌─────────────────────────────────────────────────────────────┐
│                    RESTful API 设计                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   资源：User（用户）                                        │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ HTTP 方法   URL               操作        说明      │  │
│   ├─────────────────────────────────────────────────────┤  │
│   │ GET        /users           查询列表    获取所有用户│  │
│   │ GET        /users/:id       查询详情    获取单个用户│  │
│   │ POST       /users           创建        新建用户    │  │
│   │ PUT        /users/:id       更新(全部)  更新用户信息│  │
│   │ PATCH      /users/:id       更新(部分)  部分更新    │  │
│   │ DELETE     /users/:id       删除        删除用户    │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   资源：Post（文章，嵌套在用户下）                          │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ GET    /users/:id/posts   获取用户的文章列表        │  │
│   │ POST   /users/:id/posts   为用户创建文章            │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   URL 设计原则：                                            │
│   • 使用名词（users），不用动词（getUsers）                │
│   • 使用复数形式表示集合                                    │
│   • 层级关系用嵌套表示                                      │
│   • 版本控制：/api/v1/users                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 路由概念

路由是将HTTP请求映射到处理函数的机制。

```go
// 路由匹配规则
// /           -> 精确匹配
// /prefix/    -> 前缀匹配（以/结尾）
// /api/users  -> 精确匹配
```

### 路由设计原则

1. **RESTful设计**：使用HTTP方法表示操作
2. **清晰的URL结构**：资源名词、层级关系
3. **参数传递**：路径参数、查询参数、请求体
4. **版本控制**：API版本管理

```
GET    /api/v1/users      # 获取用户列表
GET    /api/v1/users/:id  # 获取单个用户
POST   /api/v1/users      # 创建用户
PUT    /api/v1/users/:id  # 更新用户
DELETE /api/v1/users/:id  # 删除用户
```

---

## ServeMux路由

### 基本用法

```go
mux := http.NewServeMux()

// 精确匹配
mux.HandleFunc("/api/users", usersHandler)

// 前缀匹配（以/结尾）
mux.HandleFunc("/api/", apiHandler)

// 根路由
mux.HandleFunc("/", rootHandler)

http.ListenAndServe(":8080", mux)
```

### Go 1.22+ 新路由功能

```go
mux := http.NewServeMux()

// HTTP方法匹配
mux.HandleFunc("GET /api/users", getUsers)
mux.HandleFunc("POST /api/users", createUser)
mux.HandleFunc("PUT /api/users/{id}", updateUser)
mux.HandleFunc("DELETE /api/users/{id}", deleteUser)

// 路径参数
mux.HandleFunc("GET /api/users/{id}", func(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")  // 获取路径参数
    fmt.Fprintf(w, "User ID: %s", id)
})

// 通配符匹配
mux.HandleFunc("GET /files/{path...}", func(w http.ResponseWriter, r *http.Request) {
    path := r.PathValue("path")
    fmt.Fprintf(w, "File path: %s", path)
})
```

### 路由匹配优先级

```go
// 匹配优先级：
// 1. 精确匹配 > 前缀匹配
// 2. 更长的模式优先

mux.HandleFunc("/api/users", exactHandler)   // 精确匹配
mux.HandleFunc("/api/", prefixHandler)       // 前缀匹配
mux.HandleFunc("/", rootHandler)             // 默认匹配
```

---

## 中间件模式

> **要点说明**：中间件是 Go Web 开发的核心模式。每个中间件是一个函数，接收 `http.Handler`，返回一个新的 `http.Handler`。中间件可以在请求前后执行代码，实现横切关注点（如日志、认证、限流）。多个中间件可以链式组合。

### 中间件工作原理图解

```
┌─────────────────────────────────────────────────────────────┐
│                    中间件工作原理                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   请求 ──────────────────────────────────────────────────▶  │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │                    中间件链                          │  │
│   │                                                     │  │
│   │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌────────┐│  │
│   │  │ 日志    │─▶│ 认证    │─▶│ 限流    │─▶│ 处理器 ││  │
│   │  │ 中间件  │  │ 中间件  │  │ 中间件  │  │ Handler││  │
│   │  └─────────┘  └─────────┘  └─────────┘  └────────┘│  │
│   │       │            │            │            │     │  │
│   │       │            │            │            │     │  │
│   │  ┌─────┴────────────┴────────────┴────────────┴───┐ │  │
│   │  │ 中间件执行顺序：                                 │ │  │
│   │  │ 请求：日志 → 认证 → 限流 → 处理器              │ │  │
│   │  │ 响应：日志 ← 认证 ← 限流 ← 处理器              │ │  │
│   │  │ （洋葱模型：先进后出）                          │ │  │
│   │  └─────────────────────────────────────────────────┘ │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   响应 ◀──────────────────────────────────────────────────  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 中间件概念

中间件是请求处理链中的一个环节，可以在请求到达处理函数前后执行操作。

```go
// 中间件签名
type Middleware func(http.Handler) http.Handler

// 中间件链
type Chain []Middleware

func (c Chain) Then(h http.Handler) http.Handler {
    for i := len(c) - 1; i >= 0; i-- {
        h = c[i](h)
    }
    return h
}
```

### 创建中间件

```go
// 日志中间件
func LoggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        
        // 调用下一个处理器
        next.ServeHTTP(w, r)
        
        // 记录日志
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    })
}

// 认证中间件
func AuthMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        token := r.Header.Get("Authorization")
        if token == "" {
            http.Error(w, "Unauthorized", http.StatusUnauthorized)
            return
        }
        
        // 验证token
        userID, err := validateToken(token)
        if err != nil {
            http.Error(w, "Invalid token", http.StatusUnauthorized)
            return
        }
        
        // 将用户信息存入上下文
        ctx := context.WithValue(r.Context(), "userID", userID)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

### 组合中间件

```go
// 方式1：手动嵌套
mux := http.NewServeMux()
mux.HandleFunc("/", handler)

var handler http.Handler = mux
handler = LoggingMiddleware(handler)
handler = AuthMiddleware(handler)
handler = RecoveryMiddleware(handler)

http.ListenAndServe(":8080", handler)

// 方式2：使用中间件链
func Chain(h http.Handler, middlewares ...Middleware) http.Handler {
    for i := len(middlewares) - 1; i >= 0; i-- {
        h = middlewares[i](h)
    }
    return h
}

handler = Chain(mux, LoggingMiddleware, AuthMiddleware, RecoveryMiddleware)
```

---

## 常用中间件

### 日志中间件

```go
type responseWriter struct {
    http.ResponseWriter
    statusCode int
    size       int
}

func (rw *responseWriter) WriteHeader(code int) {
    rw.statusCode = code
    rw.ResponseWriter.WriteHeader(code)
}

func (rw *responseWriter) Write(b []byte) (int, error) {
    size, err := rw.ResponseWriter.Write(b)
    rw.size += size
    return size, err
}

func LoggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        
        rw := &responseWriter{ResponseWriter: w, statusCode: http.StatusOK}
        next.ServeHTTP(rw, r)
        
        log.Printf("%s %s %d %d %v",
            r.Method,
            r.URL.Path,
            rw.statusCode,
            rw.size,
            time.Since(start),
        )
    })
}
```

### 恢复中间件

```go
func RecoveryMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if err := recover(); err != nil {
                log.Printf("Panic recovered: %v", err)
                debug.PrintStack()
                http.Error(w, "Internal Server Error", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

### CORS中间件

```go
func CORSMiddleware(allowedOrigins []string) Middleware {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            origin := r.Header.Get("Origin")
            
            // 检查是否允许
            for _, allowed := range allowedOrigins {
                if origin == allowed {
                    w.Header().Set("Access-Control-Allow-Origin", origin)
                    break
                }
            }
            
            w.Header().Set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
            w.Header().Set("Access-Control-Allow-Headers", "Content-Type, Authorization")
            w.Header().Set("Access-Control-Max-Age", "86400")
            
            // 处理预检请求
            if r.Method == "OPTIONS" {
                w.WriteHeader(http.StatusOK)
                return
            }
            
            next.ServeHTTP(w, r)
        })
    }
}
```

### 限流中间件

```go
type RateLimiter struct {
    requests map[string]*rateLimiterEntry
    mu       sync.Mutex
    limit    int
    window   time.Duration
}

type rateLimiterEntry struct {
    count     int
    expiresAt time.Time
}

func (rl *RateLimiter) Allow(ip string) bool {
    rl.mu.Lock()
    defer rl.mu.Unlock()
    
    now := time.Now()
    entry, exists := rl.requests[ip]
    
    if !exists || entry.expiresAt.Before(now) {
        rl.requests[ip] = &rateLimiterEntry{
            count:     1,
            expiresAt: now.Add(rl.window),
        }
        return true
    }
    
    if entry.count >= rl.limit {
        return false
    }
    
    entry.count++
    return true
}

func RateLimitMiddleware(limiter *RateLimiter) Middleware {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            ip := r.RemoteAddr
            if !limiter.Allow(ip) {
                http.Error(w, "Too Many Requests", http.StatusTooManyRequests)
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}
```

---

## 请求上下文

### 使用context传递数据

```go
type contextKey string

const (
    UserIDKey contextKey = "userID"
    RoleKey   contextKey = "role"
)

// 设置上下文
func AuthMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        userID, role := authenticate(r)
        
        ctx := r.Context()
        ctx = context.WithValue(ctx, UserIDKey, userID)
        ctx = context.WithValue(ctx, RoleKey, role)
        
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// 获取上下文
func handler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    userID := ctx.Value(UserIDKey).(string)
    role := ctx.Value(RoleKey).(string)
    
    fmt.Fprintf(w, "User: %s, Role: %s", userID, role)
}
```

### Context超时控制

```go
func TimeoutMiddleware(timeout time.Duration) Middleware {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            ctx, cancel := context.WithTimeout(r.Context(), timeout)
            defer cancel()
            
            done := make(chan struct{})
            go func() {
                next.ServeHTTP(w, r.WithContext(ctx))
                close(done)
            }()
            
            select {
            case <-done:
                return
            case <-ctx.Done():
                http.Error(w, "Request Timeout", http.StatusRequestTimeout)
            }
        })
    }
}
```

---

## 学习清单

- [ ] 理解路由匹配规则
- [ ] 掌握ServeMux的使用
- [ ] 掌握中间件模式
- [ ] 能够编写常用中间件
- [ ] 掌握请求上下文的使用

---

## 参考资料

- [net/http包文档](https://pkg.go.dev/net/http)
- [Go中间件模式](https://drailing.net/2018/01/go-middleware-pattern/)
