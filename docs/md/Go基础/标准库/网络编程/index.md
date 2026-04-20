# 网络编程

> Go语言的网络编程：net、net/http等包详解

---

## 网络编程概述

**网络编程** 是现代应用开发的核心技能。Go 语言的 `net` 包提供了可移植的网络 I/O 接口，包括 TCP、UDP、HTTP 等协议支持。

### 网络协议栈图解

```
┌─────────────────────────────────────────────────────────────────┐
│                    网络协议栈模型                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                    应用层 (Application)                  │  │
│   │   ┌───────────┐ ┌───────────┐ ┌───────────┐            │  │
│   │   │ HTTP/HTTPS │ │ WebSocket │ │   RPC     │            │  │
│   │   │ net/http  │ │ gorilla   │ │  net/rpc  │            │  │
│   │   └───────────┘ └───────────┘ └───────────┘            │  │
│   └───────────────────────────┬─────────────────────────────┘  │
│                               │                                 │
│   ┌───────────────────────────▼─────────────────────────────┐  │
│   │                    传输层 (Transport)                    │  │
│   │   ┌─────────────────┐     ┌─────────────────┐          │  │
│   │   │      TCP        │     │      UDP        │          │  │
│   │   │  可靠、有序、连接 │     │ 无连接、快速    │          │  │
│   │   │  net.Listen()   │     │ net.ListenUDP() │          │  │
│   │   └─────────────────┘     └─────────────────┘          │  │
│   └───────────────────────────┬─────────────────────────────┘  │
│                               │                                 │
│   ┌───────────────────────────▼─────────────────────────────┐  │
│   │                    网络层 (Network)                      │  │
│   │   ┌─────────────────┐     ┌─────────────────┐          │  │
│   │   │      IPv4       │     │      IPv6       │          │  │
│   │   │  192.168.1.1    │     │  ::1            │          │  │
│   │   └─────────────────┘     └─────────────────┘          │  │
│   └───────────────────────────┬─────────────────────────────┘  │
│                               │                                 │
│   ┌───────────────────────────▼─────────────────────────────┐  │
│   │                    链路层 (Link)                         │  │
│   │                   以太网、WiFi、...                       │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### TCP 连接建立流程

```
┌─────────────────────────────────────────────────────────────────┐
│                    TCP 三次握手                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   客户端                                    服务端              │
│   ┌────────┐                              ┌────────┐          │
│   │ CLOSED │                              │ LISTEN │          │
│   └───┬────┘                              └───┬────┘          │
│       │                                       │               │
│       │  ──────── SYN ─────────────────────► │               │
│       │         (seq=x)                       │               │
│       │                                       │               │
│       │  ◄─────── SYN+ACK ───────────────     │               │
│       │         (seq=y, ack=x+1)              │               │
│       │                                       │               │
│       │  ──────── ACK ─────────────────────► │               │
│       │         (ack=y+1)                     │               │
│       │                                       │               │
│   ┌───┴────┐                              ┌───┴────┐          │
│   │ESTABLISH│                             │ESTABLISH│          │
│   └────────┘                              └────────┘          │
│                                                                 │
│   Go 代码对应：                                                 │
│   客户端: net.Dial("tcp", addr)                                │
│   服务端: listener.Accept()                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### HTTP 请求响应流程

