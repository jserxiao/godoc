# 单元测试

> Go语言的单元测试框架和最佳实践
>
> **什么是单元测试？** 单元测试是对程序最小可测试单元（通常是函数或方法）的验证。好的单元测试能让你快速发现代码错误，也能作为代码的"活文档"——告诉别人这个函数应该怎么用、预期输出是什么。
>
> **Go 测试的特点：** Go 内置测试框架，无需引入第三方库。测试文件以 `_test.go` 结尾，测试函数以 `Test` 开头。Go 没有断言库（如 assert.Equal），而是用普通的 if 判断 + `t.Error` 报错。这可能看起来啰嗦，但让测试逻辑更清晰，也避免了"断言库学习成本"。

---

## 目录

- [测试函数](#测试函数)
- [表驱动测试](#表驱动测试)
- [测试覆盖率](#测试覆盖率)
- [子测试](#子测试)
- [Mock技术](#mock技术)
- [Example测试](#example测试)

---

## 测试函数

### 基本语法

```go
// 文件名: xxx_test.go
// 函数名: TestXxx
// 参数: t *testing.T

package mypackage

import "testing"

func TestAdd(t *testing.T) {
    result := Add(1, 2)
    if result != 3 {
        t.Errorf("Add(1, 2) = %d; want 3", result)
    }
}
```

### 测试方法

```go
// 报告错误（继续执行）
t.Errorf("got %d, want %d", got, want)

// 报告错误并停止
t.Fatalf("fatal error: %v", err)

// 跳过测试
t.Skip("skipping test")

// 记录日志
t.Log("information")
t.Logf("value: %d", value)
```

### 运行测试

```bash
# 运行当前包测试
go test

# 显示详细输出
go test -v

# 运行指定测试
go test -run TestAdd

# 运行匹配正则的测试
go test -run "TestAdd|TestSub"

# 运行所有包的测试
go test ./...
```

---

## 表驱动测试

### 基本模式

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positive", 1, 2, 3},
        {"negative", -1, -2, -3},
        {"zero", 0, 0, 0},
        {"mixed", 1, -1, 0},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Add(tt.a, tt.b)
            if result != tt.expected {
                t.Errorf("Add(%d, %d) = %d; want %d", 
                    tt.a, tt.b, result, tt.expected)
            }
        })
    }
}
```

### 带错误返回

```go
func TestDivide(t *testing.T) {
    tests := []struct {
        name      string
        a, b      int
        expected  int
        expectErr bool
    }{
        {"normal", 10, 2, 5, false},
        {"zero divisor", 10, 0, 0, true},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result, err := Divide(tt.a, tt.b)
            
            if tt.expectErr {
                if err == nil {
                    t.Error("expected error, got nil")
                }
                return
            }
            
            if err != nil {
                t.Errorf("unexpected error: %v", err)
                return
            }
            
            if result != tt.expected {
                t.Errorf("got %d, want %d", result, tt.expected)
            }
        })
    }
}
```

---

## 测试覆盖率

### 生成覆盖率报告

```bash
# 查看覆盖率
go test -cover

# 生成覆盖率文件
go test -coverprofile=coverage.out

# 查看函数覆盖率
go tool cover -func=coverage.out

# 生成HTML报告
go tool cover -html=coverage.out
```

### 覆盖率输出

```
coverage: 80.0% of statements
```

### 按包查看

```bash
go test -coverprofile=coverage.out ./...
go tool cover -func=coverage.out
```

---

## 子测试

### t.Run

```go
func TestUser(t *testing.T) {
    t.Run("Create", func(t *testing.T) {
        // 创建用户测试
    })
    
    t.Run("Update", func(t *testing.T) {
        // 更新用户测试
    })
    
    t.Run("Delete", func(t *testing.T) {
        // 删除用户测试
    })
}
```

### 并行子测试

```go
func TestParallel(t *testing.T) {
    t.Run("A", func(t *testing.T) {
        t.Parallel()  // 并行执行
        // 测试A
    })
    
    t.Run("B", func(t *testing.T) {
        t.Parallel()  // 并行执行
        // 测试B
    })
}
```

### 并行测试

```go
func TestParallel(t *testing.T) {
    t.Parallel()  // 标记为并行测试
    // 测试代码
}

// 运行并行测试
// go test -parallel 4
```

---

## Mock技术

### 接口Mock

```go
// 定义接口
type UserRepository interface {
    Get(id int) (*User, error)
    Save(user *User) error
}

// 创建Mock实现
type MockUserRepository struct {
    users map[int]*User
}

func (m *MockUserRepository) Get(id int) (*User, error) {
    user, ok := m.users[id]
    if !ok {
        return nil, errors.New("not found")
    }
    return user, nil
}

func (m *MockUserRepository) Save(user *User) error {
    m.users[user.ID] = user
    return nil
}

// 使用Mock测试
func TestUserService(t *testing.T) {
    mockRepo := &MockUserRepository{
        users: make(map[int]*User),
    }
    
    service := NewUserService(mockRepo)
    
    // 测试
}
```

### httptest

```go
import "net/http/httptest"

func TestHandler(t *testing.T) {
    req := httptest.NewRequest("GET", "/users", nil)
    rec := httptest.NewRecorder()
    
    handler := UserHandler{}
    handler.ServeHTTP(rec, req)
    
    if rec.Code != http.StatusOK {
        t.Errorf("status = %d; want %d", rec.Code, http.StatusOK)
    }
}
```

### testify库

```go
import "github.com/stretchr/testify/assert"

func TestAdd(t *testing.T) {
    result := Add(1, 2)
    assert.Equal(t, 3, result, "should be equal")
    assert.NoError(t, nil)
    assert.True(t, true)
}
```

---

## Example测试

### 基本语法

```go
// Example函数名以Example开头
// 输出注释以"Output:"开头

func ExampleAdd() {
    result := Add(1, 2)
    fmt.Println(result)
    // Output: 3
}

func ExampleAdd_negative() {
    result := Add(-1, -2)
    fmt.Println(result)
    // Output: -3
}
```

### 无序输出

```go
func ExamplePrintMap() {
    m := map[string]int{"a": 1, "b": 2}
    for k, v := range m {
        fmt.Printf("%s: %d\n", k, v)
    }
    // Unordered output:
    // a: 1
    // b: 2
}
```

---

## 学习清单

- [ ] 掌握测试函数的编写
- [ ] 掌握表驱动测试模式
- [ ] 掌握测试覆盖率分析
- [ ] 掌握子测试和并行测试
- [ ] 了解Mock技术
- [ ] 掌握Example测试

---

## 参考资料

- 《Go语言圣经》第十一章
- [testing包文档](https://pkg.go.dev/testing)
