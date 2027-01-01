# Telegram 双向机器人 · 多人客服如何回复同一个私聊入口

**简体中文** · [English](languages/en.md) · [العربية](languages/ar.md) · [Español](languages/es.md) · [Français](languages/fr.md) · [हिन्दी](languages/hi.md) · [Bahasa Indonesia](languages/id.md) · [日本語](languages/ja.md) · [한국어](languages/ko.md) · [Português](languages/pt.md) · [Русский](languages/ru.md) · [ไทย](languages/th.md) · [Türkçe](languages/tr.md) · [Tiếng Việt](languages/vi.md) · [繁體中文（香港）](languages/zh-HK.md) · [繁體中文（台灣）](languages/zh-TW.md)

通过私聊、客服群和网页工作台接待客户，集中管理双向消息、团队权限、欢迎消息与自定义键盘。每台机器人独立管理客户和业务数据。

[产品官网](https://krgbot.com/bots/twoway?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=twoway_zh-CN) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [机器人总目录](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/README.md)

**客服回复发给了谁？** [在线查看客户收不到回复的排查步骤](https://krgbot.com/bots/twoway/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_field_guide&utm_content=two-way#reply-diagnosis) · [下载速查手册，见第 5 页](https://github.com/mbotj/krgbot-telegram-bot-guides/releases/download/quickstart-zh-v1.0/KRG-BOT-Telegram-Quickstart-ZH.pdf)

## 客户发了消息，客服群却没收到

1. 让测试账号发完 `/start` 后，再单独发一句「订单什么时候发货？」。只看到欢迎语，说明启动消息能送达，还需要验证私聊转接。
2. 所有者私聊机器人发送 `/admin`，进入「客服群设置」。没有绑定客服群时，在所有者私聊中找客户通知。
3. 普通群里引用客户通知回复。启用话题后，在对应客户的话题中回复。用测试账号检查是否只收到一条答复。

## 两位客户同时咨询，怎样避免串单？

1. 用两个测试账号分别私聊机器人，发「查询 A」和「查询 B」。
2. 在普通客服群引用 B 的通知回复「收到 B」，再引用 A 的通知回复「收到 A」。使用话题模式时，分别进入对应的话题。
3. 回到两个私聊，检查每人只收到自己的回复。若不一致，先暂停接待，核对群绑定及话题归属。

[查看首次配置和排查步骤](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/guides/telegram-customer-service-bot.md)

## 怎么判断双向机器人在哪一步丢了回复？

先让测试账号发一条带时间的消息。客服群里完全没有通知，就核对绑定和接待权限。如果通知到了但测试账号没收到答复，记录客服是在普通群引用回复，还是在客户话题内回复。

[客服群绑定与分工](https://krgbot.com/bots/twoway/guide#team-support) · [客户收不到回复的检查顺序](https://krgbot.com/bots/twoway/guide#reply-diagnosis)

[复制双向机器人客服转接测试单](checklist.md)

## 功能介绍

- 客户消息与回复：未绑定客服群时，所有者可在私聊中引用对应客户通知回复。绑定后可在普通群引用回复，或在对应客户话题回复；网页收件箱也可处理咨询。
- 客服群接待：普通群引用回复与固定话题会话按接待方式配置，绑定时检查机器人与操作人的权限。
- 启动欢迎消息：编辑文本、格式、会员 Emoji、图片、视频、GIF 和链接按钮，先预览再保存。
- 关键词与公告：设置关键词回复，向本实例未封禁客户发送经预览确认的公告并查看投递结果。
- 自定义底部键盘：调整按钮顺序、每行数量、内容与颜色，单独隐藏按钮或隐藏整个键盘。
- 团队与验证：按角色分配工作台权限，管理人机验证及主动开启的群组、频道加入条件。
- 独立数据与设置：客户、消息、成员和配置限定在当前实例，Telegram 与网页读取同一业务数据。

## 操作指南

### 1. 日常业务操作

在机器人发送 /admin。配置客服群并核对机器人及操作人权限；普通群引用回复，话题群进入客户话题，也可使用网页收件箱。团队只能操作已授权范围。双向机器人不提供全能机器人的记账、抽奖和群治理模块。

### 2. 消息与设置

编辑欢迎内容、关键词回复及底部键盘，预览后确认保存。可隐藏单个按钮或整个键盘；编辑时暂时收起不等于关闭已保存设置。会员 Emoji 显示需符合 Telegram 机器人条件。公告需核对受众并主动确认，只向本实例未封禁客户发送。

### 3. 核对与权限

新克隆默认开启人机验证，可自行切换。强制加入群或频道默认关闭，配置目标并主动启用后才检查；管理人员保留修复入口。免费实例广告按平台实际启用设置展示，付费实例免平台广告。数据与团队不与全能机器人混用。

## 常见问题

### 客户消息在哪里回复？

未绑定客服群时，所有者可在与机器人的私聊中引用对应客户通知回复。绑定后请在普通群引用客户消息或在对应客户话题回复。网页收件箱也可回复。

### 底部键盘可以隐藏吗？

可以隐藏整个键盘，也可以在按钮设置中逐项隐藏，保留其他自定义按钮；编辑期间暂时收起不等于关闭已保存的键盘设置。

### 启动消息支持哪些内容？

支持文本格式、会员 Emoji、媒体和链接按钮。先预览再确认保存；会员 Emoji 的实际显示还需符合 Telegram 对机器人账号的使用条件。

### 可以管理全能机器人的所有模块吗？

双向机器人专注客户接待，不提供全能机器人的记账、抽奖和群组治理模块，数据与授权也分别管理。
