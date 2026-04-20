# 实际应用

> CGO在实际项目中的应用案例

## 调用SQLite

```go
package main

/*
#cgo LDFLAGS: -lsqlite3
#include <sqlite3.h>
#include <stdlib.h>

// 辅助函数：执行SQL
int execSQL(sqlite3* db, const char* sql) {
    char* errMsg = NULL;
    int rc = sqlite3_exec(db, sql, NULL, NULL, &errMsg);
    if (errMsg != NULL) {
        sqlite3_free(errMsg);
    }
    return rc;
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // 打开数据库
    var db *C.sqlite3
    dbName := C.CString("test.db")
    defer C.free(unsafe.Pointer(dbName))
    
    rc := C.sqlite3_open(dbName, &db)
    if rc != 0 {
        fmt.Printf("Can't open database: %s\n", C.GoString(C.sqlite3_errmsg(db)))
        return
    }
    defer C.sqlite3_close(db)
    
    // 创建表
    sql := C.CString(`
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            age INTEGER
        )
    `)
    defer C.free(unsafe.Pointer(sql))
    
    if C.execSQL(db, sql) != 0 {
        fmt.Printf("SQL error: %s\n", C.GoString(C.sqlite3_errmsg(db)))
        return
    }
    
    fmt.Println("Database created successfully")
}
```

## 调用OpenSSL

```go
package main

/*
#cgo LDFLAGS: -lssl -lcrypto
#include <openssl/md5.h>
#include <openssl/sha.h>
#include <string.h>
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func MD5(data []byte) []byte {
    result := make([]byte, C.MD5_DIGEST_LENGTH)
    C.MD5(
        (*C.uchar)(unsafe.Pointer(&data[0])),
        C.size_t(len(data)),
        (*C.uchar)(unsafe.Pointer(&result[0])),
    )
    return result
}

func SHA256(data []byte) []byte {
    result := make([]byte, C.SHA256_DIGEST_LENGTH)
    C.SHA256(
        (*C.uchar)(unsafe.Pointer(&data[0])),
        C.size_t(len(data)),
        (*C.uchar)(unsafe.Pointer(&result[0])),
    )
    return result
}

func main() {
    data := []byte("hello world")
    
    md5 := MD5(data)
    fmt.Printf("MD5: %x\n", md5)
    
    sha := SHA256(data)
    fmt.Printf("SHA256: %x\n", sha)
}
```

## 调用系统API

```go
// Windows API示例
package main

/*
#cgo windows LDFLAGS: -lkernel32 -luser32
#include <windows.h>
*/
import "C"
import "fmt"

func main() {
    // 获取系统信息
    var sysInfo C.SYSTEM_INFO
    C.GetSystemInfo(&sysInfo)
    
    fmt.Printf("Number of processors: %d\n", sysInfo.dwNumberOfProcessors)
    
    // 显示消息框
    C.MessageBoxW(
        nil,
        (*C.ushort)(unsafe.StringToUTF16Ptr("Hello from Go!")),
        (*C.ushort)(unsafe.StringToUTF16Ptr("CGO Demo")),
        C.MB_OK,
    )
}
```

## 使用第三方C库

```go
package main

/*
#cgo CFLAGS: -I/usr/local/include
#cgo LDFLAGS: -L/usr/local/lib -lz
#include <zlib.h>
#include <stdlib.h>
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func Compress(data []byte) []byte {
    srcLen := C.uLong(len(data))
    dstLen := C.uLong(C.compressBound(srcLen))
    
    dst := make([]byte, dstLen)
    
    result := C.compress(
        (*C.Bytef)(unsafe.Pointer(&dst[0])),
        &dstLen,
        (*C.Bytef)(unsafe.Pointer(&data[0])),
        srcLen,
    )
    
    if result != C.Z_OK {
        return nil
    }
    
    return dst[:dstLen]
}

func main() {
    data := []byte("hello world, this is a test string for compression")
    compressed := Compress(data)
    
    fmt.Printf("Original size: %d\n", len(data))
    fmt.Printf("Compressed size: %d\n", len(compressed))
}
```

## 学习要点

- 掌握调用第三方C库的方法
- 了解常用库（SQLite、OpenSSL）的使用
- 理解跨平台编译选项的配置
- 熟悉内存管理和错误处理
