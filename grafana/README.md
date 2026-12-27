# Grafana

## 来自 [Grafana](https://github.com/grafana/grafana) GitHub

开放且可组合的可观测性和数据可视化平台。
可视化来自多个来源的指标、日志和跟踪，如 Prometheus、Loki、Elasticsearch、InfluxDB、Postgres 等。

## 初始资质

首次启动 Grafana 后，您可以使用以下凭据登录：

- 用户名：admin
- 密码：admin

## 更新支持

预设_应该_在重装时保留data和conf文件夹。因此，重新安装时选定的版本为“最新”，可以用来更新 Grafana。

如果您想完全重置服务器，请在重新安装前手动删除 `conf` 和 `data` 目录。

## 服务器端口

以表格格式运行服务器所需的端口。

|端口 |默认 |
| ------------ | ------- |
|网页界面 |3000 |
