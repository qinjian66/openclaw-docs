# 命令速查表

> 🖥️ = ECS 终端 | 🌐 = 浏览器 | 📱 = 手机

## 安装与初始化

```bash
sudo dnf update -y --disablerepo=docker-ce-stable
curl -fsSL https://rpm.nodesource.com/setup_24.x | sudo bash -
sudo dnf install -y nodejs
npm config set registry https://registry.npmmirror.com
sudo npm install -g openclaw@latest
openclaw onboard
```

## 获取 Token

```bash
grep '"token"' ~/.openclaw/openclaw.json
```

## systemd 保活（最关键）

```bash
openclaw gateway install --token 你的token
openclaw gateway status
openclaw gateway restart
```

## 诊断

```bash
ps aux | grep openclaw
ss -tlnp | grep openclaw
journalctl -u openclaw-gateway --no-pager -n 20
```

## 微信推送

```bash
curl -s "https://sctapi.ftqq.com/SendKey.send" -d "title=标题&desp=内容"
```

## 卸载与彻底清理

```bash
sudo systemctl stop openclaw-gateway
sudo systemctl disable openclaw-gateway
sudo rm -f /etc/systemd/system/openclaw-gateway.service
sudo systemctl daemon-reload
pkill -9 -f openclaw
sudo npm uninstall -g openclaw
rm -rf ~/.openclaw /tmp/openclaw
```