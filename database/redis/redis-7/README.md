# Redis

## 来自他们的 [Website](https://redis.io/)

Redis 是一个开源（BSD 许可）内存数据结构存储器，用作数据库、缓存和消息代理。

## 服务器启动

在尝试执行命令之前，必须先进行身份验证，为此请运行 `AUTH <YOUR_PASSWORD_HERE>`（不启用 `<>`）。这应该与 `SERVER_PASSWORD` 变量中设置的密码相同。

## 最低内存警告

建议redis配备4GB内存

请参见 <https://docs.redislabs.com/latest/rs/administering/designing-production/hardware-requirements/>

## 服务器端口

以表格格式运行服务器所需的端口。

|端口 |默认 |
|---------|---------|
|服务器 | 6379 |
