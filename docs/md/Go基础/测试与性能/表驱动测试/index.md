# 表驱动测试

> Go语言表驱动测试模式

---

## 目录

- [基本模式](#基本模式)
- [子测试](#子测试)
- [测试辅助](#测试辅助)
- [最佳实践](#最佳实践)

---

## 基本模式

### 传统测试 vs 表驱动测试

```go
// 传统方式：每个用例一个测试函数
func TestAdd_1(t *testing.T) {
    if got := Add(1, 2); got != 3 {
        t.Errorf("Add(1, 2) = %d, want 3", got)
    }
}

func TestAdd_2(t *testing.T) {
    if got := Add(-1, 1); got != 0 {
        t.Errorf("Add(-1, 1) = %d, want 0", got)
    }
}

// 表驱动测试：一个函数覆盖所有用例
func TestAdd(t *testing.T) {
    tests := []struct {
        name string
        a, b int
        want int
    }{
        {"positive", 1, 2, 3},
        {"negative", -1, 1, 0},
        {"zero", 0, 0, 0},
    }
    
    for _, tt := range tests {
        if got := Add(tt.a, tt.b); got != tt.want {
            t.Errorf("Add(%d, %d) = %d, want %d", tt.a, tt.b, got, tt.want)
        }
    }
}
```

---

## 子测试

### 使用t.Run

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name string
        a, b int
        want int
    }{
        {"positive", 1, 2, 3},
        {"negative", -1, 1, 0},
        {"zero", 0, 0, 0},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            if got := Add(tt.a, tt.b); got != tt.want {
                t.Errorf("got %d, want %d", got, tt.want)
            }
        })
    }
}

// 运行特定子测试
// go test -run TestAdd/positive
```

### 子测试优势

```
1. 独立运行：一个失败不影响其他
2. 并行执行：可以使用t.Parallel()
3. 精准过滤：可以只运行特定用例
4. 清晰输出：每个用例有独立名称
```

---

## 测试辅助

### t.Helper

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name string
        a, b int
        want int
    }{
        {"positive", 1, 2, 3},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            assertEqual(t, Add(tt.a, tt.b), tt.want)
        })
    }
}

// 辅助函数
func assertEqual(t *testing.T, got, want int) {
    t.Helper()  // 标记为辅助函数，错误指向调用行
    if got != want {
        t.Errorf("got %d, want %d", got, want)
    }
}
```

### setup和teardown

```go
func TestMain(m *testing.M) {
    // 全局setup
    fmt.Println("setup")
    
    code := m.Run()
    
    // 全局teardown
    fmt.Println("teardown")
    
    os.Exit(code)
}

// 单个测试的setup/teardown
func TestSomething(t *testing.T) {
    // setup
    db := setupDB(t)
    defer db.Close()  // teardown
    
    // 测试...
}

func setupDB(t *testing.T) *sql.DB {
    t.Helper()
    db, err := sql.Open("sqlite3", ":memory:")
    if err != nil {
        t.Fatal(err)
    }
    return db
}
```

---

## 最佳实践

### 结构化测试用例

```go
func TestUserService_Create(t *testing.T) {
    tests := []struct {
        name    string
        user    User
        wantErr error
    }{
        {
            name: "valid user",
            user: User{Name: "Alice", Email: "alice@example.com"},
            wantErr: nil,
        },
        {
            name: "empty name",
            user: User{Name: "", Email: "alice@example.com"},
            wantErr: ErrInvalidName,
        },
        {
            name: "invalid email",
            user: User{Name: "Alice", Email: "invalid"},
            wantErr: ErrInvalidEmail,
        },
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            svc := NewUserService()
            err := svc.Create(tt.user)
            
            if !errors.Is(err, tt.wantErr) {
                t.Errorf("got err %v, want %v", err, tt.wantErr)
            }
        })
    }
}
```

### 并行测试

```go
func TestAdd_Parallel(t *testing.T) {
    tests := []struct {
        name string
        a, b int
        want int
    }{
        {"case1", 1, 2, 3},
        {"case2", 2, 3, 5},
    }
    
    for _, tt := range tests {
        tt := tt  // 捕获变量
        t.Run(tt.name, func(t *testing.T) {
            t.Parallel()  // 并行执行
            if got := Add(tt.a, tt.b); got != tt.want {
                t.Errorf("got %d, want %d", got, tt.want)
            }
        })
    }
}
```

---

## 学习清单

- [ ] 掌握表驱动测试模式
- [ ] 掌握子测试使用
- [ ] 掌握测试辅助函数
- [ ] 掌握最佳实践

---

## 参考资料

- [testing包](https://pkg.go.dev/testing)
- [Go Blog - Table Driven Tests](https://go.dev/wiki/TableDrivenTests)
