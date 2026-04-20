# 回调函数

> 实现Go与C之间的双向函数调用，理解回调机制的原理

## 回调函数基础

回调函数是CGO编程中的高级主题,它允许C代码调用Go函数。这在很多场景中都非常有用,比如事件处理、异步通知等。

### 为什么需要回调函数?

```
┌─────────────────────────────────────────────────────────────┐
│                   回调函数的应用场景                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 事件驱动编程                                            │
│     ├── GUI事件处理                                         │
│     ├── 网络事件通知                                        │
│     └── 定时器回调                                          │
│                                                             │
│  2. 异步操作                                                │
│     ├── 文件I/O完成通知                                     │
│     ├── 网络请求完成                                        │
│     └── 数据库查询完成                                      │
│                                                             │
│  3. 库函数定制                                              │
│     ├── 排序比较函数                                        │
│     ├── 自定义处理逻辑                                      │
│     └── 插件系统                                            │
│                                                             │
│  4. 跨语言框架                                              │
│     ├── 游戏引擎                                            │
│     ├── 机器学习框架                                        │
│     └── GUI框架                                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 导出Go函数给C

### 基本导出语法

```go
package main

/*
#include <stdio.h>

// 声明Go导出函数
extern void SayHello();
extern int Add(int a, int b);
*/
import "C"
import "fmt"

//export SayHello
func SayHello() {
    fmt.Println("Hello from Go!")
}

//export Add
func Add(a, b C.int) C.int {
    return a + b
}

func main() {
    // 从Go调用导出的函数
    C.SayHello()
    
    result := C.Add(10, 20)
    fmt.Printf("Add(10, 20) = %d\n", result)
}
```

> **💡 重要提示：** `//export` 注释必须紧邻函数声明,中间不能有空行。导出的函数必须返回C类型。

### C调用Go函数

```go
package main

/*
#include <stdio.h>

extern int GoAdd(int a, int b);
extern void GoPrint(const char* s);

// C函数调用Go函数
int callGoFunctions() {
    int result = GoAdd(100, 200);
    GoPrint("Hello from C via Go");
    return result;
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

//export GoAdd
func GoAdd(a, b C.int) C.int {
    return a + b
}

//export GoPrint
func GoPrint(s *C.char) {
    fmt.Printf("Go says: %s\n", C.GoString(s))
}

func main() {
    result := C.callGoFunctions()
    fmt.Printf("Result from C: %d\n", result)
}
```

## 回调函数实现

### 从C回调Go函数

```go
package main

/*
#include <stdlib.h>

// 定义回调函数类型
typedef void (*CallbackFunc)(int value);

// 存储回调的全局变量
CallbackFunc g_callback = NULL;

// 注册回调函数
void registerCallback(CallbackFunc cb) {
    g_callback = cb;
}

// 触发回调
void triggerCallback(int value) {
    if (g_callback != NULL) {
        g_callback(value);
    }
}
*/
import "C"
import "fmt"

//export myCallback
func myCallback(value C.int) {
    fmt.Printf("Callback called with value: %d\n", value)
}

func main() {
    // 注册Go回调函数
    C.registerCallback(C.CallbackFunc(C.myCallback))
    
    // 从C触发回调
    C.triggerCallback(42)
    C.triggerCallback(100)
    C.triggerCallback(200)
}
```

### 带状态的回调函数

```go
package main

/*
#include <stdlib.h>

typedef void (*StatefulCallback)(int id, int value);

StatefulCallback g_callbacks[100] = {NULL};

void registerStatefulCallback(int id, StatefulCallback cb) {
    if (id >= 0 && id < 100) {
        g_callbacks[id] = cb;
    }
}

void triggerStatefulCallback(int id, int value) {
    if (id >= 0 && id < 100 && g_callbacks[id] != NULL) {
        g_callbacks[id](id, value);
    }
}
*/
import "C"
import (
    "fmt"
    "sync"
)

var (
    callbackMu    sync.Mutex
    callbackState = make(map[int]func(int))
    callbackID    int
)

//export statefulCallback
func statefulCallback(id C.int, value C.int) {
    callbackMu.Lock()
    cb, ok := callbackState[int(id)]
    callbackMu.Unlock()
    
    if ok {
        cb(int(value))
    }
}

func registerCallback(cb func(int)) C.int {
    callbackMu.Lock()
    defer callbackMu.Unlock()
    
    callbackID++
    id := callbackID
    callbackState[id] = cb
    
    C.registerStatefulCallback(C.int(id), C.StatefulCallback(C.statefulCallback))
    
    return C.int(id)
}

func main() {
    // 注册不同的回调
    id1 := registerCallback(func(v int) {
        fmt.Printf("Callback 1: %d\n", v)
    })
    
    id2 := registerCallback(func(v int) {
        fmt.Printf("Callback 2: %d\n", v*2)
    })
    
    // 触发不同的回调
    C.triggerStatefulCallback(id1, 10)
    C.triggerStatefulCallback(id2, 10)
}
```

## 回调函数最佳实践

### 1. 线程安全

```go
package main

import "C"
import (
    "sync"
)

var (
    mu sync.Mutex
    // 保护共享状态
)

//export ThreadSafeCallback
func ThreadSafeCallback(data *C.char) {
    mu.Lock()
    defer mu.Unlock()
    
    // 安全地处理数据
    // ...
}
```

### 2. 错误处理

```go
package main

/*
#include <stdlib.h>

extern int SafeOperation(int input);
*/
import "C"
import "errors"

//export SafeOperation
func SafeOperation(input C.int) C.int {
    defer func() {
        if r := recover(); r != nil {
            // 捕获panic，防止崩溃传播到C
            // log error
        }
    }()
    
    // 执行操作
    result, err := doOperation(int(input))
    if err != nil {
        return -1  // 返回错误码
    }
    
    return C.int(result)
}

func doOperation(input int) (int, error) {
    if input < 0 {
        return 0, errors.New("negative input")
    }
    return input * 2, nil
}
```

## 学习清单

- [ ] 理解回调函数的概念和应用场景
- [ ] 掌握导出Go函数的语法
- [ ] 学会实现C回调Go函数
- [ ] 理解带状态回调的实现
- [ ] 掌握线程安全和错误处理

## 参考资料

- [CGO文档 - 函数导出](https://go.dev/cmd/cgo/#hdr-C_references_to_Go)
- 《Go语言圣经》第13章

## 下一步

接下来学习:
- [实际应用](../实际应用/index.md) - CGO在实际项目中的应用
