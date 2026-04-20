# 微服务架构

> Go语言微服务架构设计与实践
>
> **什么是微服务？** 微服务是一种架构风格，将大型应用拆分为多个小型、独立的服务。每个服务专注于一个业务功能，可以独立部署、独立扩展。想象一个电商平台：用户服务、订单服务、商品服务、支付服务各自独立运行，通过网络通信协作。这与传统的"单体应用"（所有功能在一个程序里）形成对比。
>
> **为什么 Go 适合微服务？** Go 是微服务的首选语言之一：1) 编译快、启动快，适合容器化部署；2) 内存占用小，单实例成本低；3) 内置 HTTP/gRPC 支持；4) 强类型保证接口一致性。很多云原生项目（Docker、Kubernetes、etcd）都用 Go 开发。

---

## 目录

- [17.1 服务发现](./服务发现/index.md)
- [17.2 通信机制](./通信机制/index.md)
- [17.3 分布式追踪](./分布式追踪/index.md)

---

## 模块概览

微服务架构是一种将应用拆分为多个小型服务的架构风格，每个服务独立部署、独立扩展，通过轻量级通信机制协作。

### 核心概念

```
微服务架构
├── 服务发现
│   ├── 客户端发现
│   ├── 服务端发现
│   ├── Consul/Etcd/Nacos
│   └── 健康检查
├── 通信机制
│   ├── REST API
│   ├── gRPC
│   ├── GraphQL
│   └── 消息队列
├── 分布式追踪
│   ├── OpenTelemetry
│   ├── Jaeger/Zipkin
│   └── 链路分析
├── 服务治理
│   ├── 负载均衡
│   ├── 熔断降级
│   ├── 限流控制
│   └── 重试策略
└── 可观测性
    ├── 日志收集
    ├── 指标监控
    └── 链路追踪
```

### 学习目标

- 理解微服务架构设计原则
- 掌握服务发现机制实现
- 掌握服务间通信方式
- 掌握分布式追踪系统
- 了解服务治理最佳实践

---

## 快速参考

### gRPC服务完整示例

```go
// user.proto
syntax = "proto3";
package user;
option go_package = "./pb";

service UserService {
    rpc GetUser(GetUserRequest) returns (User);
    rpc CreateUser(CreateUserRequest) returns (User);
    rpc ListUsers(ListUsersRequest) returns (stream User);
}

message GetUserRequest { int32 id = 1; }
message CreateUserRequest {
    string name = 1;
    string email = 2;
}
message ListUsersRequest {
    int32 page = 1;
    int32 page_size = 2;
}
message User {
    int32 id = 1;
    string name = 2;
    string email = 3;
}
```

```go
// 服务端实现
package main

import (
    "context"
    "net"
    "google.golang.org/grpc"
    pb "path/to/pb"
)

type server struct {
    pb.UnimplementedUserServiceServer
    users map[int32]*pb.User
}

func (s *server) GetUser(ctx context.Context, req *pb.GetUserRequest) (*pb.User, error) {
    user, ok := s.users[req.Id]
    if !ok {
        return nil, status.Errorf(codes.NotFound, "user not found")
    }
    return user, nil
}

func (s *server) CreateUser(ctx context.Context, req *pb.CreateUserRequest) (*pb.User, error) {
    id := int32(len(s.users) + 1)
    user := &pb.User{Id: id, Name: req.Name, Email: req.Email}
    s.users[id] = user
    return user, nil
}

func main() {
    lis, _ := net.Listen("tcp", ":50051")
    s := grpc.NewServer()
    pb.RegisterUserServiceServer(s, &server{users: make(map[int32]*pb.User)})
    s.Serve(lis)
}
```

### Consul服务注册与发现