```
┌─────────────────────────────────────────────────────────────────┐
│                    HTTP 请求响应模型                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   客户端                                    服务端              │
│   ┌────────────────┐                     ┌────────────────┐   │
│   │                │                     │                │   │
│   │  http.Get()    │                     │ http.HandleFunc│   │
│   │  http.Post()   │                     │                │   │
│   │                │                     │                │   │
│   └───────┬────────┘                     └───────┬────────┘   │
│           │                                      │            │
│           │  ┌────────────────────────────┐     │            │
│           │  │     HTTP Request           │     │            │
│           │  │  GET /api/users HTTP/1.1   │     │            │
│           │  │  Host: example.com         │     │            │
│           │  │  Content-Type: application │     │            │
│           │  │  Authorization: Bearer ... │     │            │
│           │  └────────────────────────────┘     │            │
│           │ ──────────────────────────────────► │            │
│           │                                      │            │
│           │  ◄──────────────────────────────────│            │
│           │  ┌────────────────────────────┐     │            │
│           │  │     HTTP Response          │     │            │
│           │  │  HTTP/1.1 200 OK           │     │            │
│           │  │  Content-Type: application │     │            │
│           │  │  {"users": [...]}          │     │            │
│           │  └────────────────────────────┘     │            │
│           │                                      │            │
│   ┌───────▼────────┐                     ┌───────▼────────┐   │
│   │  resp.Body     │                     │  w.Write()     │   │
│   │  json.Decode   │                     │  json.Encode   │   │
│   └────────────────┘                     └────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 目录

- [TCP编程](#tcp编程)
- [UDP编程](#udp编程)
- [HTTP客户端](#http客户端)
- [HTTP服务端](#http服务端)
- [URL处理](#url处理)
- [WebSocket](#websocket)
- [实战案例](#实战案例)

---

## TCP编程

### TCP服务端

```go
import (
    "net"
    "fmt"
)

func startTCPServer(port string) error {
    // 监听端口
    listener, err := net.Listen("tcp", ":"+port)
    if err != nil {
        return err
    }
    defer listener.Close()
    
    fmt.Printf("TCP服务器启动: %s\n", port)
    
    for {
        // 接受连接
        conn, err := listener.Accept()
        if err != nil {
            fmt.Println("Accept error:", err)
            continue
        }
        
        // 处理连接
        go handleTCPConnection(conn)
    }
}

func handleTCPConnection(conn net.Conn) {
    defer conn.Close()
    
    addr := conn.RemoteAddr().String()
    fmt.Printf("客户端连接: %s\n", addr)
    
    buf := make([]byte, 1024)
    for {
        n, err := conn.Read(buf)
        if err != nil {
            fmt.Println("Read error:", err)
            return
        }
        
        // 回显
        conn.Write(buf[:n])
    }
}
```

### TCP客户端

```go
func tcpClient(address string) error {
    // 连接服务器
    conn, err := net.Dial("tcp", address)
    if err != nil {
        return err
    }
    defer conn.Close()
    
    // 发送数据
    conn.Write([]byte("Hello Server"))
    
    // 接收响应
    buf := make([]byte, 1024)
    n, err := conn.Read(buf)
    if err != nil {
        return err
    }
    
    fmt.Printf("响应: %s\n", string(buf[:n]))
    return nil
}
```

### TCP超时设置

```go
func dialWithTimeout(address string, timeout time.Duration) (net.Conn, error) {
    conn, err := net.DialTimeout("tcp", address, timeout)
    if err != nil {
        return nil, err
    }
    
    // 设置读写超时
    conn.SetDeadline(time.Now().Add(timeout))
    
    return conn, nil
}

