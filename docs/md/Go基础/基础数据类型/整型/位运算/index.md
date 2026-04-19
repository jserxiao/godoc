# 位运算

> Go语言位运算详解

---

## 目录

- [位运算符](#位运算符)
- [位运算应用](#位运算应用)
- [位域操作](#位域操作)

---

## 位运算符

### 六种位运算符

```go
// 按位与 (&)
// 两个位都为1时，结果为1
fmt.Printf("%b\n", 12 & 10)  // 1100 & 1010 = 1000 (8)

// 按位或 (|)
// 任意一个位为1时，结果为1
fmt.Printf("%b\n", 12 | 10)  // 1100 | 1010 = 1110 (14)

// 按位异或 (^)
// 两个位不同时，结果为1
fmt.Printf("%b\n", 12 ^ 10)  // 1100 ^ 1010 = 0110 (6)

// 位清除 (&^)
// 第二操作数为1的位，结果为0
fmt.Printf("%b\n", 12 &^ 10) // 1100 &^ 1010 = 0100 (4)

// 左移 (<<)
// 所有位向左移动
fmt.Printf("%b\n", 1 << 3)   // 0001 << 3 = 1000 (8)

// 右移 (>>)
// 所有位向右移动
fmt.Printf("%b\n", 8 >> 2)   // 1000 >> 2 = 0010 (2)
```

### 位运算图解

```
按位与 (&):
  1100 (12)
& 1010 (10)
------
  1000 (8)

按位或 (|):
  1100 (12)
| 1010 (10)
------
  1110 (14)

按位异或 (^):
  1100 (12)
^ 1010 (10)
------
  0110 (6)

位清除 (&^):
  1100 (12)
&^1010 (10)
------
  0100 (4)
```

---

## 位运算应用

### 判断奇偶

```go
// 判断奇数偶数
func isEven(n int) bool {
    return n&1 == 0
}

// 原理：最低位为0是偶数，为1是奇数
// 6:  0110 -> 0
// 7:  0111 -> 1
```

### 交换两数

```go
// 使用异或交换（无需临时变量）
func swap(a, b int) (int, int) {
    a ^= b
    b ^= a
    a ^= b
    return a, b
}

// 原理：
// a = a ^ b
// b = b ^ a = b ^ (a ^ b) = a
// a = a ^ b = (a ^ b) ^ a = b
```

### 获取某位

```go
// 获取第n位（从0开始）
func getBit(n, pos int) int {
    return (n >> pos) & 1
}

// 示例
n := 12  // 1100
fmt.Println(getBit(n, 3))  // 1 (第3位)
fmt.Println(getBit(n, 1))  // 0 (第1位)
```

### 设置某位

```go
// 设置第n位为1
func setBit(n, pos int) int {
    return n | (1 << pos)
}

// 设置第n位为0
func clearBit(n, pos int) int {
    return n &^ (1 << pos)
}

// 切换第n位
func toggleBit(n, pos int) int {
    return n ^ (1 << pos)
}
```

### 计算二进制中1的个数

```go
// Brian Kernighan算法
func countBits(n int) int {
    count := 0
    for n != 0 {
        n &= n - 1  // 清除最低位的1
        count++
    }
    return count
}

fmt.Println(countBits(12))  // 1100 -> 2
```

### 判断2的幂

```go
// 判断n是否是2的幂
func isPowerOfTwo(n int) bool {
    return n > 0 && n&(n-1) == 0
}

// 原理：2的幂只有一个1
// 8:  1000 & 0111 = 0
// 6:  0110 & 0101 = 0100 ≠ 0
```

---

## 位域操作

### 权限系统

```go
// 定义权限位
const (
    PermissionRead    = 1 << iota  // 1
    PermissionWrite                 // 2
    PermissionExecute               // 4
    PermissionDelete                // 8
)

// 设置权限
func grantPermission(user, perm int) int {
    return user | perm
}

// 检查权限
func hasPermission(user, perm int) bool {
    return user&perm != 0
}

// 移除权限
func revokePermission(user, perm int) int {
    return user &^ perm
}

// 使用
var user int
user = grantPermission(user, PermissionRead|PermissionWrite)
fmt.Println(hasPermission(user, PermissionRead))   // true
fmt.Println(hasPermission(user, PermissionDelete)) // false
user = revokePermission(user, PermissionWrite)
```

### 颜色RGB

```go
// RGB颜色打包
func packRGB(r, g, b uint8) uint32 {
    return uint32(r)<<16 | uint32(g)<<8 | uint32(b)
}

// 解包
func unpackRGB(color uint32) (r, g, b uint8) {
    r = uint8(color >> 16)
    g = uint8(color >> 8)
    b = uint8(color)
    return
}

// 使用
color := packRGB(255, 128, 64)
r, g, b := unpackRGB(color)
```

### 状态标志

```go
// 网络包标志
const (
    FlagSYN = 1 << iota
    FlagACK
    FlagFIN
    FlagRST
    FlagPSH
    FlagURG
)

type Packet struct {
    flags uint8
}

func (p *Packet) Set(flag uint8) {
    p.flags |= flag
}

func (p *Packet) Has(flag uint8) bool {
    return p.flags&flag != 0
}
```

---

## 学习清单

- [ ] 掌握六种位运算符
- [ ] 掌握位运算常见应用
- [ ] 掌握位域操作

---

## 参考资料

- [Go语言规范 - 算术运算符](https://go.dev/ref/spec#Arithmetic_operators)