```go
package main

import (
    "fmt"
    "github.com/hashicorp/consul/api"
)

type ServiceRegistry struct {
    client *api.Client
}

func NewServiceRegistry(addr string) (*ServiceRegistry, error) {
    config := api.DefaultConfig()
    config.Address = addr
    client, err := api.NewClient(config)
    if err != nil {
        return nil, err
    }
    return &ServiceRegistry{client: client}, nil
}

// Register 注册服务
func (r *ServiceRegistry) Register(name, id, addr string, port int) error {
    return r.client.Agent().ServiceRegister(&api.AgentServiceRegistration{
        ID:      id,
        Name:    name,
        Address: addr,
        Port:    port,
        Check: &api.AgentServiceCheck{
            HTTP:                           fmt.Sprintf("http://%s:%d/health", addr, port),
            Interval:                       "10s",
            Timeout:                        "5s",
            DeregisterCriticalServiceAfter: "30s",
        },
    })
}

// Discover 发现服务
func (r *ServiceRegistry) Discover(name string) ([]string, error) {
    services, _, err := r.client.Health().Service(name, "", true, nil)
    if err != nil {
        return nil, err
    }
    
    var addrs []string
    for _, s := range services {
        addrs = append(addrs, fmt.Sprintf("%s:%d", s.Service.Address, s.Service.Port))
    }
    return addrs, nil
}

// 使用示例
func main() {
    registry, _ := NewServiceRegistry("localhost:8500")
    
    // 注册服务
    registry.Register("user-service", "user-1", "192.168.1.100", 8080)
    
    // 发现服务
    addrs, _ := registry.Discover("user-service")
    fmt.Println("Available instances:", addrs)
}
```

### 负载均衡实现

```go
package loadbalancer

import (
    "math/rand"
    "sync"
    "sync/atomic"
)

// LoadBalancer 负载均衡器接口
type LoadBalancer interface {
    Select(instances []string) string
}

// RoundRobin 轮询负载均衡
type RoundRobin struct {
    counter uint64
}

func (lb *RoundRobin) Select(instances []string) string {
    if len(instances) == 0 {
        return ""
    }
    idx := atomic.AddUint64(&lb.counter, 1) - 1
    return instances[idx%uint64(len(instances))]
}

// Random 随机负载均衡
type Random struct{}

func (lb *Random) Select(instances []string) string {
    if len(instances) == 0 {
        return ""
    }
    return instances[rand.Intn(len(instances))]
}

// WeightedRoundRobin 加权轮询
type WeightedRoundRobin struct {
    mu      sync.Mutex
    weights map[string]int
    current map[string]int
}

func NewWeightedRoundRobin(weights map[string]int) *WeightedRoundRobin {
    return &WeightedRoundRobin{
        weights: weights,
        current: make(map[string]int),
    }
}

func (lb *WeightedRoundRobin) Select(instances []string) string {
    lb.mu.Lock()
    defer lb.mu.Unlock()
    
    var selected string
    maxWeight := -1
    
    for _, instance := range instances {
        weight := lb.weights[instance]
        current := lb.current[instance]
        current += weight
        
        if current > maxWeight {
            maxWeight = current
            selected = instance
        }
        
        lb.current[instance] = current
    }
    
    // 减少选中实例的当前权重
    if selected != "" {
        totalWeight := 0
        for _, w := range lb.weights {
            totalWeight += w
        }
        lb.current[selected] -= totalWeight
    }
    
    return selected
}
```

### 熔断器实现

```go
package circuitbreaker

import (
    "errors"
    "sync"
    "time"
)

type State int

const (
    StateClosed State = iota
    StateOpen
    StateHalfOpen
)

type CircuitBreaker struct {
    mu              sync.Mutex
    state           State
    failures        int
    successCount    int
    failureCount    int
    failureThreshold int
    successThreshold int
    timeout         time.Duration
    lastFailureTime time.Time
}

func NewCircuitBreaker(failureThreshold, successThreshold int, timeout time.Duration) *CircuitBreaker {
    return &CircuitBreaker{
        state:            StateClosed,
        failureThreshold: failureThreshold,
        successThreshold: successThreshold,
        timeout:          timeout,
    }
}

func (cb *CircuitBreaker) Call(fn func() error) error {
    cb.mu.Lock()
    
    // 检查状态
    switch cb.state {
    case StateOpen:
        if time.Since(cb.lastFailureTime) > cb.timeout {
            cb.state = StateHalfOpen
            cb.successCount = 0
        } else {
            cb.mu.Unlock()
            return errors.New("circuit breaker is open")
        }
    }
    
    cb.mu.Unlock()
    
    // 执行函数
    err := fn()
    
    cb.mu.Lock()
    defer cb.mu.Unlock()
    
    if err != nil {
        cb.onFailure()
        return err
    }
    
    cb.onSuccess()
    return nil
}

func (cb *CircuitBreaker) onSuccess() {
    switch cb.state {
    case StateClosed:
        cb.failureCount = 0
    case StateHalfOpen:
        cb.successCount++
        if cb.successCount >= cb.successThreshold {
            cb.state = StateClosed
            cb.failureCount = 0
        }
    }
}

func (cb *CircuitBreaker) onFailure() {
    cb.lastFailureTime = time.Now()
    
    switch cb.state {
    case StateClosed:
        cb.failureCount++
        if cb.failureCount >= cb.failureThreshold {
            cb.state = StateOpen
        }
    case StateHalfOpen:
        cb.state = StateOpen
    }
}

// 使用示例
func main() {
    cb := NewCircuitBreaker(5, 3, 10*time.Second)
    
    err := cb.Call(func() error {
        // 调用外部服务
        return callExternalService()
    })
    
    if err != nil {
        fmt.Println("Error:", err)
    }
}
```

