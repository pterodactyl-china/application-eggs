# MongoDB

## 来自他们的 [Website](https://www.mongodb.com/)

MongoDB 是一款通用、基于文档的分布式数据库，专为现代应用开发者和云时代打造。

### MongoDB 免费监控。

要禁用关于免费监控的消息，可以运行 `db.disableFreeMonitoring()`。

## 安全性

**MongoDB 6+预设默认在 `mongod.conf` 文件中启用访问控制**，这意味着即使人们能够以访客身份连接到您的数据库，[they will not be able to perform any operation, apart from nonhazardous commands](https://dba.stackexchange.com/a/292175) 也不会被允许

### 禁用身份验证

**如果您知道自己在做什么**并且想明确禁用访问控制，可以编辑以下几行到 `mongod.conf` 文件中：

```yaml
security:
  authorization: "disabled"
```

## 最低内存警告

MongoDB 大约需要每 100,000 个资产配备 1GB 内存。如果系统必须开始向磁盘交换内存，这将对性能产生严重负面影响，应当避免。

## 服务器端口

以表格格式运行服务器所需的端口。

|端口 |默认 |
|---------|---------|
|服务器 | 27017 |
