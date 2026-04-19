---
layout: home

hero:
  name: Go学习指南
  text: 全面系统的Go语言学习文档
  tagline: Go语言从入门到精通，涵盖并发、Web开发、微服务
  image:
    src: /hero-image.svg
    alt: Go学习指南
  actions:
    - theme: brand
      text: 开始学习
      link: /Go生态/
    - theme: alt
      text: Go基础
      link: /Go生态/
    - theme: alt
      text: 并发编程
      link: /Go生态/

features:
  - icon: 📜
    title: Go语言全面覆盖
    details: 从基础语法到高级特性，涵盖并发编程、网络编程、微服务架构等核心模块
  - icon: 🌐
    title: Web开发实战
    details: 掌握 Gin、Echo 等主流框架，构建高性能 Web 应用和 RESTful API
  - icon: 🎨
    title: 微服务架构
    details: gRPC、服务发现、配置中心、分布式追踪，构建企业级微服务系统
  - icon: 🔍
    title: 全文搜索
    details: 内置本地搜索功能，快速定位所需知识点，提升学习效率
  - icon: 🌙
    title: 深色模式
    details: 自动适配系统主题，支持亮色/深色模式切换，保护眼睛舒适阅读
  - icon: 📱
    title: 响应式设计
    details: 完美适配桌面端和移动端，随时随地学习Go语言知识
---

<script setup>
import { onMounted } from 'vue'

onMounted(() => {
  // 页面加载动画
  document.querySelectorAll('.VPFeature').forEach((el, i) => {
    el.style.opacity = '0'
    el.style.transform = 'translateY(20px)'
    setTimeout(() => {
      el.style.transition = 'all 0.5s ease'
      el.style.opacity = '1'
      el.style.transform = 'translateY(0)'
    }, 100 + i * 100)
  })
})
</script>
