# Red-DiscordBot

## 来自他们的 [Github](https://github.com/Cog-Creators/Red-DiscordBot)

一个多功能的 Discord 机器人

## 服务器端口

运行红线不需要端口。

如果您想使用内部 Lavalink 服务器，需要将端口 2333 分配为主端口

## 附加要求

使用音频齿轮时，机器人会尝试将文件保存为 /tmp，导致磁盘空间错误。 你在尝试安装齿轮时也可能遇到同样的错误，因为 pip 使用 /tmp 来构建需求。 要解决此错误，您必须使用自定义容器策略增加 `tmpfs` 的大小。

更多详情请参见：
<https://pterodactyl.io/wings/1.0/configuration.html#other-values>

### Mod/Plugin可能需要在服务器上添加端口
