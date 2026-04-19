# 通信机制

> 微服务之间的通信方式：REST、gRPC、消息队列

---

## 目录

- [REST API](#rest-api)
- [gRPC](#grpc)
- [消息队列](#消息队列)

---

## REST API

### HTTP客户端调用

```go
import (
    "bytes"
    "encoding/json"
    "net/http"
)

type User struct {
    ID   int    `json:"id"`
    Name string `json:"name"`
}

func GetUser(id int) (*User, error) {
    resp, err := http.Get(fmt.Sprintf("http://user-service/users/%d", id))
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()
    
    var user User
    if err := json.NewDecoder(resp.Body).Decode(&user); err != nil {
        return nil, err
    }
    
    return &user, nil
}

func CreateUser(user *User) error {
    data, _ := json.Marshal(user)
    resp, err := http.Post(
        "http://user-service/users",
        "application/json",
        bytes.NewBuffer(data),
    )
    if err != nil {
        return err
    }
    defer resp.Body.Close()
    
    return nil
}
```

### 使用retrofit风格的客户端

```go
// 使用resty库
import "github.com/go-resty/resty/v2"

type UserServiceClient struct {
    client *resty.Client
    baseURL string
}

func NewUserServiceClient(baseURL string) *UserServiceClient {
    return &UserServiceClient{
        client:  resty.New(),
        baseURL: baseURL,
    }
}

func (c *UserServiceClient) GetUser(id int) (*User, error) {
    var user User
    _, err := c.client.R().
        SetResult(&user).
        Get(fmt.Sprintf("%s/users/%d", c.baseURL, id))
    return &user, err
}
```

---

## gRPC

### 安装protoc

```bash
# 安装protoc
brew install protobuf

# 安装Go插件
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
```

### 定义Proto

```protobuf
// user.proto
syntax = "proto3";
package user;
option go_package = "./pb";

service UserService {
    rpc GetUser(GetUserRequest) returns (User);
    rpc CreateUser(CreateUserRequest) returns (User);
    rpc ListUsers(ListUsersRequest) returns (stream User);
}

message GetUserRequest {
    int32 id = 1;
}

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

### 生成代码

```bash
protoc --go_out=. --go-grpc_out=. user.proto
```

### 服务端实现

```go
import (
    "google.golang.org/grpc"
    pb "path/to/pb"
)

type server struct {
    pb.UnimplementedUserServiceServer
}

func (s *server) GetUser(ctx context.Context, req *pb.GetUserRequest) (*pb.User, error) {
    // 从数据库获取用户
    user, err := getUserFromDB(req.Id)
    if err != nil {
        return nil, status.Errorf(codes.NotFound, "user not found")
    }
    return &pb.User{Id: user.ID, Name: user.Name}, nil
}

func (s *server) CreateUser(ctx context.Context, req *pb.CreateUserRequest) (*pb.User, error) {
    user := &User{Name: req.Name, Email: req.Email}
    if err := saveUser(user); err != nil {
        return nil, status.Errorf(codes.Internal, "failed to create user")
    }
    return &pb.User{Id: int32(user.ID), Name: user.Name}, nil
}

func (s *server) ListUsers(req *pb.ListUsersRequest, stream pb.UserService_ListUsersServer) error {
    users := getUsers(req.Page, req.PageSize)
    for _, user := range users {
        if err := stream.Send(&pb.User{Id: int32(user.ID), Name: user.Name}); err != nil {
            return err
        }
    }
    return nil
}

func main() {
    lis, _ := net.Listen("tcp", ":50051")
    s := grpc.NewServer()
    pb.RegisterUserServiceServer(s, &server{})
    s.Serve(lis)
}
```

### 客户端调用

```go
import (
    "google.golang.org/grpc"
    "google.golang.org/grpc/credentials/insecure"
    pb "path/to/pb"
)

func main() {
    conn, _ := grpc.Dial("localhost:50051", grpc.WithTransportCredentials(insecure.NewCredentials()))
    defer conn.Close()
    
    client := pb.NewUserServiceClient(conn)
    
    // 一元调用
    user, _ := client.GetUser(context.Background(), &pb.GetUserRequest{Id: 1})
    fmt.Printf("User: %+v\n", user)
    
    // 服务端流
    stream, _ := client.ListUsers(context.Background(), &pb.ListUsersRequest{Page: 1, PageSize: 10})
    for {
        user, err := stream.Recv()
        if err == io.EOF {
            break
        }
        fmt.Printf("User: %+v\n", user)
    }
}
```

---

## 消息队列

### RabbitMQ

```go
import amqp "github.com/rabbitmq/amqp091-go"

// 生产者
func Publish(queueName string, message string) error {
    conn, _ := amqp.Dial("amqp://guest:guest@localhost:5672/")
    defer conn.Close()
    
    ch, _ := conn.Channel()
    defer ch.Close()
    
    q, _ := ch.QueueDeclare(
        queueName, // name
        false,     // durable
        false,     // autoDelete
        false,     // exclusive
        false,     // noWait
        nil,       // args
    )
    
    ch.PublishWithContext(context.Background(),
        "",     // exchange
        q.Name, // routing key
        false,  // mandatory
        false,  // immediate
        amqp.Publishing{
            ContentType: "text/plain",
            Body:        []byte(message),
        },
    )
    
    return nil
}

// 消费者
func Consume(queueName string) {
    conn, _ := amqp.Dial("amqp://guest:guest@localhost:5672/")
    defer conn.Close()
    
    ch, _ := conn.Channel()
    defer ch.Close()
    
    q, _ := ch.QueueDeclare(queueName, false, false, false, false, nil)
    
    msgs, _ := ch.Consume(q.Name, "", true, false, false, false, nil)
    
    for msg := range msgs {
        fmt.Printf("Received: %s\n", msg.Body)
    }
}
```

### Kafka

```go
import "github.com/IBM/sarama"

// 生产者
func Produce(topic string, message string) error {
    config := sarama.NewConfig()
    config.Producer.RequiredAcks = sarama.WaitForAll
    config.Producer.Retry.Max = 5
    
    producer, _ := sarama.NewSyncProducer([]string{"localhost:9092"}, config)
    defer producer.Close()
    
    msg := &sarama.ProducerMessage{
        Topic: topic,
        Value: sarama.StringEncoder(message),
    }
    
    _, _, err := producer.SendMessage(msg)
    return err
}

// 消费者
func Consume(topic string, groupID string) {
    config := sarama.NewConfig()
    config.Consumer.Group.Rebalance.Strategy = sarama.BalanceStrategyRoundRobin
    
    consumer, _ := sarama.NewConsumerGroup([]string{"localhost:9092"}, groupID, config)
    
    handler := &ConsumerHandler{}
    for {
        consumer.Consume(context.Background(), []string{topic}, handler)
    }
}

type ConsumerHandler struct{}

func (h *ConsumerHandler) ConsumeClaim(session sarama.ConsumerGroupSession, claim sarama.ConsumerGroupClaim) error {
    for msg := range claim.Messages() {
        fmt.Printf("Message: %s\n", string(msg.Value))
        session.MarkMessage(msg, "")
    }
    return nil
}
```

---

## 学习清单

- [ ] 掌握REST API调用
- [ ] 掌握gRPC的使用
- [ ] 掌握消息队列的基本使用
- [ ] 理解不同通信方式的适用场景

---

## 参考资料

- [gRPC文档](https://grpc.io/docs/)
- [RabbitMQ Go教程](https://rabbitmq.com/tutorials/tutorial-one-go.html)
- [Kafka Go客户端](https://github.com/IBM/sarama)
