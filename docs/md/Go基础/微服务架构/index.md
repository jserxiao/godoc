# 微服务架构

> Go语言微服务架构设计与实践

---

## 目录

- [17.1 服务发现](./服务发现/index.md)
- [17.2 通信机制](./通信机制/index.md)
- [17.3 分布式追踪](./分布式追踪/index.md)

---

## 模块概览

微服务架构是一种将应用拆分为多个小型服务的架构风格。

### 核心概念

```
微服务架构
├── 服务发现
│   ├── Consul
│   ├── Etcd
│   └── Nacos
├── 通信机制
│   ├── REST API
│   ├── gRPC
│   └── 消息队列
└── 分布式追踪
    ├── Jaeger
    ├── Zipkin
    └── OpenTelemetry
```

### 学习目标

- 理解微服务架构概念
- 掌握服务发现机制
- 掌握服务间通信
- 掌握分布式追踪

---

## 快速参考

### gRPC服务

```go
// 定义proto
service UserService {
    rpc GetUser(GetUserRequest) returns (User);
}

// 实现服务
func (s *server) GetUser(ctx context.Context, req *GetUserRequest) (*User, error) {
    return &User{Id: req.Id, Name: "Alice"}, nil
}
```

### Consul服务注册

```go
client := consul.NewClient(consul.DefaultConfig())
client.Agent().ServiceRegister(&consul.AgentServiceRegistration{
    Name: "user-service",
    Port: 8080,
})
```

---

## 参考资料

- 《微服务设计》
- [gRPC官方文档](https://grpc.io/docs/)
- [Consul文档](https://developer.hashicorp.com/consul/docs)
