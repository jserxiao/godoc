# 分布式追踪

> 微服务架构中的分布式追踪系统

---

## 目录

- [追踪概念](#追踪概念)
- [OpenTelemetry](#opentelemetry)
- [Jaeger](#jaeger)
- [最佳实践](#最佳实践)

---

## 追踪概念

### 什么是分布式追踪

分布式追踪用于追踪请求在多个服务间的调用链路，帮助：
- 诊断性能问题
- 定位错误来源
- 理解系统行为

### 核心概念

```
Trace（追踪）
├── Span A（服务A）
│   ├── Span B（服务B）
│   └── Span C（服务C）
│       └── Span D（服务D）
```

- **Trace**：一个请求的完整调用链
- **Span**：一个操作单元
- **Context**：追踪上下文，包含TraceID、SpanID等

---

## OpenTelemetry

### 安装

```bash
go get go.opentelemetry.io/otel
go get go.opentelemetry.io/otel/trace
go get go.opentelemetry.io/otel/exporters/jaeger
```

### 初始化Tracer

```go
import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/jaeger"
    "go.opentelemetry.io/otel/sdk/resource"
    tracesdk "go.opentelemetry.io/otel/sdk/trace"
    semconv "go.opentelemetry.io/otel/semconv/v1.10.0"
)

func InitTracer(serviceName, jaegerURL string) (func(context.Context) error, error) {
    exporter, err := jaeger.New(jaeger.WithCollectorEndpoint(jaeger.WithEndpoint(jaegerURL)))
    if err != nil {
        return nil, err
    }
    
    tp := tracesdk.NewTracerProvider(
        tracesdk.WithBatcher(exporter),
        tracesdk.WithResource(resource.NewWithAttributes(
            semconv.SchemaURL,
            semconv.ServiceNameKey.String(serviceName),
        )),
    )
    
    otel.SetTracerProvider(tp)
    
    return tp.Shutdown, nil
}
```

### 创建Span

```go
func ProcessOrder(ctx context.Context, orderID string) error {
    tracer := otel.Tracer("order-service")
    
    ctx, span := tracer.Start(ctx, "ProcessOrder",
        trace.WithAttributes(
            attribute.String("order.id", orderID),
        ),
    )
    defer span.End()
    
    // 调用其他服务
    user, err := getUser(ctx, order.UserID)
    if err != nil {
        span.RecordError(err)
        span.SetStatus(codes.Error, err.Error())
        return err
    }
    
    // 处理订单
    // ...
    
    span.SetStatus(codes.Ok, "success")
    return nil
}

func getUser(ctx context.Context, userID string) (*User, error) {
    tracer := otel.Tracer("order-service")
    
    ctx, span := tracer.Start(ctx, "getUser")
    defer span.End()
    
    span.SetAttributes(attribute.String("user.id", userID))
    
    // HTTP调用
    req, _ := http.NewRequestWithContext(ctx, "GET", "http://user-service/users/"+userID, nil)
    // ...
    
    return user, nil
}
```

### HTTP中间件

```go
import (
    "go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp"
)

func main() {
    // 初始化tracer
    shutdown, _ := InitTracer("my-service", "http://localhost:14268/api/traces")
    defer shutdown(context.Background())
    
    // 使用中间件
    handler := otelhttp.NewHandler(http.HandlerFunc(myHandler), "myHandler")
    http.Handle("/", handler)
    
    http.ListenAndServe(":8080", nil)
}
```

### gRPC拦截器

```go
import (
    "go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc"
)

func main() {
    // 服务端
    s := grpc.NewServer(
        grpc.UnaryInterceptor(otelgrpc.UnaryServerInterceptor()),
    )
    
    // 客户端
    conn, _ := grpc.Dial("localhost:50051",
        grpc.WithUnaryInterceptor(otelgrpc.UnaryClientInterceptor()),
    )
}
```

---

## Jaeger

### 安装与启动

```bash
# 使用Docker启动
docker run -d --name jaeger \
    -p 6831:6831/udp \
    -p 16686:16686 \
    jaegertracing/all-in-one:latest

# 访问UI
open http://localhost:16686
```

### 配置

```go
import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/jaeger"
    "go.opentelemetry.io/otel/sdk/trace"
)

func InitJaeger(serviceName string) (*trace.TracerProvider, error) {
    exporter, err := jaeger.New(jaeger.WithCollectorEndpoint(
        jaeger.WithEndpoint("http://localhost:14268/api/traces"),
    ))
    if err != nil {
        return nil, err
    }
    
    tp := trace.NewTracerProvider(
        trace.WithBatcher(exporter),
    )
    
    otel.SetTracerProvider(tp)
    
    return tp, nil
}
```

### 查看追踪

1. 打开 Jaeger UI: http://localhost:16686
2. 选择服务
3. 查看追踪详情
4. 分析调用链和耗时

---

## 最佳实践

### Span命名

```go
// 好的命名
span := tracer.Start(ctx, "database/query")
span := tracer.Start(ctx, "http/request")
span := tracer.Start(ctx, "cache/get")

// 不好的命名
span := tracer.Start(ctx, "query")
span := tracer.Start(ctx, "handle")
```

### 添加属性

```go
span.SetAttributes(
    attribute.String("user.id", userID),
    attribute.Int("order.amount", amount),
    attribute.String("http.method", "GET"),
    attribute.String("http.url", url),
)
```

### 记录事件

```go
span.AddEvent("cache-miss", trace.WithAttributes(
    attribute.String("key", key),
))

span.AddEvent("retry", trace.WithAttributes(
    attribute.Int("attempt", attempt),
))
```

### 错误处理

```go
if err != nil {
    span.RecordError(err)
    span.SetStatus(codes.Error, err.Error())
    return err
}
```

### 采样策略

```go
// 采样率配置
tp := tracesdk.NewTracerProvider(
    tracesdk.WithSampler(tracesdk.TraceIDRatioBased(0.1)), // 10%采样
    tracesdk.WithBatcher(exporter),
)

// 始终采样（开发环境）
tp := tracesdk.NewTracerProvider(
    tracesdk.WithSampler(tracesdk.AlwaysSample()),
    tracesdk.WithBatcher(exporter),
)
```

---

## 学习清单

- [ ] 理解分布式追踪的概念
- [ ] 掌握OpenTelemetry的使用
- [ ] 掌握Jaeger的部署和使用
- [ ] 理解追踪最佳实践

---

## 参考资料

- [OpenTelemetry文档](https://opentelemetry.io/docs/)
- [Jaeger文档](https://www.jaegertracing.io/docs/)