### 限流器实现

```go
package ratelimiter

import (
    "sync"
    "time"
)

// TokenBucket 令牌桶限流
type TokenBucket struct {
    mu         sync.Mutex
    capacity   int       // 桶容量
    tokens     int       // 当前令牌数
    rate       int       // 令牌产生速率（个/秒）
    lastUpdate time.Time // 上次更新时间
}

func NewTokenBucket(capacity, rate int) *TokenBucket {
    return &TokenBucket{
        capacity:   capacity,
        tokens:     capacity,
        rate:       rate,
        lastUpdate: time.Now(),
    }
}

func (tb *TokenBucket) Allow() bool {
    tb.mu.Lock()
    defer tb.mu.Unlock()
    
    // 计算新增令牌
    now := time.Now()
    elapsed := now.Sub(tb.lastUpdate).Seconds()
    newTokens := int(elapsed * float64(tb.rate))
    
    // 更新令牌数
    if newTokens > 0 {
        tb.tokens = min(tb.capacity, tb.tokens+newTokens)
        tb.lastUpdate = now
    }
    
    // 检查是否允许
    if tb.tokens > 0 {
        tb.tokens--
        return true
    }
    return false
}

// SlidingWindow 滑动窗口限流
type SlidingWindow struct {
    mu        sync.Mutex
    limit     int           // 窗口内最大请求数
    window    time.Duration // 窗口大小
    requests  []time.Time   // 请求时间记录
}

func NewSlidingWindow(limit int, window time.Duration) *SlidingWindow {
    return &SlidingWindow{
        limit:    limit,
        window:   window,
        requests: make([]time.Time, 0),
    }
}

func (sw *SlidingWindow) Allow() bool {
    sw.mu.Lock()
    defer sw.mu.Unlock()
    
    now := time.Now()
    cutoff := now.Add(-sw.window)
    
    // 移除过期的请求记录
    valid := make([]time.Time, 0)
    for _, t := range sw.requests {
        if t.After(cutoff) {
            valid = append(valid, t)
        }
    }
    sw.requests = valid
    
    // 检查是否允许
    if len(sw.requests) < sw.limit {
        sw.requests = append(sw.requests, now)
        return true
    }
    return false
}

// 使用示例
func main() {
    // 令牌桶：100容量，每秒补充10个令牌
    tb := NewTokenBucket(100, 10)
    
    // 滑动窗口：每秒最多100个请求
    sw := NewSlidingWindow(100, time.Second)
    
    for i := 0; i < 200; i++ {
        if tb.Allow() {
            fmt.Println("Request allowed")
        } else {
            fmt.Println("Request denied")
        }
    }
}
```

### HTTP客户端封装（含重试、超时、熔断）

