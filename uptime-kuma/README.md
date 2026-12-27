# Uptime Kuma

## 作者与撰稿人
|姓名 |GitHub 个人资料 |请我喝杯咖啡 |
| ------------- |-------------|-------------|
|gOOvER |https://github.com/gOOvER |[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/B0B351D0Q) |

## 描述
Uptime Kuma 是一款易于使用的自托管监控工具
预设基于 Parker 通用 nodejs 预设

## 链接
GitHub：https://github.com/louislam/uptime-kuma

## 管理员与登录
安装并成功启动后，浏览到你的 <ip>：<port> 并设置管理员。

## 服务器端口

Uptime Kuma 需要 1 个端口。您可以选择任何您想要的端口

|端口 |默认 |
|---------|---------------|
|默认 |    3000 |

## Cloudflared、Apprise 和 Chromium

最新镜像支持 Cloudflared 和 Apprise。

### Cloudflared
使用 Cloudflare 可以直接在 Cloudflare 上创建代理，而无需使用 nginx 代理。更多信息请见此处：
https://github.com/louislam/uptime-kuma/wiki/Reverse-Proxy-with-Cloudflare-Tunnel

### 请通知
Apprise 为各种服务提供通知。Uptime Kuma 内置支持 Apprise。
更多信息在这里：
https://github.com/caronc/apprise#supported-notifications

### 监控 HTTP（s） - 浏览器引擎（Chromium）
该图像支持“HTTP（s） - 浏览器引擎”显示器。
要使用此显示器，请在设置底部的“常规 -> Chrome/Chromium 可执行文件”下输入以下路径：

/usr/bin/chromium-browser