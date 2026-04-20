# 时间日期

> Go语言的时间日期处理：time包详解

---

## 目录

- [时间基础](#时间基础)
- [时间格式化](#时间格式化)
- [时间计算](#时间计算)
- [定时器](#定时器)
- [时区处理](#时区处理)
- [实战案例](#实战案例)

---

## 时间基础

### 时间获取

```go
import "time"

// 当前时间
now := time.Now()

// 时间分量
year := now.Year()
month := now.Month()
day := now.Day()
hour := now.Hour()
minute := now.Minute()
second := now.Second()
nanosecond := now.Nanosecond()

// 星期
weekday := now.Weekday()  // time.Sunday, time.Monday, ...
weekdayNum := int(weekday) // 0=Sunday, 1=Monday, ...

// 年月日
yearDay := now.YearDay()   // 一年中第几天
unix := now.Unix()         // Unix时间戳（秒）
unixNano := now.UnixNano() // Unix时间戳（纳秒）
```

### 时间创建

```go
// Date创建
t := time.Date(2024, time.January, 15, 10, 30, 0, 0, time.Local)

// Unix时间戳创建
t := time.Unix(1705312200, 0)      // 秒
t := time.Unix(0, 1705312200000000000) // 纳秒

// 零值
var t time.Time  // 零值：0001-01-01 00:00:00 +0000 UTC
t.IsZero()       // true
```

### 时间常量

```go
const (
    Nanosecond  time.Duration = 1
    Microsecond               = 1000 * Nanosecond
    Millisecond               = 1000 * Microsecond
    Second                    = 1000 * Millisecond
    Minute                    = 60 * Second
    Hour                      = 60 * Minute
)

// 使用
d := 5 * time.Second
d := 10 * time.Minute
d := 100 * time.Millisecond
```

---

## 时间格式化

### 格式化规则

Go使用**示例时间**进行格式化，而不是传统的格式字符串：

```
2006-01-02 15:04:05.999999999 -0700 MST
```

记忆方法：**2006-01-02 15:04:05** 对应 **1 2 3 4 5 6 7**

| 格式 | 说明 | 示例 |
|------|------|------|
| `2006` | 年 | 2024 |
| `01` | 月 | 01-12 |
| `02` | 日 | 01-31 |
| `15` | 时（24小时制） | 00-23 |
| `03` | 时（12小时制） | 01-12 |
| `04` | 分 | 00-59 |
| `05` | 秒 | 00-59 |
| `.999` | 毫秒 | .123 |
| `.999999` | 微秒 | .123456 |
| `.999999999` | 纳秒 | .123456789 |
| `PM` | AM/PM | PM |
| `MST` | 时区 | CST |
| `-0700` | 时区偏移 | +0800 |
| `Monday` | 星期全名 | Monday |
| `Mon` | 星期缩写 | Mon |
| `January` | 月全名 | January |
| `Jan` | 月缩写 | Jan |

### 格式化示例

```go
now := time.Now()

// 标准格式
fmt.Println(now.Format("2006-01-02 15:04:05"))
// 输出: 2024-01-15 10:30:00

// 日期
fmt.Println(now.Format("2006-01-02"))      // 2024-01-15
fmt.Println(now.Format("01/02/2006"))      // 01/15/2024
fmt.Println(now.Format("2006年01月02日"))    // 2024年01月15日

// 时间
fmt.Println(now.Format("15:04:05"))        // 10:30:00
fmt.Println(now.Format("03:04:05 PM"))     // 10:30:00 AM

// 带毫秒
fmt.Println(now.Format("2006-01-02 15:04:05.000"))

// 星期
fmt.Println(now.Format("2006-01-02 Monday"))  // 2024-01-15 Monday

// 预定义格式
fmt.Println(now.Format(time.RFC3339))      // 2024-01-15T10:30:00+08:00
fmt.Println(now.Format(time.RFC1123))      // Mon, 15 Jan 2024 10:30:00 CST
fmt.Println(now.Format(time.Kitchen))      // 10:30AM
fmt.Println(now.Format(time.Stamp))        // Jan 15 10:30:00
```

### 解析时间

```go
// 解析时间字符串
t, err := time.Parse("2006-01-02", "2024-01-15")
t, err := time.Parse("2006-01-02 15:04:05", "2024-01-15 10:30:00")

// 在本地时区解析
t, err := time.ParseInLocation("2006-01-02 15:04:05", "2024-01-15 10:30:00", time.Local)

// 解析RFC3339格式
t, err := time.Parse(time.RFC3339, "2024-01-15T10:30:00+08:00")

// 解析带毫秒
t, err := time.Parse("2006-01-02 15:04:05.000", "2024-01-15 10:30:00.123")

// 解析灵活日期
func parseDate(s string) (time.Time, error) {
    layouts := []string{
        "2006-01-02",
        "2006/01/02",
        "01/02/2006",
        "Jan 2, 2006",
        "2 Jan 2006",
    }
    
    for _, layout := range layouts {
        if t, err := time.Parse(layout, s); err == nil {
            return t, nil
        }
    }
    return time.Time{}, fmt.Errorf("无法解析日期: %s", s)
}
```

---

## 时间计算

### 加减操作

```go
now := time.Now()

// 加时间
tomorrow := now.Add(24 * time.Hour)
nextWeek := now.Add(7 * 24 * time.Hour)
nextMonth := now.AddDate(0, 1, 0)
nextYear := now.AddDate(1, 0, 0)

// 减时间
yesterday := now.Add(-24 * time.Hour)

// AddDate（年月日）
later := now.AddDate(1, 2, 3)  // 1年2月3天后
```

### 时间差

```go
t1 := time.Now()
t2 := t1.Add(2 * time.Hour)

// 计算差值
duration := t2.Sub(t1)
fmt.Println(duration)            // 2h0m0s
fmt.Println(duration.Hours())    // 2
fmt.Println(duration.Minutes())  // 120
fmt.Println(duration.Seconds())  // 7200

// 毫秒、微秒、纳秒
fmt.Println(duration.Milliseconds())
fmt.Println(duration.Microseconds())
fmt.Println(duration.Nanoseconds())
```

### 时间比较

```go
t1 := time.Now()
t2 := t1.Add(time.Hour)

// 比较
before := t1.Before(t2)   // true
after := t1.After(t2)     // false
equal := t1.Equal(t1)     // true

// 判断是否在范围内
func inRange(t, start, end time.Time) bool {
    return (t.After(start) || t.Equal(start)) && t.Before(end)
}
```

### 截断和舍入

```go
t := time.Now()

// 截断到整小时
truncated := t.Truncate(time.Hour)

// 截断到整分钟
truncated = t.Truncate(time.Minute)

// 四舍五入到最近的小时
rounded := t.Round(time.Hour)

// 四舍五入到最近的分钟
rounded = t.Round(time.Minute)
```

### Duration解析

```go
// 解析Duration字符串
d, err := time.ParseDuration("1h30m")
d, err := time.ParseDuration("2h45m10s")
d, err := time.ParseDuration("300ms")
d, err := time.ParseDuration("1.5h")

// 支持的单位
// ns - 纳秒
// us, µs - 微秒
// ms - 毫秒
// s - 秒
// m - 分钟
// h - 小时
```

---

## 定时器

### Timer（一次性）

```go
// 创建Timer
timer := time.NewTimer(2 * time.Second)

// 等待触发
<-timer.C
fmt.Println("Timer expired")

// 简化写法
<-time.After(2 * time.Second)

// 停止Timer
timer := time.NewTimer(2 * time.Second)
go func() {
    time.Sleep(time.Second)
    timer.Stop()  // 1秒后停止，2秒不会触发
}()

// 重置Timer
timer.Reset(time.Second)
```

### Ticker（周期性）

```go
// 创建Ticker
ticker := time.NewTicker(time.Second)
defer ticker.Stop()

for t := range ticker.C {
    fmt.Println("Tick at", t)
}

// 或使用select
for {
    select {
    case t := <-ticker.C:
        fmt.Println("Tick at", t)
    case <-done:
        return
    }
}

// 简化写法（无法停止）
for range time.Tick(time.Second) {
    fmt.Println("tick")
}
```

### AfterFunc

```go
// 延迟执行函数
timer := time.AfterFunc(2*time.Second, func() {
    fmt.Println("延迟执行")
})

// 可以取消
timer.Stop()
```

### 超时控制

```go
// 带超时的操作
func doWithTimeout(timeout time.Duration) error {
    done := make(chan error, 1)
    
    go func() {
        done <- slowOperation()
    }()
    
    select {
    case err := <-done:
        return err
    case <-time.After(timeout):
        return fmt.Errorf("操作超时")
    }
}

// 使用Context更优雅
func doWithContext(ctx context.Context) error {
    done := make(chan error, 1)
    go func() {
        done <- slowOperation()
    }()
    
    select {
    case err := <-done:
        return err
    case <-ctx.Done():
        return ctx.Err()
    }
}
```

---

## 时区处理

### 获取时区

```go
// 本地时区
local := time.Local

// UTC时区
utc := time.UTC

// 加载时区
loc, err := time.LoadLocation("Asia/Shanghai")
loc, err := time.LoadLocation("America/New_York")
loc, err := time.LoadLocation("Europe/London")

// 固定偏移
loc := time.FixedZone("CST", 8*60*60) // UTC+8
```

### 时间转换

```go
now := time.Now()

// 转换为UTC
utc := now.UTC()

// 转换为本地时间
local := now.Local()

// 转换到指定时区
shanghai, _ := time.LoadLocation("Asia/Shanghai")
shanghaiTime := now.In(shanghai)

// 获取时区信息
name, offset := now.Zone()
fmt.Println(name, offset)  // CST 28800
```

### 时区处理示例

```go
// 显示多时区时间
func showTimeZones(t time.Time) {
    zones := []struct {
        name string
        loc  *time.Location
    }{
        {"北京", mustLoadLocation("Asia/Shanghai")},
        {"纽约", mustLoadLocation("America/New_York")},
        {"伦敦", mustLoadLocation("Europe/London")},
        {"东京", mustLoadLocation("Asia/Tokyo")},
    }
    
    for _, z := range zones {
        fmt.Printf("%s: %s\n", z.name, t.In(z.loc).Format("2006-01-02 15:04:05"))
    }
}

func mustLoadLocation(name string) *time.Location {
    loc, err := time.LoadLocation(name)
    if err != nil {
        panic(err)
    }
    return loc
}
```

---

## 实战案例

### 倒计时

```go
func countdown(seconds int) {
    for i := seconds; i > 0; i-- {
        fmt.Printf("\r倒计时: %d秒", i)
        time.Sleep(time.Second)
    }
    fmt.Println("\r倒计时完成！")
}
```

### 执行时间测量

```go
// 方法1：time.Since
func measureTime(name string, fn func()) {
    start := time.Now()
    fn()
    elapsed := time.Since(start)
    fmt.Printf("%s 耗时: %v\n", name, elapsed)
}

// 方法2：defer
func measureTimeDefer(name string) func() {
    start := time.Now()
    return func() {
        fmt.Printf("%s 耗时: %v\n", name, time.Since(start))
    }
}

func main() {
    defer measureTimeDefer("main")()
    // 做一些事情
    time.Sleep(time.Second)
}
```

### 工作日计算

```go
// 判断是否工作日
func isWorkday(t time.Time) bool {
    weekday := t.Weekday()
    return weekday != time.Saturday && weekday != time.Sunday
}

// 计算N个工作日后的日期
func addWorkdays(t time.Time, days int) time.Time {
    result := t
    for days > 0 {
        result = result.AddDate(0, 0, 1)
        if isWorkday(result) {
            days--
        }
    }
    return result
}
```

### 时间窗口

```go
// 滑动时间窗口
type SlidingWindow struct {
    mu        sync.Mutex
    window    time.Duration
    timestamps []time.Time
}

func NewSlidingWindow(window time.Duration) *SlidingWindow {
    return &SlidingWindow{
        window: window,
    }
}

func (w *SlidingWindow) Add() int {
    w.mu.Lock()
    defer w.mu.Unlock()
    
    now := time.Now()
    cutoff := now.Add(-w.window)
    
    // 移除过期的
    valid := w.timestamps[:0]
    for _, t := range w.timestamps {
        if t.After(cutoff) {
            valid = append(valid, t)
        }
    }
    w.timestamps = append(valid, now)
    
    return len(w.timestamps)
}

func (w *SlidingWindow) Count() int {
    w.mu.Lock()
    defer w.mu.Unlock()
    
    now := time.Now()
    cutoff := now.Add(-w.window)
    
    count := 0
    for _, t := range w.timestamps {
        if t.After(cutoff) {
            count++
        }
    }
    return count
}
```

### Cron表达式（简化版）

```go
// 每天指定时间执行
func scheduleDaily(hour, minute int, fn func()) {
    now := time.Now()
    next := time.Date(now.Year(), now.Month(), now.Day(), hour, minute, 0, 0, now.Location())
    
    if next.Before(now) {
        next = next.AddDate(0, 0, 1)  // 明天
    }
    
    time.AfterFunc(next.Sub(now), func() {
        fn()
        scheduleDaily(hour, minute, fn)  // 递归调度下一天
    })
}

// 使用
scheduleDaily(10, 30, func() {
    fmt.Println("每天10:30执行")
})
```

---

## 学习清单

- [ ] 理解Time类型和Duration类型
- [ ] 掌握时间格式化和解析
- [ ] 掌握时间的加减和比较
- [ ] 掌握Timer和Ticker的使用
- [ ] 理解时区处理
- [ ] 能够实现定时任务和超时控制

---

## 参考资料

- [time包文档](https://pkg.go.dev/time)
- [Go时间格式化参考](https://pkg.go.dev/time#pkg-constants)