```go
package httpclient

import (
    "context"
    "net/http"
    "time"
)

type RetryConfig struct {
    MaxAttempts int
    WaitTime    time.Duration
    MaxWaitTime time.Duration
}

type Client struct {
    client       *http.Client
    retry        *RetryConfig
    circuitBreaker *CircuitBreaker
    rateLimiter  *TokenBucket
}

func NewClient(opts ...Option) *Client {
    c := &Client{
        client: &http.Client{
            Timeout: 30 * time.Second,
        },
        retry: &RetryConfig{
            MaxAttempts: 3,
            WaitTime:    100 * time.Millisecond,
            MaxWaitTime: 1 * time.Second,
        },
    }
    
    for _, opt := range opts {
        opt(c)
    }
    
    return c
}

type Option func(*Client)

func WithTimeout(timeout time.Duration) Option {
    return func(c *Client) {
        c.client.Timeout = timeout
    }
}

func WithRetry(maxAttempts int, waitTime time.Duration) Option {
    return func(c *Client) {
        c.retry = &RetryConfig{
            MaxAttempts: maxAttempts,
            WaitTime:    waitTime,
        }
    }
}

func WithCircuitBreaker(failureThreshold int, timeout time.Duration) Option {
    return func(c *Client) {
        c.circuitBreaker = NewCircuitBreaker(failureThreshold, 3, timeout)
    }
}

func WithRateLimiter(capacity, rate int) Option {
    return func(c *Client) {
        c.rateLimiter = NewTokenBucket(capacity, rate)
    }
}

func (c *Client) Do(req *http.Request) (*http.Response, error) {
    // 限流检查
    if c.rateLimiter != nil && !c.rateLimiter.Allow() {
        return nil, errors.New("rate limit exceeded")
    }
    
    // 熔断检查
    if c.circuitBreaker != nil {
        return c.doWithCircuitBreaker(req)
    }
    
    return c.doWithRetry(req)
}

func (c *Client) doWithCircuitBreaker(req *http.Request) (*http.Response, error) {
    var resp *http.Response
    var err error
    
    err = c.circuitBreaker.Call(func() error {
        resp, err = c.doWithRetry(req)
        return err
    })
    
    return resp, err
}

func (c *Client) doWithRetry(req *http.Request) (*http.Response, error) {
    var lastErr error
    var resp *http.Response
    
    for i := 0; i < c.retry.MaxAttempts; i++ {
        resp, lastErr = c.client.Do(req)
        
        if lastErr == nil && resp.StatusCode < 500 {
            return resp, nil
        }
        
        if resp != nil {
            resp.Body.Close()
        }
        
        // 等待后重试
        time.Sleep(c.retry.WaitTime * time.Duration(i+1))
    }
    
    return nil, lastErr
}

// 使用示例
func main() {
    client := NewClient(
        WithTimeout(10*time.Second),
        WithRetry(3, 100*time.Millisecond),
        WithCircuitBreaker(5, 10*time.Second),
        WithRateLimiter(100, 10),
    )
    
    req, _ := http.NewRequest("GET", "http://example.com/api", nil)
    resp, err := client.Do(req)
    // ...
}
```

---

## 微服务架构模式

```
┌─────────────────────────────────────────────────────────────────┐
│                     微服务架构核心模式                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                │
│  服务发现模式                                                   │
│  ├── 客户端发现：客户端直接查询注册中心                         │
│  └── 服务端发现：通过负载均衡器/网关                           │
│                                                                │
│  通信模式                                                       │
│  ├── 同步通信：REST、gRPC、GraphQL                             │
│  └── 异步通信：消息队列、事件驱动                               │
│                                                                │
│  数据管理模式                                                   │
│  ├── 每服务独有数据库                                          │
│  ├── 共享数据库（反模式）                                      │
│  └── CQRS（命令查询职责分离）                                  │
│                                                                │
│  弹性模式                                                       │
│  ├── 熔断器（Circuit Breaker）                                 │
│  ├── 舱壁隔离（Bulkhead）                                      │
│  ├── 限流（Rate Limiting）                                     │
│  └── 降级（Fallback）                                          │
│                                                                │
│  可观测性模式                                                   │
│  ├── 日志聚合（ELK、Loki）                                     │
│  ├── 指标监控（Prometheus）                                    │
│  └── 分布式追踪（Jaeger、Zipkin）                              │
│                                                                │
└─────────────────────────────────────────────────────────────────┘
```

---

## 参考资料

- 《微服务设计》
- 《构建微服务》
- [gRPC官方文档](https://grpc.io/docs/)
- [Consul文档](https://developer.hashicorp.com/consul/docs)
- [OpenTelemetry文档](https://opentelemetry.io/docs/)
- [微服务模式](https://microservices.io/patterns/)
