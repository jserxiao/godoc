# 加密安全

> Go语言的加密安全：crypto包详解

---

## 目录

- [哈希函数](#哈希函数)
- [对称加密](#对称加密)
- [非对称加密](#非对称加密)
- [数字签名](#数字签名)
- [密码学随机数](#密码学随机数)
- [实战案例](#实战案例)

---

## 哈希函数

### MD5（不推荐用于安全场景）

```go
import (
    "crypto/md5"
    "encoding/hex"
)

func MD5Hash(data string) string {
    h := md5.New()
    h.Write([]byte(data))
    return hex.EncodeToString(h.Sum(nil))
}

// 或使用Sum
hash := md5.Sum([]byte("hello"))
fmt.Printf("%x\n", hash)
```

### SHA256

```go
import (
    "crypto/sha256"
    "encoding/hex"
)

func SHA256Hash(data string) string {
    h := sha256.New()
    h.Write([]byte(data))
    return hex.EncodeToString(h.Sum(nil))
}

// 或使用Sum
hash := sha256.Sum256([]byte("hello"))
fmt.Printf("%x\n", hash)

// SHA512
import "crypto/sha512"
hash := sha512.Sum512([]byte("hello"))
```

### HMAC

```go
import (
    "crypto/hmac"
    "crypto/sha256"
)

func HMACSHA256(data, key string) string {
    h := hmac.New(sha256.New, []byte(key))
    h.Write([]byte(data))
    return hex.EncodeToString(h.Sum(nil))
}

// 验证HMAC
func VerifyHMAC(data, key, expectedHMAC string) bool {
    actualHMAC := HMACSHA256(data, key)
    return hmac.Equal([]byte(actualHMAC), []byte(expectedHMAC))
}
```

---

## 对称加密

### AES加密

```go
import (
    "crypto/aes"
    "crypto/cipher"
    "crypto/rand"
)

// AES-CBC加密
func AESEncrypt(plaintext, key []byte) ([]byte, error) {
    block, err := aes.NewCipher(key)
    if err != nil {
        return nil, err
    }
    
    // PKCS7填充
    blockSize := block.BlockSize()
    padding := blockSize - len(plaintext)%blockSize
    padded := append(plaintext, bytes.Repeat([]byte{byte(padding)}, padding)...)
    
    // 生成IV
    ciphertext := make([]byte, blockSize+len(padded))
    iv := ciphertext[:blockSize]
    if _, err := rand.Read(iv); err != nil {
        return nil, err
    }
    
    // 加密
    mode := cipher.NewCBCEncrypter(block, iv)
    mode.CryptBlocks(ciphertext[blockSize:], padded)
    
    return ciphertext, nil
}

// AES-CBC解密
func AESDecrypt(ciphertext, key []byte) ([]byte, error) {
    block, err := aes.NewCipher(key)
    if err != nil {
        return nil, err
    }
    
    blockSize := block.BlockSize()
    if len(ciphertext) < blockSize {
        return nil, fmt.Errorf("ciphertext too short")
    }
    
    iv := ciphertext[:blockSize]
    ciphertext = ciphertext[blockSize:]
    
    mode := cipher.NewCBCDecrypter(block, iv)
    mode.CryptBlocks(ciphertext, ciphertext)
    
    // 去除PKCS7填充
    padding := int(ciphertext[len(ciphertext)-1])
    return ciphertext[:len(ciphertext)-padding], nil
}
```

### AES-GCM（推荐）

```go
// AES-GCM加密（推荐，更安全简单）
func AESGCMEncrypt(plaintext, key []byte) ([]byte, error) {
    block, err := aes.NewCipher(key)
    if err != nil {
        return nil, err
    }
    
    gcm, err := cipher.NewGCM(block)
    if err != nil {
        return nil, err
    }
    
    // 生成nonce
    nonce := make([]byte, gcm.NonceSize())
    if _, err := rand.Read(nonce); err != nil {
        return nil, err
    }
    
    // 加密并附加认证标签
    ciphertext := gcm.Seal(nil, nonce, plaintext, nil)
    return append(nonce, ciphertext...), nil
}

// AES-GCM解密
func AESGCMDecrypt(ciphertext, key []byte) ([]byte, error) {
    block, err := aes.NewCipher(key)
    if err != nil {
        return nil, err
    }
    
    gcm, err := cipher.NewGCM(block)
    if err != nil {
        return nil, err
    }
    
    nonceSize := gcm.NonceSize()
    if len(ciphertext) < nonceSize {
        return nil, fmt.Errorf("ciphertext too short")
    }
    
    nonce, ciphertext := ciphertext[:nonceSize], ciphertext[nonceSize:]
    return gcm.Open(nil, nonce, ciphertext, nil)
}
```

---

## 非对称加密

### RSA密钥生成

```go
import (
    "crypto/rsa"
    "crypto/x509"
    "encoding/pem"
)

// 生成RSA密钥对
func GenerateRSAKeyPair(bits int) (*rsa.PrivateKey, error) {
    return rsa.GenerateKey(rand.Reader, bits)
}

// 导出私钥为PEM
func ExportPrivateKeyPEM(key *rsa.PrivateKey) []byte {
    der := x509.MarshalPKCS1PrivateKey(key)
    block := &pem.Block{
        Type:  "RSA PRIVATE KEY",
        Bytes: der,
    }
    return pem.EncodeToMemory(block)
}

// 导出公钥为PEM
func ExportPublicKeyPEM(key *rsa.PublicKey) ([]byte, error) {
    der, err := x509.MarshalPKIXPublicKey(key)
    if err != nil {
        return nil, err
    }
    block := &pem.Block{
        Type:  "PUBLIC KEY",
        Bytes: der,
    }
    return pem.EncodeToMemory(block), nil
}
```

### RSA加密解密

```go
// RSA加密
func RSAEncrypt(plaintext []byte, key *rsa.PublicKey) ([]byte, error) {
    return rsa.EncryptPKCS1v15(rand.Reader, key, plaintext)
}

// RSA解密
func RSADecrypt(ciphertext []byte, key *rsa.PrivateKey) ([]byte, error) {
    return rsa.DecryptPKCS1v15(rand.Reader, key, ciphertext)
}

// RSA-OAEP（更安全）
func RSAOAEPEncrypt(plaintext []byte, key *rsa.PublicKey) ([]byte, error) {
    hash := sha256.New()
    return rsa.EncryptOAEP(hash, rand.Reader, key, plaintext, nil)
}

func RSAOAEPDecrypt(ciphertext []byte, key *rsa.PrivateKey) ([]byte, error) {
    hash := sha256.New()
    return rsa.DecryptOAEP(hash, rand.Reader, key, ciphertext, nil)
}
```

---

## 数字签名

### RSA签名验证

```go
import "crypto/sha256"

// 签名
func RSASign(data []byte, key *rsa.PrivateKey) ([]byte, error) {
    hashed := sha256.Sum256(data)
    return rsa.SignPKCS1v15(rand.Reader, key, crypto.SHA256, hashed[:])
}

// 验证签名
func RSAVerify(data, signature []byte, key *rsa.PublicKey) error {
    hashed := sha256.Sum256(data)
    return rsa.VerifyPKCS1v15(key, crypto.SHA256, hashed[:], signature)
}
```

### ECDSA签名

```go
import (
    "crypto/ecdsa"
    "crypto/elliptic"
)

// 生成ECDSA密钥对
func GenerateECDSAKey() (*ecdsa.PrivateKey, error) {
    return ecdsa.GenerateKey(elliptic.P256(), rand.Reader)
}

// ECDSA签名
func ECDSASign(data []byte, key *ecdsa.PrivateKey) (r, s *big.Int, err error) {
    hashed := sha256.Sum256(data)
    return ecdsa.Sign(rand.Reader, key, hashed[:])
}

// ECDSA验证
func ECDSAVerify(data []byte, r, s *big.Int, key *ecdsa.PublicKey) bool {
    hashed := sha256.Sum256(data)
    return ecdsa.Verify(key, hashed[:], r, s)
}
```

---

## 密码学随机数

### crypto/rand

```go
import (
    "crypto/rand"
    "math/big"
    "encoding/hex"
)

// 生成随机字节
func RandomBytes(n int) ([]byte, error) {
    b := make([]byte, n)
    _, err := rand.Read(b)
    return b, err
}

// 生成随机字符串
func RandomString(n int) (string, error) {
    b, err := RandomBytes(n)
    if err != nil {
        return "", err
    }
    return hex.EncodeToString(b), nil
}

// 生成随机整数
func RandomInt(max int64) (int64, error) {
    n, err := rand.Int(rand.Reader, big.NewInt(max))
    if err != nil {
        return 0, err
    }
    return n.Int64(), nil
}

// 生成安全的随机密码
func GeneratePassword(length int) (string, error) {
    const charset = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*"
    
    password := make([]byte, length)
    for i := range password {
        n, err := rand.Int(rand.Reader, big.NewInt(int64(len(charset))))
        if err != nil {
            return "", err
        }
        password[i] = charset[n.Int64()]
    }
    return string(password), nil
}
```

---

## 实战案例

### 密码存储

```go
import "golang.org/x/crypto/bcrypt"

// 哈希密码
func HashPassword(password string) (string, error) {
    bytes, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
    return string(bytes), err
}

// 验证密码
func CheckPassword(password, hash string) bool {
    err := bcrypt.CompareHashAndPassword([]byte(hash), []byte(password))
    return err == nil
}
```

### JWT令牌

```go
import "github.com/golang-jwt/jwt/v5"

type Claims struct {
    UserID int    `json:"user_id"`
    Role   string `json:"role"`
    jwt.RegisteredClaims
}

var jwtSecret = []byte("your-secret-key")

// 生成JWT
func GenerateJWT(userID int, role string) (string, error) {
    claims := Claims{
        UserID: userID,
        Role:   role,
        RegisteredClaims: jwt.RegisteredClaims{
            ExpiresAt: jwt.NewNumericDate(time.Now().Add(24 * time.Hour)),
            IssuedAt:  jwt.NewNumericDate(time.Now()),
            Issuer:    "myapp",
        },
    }
    
    token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
    return token.SignedString(jwtSecret)
}

// 解析JWT
func ParseJWT(tokenString string) (*Claims, error) {
    token, err := jwt.ParseWithClaims(tokenString, &Claims{}, func(token *jwt.Token) (interface{}, error) {
        return jwtSecret, nil
    })
    
    if err != nil {
        return nil, err
    }
    
    if claims, ok := token.Claims.(*Claims); ok && token.Valid {
        return claims, nil
    }
    
    return nil, fmt.Errorf("invalid token")
}
```

### 加密配置

```go
type EncryptionConfig struct {
    Key string `json:"key"`
}

type SecureConfig struct {
    AESKey []byte
}

func LoadSecureConfig(path string) (*SecureConfig, error) {
    // 从环境变量获取密钥
    keyHex := os.Getenv("ENCRYPTION_KEY")
    if keyHex == "" {
        return nil, fmt.Errorf("ENCRYPTION_KEY not set")
    }
    
    key, err := hex.DecodeString(keyHex)
    if err != nil {
        return nil, err
    }
    
    if len(key) != 32 {
        return nil, fmt.Errorf("key must be 32 bytes for AES-256")
    }
    
    return &SecureConfig{AESKey: key}, nil
}
```

---

## 学习清单

- [ ] 掌握哈希函数的使用
- [ ] 掌握HMAC的使用
- [ ] 掌握AES加密解密
- [ ] 掌握RSA加密解密
- [ ] 掌握数字签名
- [ ] 掌握密码学随机数生成

---

## 参考资料

- [crypto包文档](https://pkg.go.dev/crypto)
- [Go加密标准库](https://go.dev/src/crypto/)
- [OWASP加密指南](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
