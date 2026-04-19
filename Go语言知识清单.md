# Go语言知识清单

> 基于《Go语言圣经》、《Go语言实战》、《Go语言设计与实现》、《Go语言高级编程》及官方文档整理

---

## 📚 目录

- [一、Go语言概述](#一go语言概述)
- [二、程序结构](#二程序结构)
- [三、基础数据类型](#三基础数据类型)
- [四、复合数据类型](#四复合数据类型)
- [五、函数](#五函数)
- [六、方法](#六方法)
- [七、接口](#七接口)
- [八、Goroutines和Channels](#八goroutines和channels)
- [九、基于共享变量的并发](#九基于共享变量的并发)
- [十、包和工具](#十包和工具)
- [十一、测试与性能](#十一测试与性能)
- [十二、反射](#十二反射)
- [十三、底层编程](#十三底层编程)
- [十四、泛型编程](#十四泛型编程)
- [十五、标准库](#十五标准库)
- [十六、Web开发](#十六web开发)
- [十七、微服务架构](#十七微服务架构)
- [十八、性能优化](#十八性能优化)
- [十九、设计模式](#十九设计模式)
- [二十、工程化与构建](#二十工程化与构建)
- [二十一、Go运行时与编译原理](#二十一go运行时与编译原理)

---

## 一、Go语言概述

### 1.1 Go语言起源与特性
- [ ] Go语言的历史与设计理念（Google，2007年开始设计，2009年开源，2012年发布1.0）
- [ ] Go语言的主要特性（静态类型、编译型、并发型、垃圾回收）
- [ ] Go语言的适用场景（云原生、微服务、网络编程、DevOps工具）
- [ ] Go语言与其他语言的对比（vs Java、vs Python、vs Rust、vs C++）
- [ ] Go语言的版本演进（1.5自举、1.11 Modules、1.18泛型）

### 1.2 环境搭建
- [ ] Go安装与配置（多平台安装）
- [ ] GOROOT、GOPATH、GOBIN环境变量
- [ ] Go模块（Go Modules）详解
- [ ] GOPROXY配置与私有代理
- [ ] IDE与编辑器配置（VSCode + Go扩展、GoLand）
- [ ] Go命令行工具概览

### 1.3 第一个Go程序
- [ ] Hello World程序
- [ ] 程序结构解析（package、import、main函数）
- [ ] 代码格式化（gofmt、goimports）
- [ ] 代码静态检查（go vet、staticcheck）
- [ ] 代码风格规范（Effective Go）

### 1.4 Go语言工具链
- [ ] go build 编译
- [ ] go run 运行
- [ ] go install 安装
- [ ] go get 下载依赖
- [ ] go mod 模块管理
- [ ] go clean 清理
- [ ] go doc 文档
- [ ] go env 环境信息
- [ ] go fmt 格式化
- [ ] go vet 静态分析
- [ ] go test 测试
- [ ] go version 版本

---

## 二、程序结构

### 2.1 命名规范
- [ ] 标识符命名规则（字母、数字、下划线）
- [ ] 导出与非导出标识符（大小写决定可见性）
- [ ] 命名约定与最佳实践（驼峰命名、简短有意义）
- [ ] 常见命名风格（camelCase、PascalCase）

### 2.2 声明
- [ ] 包声明（package）
- [ ] 变量声明（var）
- [ ] 常量声明（const）
- [ ] 类型声明（type）
- [ ] 函数声明（func）

### 2.3 变量
- [ ] 变量声明方式（var、短声明）
- [ ] 短变量声明（:=）与限制
- [ ] 指针概念与使用
- [ ] new函数
- [ ] make函数
- [ ] 变量的生命周期
- [ ] 变量作用域
- [ ] 零值概念

### 2.4 赋值
- [ ] 基本赋值
- [ ] 多重赋值
- [ ] 元组赋值
- [ ] 可赋值性

### 2.5 类型
- [ ] 基本类型
- [ ] 类型定义（type T int）
- [ ] 类型别名（type T = int）
- [ ] 类型转换
- [ ] 类型推断

### 2.6 包和文件
- [ ] 包的概念与组织
- [ ] 导入包（import）
- [ ] 包的初始化
- [ ] go.mod文件详解
- [ ] go.sum文件
- [ ] 包的循环依赖问题

### 2.7 作用域
- [ ] 块作用域
- [ ] 词法作用域
- [ ] 闭包与作用域
- [ ] 全局作用域
- [ ] 局部作用域

---

## 三、基础数据类型

### 3.1 整型
- [ ] int、int8、int16、int32、int64
- [ ] uint、uint8、uint16、uint32、uint64
- [ ] rune（int32别名，Unicode码点）
- [ ] byte（uint8别名）
- [ ] uintptr（指针大小）
- [ ] 整型运算（+、-、*、/、%）
- [ ] 位运算（&、|、^、&^、<<、>>）
- [ ] 整型溢出处理
- [ ] big.Int大整数

### 3.2 浮点数
- [ ] float32、float64
- [ ] 浮点数表示（IEEE 754）
- [ ] 浮点数运算
- [ ] 精度问题与解决方案
- [ ] 特殊值（NaN、Inf）
- [ ] math包常用函数
- [ ] big.Float高精度

### 3.3 复数
- [ ] complex64、complex128
- [ ] 复数创建（complex函数）
- [ ] 复数运算
- [ ] real()、imag()函数
- [ ] cmath包

### 3.4 布尔型
- [ ] bool类型（true、false）
- [ ] 布尔运算（&&、||、!）
- [ ] 短路求值

### 3.5 字符串
- [ ] 字符串本质（不可变字节序列）
- [ ] 字符串字面量（原始字符串、解释字符串）
- [ ] Unicode与UTF-8编码
- [ ] rune类型与字符遍历
- [ ] 字符串操作（拼接、分割、查找）
- [ ] strings包详解
- [ ] strconv包（类型转换）
- [ ] bytes包
- [ ] strings.Builder高效拼接
- [ ] 字符串底层实现

### 3.6 常量
- [ ] 常量声明（const）
- [ ] iota常量生成器
- [ ] 无类型常量
- [ ] 常量表达式
- [ ] 枚举常量

---

## 四、复合数据类型

### 4.1 数组
- [ ] 数组声明与初始化
- [ ] 数组遍历（for、for-range）
- [ ] 数组的值语义
- [ ] 数组比较
- [ ] 多维数组
- [ ] 数组作为函数参数
- [ ] 数组底层实现

### 4.2 切片（Slice）
- [ ] 切片概念与结构（指针、长度、容量）
- [ ] 切片创建（make、字面量、从数组）
- [ ] append操作与扩容机制
- [ ] copy操作
- [ ] 切片技巧（删除、插入、翻转）
- [ ] 切片与数组的区别
- [ ] 切片表达式（简单切片、完整切片）
- [ ] 切片底层实现
- [ ] 内存逃逸分析

### 4.3 映射（Map）
- [ ] Map声明与初始化
- [ ] Map操作（增删改查）
- [ ] Map遍历（随机顺序）
- [ ] Map的零值与nil
- [ ] Map的键类型限制（可比较）
- [ ] Map底层实现（哈希表）
- [ ] Map性能考量
- [ ] 并发安全Map（sync.Map）

### 4.4 结构体
- [ ] 结构体定义
- [ ] 结构体初始化
- [ ] 结构体嵌套
- [ ] 匿名字段
- [ ] 结构体标签（Tag）
- [ ] 结构体方法
- [ ] 结构体比较
- [ ] 结构体深拷贝与浅拷贝
- [ ] 空结构体（struct{}）的用途

### 4.5 JSON
- [ ] JSON序列化（json.Marshal）
- [ ] JSON反序列化（json.Unmarshal）
- [ ] 结构体标签与JSON映射
- [ ] 自定义JSON处理（MarshalJSON/UnmarshalJSON）
- [ ] json.RawMessage延迟解析
- [ ] JSON流式处理（json.Encoder/Decoder）
- [ ] 第三方JSON库（jsoniter、gjson）

### 4.6 文本和HTML模板
- [ ] text/template包
- [ ] html/template包（自动转义）
- [ ] 模板语法（变量、条件、循环）
- [ ] 自定义模板函数
- [ ] 模板嵌套与继承
- [ ] 模板缓存

### 4.7 XML
- [ ] XML序列化（xml.Marshal）
- [ ] XML反序列化（xml.Unmarshal）
- [ ] 结构体标签与XML映射
- [ ] XML属性处理

---

## 五、函数

### 5.1 函数声明
- [ ] 函数定义
- [ ] 参数传递（值传递）
- [ ] 返回值
- [ ] 命名返回值
- [ ] 参数默认值实现
- [ ] 函数签名

### 5.2 递归
- [ ] 递归函数
- [ ] 尾递归优化
- [ ] 递归与栈溢出

### 5.3 多返回值
- [ ] 多返回值函数
- [ ] 空白标识符（_）忽略返回值
- [ ] 命名多返回值

### 5.4 错误处理
- [ ] error接口
- [ ] errors包
- [ ] errors.New创建错误
- [ ] fmt.Errorf格式化错误
- [ ] 错误处理策略
- [ ] 自定义错误类型
- [ ] 错误包装（%w）
- [ ] 错误解包（errors.Is、errors.As）
- [ ] panic与recover
- [ ] 错误处理最佳实践
- [ ] pkg/errors库

### 5.5 函数值
- [ ] 函数作为值
- [ ] 函数类型
- [ ] 高阶函数
- [ ] 函数作为参数
- [ ] 函数作为返回值

### 5.6 匿名函数
- [ ] 匿名函数定义
- [ ] 闭包概念
- [ ] 闭包与循环变量陷阱
- [ ] 闭包实现原理
- [ ] 闭包内存泄漏

### 5.7 可变参数
- [ ] 可变参数函数
- [ ] ...语法
- [ ] 可变参数与切片
- [ ] 可变参数位置

### 5.8 Deferred函数
- [ ] defer关键字
- [ ] defer执行时机（LIFO顺序）
- [ ] defer与闭包
- [ ] defer性能考量
- [ ] defer预计算参数
- [ ] defer用于资源释放

### 5.9 Panic异常
- [ ] panic触发
- [ ] panic传播机制
- [ ] panic使用场景

### 5.10 Recover捕获
- [ ] recover函数
- [ ] panic/recover模式
- [ ] recover使用限制

---

## 六、方法

### 6.1 方法声明
- [ ] 方法定义（接收者）
- [ ] 接收者类型
- [ ] 方法调用
- [ ] 方法与函数的区别

### 6.2 基于指针对象的方法
- [ ] 指针接收者
- [ ] 值接收者与指针接收者选择
- [ ] 方法集规则
- [ ] 自动引用与自动解引用

### 6.3 结构体嵌入
- [ ] 结构体嵌入（组合）
- [ ] 方法继承
- [ ] 方法重写
- [ ] 内嵌字段访问

### 6.4 方法值与方法表达式
- [ ] 方法值（绑定接收者）
- [ ] 方法表达式
- [ ] 方法值与闭包

### 6.5 封装
- [ ] 封装原则
- [ ] setter/getter方法
- [ ] 包级别封装

---

## 七、接口

### 7.1 接口约定
- [ ] 接口概念
- [ ] 接口定义
- [ ] 接口的意义（多态、解耦）
- [ ] 鸭子类型

### 7.2 接口类型
- [ ] 接口声明
- [ ] 接口组合
- [ ] 空接口（interface{} / any）
- [ ] 接口嵌入

### 7.3 实现接口
- [ ] 隐式实现
- [ ] 接口实现条件
- [ ] 接口检查（编译时断言）
- [ ] 接口完整性检查

### 7.4 接口值
- [ ] 接口值结构（类型+值）
- [ ] 接口值比较
- [ ] 接口值与nil（nil接口vs空接口值）
- [ ] 接口值的动态类型
- [ ] 接口值的动态值

### 7.5 标准库接口
- [ ] fmt.Stringer接口
- [ ] io.Reader接口
- [ ] io.Writer接口
- [ ] io.Closer接口
- [ ] io.ReadWriter接口
- [ ] sort.Interface接口
- [ ] http.Handler接口
- [ ] error接口
- [ ] context.Context接口

### 7.6 类型断言
- [ ] 类型断言语法
- [ ] 类型断言与错误
- [ ] 类型开关（type switch）
- [ ] 类型断言最佳实践

### 7.7 接口最佳实践
- [ ] 接口设计原则
- [ ] 小接口优先
- [ ] 接口与实现分离
- [ ] 接口污染问题
- [ ] Accept interfaces, return structs

---

## 八、Goroutines和Channels

### 8.1 Goroutines
- [ ] Goroutine概念
- [ ] Goroutine创建（go关键字）
- [ ] Goroutine调度（GMP模型）
- [ ] Goroutine与线程的区别
- [ ] Goroutine开销
- [ ] Goroutine泄漏
- [ ] runtime.NumGoroutine

### 8.2 Channels
- [ ] Channel概念
- [ ] Channel创建（make）
- [ ] Channel操作（发送、接收、关闭）
- [ ] 无缓冲Channel（同步）
- [ ] 有缓冲Channel（异步）
- [ ] 单向Channel（只读、只写）
- [ ] Channel的零值与nil
- [ ] 关闭Channel的规则
- [ ] Channel底层实现

### 8.3 并发模式
- [ ] 生产者-消费者模式
- [ ] 工作池模式（Worker Pool）
- [ ] 扇出扇入模式
- [ ] 管道模式
- [ ] 取消模式
- [ ] 超时模式
- [ ] 心跳模式
- [ ] 速率限制模式

### 8.4 Select多路复用
- [ ] select语句
- [ ] 超时处理（time.After）
- [ ] 非阻塞操作
- [ ] 默认分支
- [ ] select随机选择
- [ ] 空select（永久阻塞）

### 8.5 并发退出
- [ ] 退出信号（done channel）
- [ ] context包详解
- [ ] context.Background
- [ ] context.TODO
- [ ] context.WithCancel
- [ ] context.WithTimeout
- [ ] context.WithDeadline
- [ ] context.WithValue
- [ ] 优雅退出

---

## 九、基于共享变量的并发

### 9.1 竞争条件
- [ ] 数据竞争
- [ ] 竞争条件检测（go run -race、go build -race）
- [ ] 竞争条件示例分析

### 9.2 互斥锁
- [ ] sync.Mutex
- [ ] Lock/Unlock
- [ ] 临界区保护
- [ ] 死锁避免
- [ ] tryLock（Go 1.18+）

### 9.3 读写锁
- [ ] sync.RWMutex
- [ ] RLock/RUnlock
- [ ] 读写分离
- [ ] 适用场景

### 9.4 内存同步
- [ ] 内存可见性
- [ ] happens-before原则
- [ ] 内存屏障

### 9.5 初始化
- [ ] sync.Once
- [ ] 懒加载
- [ ] 单例模式实现

### 9.6 原子操作
- [ ] sync/atomic包
- [ ] 原子操作类型
- [ ] Add、Load、Store、Swap
- [ ] 比较并交换（CAS）
- [ ] atomic.Value
- [ ] 原子操作 vs 互斥锁

### 9.7 WaitGroup与并发控制
- [ ] sync.WaitGroup
- [ ] Add、Wait、Done
- [ ] 并发任务同步
- [ ] sync.Cond条件变量
- [ ] Broadcast、Signal

### 9.8 并发安全容器
- [ ] sync.Map
- [ ] sync.Map使用场景
- [ ] sync.Pool对象池
- [ ] sync.Pool GC行为

---

## 十、包和工具

### 10.1 包简介
- [ ] 包的概念
- [ ] 包的组织
- [ ] 包命名规范
- [ ] 包的职责划分

### 10.2 导入路径
- [ ] 导入路径格式
- [ ] 远程导入
- [ ] 相对导入（不推荐）
- [ ] vendor目录

### 10.3 包声明
- [ ] package子句
- [ ] 包名与目录名
- [ ] main包

### 10.4 导入声明
- [ ] import语句
- [ ] 别名导入
- [ ] 匿名导入（_）
- [ ] 点导入（.）
- [ ] 多行导入

### 10.5 包初始化
- [ ] init函数
- [ ] 初始化顺序
- [ ] 单初始化

### 10.6 Go工具链详解
- [ ] go build 构建模式
- [ ] go run 临时运行
- [ ] go install 安装到GOPATH/bin
- [ ] go get 下载依赖
- [ ] go mod init 创建模块
- [ ] go mod tidy 整理依赖
- [ ] go mod graph 依赖图
- [ ] go mod verify 验证依赖
- [ ] go clean 清理
- [ ] go doc 文档查看
- [ ] go env 环境变量
- [ ] go fmt 格式化
- [ ] go vet 静态检查
- [ ] go test 测试
- [ ] go list 列出包
- [ ] go version 版本信息
- [ ] go tool 工具集

---

## 十一、测试与性能

### 11.1 单元测试
- [ ] testing包
- [ ] Test函数命名规范
- [ ] 测试文件命名（_test.go）
- [ ] 测试运行（go test）
- [ ] 测试跳过（t.Skip）
- [ ] 测试并行（t.Parallel）
- [ ] 测试清理（t.Cleanup）

### 11.2 测试技巧
- [ ] 表驱动测试（Table-Driven Tests）
- [ ] 子测试（t.Run）
- [ ] 测试覆盖率（go test -cover）
- [ ] 测试辅助函数
- [ ] Mock与Stub
- [ ] testify测试框架
- [ ] gomock
- [ ] testify/suite
- [ ] Golden文件测试

### 11.3 基准测试
- [ ] Benchmark函数
- [ ] 基准测试运行（go test -bench）
- [ ] benchstat比较工具
- [ ] 性能比较
- [ ] 内存分配统计（-benchmem）

### 11.4 示例测试
- [ ] Example函数
- [ ] 示例文档生成
- [ ] 示例测试验证
- [ ] Output注释

### 11.5 模糊测试
- [ ] Fuzz函数（Go 1.18+）
- [ ] 模糊测试运行
- [ ] 模糊测试语料库
- [ ] testing.F

### 11.6 性能分析
- [ ] pprof工具
- [ ] CPU分析（go tool pprof）
- [ ] 内存分析
- [ ] goroutine分析
- [ ] heap分析
- [ ] block分析
- [ ] mutex分析
- [ ] trace工具
- [ ] 火焰图生成
- [ ] net/http/pprof

---

## 十二、反射

### 12.1 反射概念
- [ ] reflect包
- [ ] Type和Value
- [ ] 反射的三大定律
- [ ] 反射的性能影响

### 12.2 reflect.Type
- [ ] 获取类型信息（reflect.TypeOf）
- [ ] 类型遍历
- [ ] 类型判断（Kind）
- [ ] 结构体字段遍历
- [ ] 类型方法遍历

### 12.3 reflect.Value
- [ ] 获取值（reflect.ValueOf）
- [ ] 修改值（CanSet、Set）
- [ ] 调用方法（MethodByName）
- [ ] 创建新值（reflect.New）
- [ ] 判断是否为nil
- [ ] 判断是否有效

### 12.4 反射应用
- [ ] 结构体标签解析
- [ ] 动态方法调用
- [ ] 序列化/反序列化
- [ ] 依赖注入
- [ ] ORM框架实现
- [ ] 配置解析

### 12.5 反射性能
- [ ] 反射开销分析
- [ ] 反射缓存优化
- [ ] 反射使用建议
- [ ] 避免反射的替代方案

---

## 十三、底层编程

### 13.1 unsafe包
- [ ] unsafe包概述
- [ ] unsafe.Sizeof 获取大小
- [ ] unsafe.Alignof 获取对齐
- [ ] unsafe.Offsetof 获取偏移量
- [ ] unsafe.Pointer 通用指针

### 13.2 unsafe.Pointer转换
- [ ] unsafe.Pointer安全模式
- [ ] 指针类型转换
- [ ] uintptr与Pointer互转
- [ ] 切片底层数组访问
- [ ] 字符串与字节切片零拷贝

### 13.3 CGO编程
- [ ] cgo工具
- [ ] import "C"
- [ ] C类型映射
- [ ] C函数调用
- [ ] Go函数导出给C
- [ ] C字符串处理
- [ ] CGO性能考量
- [ ] CGO内存管理

### 13.4 Go汇编
- [ ] Go汇编语言基础
- [ ] 函数定义
- [ ] 寄存器使用
- [ ] 与Go代码交互

### 13.5 内存布局
- [ ] 结构体内存对齐
- [ ] 大小端（Byte Order）
- [ ] 内存模型
- [ ] 内存分配器原理

---

## 十四、泛型编程

### 14.1 泛型概述
- [ ] 泛型概念（Go 1.18+）
- [ ] 类型参数
- [ ] 泛型的使用场景
- [ ] 泛型 vs 接口

### 14.2 泛型函数
- [ ] 泛型函数定义
- [ ] 类型参数列表
- [ ] 类型推断
- [ ] 泛型函数调用

### 14.3 泛型类型
- [ ] 泛型结构体
- [ ] 泛型接口
- [ ] 泛型类型方法
- [ ] 泛型类型实例化

### 14.4 类型约束
- [ ] 约束概念
- [ ] any约束
- [ ] comparable约束
- [ ] 自定义约束接口
- [ ] 约束类型近似（~）
- [ ] 约束类型联合（|）
- [ ] constraints包

### 14.5 泛型最佳实践
- [ ] 何时使用泛型
- [ ] 泛型代码可读性
- [ ] 泛型与接口选择
- [ ] 泛型性能考量

---

## 十五、标准库

### 15.1 输入输出
- [ ] io包（Reader、Writer、Closer）
- [ ] io.Copy、io.CopyN
- [ ] io.MultiReader、MultiWriter
- [ ] io.Pipe
- [ ] io.TeeReader
- [ ] ioutil包（Go 1.16后移至io和os）
- [ ] bufio包（带缓冲I/O）
- [ ] bufio.Scanner
- [ ] fmt包（格式化I/O）
- [ ] fmt.Printf格式化动词

### 15.2 文件操作
- [ ] os包文件操作
- [ ] os.Open、os.Create
- [ ] os.Stat文件信息
- [ ] path/filepath路径处理
- [ ] filepath.Walk目录遍历
- [ ] embed包（静态资源嵌入）
- [ ] os/exec执行外部命令
- [ ] 文件锁

### 15.3 字符串处理
- [ ] strings包详解
- [ ] strings.Builder高效拼接
- [ ] strings.Reader
- [ ] strconv包类型转换
- [ ] unicode包
- [ ] unicode/utf8包
- [ ] regexp正则表达式
- [ ] text/scanner词法分析

### 15.4 数据结构
- [ ] container/list双向链表
- [ ] container/heap堆
- [ ] container/ring环形链表
- [ ] slices包（Go 1.21+）
- [ ] maps包（Go 1.21+）

### 15.5 编码解码
- [ ] encoding/json
- [ ] encoding/xml
- [ ] encoding/gob
- [ ] encoding/base64
- [ ] encoding/hex
- [ ] encoding/binary
- [ ] encoding/csv
- [ ] encoding/pem

### 15.6 网络编程
- [ ] net包
- [ ] net.TCPConn、TCPListener
- [ ] net.UDPConn
- [ ] net.Dial、net.Listen
- [ ] net/http客户端
- [ ] net/http服务端
- [ ] http.Client
- [ ] http.Server
- [ ] http.Handler
- [ ] http.HandleFunc
- [ ] http中间件
- [ ] net/url包
- [ ] net/rpc包
- [ ] net/smtp邮件
- [ ] net/mail邮件解析

### 15.7 时间日期
- [ ] time.Time类型
- [ ] time.Now当前时间
- [ ] 时间格式化（参考时间2006-01-02）
- [ ] time.Parse解析
- [ ] time.Format格式化
- [ ] time.Duration时间间隔
- [ ] time.Sleep休眠
- [ ] time.Timer定时器
- [ ] time.Ticker周期定时器
- [ ] time.After超时
- [ ] time.Tick周期触发
- [ ] 时区处理

### 15.8 数学运算
- [ ] math包数学函数
- [ ] math/rand随机数
- [ ] math/big大数运算
- [ ] math/bits位操作
- [ ] crypto/rand加密安全随机数
- [ ] complex复数运算

### 15.9 加密解密
- [ ] crypto包概述
- [ ] crypto/md5
- [ ] crypto/sha1、sha256、sha512
- [ ] crypto/aes对称加密
- [ ] crypto/des
- [ ] crypto/rsa非对称加密
- [ ] crypto/ecdsa
- [ ] crypto/hmac
- [ ] crypto/cipher
- [ ] crypto/tls
- [ ] crypto/x509证书

### 15.10 压缩
- [ ] compress/gzip
- [ ] compress/zlib
- [ ] compress/flate
- [ ] compress/lzw
- [ ] archive/zip
- [ ] archive/tar

### 15.11 其他常用包
- [ ] log包日志
- [ ] log/slog结构化日志（Go 1.21+）
- [ ] context包上下文
- [ ] sort包排序
- [ ] slices.Sorted（Go 1.21+）
- [ ] flag包命令行参数
- [ ] os/signal信号处理
- [ ] os/user用户信息
- [ ] runtime包运行时信息
- [ ] runtime/debug调试信息
- [ ] runtime/pprof性能分析
- [ ] runtime/trace执行追踪
- [ ] sync同步原语
- [ ] sync/atomic原子操作
- [ ] syscall系统调用
- [ ] plugin插件系统
- [ ] database/sql数据库接口

---

## 十六、Web开发

### 16.1 HTTP基础
- [ ] HTTP协议概述
- [ ] HTTP/1.1 vs HTTP/2 vs HTTP/3
- [ ] 请求方法（GET、POST、PUT、DELETE等）
- [ ] 状态码分类
- [ ] 请求头与响应头
- [ ] Cookie与Session
- [ ] HTTPS与TLS
- [ ] WebSocket协议

### 16.2 标准库HTTP服务
- [ ] http.ListenAndServe
- [ ] http.ListenAndServeTLS
- [ ] http.HandleFunc
- [ ] http.Handle
- [ ] http.Handler接口
- [ ] http.ServeMux路由
- [ ] 中间件模式
- [ ] 请求处理（http.Request）
- [ ] 响应写入（http.ResponseWriter）
- [ ] 文件服务器（http.FileServer）
- [ ] HTTP/2支持

### 16.3 Gin框架
- [ ] Gin安装与配置
- [ ] 路由（GET、POST、PUT、DELETE）
- [ ] 路由参数与查询参数
- [ ] 路由分组
- [ ] 中间件
- [ ] 请求绑定（JSON、Form、URI）
- [ ] 响应处理（JSON、XML、HTML）
- [ ] 文件上传
- [ ] 静态文件服务
- [ ] HTML模板渲染
- [ ] 自定义验证器
- [ ] Gin性能优势

### 16.4 Echo框架
- [ ] Echo安装与配置
- [ ] 路由
- [ ] 中间件
- [ ] Context上下文
- [ ] 绑定与验证
- [ ] 响应处理
- [ ] WebSocket支持
- [ ] 自动TLS

### 16.5 其他Web框架
- [ ] Fiber框架
- [ ] Chi框架
- [ ] httprouter
- [ ] mux

### 16.6 数据库操作
- [ ] database/sql接口
- [ ] database/sql连接池配置
- [ ] database/sql预处理语句
- [ ] database/sql事务
- [ ] GORM安装与配置
- [ ] GORM模型定义
- [ ] GORM CRUD操作
- [ ] GORM关联关系
- [ ] GORM事务
- [ ] GORM钩子
- [ ] GORM迁移
- [ ] sqlx库
- [ ] sqlc代码生成
- [ ] ent ORM

### 16.7 缓存操作
- [ ] go-redis
- [ ] Redis连接配置
- [ ] Redis基本操作
- [ ] Redis Pipeline
- [ ] Redis事务
- [ ] Redis分布式锁
- [ ] Redis Pub/Sub
- [ ] go-cache内存缓存
- [ ] bigcache
- [ ] freecache

### 16.8 WebSocket
- [ ] gorilla/websocket
- [ ] 连接建立
- [ ] 消息收发
- [ ] 心跳机制
- [ ] 房间管理
- [ ] nhooyr/websocket

### 16.9 GraphQL
- [ ] GraphQL概念
- [ ] graphql-go
- [ ] gqlgen

---

## 十七、微服务架构

### 17.1 微服务概念
- [ ] 微服务架构概述
- [ ] 单体架构 vs 微服务架构
- [ ] 服务拆分原则
- [ ] 分布式系统挑战
- [ ] CAP理论
- [ ] BASE理论
- [ ] 最终一致性

### 17.2 gRPC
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

### 17.3 服务发现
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

### 17.4 配置中心
- [ ] 配置中心概念
- [ ] Viper配置库
- [ ] Viper多格式支持
- [ ] Viper热加载
- [ ] Consul配置
- [ ] etcd配置
- [ ] Apollo
- [ ] Nacos配置

### 17.5 消息队列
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

### 17.6 分布式追踪
- [ ] 分布式追踪概念
- [ ] OpenTelemetry
- [ ] Trace、Span概念
- [ ] Jaeger
- [ ] Jaeger集成
- [ ] Zipkin
- [ ] SkyWalking

### 17.7 服务网关
- [ ] API网关概念
- [ ] 网关功能（路由、限流、鉴权）
- [ ] Kong
- [ ] Traefik
- [ ] APISIX
- [ ] 自建网关

### 17.8 服务治理
- [ ] 服务熔断
- [ ] 服务降级
- [ ] 服务限流
- [ ] 负载均衡
- [ ] 重试机制
- [ ] hystrix-go
- [ ] sentinel-golang
- [ ] kratos

### 17.9 容器化部署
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

---

## 十八、性能优化

### 18.1 性能分析基础
- [ ] 性能指标（CPU、内存、延迟、吞吐量）
- [ ] 性能基准建立
- [ ] 性能测试方法论
- [ ] 性能分析工具链

### 18.2 CPU优化
- [ ] CPU性能分析
- [ ] 热点函数识别
- [ ] 算法优化
- [ ] 减少计算复杂度
- [ ] 并行计算
- [ ] CGO调用优化

### 18.3 内存优化
- [ ] 内存分配分析
- [ ] 逃逸分析（go build -gcflags="-m"）
- [ ] 减少内存分配
- [ ] 对象池（sync.Pool）
- [ ] 预分配切片容量
- [ ] 字符串优化
- [ ] 结构体字段对齐
- [ ] 内存复用技巧

### 18.4 GC优化
- [ ] GC工作原理
- [ ] GOGC环境变量
- [ ] GC调优
- [ ] 减少GC压力
- [ ] 内存泄漏检测
- [ ] offheap内存

### 18.5 并发优化
- [ ] Goroutine数量控制
- [ ] Channel缓冲优化
- [ ] 锁优化（减少锁粒度）
- [ ] 无锁编程
- [ ] false sharing问题
- [ ] Goroutine调度优化

### 18.6 I/O优化
- [ ] 文件I/O优化
- [ ] 网络I/O优化
- [ ] 缓冲区大小调优
- [ ] 零拷贝技术
- [ ] 异步I/O

### 18.7 编译优化
- [ ] 内联优化
- [ ] 逃逸分析优化
- [ ] 死代码消除
- [ ] 编译标志（-ldflags）
- [ ] 二进制文件优化（-ldflags="-s -w"）
- [ ] PGO优化（Go 1.20+）

### 18.8 性能调优案例
- [ ] JSON序列化优化
- [ ] HTTP服务优化
- [ ] 数据库访问优化
- [ ] 缓存策略优化
- [ ] 连接池优化

---

## 十九、设计模式

### 19.1 创建型模式
- [ ] 单例模式（Singleton）
- [ ] 工厂方法模式（Factory Method）
- [ ] 抽象工厂模式（Abstract Factory）
- [ ] 建造者模式（Builder）
- [ ] 原型模式（Prototype）
- [ ] 对象池模式（Object Pool）

### 19.2 结构型模式
- [ ] 适配器模式（Adapter）
- [ ] 装饰器模式（Decorator）
- [ ] 代理模式（Proxy）
- [ ] 外观模式（Facade）
- [ ] 桥接模式（Bridge）
- [ ] 组合模式（Composite）
- [ ] 享元模式（Flyweight）

### 19.3 行为型模式
- [ ] 策略模式（Strategy）
- [ ] 观察者模式（Observer）
- [ ] 命令模式（Command）
- [ ] 责任链模式（Chain of Responsibility）
- [ ] 迭代器模式（Iterator）
- [ ] 模板方法模式（Template Method）
- [ ] 状态模式（State）
- [ ] 备忘录模式（Memento）
- [ ] 中介者模式（Mediator）
- [ ] 访问者模式（Visitor）
- [ ] 解释器模式（Interpreter）

### 19.4 并发模式
- [ ] 生产者-消费者
- [ ] 工作池
- [ ] 扇出扇入
- [ ] 管道
- [ ] 取消
- [ ] 超时
- [ ] 心跳

### 19.5 Go惯用模式
- [ ] 函数选项模式（Functional Options）
- [ ] 错误处理模式
- [ ] 中间件模式
- [ ] 依赖注入
- [ ] 接口隔离

---

## 二十、工程化与构建

### 20.1 项目结构
- [ ] 标准项目布局（Standard Go Project Layout）
- [ ] /cmd 应用入口
- [ ] /internal 私有代码
- [ ] /pkg 公共代码
- [ ] /api API定义
- [ ] /configs 配置文件
- [ ] /scripts 脚本
- [ ] 领域驱动设计目录结构
- [ ] 清洁架构目录结构
- [ ] 六边形架构

### 20.2 依赖管理
- [ ] go.mod详解
- [ ] go.sum校验
- [ ] 语义化版本（SemVer）
- [ ] 版本选择算法
- [ ] replace指令
- [ ] exclude指令
- [ ] 私有模块配置
- [ ] GOPRIVATE配置
- [ ] 依赖版本更新
- [ ] 依赖安全审计

### 20.3 代码质量
- [ ] gofmt格式化
- [ ] goimports导入排序
- [ ] go vet静态检查
- [ ] staticcheck
- [ ] golangci-lint
- [ ] 自定义lint规则
- [ ] 代码复杂度分析
- [ ] 代码重复检测

### 20.4 构建与发布
- [ ] 交叉编译（GOOS、GOARCH）
- [ ] 构建标签（Build Tags）
- [ ] 条件编译
- [ ] 版本信息注入（-ldflags）
- [ ] 二进制文件优化
- [ ] UPX压缩
- [ ] 多平台发布
- [ ] Homebrew发布

### 20.5 CI/CD
- [ ] GitHub Actions
- [ ] GitLab CI/CD
- [ ] Jenkins
- [ ] CircleCI
- [ ] Travis CI
- [ ] 自动化测试集成
- [ ] 自动化部署
- [ ] 蓝绿部署
- [ ] 金丝雀发布

### 20.6 Monorepo
- [ ] Monorepo概念
- [ ] Go Workspace（go.work）
- [ ] 多模块管理
- [ ] 目录结构组织
- [ ] 共享代码管理

### 20.7 代码生成
- [ ] go generate
- [ ] stringer枚举生成
- [ ] mockery接口Mock
- [ ] protoc代码生成
- [ ] Wire依赖注入
- [ ] 代码模板

### 20.8 调试
- [ ] Delve调试器
- [ ] dlv命令
- [ ] IDE调试配置
- [ ] 日志调试
- [ ] 条件断点
- [ ] 变量监视

### 20.9 文档
- [ ] 包文档注释
- [ ] godoc工具
- [ ] pkg.go.dev
- [ ] 示例文档

---

## 二十一、Go运行时与编译原理

### 21.1 Go运行时
- [ ] runtime概述
- [ ] 调度器（Scheduler）
- [ ] GMP模型详解
- [ ] Goroutine调度原理
- [ ] 调度器抢占
- [ ] 系统调用处理
- [ ] 网络轮询器（Netpoller）

### 21.2 内存管理
- [ ] 内存分配器
- [ ] TCMalloc思想
- [ ] mcache、mcentral、mheap
- [ ] 内存逃逸分析
- [ ] 栈增长
- [ ] 堆栈区别

### 21.3 垃圾回收
- [ ] GC算法概述
- [ ] 三色标记法
- [ ] 写屏障
- [ ] 混合写屏障
- [ ] GC触发条件
- [ ] GC调优参数
- [ ] GC性能监控

### 21.4 编译原理
- [ ] 编译流程概述
- [ ] 词法分析
- [ ] 语法分析
- [ ] 抽象语法树（AST）
- [ ] 类型检查
- [ ] 中间代码生成
- [ ] 中间代码优化
- [ ] 机器码生成
- [ ] 链接过程

### 21.5 链接器
- [ ] 静态链接
- [ ] 动态链接
- [ ] 符号解析
- [ ] 重定位
- [ ] 插件机制

### 21.6 运行时监控
- [ ] pprof集成
- [ ] trace分析
- [ ] runtime/metrics
- [ ] expvar

---

## 📖 推荐资源

### 官方资源
- [Go官方文档](https://golang.org/doc/)
- [Go语言之旅](https://tour.golang.org/)
- [Effective Go](https://golang.org/doc/effective_go)
- [Go by Example](https://gobyexample.com/)
- [Go博客](https://blog.golang.org/)
- [Go提案](https://github.com/golang/proposal)

### 经典书籍
- 《Go语言圣经》（The Go Programming Language）- Alan Donovan & Brian Kernighan
- 《Go语言实战》（Go in Action）- William Kennedy
- 《Go语言设计与实现》- 左书祺
- 《Go语言高级编程》- 柴树杉、曹春晖
- 《Go语言核心36讲》- 郝林
- 《Go并发编程实战》- 那客文化
- 《Go语言编程》- 许式伟

### 在线资源
- [Go语言中文网](https://studygolang.com/)
- [地鼠文档](https://www.topgoer.cn/)
- [Go开发者路线图](https://github.com/Alikhll/golang-developer-roadmap)
- [Go夜读](https://talkgo.org/)
- [Draveness博客](https://draveness.me/)

### 视频课程
- 极客时间《Go语言核心36讲》
- 极客时间《Go语言从入门到实战》
- 慕课网Go相关课程

### 优秀开源项目
- [Docker](https://github.com/docker/docker)
- [Kubernetes](https://github.com/kubernetes/kubernetes)
- [Prometheus](https://github.com/prometheus/prometheus)
- [Etcd](https://github.com/etcd-io/etcd)
- [Gin](https://github.com/gin-gonic/gin)
- [Gorm](https://github.com/go-gorm/gorm)

---

## 📝 学习建议

### 初级阶段（1-3个月）
1. 掌握基本语法和数据类型
2. 理解函数、方法、接口
3. 熟悉标准库常用包
4. 能够编写简单的命令行程序
5. 理解Go的错误处理机制
6. 学会使用go mod管理依赖

### 中级阶段（3-6个月）
1. 深入理解并发编程（Goroutine、Channel）
2. 掌握错误处理最佳实践
3. 学习Web开发框架（Gin/Echo）
4. 熟悉数据库操作（GORM/sqlx）
5. 编写可测试的代码
6. 了解性能分析工具（pprof）
7. 学习泛型编程

### 高级阶段（6个月以上）
1. 微服务架构设计与实现
2. 性能优化与调优
3. Go运行时原理理解
4. 源码阅读与分析
5. 分布式系统设计
6. 工程化最佳实践
7. 参与开源项目

### 学习方法
1. **实践驱动**：边学边写代码，不要只看不练
2. **项目导向**：通过实际项目巩固知识
3. **源码阅读**：阅读标准库和优秀开源项目源码
4. **社区参与**：加入Go社区，参与讨论和分享
5. **持续学习**：关注Go版本更新和新特性

---

## 🎯 面试高频知识点

### 基础必问
- [ ] Go语言特点与适用场景
- [ ] Go数据类型
- [ ] 切片与数组区别
- [ ] 切片扩容机制
- [ ] Map底层实现
- [ ] defer执行顺序
- [ ] panic/recover机制
- [ ] interface底层实现
- [ ] 值传递与引用传递

### 并发必问
- [ ] Goroutine与线程区别
- [ ] GMP调度模型
- [ ] Channel底层实现
- [ ] Channel使用场景
- [ ] select使用
- [ ] context包使用
- [ ] sync.Map原理
- [ ] sync.Pool原理
- [ ] 原子操作实现

### 进阶必问
- [ ] GC原理
- [ ] 内存逃逸分析
- [ ] 内存分配原理
- [ ] 反射原理与性能
- [ ] Go modules原理
- [ ] HTTP服务性能优化

### 架构设计
- [ ] 微服务架构设计
- [ ] 分布式事务处理
- [ ] 高并发系统设计
- [ ] 服务治理（熔断、限流、降级）
- [ ] 分布式锁实现

---

> 📌 **提示**：使用 `[x]` 标记已完成的学习项，渐进式学习效果更佳！

---

## 📊 学习进度统计

| 模块 | 总条目 | 已完成 | 进度 |
|------|--------|--------|------|
| Go语言概述 | 28 | 0 | 0% |
| 程序结构 | 30 | 0 | 0% |
| 基础数据类型 | 32 | 0 | 0% |
| 复合数据类型 | 40 | 0 | 0% |
| 函数 | 32 | 0 | 0% |
| 方法 | 18 | 0 | 0% |
| 接口 | 24 | 0 | 0% |
| Goroutines和Channels | 28 | 0 | 0% |
| 并发编程 | 26 | 0 | 0% |
| 包和工具 | 32 | 0 | 0% |
| 测试与性能 | 28 | 0 | 0% |
| 反射 | 18 | 0 | 0% |
| 底层编程 | 22 | 0 | 0% |
| 泛型编程 | 18 | 0 | 0% |
| 标准库 | 70 | 0 | 0% |
| Web开发 | 48 | 0 | 0% |
| 微服务架构 | 52 | 0 | 0% |
| 性能优化 | 34 | 0 | 0% |
| 设计模式 | 28 | 0 | 0% |
| 工程化与构建 | 48 | 0 | 0% |
| Go运行时与编译原理 | 32 | 0 | 0% |

---

**文档版本**: v2.0  
**最后更新**: 2026年  
**贡献者**: 基于《Go语言圣经》《Go语言设计与实现》《Go语言高级编程》等权威资料整理
