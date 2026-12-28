# Bastion Discord 多用途机器人

## 来自他们的 [Github](https://github.com/TheBastionBot/Bastion)

Bastion 是一款多功能的 Discord 机器人，可以帮助你自动化服务器中的大部分任务，从管理和管理，到通过各种激励、游戏和其他有趣活动保持成员活跃。


## 运行机器人

你需要同时启用 `Privileged Gateway Intents` 才能让机器人运行。

邀请链接：`https://discord.com/oauth2/authorize?client_id=INSERT_APP_ID_HERE&scope=bot&permissions=8`

## 服务器端口


|           端口 |默认 |
|-----------------------|---------|
| Bastion API 端口 |8377 |

## Mongodb

Mongodb 在后台自动运行。让 Mongo URL 默认使用。如果你想使用外部 mongodb 服务器，连接字符串应该是：`mongodb+srv://<username>:<password>@<ip>/?retryWrites=true&w=majority`

## 启动指令
默认情况下应该是 `npm start`，但如果你想注册斜线命令，可以设为 `npm run commands`，它会激活 Discord 那边的斜线命令。然后服务器会崩溃，把它改回 `npm run` 来重新启动机器人，并启用斜杠命令。