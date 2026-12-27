# RabbitMQ

## 摘自 [RabbitMQ](https://www.rabbitmq.com/) 网站

RabbitMQ 是部署最广泛的开源消息代理。

## 安装

按照通用的预设安装指南在您的 Pterodactyl 实例上安装预设。
在设置服务器时，默认将使用最新的 RabbitMQ 版本。

对于比较新旧的 RabbitMQ 版本来说，你可能需要调整二手的 Erlang 版本。
通过调整所用图像的版本号（例如将 `ghcr.io/pterodactyl/yolks:erlang_22` 取代 `ghcr.io/pterodactyl/yolks:erlang_24`）来归档此类文件。

目前最新版本至少需要使用 ghcr.io/pterodactyl/yolks:erlang_25

## 配置

在 Pterodactyl 中配置 RabbitMQ 只能通过配置文件进行。
这意味着：

- 像正常一样使用 `/home/container/etc/rabbitmq/rabbitmq.conf` 配置服务器本身
- 使用位于 `/home/container/etc/rabbitmq/enabled_plugins` 的插件文件启用插件
- 通过 [definitions.json](https://www.rabbitmq.com/definitions.html) 配置用户和 vhost

你可以在配置中用 `load_definitions` 选项设置已使用的 `definitions.json` 路径。
请注意，RabbitMQ 3.8.6 之前的版本需要正确配置的管理插件才能做到这一点！
让 `definitions.json` 正常工作最简单的方法是用管理插件搭建一个本地实例。你可以在那里配置实例，并按上传定义加载定义。

默认情况下，只有 `listeners.tcp.default` 配置为匹配您的主分配。
如果你想暴露其他端口（例如网页管理界面），就必须手动配置
端口 在你的 `rabbitmq.conf` 里。

## 更新支持

预设_应_在重新安装时保留 `etc` 文件夹，以防止意外破坏配置。因此，重新安装时选定的版本为“最新”，可用于更新 RabbitMQ。

如果您想彻底重置服务器，请在重新安装前手动删除 `etc` 目录。

### 服务器端口

以表格格式运行服务器所需的端口。

|端口 |默认 |
| --------------- | ------- |
|RabbitMQ 经纪商 |5672 |
