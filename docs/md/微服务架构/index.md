# 微服务架构

> 本章节介绍Go语言的微服务架构开发

---

## 目录

- [17.1 微服务概念](#171-微服务概念)
- [17.2 gRPC](#172-grpc)
- [17.3 服务发现](#173-服务发现)
- [17.4 配置中心](#174-配置中心)
- [17.5 消息队列](#175-消息队列)
- [17.6 分布式追踪](#176-分布式追踪)
- [17.7 服务网关](#177-服务网关)
- [17.8 服务治理](#178-服务治理)
- [17.9 容器化部署](#179-容器化部署)

---

## 17.1 微服务概念

### 学习清单

- [ ] 微服务架构概述
- [ ] 单体架构 vs 微服务架构
- [ ] 服务拆分原则
- [ ] 分布式系统挑战
- [ ] CAP理论
- [ ] BASE理论
- [ ] 最终一致性

### 微服务 vs 单体

| 特性 | 单体架构 | 微服务架构 |
|------|----------|------------|
| 部署 | 整体部署 | 独立部署 |
| 扩展 | 整体扩展 | 按需扩展 |
| 技术栈 | 统一 | 可多样化 |
| 复杂度 | 简单 | 复杂 |
| 运维 | 简单 | 复杂 |

### CAP理论

- **Consistency（一致性）**
- **Availability（可用性）**
- **Partition Tolerance（分区容错性）**

只能同时满足其中两项。

---

## 17.2 gRPC

### 学习清单

- [ ] gRPC概念
- [ ] Protocol Buffers
- [ ] Protobuf定义（.proto文件）
- [ ] protoc编译器
- [ ] protoc-gen-go插件
- [ ] 服务定义
- [ ] 客户端与服务端
- [ ] 一元RPC
- [ ] 服务端流式RPC
- [ ] 客户端流式RPC
- [ ] 双向流式RPC
- [ ] 拦截器（Interceptor）
- [ ] gRPC错误处理
- [ ] gRPC超时控制
- [ ] gRPC负载均衡
- [ ] gRPC健康检查
- [ ] gRPC认证（TLS、Token）

### Protobuf定义

```protobuf
// hello.proto
syntax = "proto3";

package hello;

option go_package = "./pb";

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply) {}
  rpc SayHelloStream (HelloRequest) returns (stream HelloReply) {}
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

### gRPC服务端

```go
type server struct {
    pb.UnimplementedGreeterServer
}

func (s *server) SayHello(ctx context.Context, req *pb.HelloRequest) (*pb.HelloReply, error) {
    return &pb.HelloReply{Message: "Hello " + req.Name}, nil
}

func main() {
    lis, _ := net.Listen("tcp", ":50051")
    s := grpc.NewServer()
    pb.RegisterGreeterServer(s, &server{})
    s.Serve(lis)
}
```

### gRPC客户端

```go
conn, _ := grpc.Dial("localhost:50051", grpc.WithTransportCredentials(insecure.NewCredentials()))
defer conn.Close()

client := pb.NewGreeterClient(conn)
reply, _ := client.SayHello(context.Background(), &pb.HelloRequest{Name: "World"})
fmt.Println(reply.Message)
```

---

## 17.3 服务发现

### 学习清单

- [ ] 服务发现问题
- [ ] 客户端发现模式
- [ ] 服务端发现模式
- [ ] Consul
- [ ] Consul服务注册与发现
- [ ] Consul KV存储
- [ ] etcd
- [ ] etcd服务注册
- [ ] etcd分布式锁
- [ ] Nacos
- [ ] Zookeeper

### Consul服务注册

```go
// 注册服务
client, _ := api.NewClient(api.DefaultConfig())
registration := &api.AgentServiceRegistration{
    Name: "my-service",
    Port: 8080,
    Check: &api.AgentServiceCheck{
        HTTP:     "http://localhost:8080/health",
        Interval: "10s",
    },
}
client.Agent().ServiceRegister(registration)

// 发现服务
services, _ := client.Agent().Services()
for _, service := range services {
    fmt.Println(service.Address, service.Port)
}
```

---

## 17.4 配置中心

### 学习清单

- [ ] 配置中心概念
- [ ] Viper配置库
- [ ] Viper多格式支持
- [ ] Viper热加载
- [ ] Consul配置
- [ ] etcd配置
- [ ] Apollo
- [ ] Nacos配置

### Viper配置

```go
viper.SetConfigName("config")
viper.SetConfigType("yaml")
viper.AddConfigPath(".")
viper.ReadInConfig()

// 读取配置
viper.GetString("database.host")
viper.GetInt("database.port")

// 环境变量
viper.AutomaticEnv()
viper.BindEnv("database.password", "DB_PASSWORD")

// 热加载
viper.WatchConfig()
viper.OnConfigChange(func(e fsnotify.Event) {
    fmt.Println("Config changed:", e.Name)
})
```

---

## 17.5 消息队列

### 学习清单

- [ ] 消息队列概述
- [ ] RabbitMQ
- [ ] RabbitMQ交换机类型
- [ ] RabbitMQ消息确认
- [ ] Kafka
- [ ] Kafka生产者
- [ ] Kafka消费者
- [ ] Kafka消费者组
- [ ] NATS
- [ ] NATS JetStream
- [ ] Redis消息队列

### RabbitMQ

```go
// 连接
conn, _ := amqp.Dial("amqp://guest:guest@localhost:5672/")
ch, _ := conn.Channel()

// 声明队列
q, _ := ch.QueueDeclare("hello", false, false, false, false, nil)

// 发送消息
ch.Publish("", q.Name, false, false, amqp.Publishing{
    ContentType: "text/plain",
    Body:        []byte("Hello"),
})

// 消费消息
msgs, _ := ch.Consume(q.Name, "", true, false, false, false, nil)
for msg := range msgs {
    fmt.Println(string(msg.Body))
}
```

### Kafka

```go
// 生产者
writer := &kafka.Writer{
    Addr:     kafka.TCP("localhost:9092"),
    Topic:    "my-topic",
    Balancer: &kafka.LeastBytes{},
}
writer.WriteMessages(context.Background(), kafka.KeyValue{
    Key:   []byte("key"),
    Value: []byte("value"),
})

// 消费者
reader := kafka.NewReader(kafka.ReaderConfig{
    Brokers: []string{"localhost:9092"},
    Topic:   "my-topic",
    GroupID: "my-group",
})
for {
    msg, _ := reader.ReadMessage(context.Background())
    fmt.Println(string(msg.Value))
}
```

---

## 17.6 分布式追踪

### 学习清单

- [ ] 分布式追踪概念
- [ ] OpenTelemetry
- [ ] Trace、Span概念
- [ ] Jaeger
- [ ] Jaeger集成
- [ ] Zipkin
- [ ] SkyWalking

### OpenTelemetry + Jaeger

```go
// 初始化
exp, _ := jaeger.New(jaeger.WithCollectorEndpoint(jaeger.WithEndpoint("http://localhost:14268/api/traces")))
tp := tracesdk.NewTracerProvider(
    tracesdk.WithBatcher(exp),
    tracesdk.WithResource(resource.NewWithAttributes(semconv.SchemaURL)),
)
otel.SetTracerProvider(tp)

// 使用
tracer := otel.Tracer("my-service")
ctx, span := tracer.Start(context.Background(), "operation")
defer span.End()
```

---

## 17.7 服务网关

### 学习清单

- [ ] API网关概念
- [ ] 网关功能（路由、限流、鉴权）
- [ ] Kong
- [ ] Traefik
- [ ] APISIX
- [ ] 自建网关

### API网关功能

- 路由转发
- 负载均衡
- 限流熔断
- 认证鉴权
- 日志监控
- 协议转换

---

## 17.8 服务治理

### 学习清单

- [ ] 服务熔断
- [ ] 服务降级
- [ ] 服务限流
- [ ] 负载均衡
- [ ] 重试机制
- [ ] hystrix-go
- [ ] sentinel-golang
- [ ] kratos

### 熔断器

```go
// hystrix-go
hystrix.ConfigureCommand("my_command", hystrix.CommandConfig{
    Timeout:               1000,
    MaxConcurrentRequests: 100,
    ErrorPercentThreshold: 25,
})

hystrix.Go("my_command", func() error {
    // 业务逻辑
    return nil
}, func(err error) error {
    // 降级逻辑
    return nil
})
```

---

## 17.9 容器化部署

### 学习清单

- [ ] Docker基础
- [ ] Dockerfile编写
- [ ] 多阶段构建
- [ ] Docker Compose
- [ ] Docker镜像优化
- [ ] Kubernetes基础
- [ ] Pod、Service、Deployment
- [ ] ConfigMap、Secret
- [ ] Helm包管理
- [ ] Service Mesh
- [ ] Istio

### Dockerfile

```dockerfile
# 多阶段构建
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o main .

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/main .
EXPOSE 8080
CMD ["./main"]
```

### Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-app:latest
        ports:
        - containerPort: 8080
```

---

## 参考资料

- [gRPC官方文档](https://grpc.io/docs/)
- [Consul文档](https://www.consul.io/docs)
- [Kafka文档](https://kafka.apache.org/documentation/)
- [Kubernetes文档](https://kubernetes.io/docs/)
