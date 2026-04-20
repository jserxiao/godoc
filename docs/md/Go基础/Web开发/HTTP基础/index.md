# HTTP基础

> Go语言HTTP服务端和客户端开发
>
> **HTTP 是什么？** HTTP（超文本传输协议）是 Web 的基础协议。客户端发送请求（Request），服务端返回响应（Response）。每个请求包含方法（GET/POST/PUT/DELETE）、路径、头部、体等；响应包含状态码（200/404/500）、头部、体等。
>
> **Go 的 HTTP 优势：** Go 标准库 `net/http` 提供了完整的 HTTP 客户端和服务端实现，开箱即用。一个简单的 HTTP 服务只需几行代码。Go 的 HTTP 服务器使用 Goroutine 处理每个请求，天然支持高并发。很多知名的 Go Web 框架（如 Gin、Echo）都是在 `net/http` 之上构建的。

---

## 目录

- [HTTP服务端](#http服务端)
- [HTTP客户端](#http客户端)
- [请求处理](#请求处理)
- [响应构建](#响应构建)
- [Cookie与Session](#cookie与session)
- [HTTPS与TLS](#https与tls)

---

## HTTP服务端

> **本节要点：** 掌握如何创建 HTTP 服务器，理解请求处理流程。

### 基本服务器

**HTTP 请求处理流程：**

```
┌─────────────────────────────────────────────────────────────┐
│                    HTTP 请求处理流程                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   客户端                                                    │
│   ┌─────────────────────────────────────────────────────┐   │
│   │  GET /hello HTTP/1.1                                │   │
│   │  Host: localhost:8080                               │   │
│   │  User-Agent: curl/7.64.1                            │   │
│   └─────────────────────────────────────────────────────┘   │
│                         │                                   │
│                         ▼                                   │
│   ┌─────────────────────────────────────────────────────┐   │
│   │                 Go HTTP Server                      │   │
│   │  ┌───────────────────────────────────────────────┐ │   │
│   │  │ 1. 接收请求，解析 HTTP 协议                    │ │   │
│   │  │ 2. 创建 *http.Request 对象                    │ │   │
│   │  │ 3. 根据 URL 路由到对应 Handler                │ │   │
│   │  │ 4. 调用 Handler(w, r)                         │ │   │
│   │  │ 5. Handler 写入 ResponseWriter               │ │   │
│   │  │ 6. 发送响应给客户端                           │ │   │
│   │  └───────────────────────────────────────────────┘ │   │
│   └─────────────────────────────────────────────────────┘   │
│                         │                                   │
│                         ▼                                   │
│   ┌─────────────────────────────────────────────────────┐   │
│   │  HTTP/1.1 200 OK                                    │   │
│   │  Content-Type: text/plain                          │   │
│   │                                                    │   │
│   │  Hello, World!                                     │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                             │
│   每个请求在一个独立的 Goroutine 中处理！                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```go
package main

import (
    "fmt"
    "net/http"
)

func handler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "Hello, %s!", r.URL.Path[1:])
}

func main() {
    http.HandleFunc("/", handler)
    http.ListenAndServe(":8080", nil)
}
```

### 使用http.Server

```go
server := &http.Server{
    Addr:         ":8080",
    Handler:      mux,
    ReadTimeout:  10 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second,
}
server.ListenAndServe()
```

### 优雅关闭

```go
server := &http.Server{Addr: ":8080"}

go func() {
    if err := server.ListenAndServe(); err != http.ErrServerClosed {
        log.Fatal(err)
    }
}()

// 等待中断信号
quit := make(chan os.Signal, 1)
signal.Notify(quit, os.Interrupt, syscall.SIGTERM)
<-quit

// 优雅关闭
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
server.Shutdown(ctx)
```

---

## HTTP客户端

### 基本请求

```go
// GET请求
resp, err := http.Get("https://example.com")
if err != nil {
    log.Fatal(err)
}
defer resp.Body.Close()
body, _ := io.ReadAll(resp.Body)

// POST请求
resp, err := http.Post(
    "https://example.com",
    "application/json",
    bytes.NewBuffer(jsonData),
)
```

### 自定义请求

```go
req, err := http.NewRequest("GET", "https://example.com", nil)
if err != nil {
    log.Fatal(err)
}

// 设置请求头
req.Header.Set("Authorization", "Bearer token")
req.Header.Set("Content-Type", "application/json")

// 发送请求
client := &http.Client{}
resp, err := client.Do(req)
```

### 带超时的客户端

```go
client := &http.Client{
    Timeout: 30 * time.Second,
    Transport: &http.Transport{
        DialContext: (&net.Dialer{
            Timeout:   30 * time.Second,
            KeepAlive: 30 * time.Second,
        }).DialContext,
        MaxIdleConns:          100,
        IdleConnTimeout:       90 * time.Second,
        TLSHandshakeTimeout:   10 * time.Second,
        ExpectContinueTimeout: 1 * time.Second,
    },
}
```

---

## 请求处理

### 请求信息

```go
func handler(w http.ResponseWriter, r *http.Request) {
    // 请求方法
    method := r.Method  // GET, POST, PUT, DELETE, etc.
    
    // URL信息
    scheme := r.URL.Scheme
    host := r.URL.Host
    path := r.URL.Path
    query := r.URL.Query()
    
    // 请求头
    contentType := r.Header.Get("Content-Type")
    userAgent := r.Header.Get("User-Agent")
    
    // 请求体
    body, _ := io.ReadAll(r.Body)
    
    // 表单数据
    r.ParseForm()
    username := r.FormValue("username")
    password := r.FormValue("password")
}
```

### JSON请求

```go
type User struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}

func handler(w http.ResponseWriter, r *http.Request) {
    var user User
    if err := json.NewDecoder(r.Body).Decode(&user); err != nil {
        http.Error(w, err.Error(), http.StatusBadRequest)
        return
    }
    fmt.Printf("Received: %+v\n", user)
}
```

### 文件上传

```go
func uploadHandler(w http.ResponseWriter, r *http.Request) {
    // 限制大小
    r.ParseMultipartForm(10 << 20) // 10MB
    
    file, handler, err := r.FormFile("file")
    if err != nil {
        http.Error(w, err.Error(), http.StatusBadRequest)
        return
    }
    defer file.Close()
    
    // 保存文件
    dst, _ := os.Create("./uploads/" + handler.Filename)
    defer dst.Close()
    io.Copy(dst, file)
}
```

---

## 响应构建

### 响应类型

```go
// 文本响应
w.Header().Set("Content-Type", "text/plain")
w.Write([]byte("Hello, World!"))

// HTML响应
w.Header().Set("Content-Type", "text/html")
w.Write([]byte("<h1>Hello, World!</h1>"))

// JSON响应
w.Header().Set("Content-Type", "application/json")
json.NewEncoder(w).Encode(map[string]string{"message": "success"})

// 文件响应
http.ServeFile(w, r, "./static/index.html")

// 文件下载
w.Header().Set("Content-Disposition", "attachment; filename=file.txt")
http.ServeFile(w, r, "./files/file.txt")
```

### 状态码

```go
// 成功响应
w.WriteHeader(http.StatusOK)          // 200
w.WriteHeader(http.StatusCreated)     // 201

// 重定向
w.WriteHeader(http.StatusMovedPermanently) // 301
w.Header().Set("Location", "/new-url")

// 客户端错误
http.Error(w, "Bad Request", http.StatusBadRequest)      // 400
http.Error(w, "Unauthorized", http.StatusUnauthorized)    // 401
http.Error(w, "Not Found", http.StatusNotFound)           // 404

// 服务器错误
http.Error(w, "Internal Server Error", http.StatusInternalServerError) // 500
```

### 响应写入器

```go
// 使用http.Error
http.Error(w, "error message", http.StatusBadRequest)

// 使用fmt.Fprintf
fmt.Fprintf(w, "Hello, %s!", name)

// 使用json.Encoder
json.NewEncoder(w).Encode(data)

// 使用模板
tmpl.Execute(w, data)
```

---

## Cookie与Session

### Cookie操作

```go
// 设置Cookie
http.SetCookie(w, &http.Cookie{
    Name:     "session_id",
    Value:    "abc123",
    Path:     "/",
    Domain:   "example.com",
    MaxAge:   3600,
    Secure:   true,
    HttpOnly: true,
    SameSite: http.SameSiteStrictMode,
})

// 读取Cookie
cookie, err := r.Cookie("session_id")
if err != nil {
    // Cookie不存在
}

// 读取所有Cookie
for _, cookie := range r.Cookies() {
    fmt.Printf("%s: %s\n", cookie.Name, cookie.Value)
}

// 删除Cookie
http.SetCookie(w, &http.Cookie{
    Name:   "session_id",
    MaxAge: -1,
})
```

### Session管理

```go
type Session struct {
    ID        string
    UserID    string
    CreatedAt time.Time
    ExpiresAt time.Time
}

type SessionManager struct {
    sessions map[string]*Session
    mu       sync.RWMutex
}

func NewSessionManager() *SessionManager {
    return &SessionManager{
        sessions: make(map[string]*Session),
    }
}

func (sm *SessionManager) Create(userID string) *Session {
    session := &Session{
        ID:        uuid.New().String(),
        UserID:    userID,
        CreatedAt: time.Now(),
        ExpiresAt: time.Now().Add(24 * time.Hour),
    }
    sm.mu.Lock()
    sm.sessions[session.ID] = session
    sm.mu.Unlock()
    return session
}

func (sm *SessionManager) Get(id string) (*Session, bool) {
    sm.mu.RLock()
    defer sm.mu.RUnlock()
    session, ok := sm.sessions[id]
    return session, ok
}

func (sm *SessionManager) Delete(id string) {
    sm.mu.Lock()
    delete(sm.sessions, id)
    sm.mu.Unlock()
}
```

---

## HTTPS与TLS

### HTTPS服务器

```go
// 使用证书文件
err := http.ListenAndServeTLS(
    ":443",
    "server.crt",
    "server.key",
    nil,
)

// 自定义配置
server := &http.Server{
    Addr: ":443",
    TLSConfig: &tls.Config{
        MinVersion: tls.VersionTLS12,
        CipherSuites: []uint16{
            tls.TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,
            tls.TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,
        },
    },
}
server.ListenAndServeTLS("server.crt", "server.key")
```

### 自签名证书

```bash
# 生成私钥
openssl genrsa -out server.key 2048

# 生成证书
openssl req -new -x509 -sha256 -key server.key -out server.crt -days 365
```

---

## 学习清单

- [ ] 掌握HTTP服务端开发
- [ ] 掌握HTTP客户端使用
- [ ] 掌握请求解析方法
- [ ] 掌握响应构建方式
- [ ] 掌握Cookie和Session
- [ ] 掌握HTTPS配置

---

## 参考资料

- [net/http包文档](https://pkg.go.dev/net/http)
- [Go Web编程](https://github.com/astaxie/build-web-application-with-golang)
