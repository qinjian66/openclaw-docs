# 常见问题与排错

## 问题 1:安装 epel-release 时报冲突

> 🖥️ **ECS 终端**

**现象**：

```
Error: Problem: problem with installed package epel-release...
```

**原因**：Alibaba Cloud Linux 3 为了稳定性已经预装了优化版 EPEL 仓库。

**解决方案**：

```bash
sudo dnf install -y https://mirrors.aliyun.com/rpmfusion/free/el/rpmfusion-free-release-8.noarch.rpm
```

**解决思路**：系统自带 EPEL → 跳过 → 直接装 RPM Fusion。

---

## 问题 2:Node.js 版本过低导致安装失败

> 🖥️ **ECS 终端**

**现象**：

```
npm install -g openclaw@latest
# openclaw --version 报错或无反应
```

**原因**：2026 版 OpenClaw 要求 Node.js ≥ v22.12，而 `yum install nodejs` 可能装到 v16/v18。

**解决方案**：

```bash
sudo dnf remove -y nodejs
curl -fsSL https://rpm.nodesource.com/setup_24.x | sudo bash -
sudo dnf install -y nodejs
node -v
```

**解决思路**：卸载旧版 → NodeSource 装最新 LTS → 验证。

---

## 问题 3:安装后 openclaw 命令找不到

> 🖥️ **ECS 终端**

**现象**：

```
-bash: openclaw: command not found
```

**原因**：npm 全局安装目录不在系统 PATH 中。

**解决方案**：

```bash
# 查找位置后加入 PATH
which openclaw || find / -name "openclaw" -type f 2>/dev/null
echo 'export PATH=$PATH:/usr/local/bin' >> ~/.bashrc
source ~/.bashrc
```

**解决思路**：找到安装位置 → 加入 PATH → 重新加载。

---

## 问题 4:浏览器无法访问 Gateway 页面

> 🌐 **浏览器（安全组）** | 🖥️ **ECS 终端（诊断）**

**现象**：
- 页面转圈超时、`ERR_CONNECTION_REFUSED`
- Chrome 提示"不安全"

**原因**：
- 连不上：阿里云安全组没放行端口
- 不安全提示：本地 Gateway 没有 SSL 证书

**解决方案**：

**A. 安全组放行**（🌐 浏览器）
1. 阿里云控制台 → ECS → 安全组 → 入方向 → 添加规则
2. 协议 TCP，端口以 `openclaw gateway status` 显示为准，授权 0.0.0.0/0

**B. 绕过 Chrome HTTPS 限制**（🌐 浏览器）
1. 地址栏输入 `chrome://flags/#unsafely-treat-insecure-origin-as-secure`
2. 设为 **Enabled**，填入 `http://你的公网IP:18997`
3. Relaunch 重启浏览器

**C. 确认服务运行**（🖥️ ECS 终端）

```bash
openclaw gateway status
ss -tlnp | grep openclaw
```

**解决思路**：安全组放行 → Chrome 允许不安全源 → 确认服务运行。

---

## 问题 5:元宝关联 OpenClaw（⏳ 当前不可用，见问题 9）

**说明**：元宝插件与 openclaw 2026.4.27 不兼容。以下配置流程待插件更新后可用。

**方式一：命令接入**
1. 元宝 App ≥ V2.60.10 → 「派」→「关联已有 OpenClaw」
2. 选「运行命令」，复制命令
3. Dashboard 对话窗口粘贴发送
4. 等 20 秒回元宝点「我已操作」

**方式二：通道配置**
1. 元宝 App 查看 AppID + AppSecret
2. SSH 后 `openclaw config set` 配置，重启 Gateway

---

## 问题 6:百度网盘 Skill 报错码 -6

> 🌐 **获取新凭证:浏览器** | 🖥️ **更新配置:ECS 终端**

**现象**：`错误码: -6`

**原因**：BDUSS 和 STOKEN 有过期时间（数周到数月），过期后 API 拒绝。

**解决方案**：

