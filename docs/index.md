# 🛠️ 阿里云部署 OpenClaw + 元宝关联 + 百度网盘控制 技术指南

## 总览

> **日期**: 2026年05月01日 (实操验证版)
> **环境**: 阿里云 ECS (Alibaba Cloud Linux 3 / CentOS 7+ / Ubuntu 22.04+)
> **目标**: 在阿里云服务器上部署 OpenClaw，关联元宝实现 7×24 小时控制，并配置百度网盘 Skill

OpenClaw 是一个开源 AI 智能体 Gateway，部署到阿里云 ECS 后可通过元宝 App 远程控制，实现 7×24 小时在线的个人 AI 助手。配合百度网盘 Skill，可让 AI 直接读取、搜索、转存你的网盘文件。

本指南涵盖：**服务器环境准备 → 安装 → systemd 保活 → 安全组放行 → Dashboard 登录 → 配模型 API → ✅ 7×24 可用**。

## 执行环境

| 环境 | 图标 | 如何进入 | 干什么 |
|------|------|----------|--------|
| **ECS 终端** | 🖥️ | SSH 连接服务器 | 安装依赖、Node.js、OpenClaw、systemd 服务 |
| **浏览器** | 🌐 | Chrome/Edge | 访问 Gateway Dashboard、阿里云安全组 |
| **手机 App** | 📱 | 元宝/微信 App | 接收推送通知、与 AI 对话 |

> ⚠️ **常见错误**：在 Windows 本地 PowerShell 里粘贴 `sudo dnf install` → 必定失败。请确认你当前在哪个环境。

## 路线图

```
购买 ECS → 环境配置 → 安装 OpenClaw → onboard 跳过插件 → systemd 保活 → 安全组放行 → Dashboard 登录 → 配模型 API → ✅ 7×24 可用
```

## 导航

- [部署指南](deployment.md) — 完整的安装步骤
- [常见问题](faq.md) — 12 个常见问题与解决方案
- [命令速查](commands.md) — 常用命令快速参考