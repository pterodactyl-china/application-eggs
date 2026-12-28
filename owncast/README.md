# Owncast（自托管直播）

## 摘自 [Owncast](https://owncast.online) 网站

Owncast 是一个自托管的直播视频和网络聊天服务器，用于配合现有的流行广播软件使用。

## 安装

按照通用的预设安装指南在您的 Pterodactyl 实例上安装预设。
在设置服务器时，将使用变量中设置的版本，默认为 0.0.11。

## 配置

在 Pterodactyl 中配置 Owncast 可以通过以下命令行开关完成：
* -备份dir字符串
	* 将要写入备份的目录
* -数据库字符串
	* 数据库文件的路径。
* -enableDebugFeatures
	* 启用其他调试选项。
* -enableVerboseLogging
	* 启用额外的日志记录。
* -logdir 字符串
	* 日志将被写入的目录
* -restoreDatabase 字符串
	* 恢复 Owncast 数据库备份
* -rtmpport int
	* 为 RTMP 服务器设置监听端口
* -streamkey 字符串
	* 设置您的流密钥/管理员密码
* -webserverip 字符串
	* 强制 Web 服务器监听此 IP 地址
* -webserverport 字符串
	* 强制 Web 服务器监听特定端口



## 更新支持

预设_应_在重新安装时保留 `data` 文件夹，以防止意外破坏配置。

如果您想彻底重置服务器，请在重新安装前手动删除 `data` 目录。

### 服务器端口

以表格格式运行服务器所需的端口。

|端口 |默认 |
| --------------- | ------- |
|Webserver |8090 |
|RTMP |8091 |
