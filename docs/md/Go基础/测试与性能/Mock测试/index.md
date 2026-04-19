# Mock测试

> Go语言Mock测试技术

---

## 目录

- [接口Mock](#接口mock)
- [gomock](#gomock)
- [ testify/mock](#testify-mock)
- [HTTP Mock](#http-mock)

---

## 接口Mock

### 手动Mock

```go
// 定义接口
type UserRepository interface {
    FindByID(id int) (*User, error)
    Save(user *User) error
}

// 真实实现
type DBRepository struct {
    db *sql.DB
}

func (r *DBRepository) FindByID(id int) (*User, error) {
    // 数据库查询
}

// Mock实现
type MockRepository struct {
    users map[int]*User
    err   error
}

func (m *MockRepository) FindByID(id int) (*User, error) {
    if m.err != nil {
        return nil, m.err
    }
    return m.users[id], nil
}

func (m *MockRepository) Save(user *User) error {
    m.users[user.ID] = user
    return m.err
}

// 测试
func TestUserService_GetUser(t *testing.T) {
    mock := &MockRepository{
        users: map[int]*User{
            1: {ID: 1, Name: "Alice"},
        },
    }
    
    svc := NewUserService(mock)
    user, err := svc.GetUser(1)
    
    if err != nil {
        t.Errorf("unexpected error: %v", err)
    }
    if user.Name != "Alice" {
        t.Errorf("got %s, want Alice", user.Name)
    }
}
```

---

## gomock

### 安装

```bash
go install github.com/golang/mock/mockgen@latest
```

### 生成Mock

```go
//go:generate mockgen -source=repository.go -destination=mock_repository.go

type UserRepository interface {
    FindByID(id int) (*User, error)
    Save(user *User) error
}
```

### 使用Mock

```go
import (
    "github.com/golang/mock/gomock"
    "testing"
)

func TestUserService_GetUser(t *testing.T) {
    ctrl := gomock.NewController(t)
    defer ctrl.Finish()
    
    mockRepo := NewMockUserRepository(ctrl)
    
    // 设置期望
    mockRepo.EXPECT().
        FindByID(1).
        Return(&User{ID: 1, Name: "Alice"}, nil)
    
    svc := NewUserService(mockRepo)
    user, err := svc.GetUser(1)
    
    if err != nil || user.Name != "Alice" {
        t.Errorf("unexpected result")
    }
}
```

### 匹配器

```go
// 任意参数
mockRepo.EXPECT().
    FindByID(gomock.Any()).
    Return(&User{}, nil)

// 自定义匹配
mockRepo.EXPECT().
    Save(gomock.Cond(func(x interface{}) bool {
        user := x.(*User)
        return user.Name != ""
    })).
    Return(nil)

// 调用次数
mockRepo.EXPECT().
    FindByID(1).
    Times(2)  // 期望调用2次

mockRepo.EXPECT().
    FindByID(2).
    Return(nil, errors.New("not found"))
```

---

## testify/mock

### 安装

```bash
go get github.com/stretchr/testify
```

### 使用

```go
import (
    "github.com/stretchr/testify/mock"
    "github.com/stretchr/testify/assert"
)

type MockRepository struct {
    mock.Mock
}

func (m *MockRepository) FindByID(id int) (*User, error) {
    args := m.Called(id)
    return args.Get(0).(*User), args.Error(1)
}

func TestUserService_GetUser(t *testing.T) {
    mockRepo := new(MockRepository)
    
    // 设置期望
    mockRepo.On("FindByID", 1).Return(&User{ID: 1, Name: "Alice"}, nil)
    
    svc := NewUserService(mockRepo)
    user, err := svc.GetUser(1)
    
    assert.NoError(t, err)
    assert.Equal(t, "Alice", user.Name)
    mockRepo.AssertExpectations(t)
}
```

---

## HTTP Mock

### httptest

```go
import "net/http/httptest"

func TestHTTPHandler(t *testing.T) {
    req := httptest.NewRequest("GET", "/users/1", nil)
    w := httptest.NewRecorder()
    
    handler := GetUserHandler()
    handler.ServeHTTP(w, req)
    
    if w.Code != http.StatusOK {
        t.Errorf("got status %d, want %d", w.Code, http.StatusOK)
    }
}
```

### Mock HTTP服务器

```go
func TestAPIClient(t *testing.T) {
    // 创建测试服务器
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
        w.Write([]byte(`{"id": 1, "name": "Alice"}`))
    }))
    defer server.Close()
    
    // 使用测试服务器URL
    client := NewAPIClient(server.URL)
    user, err := client.GetUser(1)
    
    if err != nil || user.Name != "Alice" {
        t.Errorf("unexpected result")
    }
}
```

---

## 学习清单

- [ ] 掌握手动Mock
- [ ] 掌握gomock使用
- [ ] 掌握testify/mock
- [ ] 掌握HTTP Mock

---

## 参考资料

- [gomock](https://github.com/golang/mock)
- [testify](https://github.com/stretchr/testify)
- [httptest包](https://pkg.go.dev/net/http/httptest)
