# 部署指南

## 前置条件

| 要求 | 说明 |
|------|------|
| 阿里云 ECS | 最低 2核4GB，推荐 4核8GB，系统选 Alibaba Cloud Linux 3 或 Ubuntu 22.04 |
| 公网 IP | 需要公网可访问 |
| 安全组 | 放行 TCP 18997（以 `openclaw gateway status` 显示为准） |
| Node.js | ≥ v22.12（2026 版强制要求） |
| npm | ≥ 10.0.0 |

## 步骤 1:系统依赖安装

> 🖥️ **ECS 终端** — SSH 登录服务器后执行

```bash
sudo dnf update -y --disablerepo=docker-ce-stable
sudo dnf install -y git python3
```

> ⚠️ **不要安装 epel-release**：Alibaba Cloud Linux 3 自带优化版 EPEL，手动装会冲突。遇到此问题请参考 [问题 1:epel-release 冲突](faq.md#问题1-epelrelease冲突)。

## 步骤 2:安装 Node.js v24 LTS

> 🖥️ **ECS 终端**

2026 版 OpenClaw 强制要求 Node.js ≥ v22.12，低于此版本 npm 会安装空占位符。

```bash
curl -fsSL https://rpm.nodesource.com/setup_24.x | sudo bash -
sudo dnf install -y nodejs
node -v
npm -v
```

> ⚠️ 如果版本低于 v22.12，请参考 [问题 2:Node.js 版本过低](faq.md#问题2-nodejs版本过低)。

## 步骤 3:安装 OpenClaw

> ⚠️ onboard 阶段不要选任何插件

> 🖥️ **ECS 终端**

```bash
npm config set registry https://registry.npmmirror.com
sudo npm install -g openclaw@latest
openclaw --version
openclaw onboard
```

> ⚠️ **onboard 时除了 Provider + API Key，其他全部 Skip**。详见 [问题 9:插件 SDK 不兼容](faq.md#问题9-插件sdk不兼容)。

> ⚠️ 如果安装后报 `command not found`，参考 [问题 3:openclaw 命令找不到](faq.md#问题3-openclaw命令找不到)。

## 步骤 4:配置 Gateway 为系统服务（7×24 运行）⭐ 最关键

> 🖥️ **ECS 终端**

这是整个部署的核心。没有这一步，SSH 终端一关 openclaw 就停。使用 openclaw 官方命令注册 systemd 服务，实现**开机自启 + 崩溃自动重启**。

**先获取 Token：**

```bash
grep '"token"' ~/.openclaw/openclaw.json
```

**然后用官方命令注册服务：**

```bash
openclaw gateway install --token 你的token
openclaw gateway status
```

> ⚠️ **不要手写 systemd service 文件**。遇到问题参考 [问题 11:systemd 手动配置常见坑](faq.md#问题11-systemd手动配置常见坑)。

> 🧪 **验证 7×24 保活**：`sudo reboot` 重启服务器，2 分钟后浏览器访问 Dashboard，能打开即成功。

## 步骤 5:安全组放行 + 获取 Dashboard 地址

> 🖥️ **ECS 终端** | 🌐 **浏览器**

```bash
openclaw gateway status
```

> ⚠️ **端口陷阱**：`gateway status` 显示的才是真实端口，不要只看 `openclaw config get gateway.port`。详见 [问题 10:端口与配置不一致](faq.md#问题10-端口配置不一致)。

🌐 **浏览器**：阿里云控制台 → ECS → 安全组 → 入方向 → 添加规则：
- **端口**：TCP **18997**（以 `gateway status` 输出为准）
- **授权对象**：0.0.0.0/0

🌐 **浏览器**访问 Dashboard URL（**注意带数字路径后缀**，不是裸 IP:端口）：

```
http://47.96.171.26:18997/49370933/
```

> ⚠️ 浏览器可能提示 HTTPS 不安全，参考 [问题 4:浏览器无法访问 Gateway](faq.md#问题4-浏览器无法访问gateway)。

## 使用指南

### 基础操作

| 操作 | 命令 | 在哪执行 |
|------|------|----------|
| 查看状态 | `openclaw gateway status` | 🖥️ |
| 重启 Gateway | `openclaw gateway restart` | 🖥️ |
| 查看日志 | `journalctl -u openclaw-gateway --no-pager -n 20` | 🖥️ |
| Dashboard | `http://公网IP:18997/路径/` | 🌐 |

### 元宝关联（⏳ 待插件更新）

> 元宝/飞书/企微插件与 openclaw 2026.4.27 的插件 SDK 不兼容，报 `Cannot find module root-alias.cjs/xxx`。
> 临时替代：使用 **Server酱微信推送** 接收通知（详见 [Server酱配置](#server酱配置)）。

关联方式（待插件更新后可用）：
- **方式一（命令接入）**：元宝 App → 关联已有 OpenClaw → 选「运行命令」→ Dashboard 粘贴执行
- **方式二（通道配置）**：元宝 App 拿到 AppID/AppSecret → SSH 后 `openclaw config set` 配置

### 百度网盘 Skill（⏳ 待安装）

ECS 无法直接访问 GitHub/ClawHub，建议本地下载 skill 后 scp 上传。

**安装（本地电脑执行）：**

```bash
git clone https://github.com/clawhub/baidunetdisk-skill.git
scp -r baidunetdisk-skill admin@47.96.171.26:~/.openclaw/skills/
```

**获取凭证（BDUSS + STOKEN）**：
> 🌐 浏览器打开 [pan.baidu.com](https://pan.baidu.com) 登录 → F12 → Application → Cookies → 找到 `BDUSS` 和 `STOKEN`

**配置凭证**：

```bash
export BAIDU_BDUSS="你的BDUSS"
export BAIDU_STOKEN="你的STOKEN"
```

> ⚠️ BDUSS 过期会报 -6 错误，参考 [问题 6:百度网盘 -6 错误](faq.md#问题6-百度网盘-6错误)。

## Server酱配置

手机微信接收 openclaw 通知，免费不需要客户端。

1. 🌐 浏览器打开 [sct.ftqq.com](https://sct.ftqq.com)，微信扫码登录
2. 获取 **SendKey**
3. 测试推送：

```bash
curl -s "https://sctapi.ftqq.com/你的SendKey.send" -d "title=测试&desp=OpenClaw已连接"
```

**定时推送**：

```bash
crontab -e
# 添加: 0 8 * * * curl -s "https://sctapi.ftqq.com/你的SendKey.send" -d "title=早安&desp=OpenClaw就绪"
```

**监控元宝插件更新**：

```bash
cat > ~/check-yuanbao-update.sh << 'EOF'
#!/bin/bash
LOCAL=$(npm view openclaw-plugin-yuanbao version 2>/dev/null)
CURRENT=$(grep version ~/.openclaw/extensions/openclaw-plugin-yuanbao/package.json 2>/dev/null | head -1 | sed 's/.*"version": "\(.*\)".*/\1/')
if [ -n "$LOCAL" ] && [ "$LOCAL" != "$CURRENT" ]; then
  curl -s "https://sctapi.ftqq.com/你的SendKey.send" -d "title=元宝插件有更新&desp=当前:$CURRENT 最新:$LOCAL"
fi
EOF
chmod +x ~/check-yuanbao-update.sh
crontab -e
# 添加: 0 9 * * * /home/admin/check-yuanbao-update.sh
```

## 关键收获

- **安全组是第一关**：大部分"连不上"是安全组没放行
- **用官方命令，别手写**：`gateway install` 替代手写 systemd
- **onboard 全部 Skip**：插件 SDK 不兼容，全 Skip 绕过
- **2026 版强制 LAN 认证**：不能 `--auth none`，必须带 token
- **ECS GitHub 困难**：百度网盘 skill 本地下载后 scp 上传
- **百度网盘凭证会过期**：不是一次配置永久有效