// 设置keepalive
func setKeepAlive(conn *net.TCPConn) error {
    conn.SetKeepAlive(true)
    conn.SetKeepAlivePeriod(30 * time.Second)
    conn.SetNoDelay(true)  // 禁用Nagle算法
    return nil
}
```

---

## UDP编程

### UDP服务端

```go
func startUDPServer(port string) error {
    // 监听UDP端口
    addr, _ := net.ResolveUDPAddr("udp", ":"+port)
    conn, err := net.ListenUDP("udp", addr)
    if err != nil {
        return err
    }
    defer conn.Close()
    
    fmt.Printf("UDP服务器启动: %s\n", port)
    
    buf := make([]byte, 1024)
    for {
        n, remoteAddr, err := conn.ReadFromUDP(buf)
        if err != nil {
            fmt.Println("Read error:", err)
            continue
        }
        
        fmt.Printf("收到来自 %s: %s\n", remoteAddr, string(buf[:n]))
        
        // 回复
        conn.WriteToUDP(buf[:n], remoteAddr)
    }
}
```

### UDP客户端

```go
func udpClient(address string) error {
    // 解析地址
    addr, err := net.ResolveUDPAddr("udp", address)
    if err != nil {
        return err
    }
    
    // 创建UDP连接
    conn, err := net.DialUDP("udp", nil, addr)
    if err != nil {
        return err
    }
    defer conn.Close()
    
    // 发送数据
    conn.Write([]byte("Hello UDP Server"))
    
    // 接收响应
    buf := make([]byte, 1024)
    n, err := conn.Read(buf)
    if err != nil {
        return err
    }
    
    fmt.Printf("响应: %s\n", string(buf[:n]))
    return nil
}
```

---

## HTTP客户端

### 基本请求

```go
import (
    "net/http"
    "io"
)

// GET请求
resp, err := http.Get("https://example.com")
if err != nil {
    log.Fatal(err)
}
defer resp.Body.Close()

body, _ := io.ReadAll(resp.Body)
fmt.Println(string(body))

// POST请求
resp, err := http.Post(
    "https://example.com/api",
    "application/json",
    bytes.NewBuffer(jsonData),
)
```

### 自定义请求

```go
// 创建请求
req, err := http.NewRequest("GET", "https://example.com", nil)
if err != nil {
    log.Fatal(err)
}

// 设置请求头
req.Header.Set("Authorization", "Bearer token")
req.Header.Set("Content-Type", "application/json")
req.Header.Set("User-Agent", "MyClient/1.0")

// 设置Cookie
req.AddCookie(&http.Cookie{
    Name:  "session",
    Value: "abc123",
})

// 发送请求
client := &http.Client{}
resp, err := client.Do(req)
```

### 高级配置

```go
// 带超时的客户端
client := &http.Client{
    Timeout: 30 * time.Second,
}

// 自定义Transport
client := &http.Client{
    Transport: &http.Transport{
        DialContext: (&net.Dialer{
            Timeout:   30 * time.Second,
            KeepAlive: 30 * time.Second,
        }).DialContext,
        MaxIdleConns:          100,
        MaxIdleConnsPerHost:   10,
        IdleConnTimeout:       90 * time.Second,
        TLSHandshakeTimeout:   10 * time.Second,
        ResponseHeaderTimeout: 10 * time.Second,
        ExpectContinueTimeout: 1 * time.Second,
    },
}

// 代理设置
client := &http.Client{
    Transport: &http.Transport{
        Proxy: http.ProxyURL(proxyURL),
    },
}

// 跳过TLS验证（仅测试用）
client := &http.Client{
    Transport: &http.Transport{
        TLSClientConfig: &tls.Config{
            InsecureSkipVerify: true,
        },
    },
}
```

### 带Context的请求

```go
func fetchWithTimeout(url string, timeout time.Duration) ([]byte, error) {
    ctx, cancel := context.WithTimeout(context.Background(), timeout)
    defer cancel()
    
    req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
    if err != nil {
        return nil, err
    }
    
    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()
    
    return io.ReadAll(resp.Body)
}
```

---

## HTTP服务端

### 基本服务器

```go
// 简单服务器
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "Hello, %s!", r.URL.Path)
})

http.ListenAndServe(":8080", nil)

// 使用ServeMux
mux := http.NewServeMux()
mux.HandleFunc("/", homeHandler)
mux.HandleFunc("/api", apiHandler)
mux.Handle("/static/", http.StripPrefix("/static/", http.FileServer(http.Dir("./static"))))