```bash
# 重新获取凭证后更新配置后重启
export BAIDU_BDUSS="你的BDUSS"
export BAIDU_STOKEN="你的STOKEN"
openclaw gateway restart
```

**解决思路**：过期 → 重新登录 → 新凭证 → 更新配置 → 重启。

---

## 问题 7:2026 版 Token 脱敏 + 设备配对

> 🖥️ **ECS 终端** | 🌐 **浏览器**

**现象**：
- `openclaw config get` 显示 `__REDACTED__`
- 页面提示 "Pairing required"

**原因**：2026 版出于安全考虑隐藏 Token，且首次访问需审批设备。

**解决方案**：

```bash
# 从配置文件直接读 Token
grep '"token"' ~/.openclaw/openclaw.json

# 审批设备
openclaw devices list
openclaw devices approve <REQUEST_ID>
```

🌐 刷新 Gateway 页面即可进入。

**解决思路**：读配置文件拿 Token → 审批设备 → 刷新。

---

## 问题 8:dnf update 报 Docker CE SSL 错误

> 🖥️ **ECS 终端**

**现象**：

```
Errors during downloading metadata for repository 'docker-ce-stable':
 - Curl error (35): SSL connect error
```

**原因**：之前装 Docker 添加了国外源，阿里云国内 ECS 访问国外 SSL 握手不稳定。

**解决方案**：

```bash
sudo dnf update -y --disablerepo=docker-ce-stable
# 或永久禁用
sudo dnf config-manager --set-disabled docker-ce-stable
```

**解决思路**：报错指向 Docker 源 → 确认 OpenClaw 不需要 Docker → 跳过/禁用 Docker 源。

---

## 问题 9:元宝/飞书插件 SDK 不兼容 ⚠️ 已过时

> 当前使用内置 `channels.feishu` 替代 openclaw-lark 插件，此问题已解决。保留供参考。

**现象**：

```bash
[plugins] openclaw-plugin-yuanbao failed to load:
  Error: Cannot find module '.../root-alias.cjs/matrix'
```

**原因**：openclaw 2026.4.27 重构插件 SDK，旧插件路径失效。

**解决方案**：
- 使用内置 `channels.feishu` 替代（推荐）
- 或等待插件更新后使用 Server酱 微信推送临时替代

---

## 问题 10:Gateway 端口与配置不一致

> 🖥️ **ECS 终端**

**现象**：

```bash
openclaw config get gateway.port  # 返回 18789
openclaw gateway status           # 显示 18997
# 浏览器 18789 → 连不上，18997 → 能连上
```

**原因**：`gateway install` 时的端口被写入 systemd service，后续改 config 不会覆盖。

**解决方案**：

```bash
# 以 gateway status 为准
openclaw gateway status
# Dashboard: http://xxx:18997/xxx/  ← 这就是真实地址
```

**解决思路**：`gateway status` 是唯一权威 → 浏览器用它给的 URL。

---

## 问题 11:systemd 手动配置常见坑

> 🖥️ **ECS 终端**

**现象**：`bad-setting` / `exit-code 78/CONFIG` / 反复重启。

**原因**：
1. `$(which openclaw)` 在 systemd 中不认
2. 非 root 用户路径不一致
3. 2026.4.27 强制 LAN 认证

**解决方案**：

```bash
# 永远用官方命令
openclaw gateway install --token 你的token

# 如果已被手写搞乱，先清理再重来
sudo systemctl stop openclaw-gateway
sudo systemctl disable openclaw-gateway
sudo rm -f /etc/systemd/system/openclaw-gateway.service
sudo systemctl daemon-reload
pkill -9 -f openclaw
openclaw gateway install --token 你的token
```

---

## 问题 12:OpenClaw 完全卸载与彻底清理

> 🖥️ **ECS 终端**

用户需要彻底卸载 OpenClaw，包括程序、配置、日志、扩展、会话数据，恢复到未安装状态。

**完整卸载方案**：

