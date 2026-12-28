# Grafana Loki（日志聚合系统）

## 来自 [Loki](https://github.com/grafana/loki) GitHub 存储库

Loki 是一个水平扩展、高度可用、多租户日志聚合系统，灵感来自普罗米修斯。它被设计成非常经济且操作简便。

## 与洛基合作

要把日志“导入”Loki，你需要一个抓取代理，比如官方的[Promtail](https://grafana.com/docs/loki/latest/clients/promtail/installation/)，或者你应用里能通过HTTP端点推送日志的库（默认在Docker环境里gRPC端点是禁用的）。

## 资源消耗

由于这个预设将 Loki 设置为单节点模式，它会非常快速地占用大量磁盘空间。可以为 Loki 文件的不同部分设置不同类型的存储。更多信息请参见官方 [Loki documentation](https://grafana.com/docs/loki/latest/operations/storage/)。

开始时，你可以至少配备3GB内存和>=2.5GB磁盘空间。

记住，这些数字增长得非常快！

## 服务器端口

以表格格式运行服务器所需的端口。

|端口 |默认 |
|-------------|---------|
|Loki 服务器 |3100 |