http.ListenAndServe(":8080", mux)
```

### 请求处理

```go
func handler(w http.ResponseWriter, r *http.Request) {
    // 请求方法
    method := r.Method
    
    // URL信息
    path := r.URL.Path
    query := r.URL.Query()
    fragment := r.URL.Fragment
    
    // 请求头
    contentType := r.Header.Get("Content-Type")
    userAgent := r.Header.Get("User-Agent")
    
    // Cookie
    cookie, err := r.Cookie("session")
    cookies := r.Cookies()
    
    // 请求体
    body, _ := io.ReadAll(r.Body)
    
    // 表单数据
    r.ParseForm()
    username := r.FormValue("username")
    password := r.FormValue("password")
    
    // JSON数据
    var data MyData
    json.NewDecoder(r.Body).Decode(&data)
    
    // 文件上传
    file, header, err := r.FormFile("file")
    
    // 客户端信息
    remoteAddr := r.RemoteAddr
    host := r.Host
}
```

### 响应构建

```go
// 文本响应
w.Header().Set("Content-Type", "text/plain")
w.Write([]byte("Hello"))

// JSON响应
w.Header().Set("Content-Type", "application/json")
json.NewEncoder(w).Encode(data)

// 状态码
w.WriteHeader(http.StatusOK)
w.WriteHeader(http.StatusNotFound)

// 错误响应
http.Error(w, "Bad Request", http.StatusBadRequest)

// 重定向
http.Redirect(w, r, "/new", http.StatusFound)

// 文件响应
http.ServeFile(w, r, "./static/index.html")

// 文件下载
w.Header().Set("Content-Disposition", "attachment; filename=file.txt")
http.ServeFile(w, r, "./files/file.txt")
```

### 中间件

```go
// 日志中间件
func loggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    })
}

// 认证中间件
func authMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        token := r.Header.Get("Authorization")
        if token == "" {
            http.Error(w, "Unauthorized", http.StatusUnauthorized)
            return
        }
        next.ServeHTTP(w, r)
    })
}

// 使用中间件
mux := http.NewServeMux()
mux.HandleFunc("/", handler)

handler := loggingMiddleware(authMiddleware(mux))
http.ListenAndServe(":8080", handler)
```

### 优雅关闭

```go
func startServer() {
    server := &http.Server{
        Addr:    ":8080",
        Handler: mux,
    }
    
    // 启动服务器
    go func() {
        if err := server.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatal(err)
        }
    }()
    
    // 等待中断信号
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit
    
    // 优雅关闭
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    
    if err := server.Shutdown(ctx); err != nil {
        log.Fatal("Server shutdown:", err)
    }
    log.Println("Server stopped")
}
```

---

## URL处理

### URL解析

```go
import "net/url"

// 解析URL
u, err := url.Parse("https://example.com/path?a=1&b=2#fragment")

fmt.Println(u.Scheme)   // https
fmt.Println(u.Host)     // example.com
fmt.Println(u.Path)     // /path
fmt.Println(u.RawQuery) // a=1&b=2
fmt.Println(u.Fragment) // fragment

// 查询参数
query := u.Query()
fmt.Println(query.Get("a"))  // "1"

// 解析RequestURI
u, err := url.ParseRequestURI("/path?a=1&b=2")
```

### URL构建

```go
// 构建URL
u := &url.URL{
    Scheme:   "https",
    Host:     "example.com",
    Path:     "/api/users",
    RawQuery: "page=1&limit=10",
}
fmt.Println(u.String())  // https://example.com/api/users?page=1&limit=10

// 构建查询参数
params := url.Values{}
params.Set("page", "1")
params.Set("limit", "10")
params.Add("tag", "go")
params.Add("tag", "web")

u.RawQuery = params.Encode()
// page=1&limit=10&tag=go&tag=web
```

### URL编码

```go
// Path编码
encoded := url.PathEscape("hello world")
// "hello%20world"

decoded, _ := url.PathUnescape("hello%20world")
// "hello world"

// Query编码
encoded := url.QueryEscape("hello world&a=1")
// "hello+world%26a%3D1"