```bash
# === 第 1 步:停止并移除 systemd 服务 ===
sudo systemctl stop openclaw-gateway
sudo systemctl disable openclaw-gateway
sudo rm -f /etc/systemd/system/openclaw-gateway.service
sudo systemctl daemon-reload

# === 第 2 步:杀死所有 openclaw 进程 ===
pkill -9 -f openclaw
sleep 2
ps aux | grep openclaw | grep -v grep

# === 第 3 步:卸载全局 npm 包 ===
sudo npm uninstall -g openclaw
which openclaw

# === 第 4 步:清理配置与数据 ===
rm -rf ~/.openclaw /tmp/openclaw
rm -rf ~/.npm-global/lib/node_modules/openclaw

# === 第 5 步(可选):卸载 Node.js ===
sudo dnf remove -y nodejs
sudo rm -rf /etc/yum.repos.d/nodesource*.repo
sudo dnf clean all

# === 验证清理完成 ===
which openclaw
openclaw --version 2>&1 | grep "not found"
systemctl status openclaw-gateway 2>&1 | grep "not-found"
ls ~/.openclaw 2>&1 | grep "No such file"
```

**验证清单**：

| 检查项 | 命令 | 期望结果 |
|--------|------|----------|
| openclaw 命令 | `which openclaw` | 无输出 |
| systemd 服务 | `systemctl status openclaw-gateway` | `Unit not-found` |
| 配置目录 | `ls ~/.openclaw` | `No such file` |
| 日志目录 | `ls /tmp/openclaw` | `No such file` |
| 残留进程 | `ps aux | grep openclaw` | 无结果 |

**没清理完的针对性处理**：

```bash
# 情况 1:npm 包残留
sudo npm uninstall -g openclaw --force

# 情况 2:systemd 服务残留
sudo systemctl stop openclaw-gateway
sudo systemctl disable openclaw-gateway
sudo rm -f /etc/systemd/system/openclaw-gateway.service
sudo systemctl daemon-reload

# 情况 3:配置目录还在
rm -rf ~/.openclaw

# 情况 4:进程还在
pkill -9 -f openclaw

# 情况 5:日志还在
rm -rf /tmp/openclaw
```

> ⚠️ **注意**：
> - 卸载前如需备份配置：`cp -r ~/.openclaw ~/openclaw-backup-$(date +%Y%m%d)`
> - 如有其他应用依赖 Node.js，第 5 步不要执行

---

## 经验总结

| # | 问题 | 根因 | 解决方案 | 关键词 |
|---|------|------|----------|--------|
| 1 | epel-release 冲突 | 系统已自带 | 跳过，直接装 RPM Fusion | Alinux3, epel |
| 2 | Node.js 版本过低 | yum 源版本老 | 从 NodeSource 装 v24 | Node.js, 2026 |
| 3 | 命令找不到 | PATH 不含 npm bin | 加入 PATH | PATH, npm |
| 4 | 浏览器连不上 | 安全组未放行 | 放行 gateway 实际端口 | 安全组 |
| 5 | 元宝关联失败 | 插件 SDK 不兼容 | 使用内置 channels.feishu 或 Server酱替代 | 元宝, feishu |
| 6 | 网盘 -6 错误 | BDUSS 过期 | 重新获取 Cookie | BDUSS |
| 7 | Token 脱敏 | 2026 安全机制 | 读配置文件或 device approve | Token |
| 8 | dnf Docker 源 SSL | 国外源连不上 | 跳过 Docker 源 | dnf, Docker |
| 9 | 元宝/飞书报错 | SDK 重构 | 已解决：使用内置 channels.feishu | channels.feishu |
| 10 | 端口不一致 | gateway install 锁定 | 以 gateway status 为准 | 18997 |
| 11 | systemd 手写失败 | 路径/用户/认证 | 用官方 gateway install | systemd |
| 12 | 卸载残留文件 | 未清理配置/服务/日志 | 逐步清理 systemd+npm+数据 | 卸载, 清理 |