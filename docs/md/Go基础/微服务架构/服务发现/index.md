# 服务发现

> 微服务架构中的服务注册与发现机制

---

## 目录

- [服务发现概念](#服务发现概念)
- [Consul](#consul)
- [Etcd](#etcd)
- [Nacos](#nacos)

---

## 服务发现概念

### 什么是服务发现

服务发现是微服务架构中的核心组件，用于：
- 服务注册：服务启动时注册自己
- 服务发现：客户端查找可用服务实例
- 健康检查：监控服务可用性

### 工作模式

```
┌─────────────┐     注册     ┌─────────────┐
│  Service A  │────────────→│   Registry  │
└─────────────┘             └─────────────┘
                                  ↑
┌─────────────┐     发现          │
│  Client     │───────────────────┘
└─────────────┘
```

---

## Consul

### 安装与启动

```bash
# 安装Consul
brew install consul

# 启动开发模式
consul agent -dev

# 访问UI
open http://localhost:8500
```

### 服务注册

```go
import "github.com/hashicorp/consul/api"

func RegisterService() error {
    config := api.DefaultConfig()
    config.Address = "localhost:8500"
    client, err := api.NewClient(config)
    if err != nil {
        return err
    }
    
    registration := &api.AgentServiceRegistration{
        ID:      "user-service-1",
        Name:    "user-service",
        Port:    8080,
        Address: "192.168.1.100",
        Check: &api.AgentServiceCheck{
            HTTP:     "http://192.168.1.100:8080/health",
            Interval: "10s",
            Timeout:  "5s",
        },
    }
    
    return client.Agent().ServiceRegister(registration)
}
```

### 服务发现

```go
func DiscoverService(serviceName string) (string, error) {
    config := api.DefaultConfig()
    client, _ := api.NewClient(config)
    
    services, _, err := client.Health().Service(serviceName, "", true, nil)
    if err != nil {
        return "", err
    }
    
    if len(services) == 0 {
        return "", errors.New("no services found")
    }
    
    // 简单负载均衡：随机选择
    service := services[rand.Intn(len(services))]
    return fmt.Sprintf("%s:%d", service.Service.Address, service.Service.Port), nil
}
```

### 健康检查

```go
// HTTP健康检查
Check: &api.AgentServiceCheck{
    HTTP:                           "http://localhost:8080/health",
    Interval:                       "10s",
    Timeout:                        "5s",
    DeregisterCriticalServiceAfter: "30s",
}

// gRPC健康检查
Check: &api.AgentServiceCheck{
    GRPC:     "localhost:50051",
    Interval: "10s",
}

// TTL健康检查
Check: &api.AgentServiceCheck{
    TTL: "30s",
}
```

---

## Etcd

### 安装与启动

```bash
# 安装etcd
brew install etcd

# 启动
etcd

# 使用etcdctl
etcdctl put /services/user-service/1 '{"address":"localhost:8080"}'
etcdctl get /services/user-service/1
```

### 服务注册

```go
import (
    "context"
    clientv3 "go.etcd.io/etcd/client/v3"
)

func RegisterService() error {
    cli, err := clientv3.New(clientv3.Config{
        Endpoints: []string{"localhost:2379"},
    })
    if err != nil {
        return err
    }
    defer cli.Close()
    
    key := "/services/user-service/1"
    value := `{"address":"localhost:8080"}`
    
    // 创建租约（10秒过期）
    lease, _ := cli.Grant(context.Background(), 10)
    
    // 注册服务
    cli.Put(context.Background(), key, value, clientv3.WithLease(lease.ID))
    
    // 保持租约
    ch, _ := cli.KeepAlive(context.Background(), lease.ID)
    go func() {
        for range ch {}
    }()
    
    return nil
}
```

### 服务发现

```go
func DiscoverService(serviceName string) ([]string, error) {
    cli, _ := clientv3.New(clientv3.Config{
        Endpoints: []string{"localhost:2379"},
    })
    defer cli.Close()
    
    resp, err := cli.Get(context.Background(), "/services/"+serviceName+"/", 
        clientv3.WithPrefix())
    if err != nil {
        return nil, err
    }
    
    var addresses []string
    for _, kv := range resp.Kvs {
        var service map[string]string
        json.Unmarshal(kv.Value, &service)
        addresses = append(addresses, service["address"])
    }
    
    return addresses, nil
}
```

---

## Nacos

### 安装与启动

```bash
# 下载并启动Nacos
sh startup.sh -m standalone

# 访问控制台
open http://localhost:8848/nacos
```

### 服务注册

```go
import "github.com/nacos-group/nacos-sdk-go/clients"

func RegisterService() error {
    client, err := clients.NewNamingClient(
        vo.NacosClientParam{
            ServerConfigs: []constant.ServerConfig{
                {IpAddr: "127.0.0.1", Port: 8848},
            },
        },
    )
    if err != nil {
        return err
    }
    
    return client.RegisterInstance(vo.RegisterInstanceParam{
        Ip:          "192.168.1.100",
        Port:        8080,
        ServiceName: "user-service",
        Weight:      10,
        Enable:      true,
        Healthy:     true,
    })
}
```

### 服务发现

```go
func DiscoverService(serviceName string) ([]vo.Instance, error) {
    client, _ := clients.NewNamingClient(
        vo.NacosClientParam{
            ServerConfigs: []constant.ServerConfig{
                {IpAddr: "127.0.0.1", Port: 8848},
            },
        },
    )
    
    instances, err := client.SelectInstances(vo.SelectInstancesParam{
        ServiceName: serviceName,
        HealthyOnly: true,
    })
    
    return instances, err
}
```

---

## 学习清单

- [ ] 理解服务发现的概念
- [ ] 掌握Consul的使用
- [ ] 掌握Etcd的使用
- [ ] 了解Nacos的使用

---

## 参考资料

- [Consul文档](https://developer.hashicorp.com/consul/docs)
- [Etcd文档](https://etcd.io/docs/)
- [Nacos文档](https://nacos.io/zh-cn/docs/quick-start.html)
