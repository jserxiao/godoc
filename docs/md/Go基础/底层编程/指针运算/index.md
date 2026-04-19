# 指针运算

> Go语言unsafe指针运算

---

## 目录

- [unsafe.Pointer](#unsafepointer)
- [指针转换](#指针转换)
- [指针运算](#指针运算)
- [安全使用](#安全使用)

---

## unsafe.Pointer

### 四种指针

```go
// 1. *T：类型指针
var p *int

// 2. unsafe.Pointer：通用指针
var up unsafe.Pointer

// 3. uintptr：整数，可以运算
var u uintptr

// 转换关系
*T ←→ unsafe.Pointer ←→ uintptr
```

### 转换规则

```
        *T
         │
    ←→ unsafe.Pointer ←→ uintptr
         │
        other *T

规则：
1. *T 可以转换为 unsafe.Pointer
2. unsafe.Pointer 可以转换为 *T
3. unsafe.Pointer 可以转换为 uintptr
4. uintptr 可以转换为 unsafe.Pointer
```

---

## 指针转换

### 类型转换

```go
import "unsafe"

// int -> float64 指针转换
func intToFloatBits(n int64) float64 {
    return *(*float64)(unsafe.Pointer(&n))
}

// float64 -> int 指针转换
func floatToIntBits(f float64) int64 {
    return *(*int64)(unsafe.Pointer(&f))
}

// 使用
fmt.Println(intToFloatBits(1))  // 5e-324
```

### 切片转换

```go
// []int -> []byte
func IntSliceToBytes(s []int) []byte {
    var b []byte
    hdr := (*reflect.SliceHeader)(unsafe.Pointer(&b))
    hdr.Len = len(s) * int(unsafe.Sizeof(s[0]))
    hdr.Cap = hdr.Len
    hdr.Data = (*reflect.SliceHeader)(unsafe.Pointer(&s)).Data
    return b
}
```

### 字符串转换

```go
// string -> []byte (零复制)
func StringToBytes(s string) []byte {
    return *(*[]byte)(unsafe.Pointer(
        &struct {
            string
            int
        }{s, len(s)},
    ))
}

// []byte -> string (零复制)
func BytesToString(b []byte) string {
    return *(*string)(unsafe.Pointer(&b))
}
```

---

## 指针运算

### 偏移访问

```go
type MyStruct struct {
    a int
    b int
    c int
}

func main() {
    s := MyStruct{a: 1, b: 2, c: 3}
    
    // 获取字段b的值
    ptr := unsafe.Pointer(&s)
    // 偏移8字节（a的大小）
    bPtr := (*int)(unsafe.Pointer(uintptr(ptr) + unsafe.Sizeof(s.a)))
    fmt.Println(*bPtr)  // 2
}
```

### 数组访问

```go
func accessArray(arr *[5]int, index int) int {
    ptr := unsafe.Pointer(arr)
    size := unsafe.Sizeof(arr[0])
    elemPtr := (*int)(unsafe.Pointer(uintptr(ptr) + uintptr(index)*size))
    return *elemPtr
}

arr := [5]int{10, 20, 30, 40, 50}
fmt.Println(accessArray(&arr, 2))  // 30
```

### 使用unsafe.Offsetof

```go
type Person struct {
    Name string
    Age  int
    City string
}

func main() {
    p := Person{Name: "Alice", Age: 30, City: "Beijing"}
    
    // 通过偏移访问Age字段
    agePtr := (*int)(unsafe.Pointer(
        uintptr(unsafe.Pointer(&p)) + unsafe.Offsetof(p.Age),
    ))
    fmt.Println(*agePtr)  // 30
}
```

---

## 安全使用

### 六条规则

```
1. unsafe.Pointer可以转换为*T（T可以是任意类型）

2. unsafe.Pointer可以转换为uintptr

3. unsafe.Pointer可以转换为uintptr后再转回unsafe.Pointer
   （但不能保留uintptr值）

4. uintptr可以用于指针运算，但结果必须立即转换为unsafe.Pointer

5. 调用unsafe.Pointer(&x)必须确保x有效

6. unsafe.Pointer转换后的指针必须符合原类型的对齐要求
```

### 危险示例

```go
// 危险：uintptr不是指针
func dangerous() {
    var x int = 42
    u := uintptr(unsafe.Pointer(&x))  // uintptr不是指针
    // GC可能在此时移动x，u指向的地址可能无效
    // ...
    p := (*int)(unsafe.Pointer(u))  // 危险！
}

// 安全：立即转换
func safe() {
    var x int = 42
    p := (*int)(unsafe.Pointer(uintptr(unsafe.Pointer(&x)) + 0))
    fmt.Println(*p)
}
```

### 最佳实践

```go
// 使用标准库函数替代unsafe
import "strings"

// 推荐
b := []byte("hello")
s := string(b)  // 复制，但安全

// 不推荐（除非性能关键）
var sb strings.Builder
sb.WriteString("hello")
b := sb.Bytes()  // 零复制，但需要小心
```

---

## 学习清单

- [ ] 理解unsafe.Pointer
- [ ] 掌握指针转换
- [ ] 掌握指针运算
- [ ] 理解安全使用规则

---

## 参考资料

- [unsafe包](https://pkg.go.dev/unsafe)
- [unsafe.Pointer规则](https://go.dev/pkg/unsafe/#Pointer)
