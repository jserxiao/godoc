# Go学习指南

> 全面系统的 Go语言学习文档站点

## 🚀 快速开始

### 安装依赖

```bash
npm install
```

### 启动开发服务器

```bash
npm run docs:dev
```

访问 http://localhost:5173 查看文档站点

### 构建生产版本

```bash
npm run docs:build
```

### 预览生产版本

```bash
npm run docs:preview
```

## 📚 文档结构

```
docs/
├── .vitepress/          # VitePress 配置
│   ├── config.mts       # 站点配置
│   └── theme/           # 自定义主题
│       ├── index.ts
│       └── custom.css
├── Go生态/              # Go 学习文档
│   ├── 基础语法/
│   ├── 并发编程/
│   ├── Web开发/
│   └── 微服务架构/
└── index.md             # 首页
```

## ✨ 特性

- 🎨 **美观的界面** - 现代化的设计风格，紫色调主题
- 🔍 **全文搜索** - 内置本地搜索功能，快速定位知识点
- 🌙 **深色模式** - 自动适配系统主题，支持手动切换
- 📱 **响应式设计** - 完美适配桌面端和移动端
- 📖 **目录导航** - 清晰的侧边栏和文档目录
- 🌐 **中文优化** - 完全中文化的界面和内容

## 🛠️ 技术栈

- [VitePress](https://vitepress.dev/) - Vue 驱动的静态站点生成器
- [Vue 3](https://vuejs.org/) - 渐进式 JavaScript 框架
- Markdown - 文档编写

## 📝 内容模块

### Go语言核心

1. 基础语法与核心概念
2. 数据类型与变量
3. 函数与方法
4. 结构体与接口
5. 并发编程（Goroutine、Channel）
6. 错误处理
7. 包管理与模块化
8. 文件操作
9. 网络编程
10. 测试与基准测试

### Web开发

1. Gin框架
2. Echo框架
3. 中间件开发
4. RESTful API设计
5. 数据库操作（GORM、sqlx）

### 微服务架构

1. gRPC服务通信
2. 服务发现与注册
3. 配置中心
4. 分布式追踪
5. 容器化部署

## 📄 License

ISC