decoded, _ := url.QueryUnescape("hello+world")
// "hello world"
```

---

## WebSocket

### 使用gorilla/websocket

```go
import "github.com/gorilla/websocket"

var upgrader = websocket.Upgrader{
    ReadBufferSize:  1024,
    WriteBufferSize: 1024,
}

func wsHandler(w http.ResponseWriter, r *http.Request) {
    // 升级HTTP连接
    conn, err := upgrader.Upgrade(w, r, nil)
    if err != nil {
        log.Println("Upgrade error:", err)
        return
    }
    defer conn.Close()
    
    for {
        // 读取消息
        messageType, message, err := conn.ReadMessage()
        if err != nil {
            log.Println("Read error:", err)
            break
        }
        
        log.Printf("Received: %s", message)
        
        // 发送消息
        err = conn.WriteMessage(messageType, message)
        if err != nil {
            log.Println("Write error:", err)
            break
        }
    }
}
```

### WebSocket客户端

```go
func wsClient(url string) error {
    conn, _, err := websocket.DefaultDialer.Dial(url, nil)
    if err != nil {
        return err
    }
    defer conn.Close()
    
    // 发送消息
    err = conn.WriteMessage(websocket.TextMessage, []byte("Hello"))
    if err != nil {
        return err
    }
    
    // 读取消息
    _, message, err := conn.ReadMessage()
    if err != nil {
        return err
    }
    
    fmt.Printf("Received: %s\n", message)
    return nil
}
```

---

## 实战案例

### HTTP客户端封装

```go
type HTTPClient struct {
    client *http.Client
    baseURL string
}

func NewHTTPClient(baseURL string, timeout time.Duration) *HTTPClient {
    return &HTTPClient{
        client: &http.Client{
            Timeout: timeout,
        },
        baseURL: baseURL,
    }
}

func (c *HTTPClient) Get(path string, result interface{}) error {
    resp, err := c.client.Get(c.baseURL + path)
    if err != nil {
        return err
    }
    defer resp.Body.Close()
    
    if resp.StatusCode != http.StatusOK {
        return fmt.Errorf("HTTP error: %d", resp.StatusCode)
    }
    
    return json.NewDecoder(resp.Body).Decode(result)
}

func (c *HTTPClient) Post(path string, data, result interface{}) error {
    body, _ := json.Marshal(data)
    
    resp, err := c.client.Post(
        c.baseURL+path,
        "application/json",
        bytes.NewReader(body),
    )
    if err != nil {
        return err
    }
    defer resp.Body.Close()
    
    return json.NewDecoder(resp.Body).Decode(result)
}
```

### 简单HTTP路由

```go
type Router struct {
    routes map[string]http.HandlerFunc
}

func NewRouter() *Router {
    return &Router{
        routes: make(map[string]http.HandlerFunc),
    }
}

func (r *Router) GET(path string, handler http.HandlerFunc) {
    r.routes["GET:"+path] = handler
}

func (r *Router) POST(path string, handler http.HandlerFunc) {
    r.routes["POST:"+path] = handler
}

func (r *Router) ServeHTTP(w http.ResponseWriter, req *http.Request) {
    key := req.Method + ":" + req.URL.Path
    if handler, ok := r.routes[key]; ok {
        handler(w, req)
        return
    }
    http.NotFound(w, req)
}
```

---

## 学习清单

- [ ] 掌握TCP服务端和客户端编程
- [ ] 掌握UDP编程
- [ ] 掌握HTTP客户端使用
- [ ] 掌握HTTP服务端开发
- [ ] 掌握中间件模式
- [ ] 掌握URL处理
- [ ] 了解WebSocket编程

---

## 参考资料

- [net包文档](https://pkg.go.dev/net)
- [net/http包文档](https://pkg.go.dev/net/http)
- [gorilla/websocket](https://github.com/gorilla/websocket)
- [Go Web编程](https://github.com/astaxie/build-web-application-with-golang)
