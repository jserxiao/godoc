# 递归

> Go语言递归函数

---

## 目录

- [递归基础](#递归基础)
- [经典案例](#经典案例)
- [递归优化](#递归优化)

---

## 递归基础

### 什么是递归

函数直接或间接调用自身。

```go
// 直接递归
func factorial(n int) int {
    if n <= 1 {
        return 1  // 基准情况
    }
    return n * factorial(n-1)  // 递归调用
}
```

### 递归要素

```
递归 = 基准情况 + 递归调用

1. 基准情况：终止递归
2. 递归调用：问题规模缩小
3. 终止条件：必须能到达基准情况
```

---

## 经典案例

### 阶乘

```go
func factorial(n int) int {
    if n <= 1 {
        return 1
    }
    return n * factorial(n-1)
}

factorial(5)  // 120
```

### 斐波那契数列

```go
// 简单递归（效率低）
func fib(n int) int {
    if n <= 1 {
        return n
    }
    return fib(n-1) + fib(n-2)
}

// 带缓存优化
func fibMemo(n int, memo map[int]int) int {
    if n <= 1 {
        return n
    }
    if v, ok := memo[n]; ok {
        return v
    }
    memo[n] = fibMemo(n-1, memo) + fibMemo(n-2, memo)
    return memo[n]
}

// 迭代版本
func fibIter(n int) int {
    if n <= 1 {
        return n
    }
    a, b := 0, 1
    for i := 2; i <= n; i++ {
        a, b = b, a+b
    }
    return b
}
```

### 二叉树遍历

```go
type TreeNode struct {
    Val   int
    Left  *TreeNode
    Right *TreeNode
}

// 前序遍历
func preorder(root *TreeNode) {
    if root == nil {
        return
    }
    fmt.Println(root.Val)
    preorder(root.Left)
    preorder(root.Right)
}

// 中序遍历
func inorder(root *TreeNode) {
    if root == nil {
        return
    }
    inorder(root.Left)
    fmt.Println(root.Val)
    inorder(root.Right)
}

// 后序遍历
func postorder(root *TreeNode) {
    if root == nil {
        return
    }
    postorder(root.Left)
    postorder(root.Right)
    fmt.Println(root.Val)
}
```

### 汉诺塔

```go
func hanoi(n int, from, to, aux string) {
    if n == 1 {
        fmt.Printf("移动 %d: %s -> %s\n", n, from, to)
        return
    }
    hanoi(n-1, from, aux, to)
    fmt.Printf("移动 %d: %s -> %s\n", n, from, to)
    hanoi(n-1, aux, to, from)
}

hanoi(3, "A", "C", "B")
```

### 快速排序

```go
func quickSort(arr []int) []int {
    if len(arr) <= 1 {
        return arr
    }
    
    pivot := arr[0]
    var left, right []int
    
    for _, v := range arr[1:] {
        if v < pivot {
            left = append(left, v)
        } else {
            right = append(right, v)
        }
    }
    
    result := append(quickSort(left), pivot)
    result = append(result, quickSort(right)...)
    return result
}
```

---

## 递归优化

### 尾递归

```go
// 普通递归
func factorial(n int) int {
    if n <= 1 {
        return 1
    }
    return n * factorial(n-1)  // 乘法在递归后
}

// 尾递归
func factorialTail(n, acc int) int {
    if n <= 1 {
        return acc
    }
    return factorialTail(n-1, n*acc)  // 递归是最后操作
}

factorialTail(5, 1)  // 120
```

### 记忆化

```go
func memoize[T any, R any](fn func(T) R) func(T) R {
    cache := make(map[any]R)
    return func(x T) R {
        if v, ok := cache[x]; ok {
            return v
        }
        result := fn(x)
        cache[x] = result
        return result
    }
}

// 使用
var fibMem = memoize(func(n int) int {
    if n <= 1 {
        return n
    }
    return fibMem(n-1) + fibMem(n-2)
})
```

### 转换为迭代

```go
// 递归版
func sumRec(n int) int {
    if n == 0 {
        return 0
    }
    return n + sumRec(n-1)
}

// 迭代版
func sumIter(n int) int {
    total := 0
    for i := 1; i <= n; i++ {
        total += i
    }
    return total
}
```

---

## 学习清单

- [ ] 理解递归的概念
- [ ] 掌握经典递归案例
- [ ] 掌握递归优化方法

---

## 参考资料

- [递归算法](https://en.wikipedia.org/wiki/Recursion_(computer_science))
