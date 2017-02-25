## 使用须知

若要使用 extend 版本的 `eh_telegram_master`，则需要在 `config.py` 里如下配置：

```
master_channel = 'extend.eh_telegram_master', 'TelegramExChannel'
```

extend 版本的 `eh_wechat_slave` 则如下配置：

```
slave_channels = [('extend.eh_wechat_slave', 'WechatExChannel')]
```

## ETM 新增 flag 说明

### `webhook_url`

此项需配置为一个公网可以访问的 https 地址，并将所有请求转发到 EFB 所在机器的 5000 端口

### `linked_only`

此项默认为 `False`，改为 `True` 则 bot 仅转发已 linked 的联系人发来的消息

## EWS 新增 flag 说明

### `gif_as_video`

此项默认为 `False`，改为 `True` 则会将 Telegram 上发出的 gif 文件作为小视频发送到微信端

## 跟随[上游](https://github.com/blueset/ehForwarderBot)更新方法

以更新到版本 v1.5.5 为例：

```
$ git remote add upstream https://github.com/blueset/ehForwarderBot.git
$ git fetch upstream
$ git merge --no-ff v1.5.5
```