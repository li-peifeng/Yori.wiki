# 通知与 Webhook

[Wiki 首页](https://github.com/li-peifeng/Yori/wiki/Home) · [完整目录](https://github.com/li-peifeng/Yori/wiki/Home#%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C%E7%9B%AE%E5%BD%95) · [常见问题](https://github.com/li-peifeng/Yori/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

## 设置接收端

进入“设置 → 连接 → 通知”，开启 Webhook 通知，可添加多个 Endpoint。每个接收端可独立设置名称、URL、请求方式、请求头、事件、分类过滤、条件、Body 模板和超时。

关闭“启用 Webhook 通知”时，接收端及模板设置会隐藏，已有值继续保留；重新开启后可继续编辑。切换后仍需保存页面，删除接收端才会移除对应配置。

请求方式支持 `POST`、`GET`、`PUT`、`PATCH`。默认新接收端为 POST，默认超时 10 秒。名称便于辨识，不决定远端接口行为。要从 Emby 接收新增媒体事件，请改看[演员自动补齐](PRO演员管理与Emby自动补齐#配置-emby-webhook)。

## 触发范围

- `finished`：刮削成功。
- `failed`：刮削失败。
- 分类不勾选：所有分类可触发。
- 选择分类：按任务分类过滤；分类名称来源于命名分类配置与自定义规则。
- 「高级触发条件」使用 MiniJinja 表达式，例如 `category == '有码' and year | int >= 2025`。

新接收端默认只勾选成功。只想收失败消息时，请只勾选失败。两项都不勾选时成功和失败都可触发。

URL 与 Body 支持模板变量，例如 `{{number}}`。编写时使用该页变量帮助和测试结果，不要假定命名模板的全部上下文都等同于通知上下文。

## 逐条通知与批次汇总

每个 Endpoint 可以分别设置「批次完成后统一通知」。例如把失败任务逐条发到手机，同时给群聊发送一条整批结果。

| 方式 | 何时发送 | 用哪份模板 |
| --- | --- | --- |
| 逐条通知（默认） | 每个符合条件的任务结束时 | 该任务的成功或失败模板 |
| 批次汇总 | 手动批次完成或监控队列清空后 | 符合条件的任务中有失败项就发一次失败汇总，全部成功才发成功汇总 |

Yori 先逐条应用事件、分类和高级条件，再按接收端统计。没有匹配项就不发消息。例如一批成功 8 项、失败 2 项，只勾选失败的接收端会汇总 2 项。想看到完整的成功和失败计数，请同时勾选这两种事件并检查分类和高级条件。

## 编辑模板

1. 对于 POST、PUT 或 PATCH，先选逐条或批次，再切换「成功模板」和「失败模板」。实际发送范围由「触发事件」等条件决定。GET 直接将变量插入 URL。
2. 「可视化」可从「编辑字段」选择正文、图片地址或聊天 ID，再搜索并插入变量。「源码」适合增删 JSON 字段和编辑复杂的条件模板。
3. 切到「预览」检查本次选择的模板。新接收端的单条成功默认使用图文，失败默认显示源文件和失败原因，批次使用汇总文字。原有模板继续生效。替换当前模板前先确认是否需要保留已写内容。

## 通知变量

| 变量 | 含义 |
| --- | --- |
| `event`、`task_id` | 任务结果 `finished` 或 `failed`、任务编号 |
| `duration`、`started_at`、`timestamp`、`finished_time` | 耗时秒数、开始时间、结束时间和便于阅读的完成时间 |
| `number`、`publish_number` | 番号与发行码 |
| `series_name`、`serial_number`、`first_letter` | 番号前缀、数字部分与首字母 |
| `series`、`category` | 系列与任务分类 |
| `actor`、`first_actor` | 演员文本与首位演员 |
| `title`、`originaltitle`、`outline` | 标题、原标题、简介 |
| `year`、`release`、`runtime` | 年份、发行日期、影片时长 |
| `director`、`studio`、`publisher` | 导演、片商与发行方 |
| `subtitle`、`mosaic`、`resolution`、`tags` | 字幕、马赛克、分辨率与标签文本 |
| `rating`、`rating_stars` | 十分制评分与五颗星显示 |
| `nfo_tags` | 影片标签与 NFO 设置中启用的附加标签 |
| `ltx_quality`、`ltx_quality_cn` | LTX 档位及中文名称 |
| `source_filename`、`filename` | 源文件名，不含扩展名 |
| `thumb`、`poster` | 来源图片地址；是否可由接收端读取取决于来源 |
| `source_path`、`target_path` | 源媒体和目标媒体路径 |
| `error_message` | 失败原因；成功或测试时可能为空 |

批次模板只提供汇总字段，不会用其中某一部影片的演员或图片代替整批资料。

| 变量 | 批次中的含义 |
| --- | --- |
| `batch_id` | 手动任务批次编号，监控为 `monitor` |
| `batch_total`、`batch_finished`、`batch_failed` | 本接收端匹配总数、成功数、失败数 |
| `batch_summary`、`title`、`outline` | 批次摘要 |
| `event`、`error_message` | 整批结果，有匹配的失败项时附上摘要 |
| `number` | 最多 12 个番号，每个最多 32 个字符，缺少番号时显示任务编号 |
| `started_at`、`timestamp`、`finished_time`、`duration` | 最早开始时间、最晚结束时间、格式化完成时间、两者相隔秒数 |

实际任务可能缺少某些元数据字段，不应把测试样本的完整字段当作所有任务都有。请求体会按 JSON 字符串语境处理变量，URL 的特殊字符编码仍需按目标接口设计。

## 通用 JSON 示例

下面仅适用于自己控制且接受此 JSON 的普通接收端，替换域名后使用：

```text
名称：我的接收端
请求方式：POST
URL：https://example.com/yori-hook
请求头：Content-Type = application/json
事件：finished、failed
```

```json
{"number":"{{number}}","title":"{{title}}"}
```

如果接收端希望收到一条汇总，可开启「批次完成后统一通知」，为成功和失败模板都填写下面的 JSON。失败批次也会提供匹配的成功数。

```json
{"event":"{{ event }}","batch":"{{ batch_id }}","text":"{{ batch_summary }}","numbers":"{{ number }}"}
```

远端需要 Authorization 或其它字段时，按其真实接口填写请求头和 Body。Telegram 等服务有自己的接口格式和图片要求，不是填一个频道网址就能发送通知。

## Telegram 图文和纯文字

单条成功可选「图文」或「纯文字」，两种默认模板使用相同的正文。图文接收端填写机器人的 `sendPhoto` 接口，在「编辑字段」选择 `chat_id` 并填写接收方。Yori 向同一机器人发纯文字、失败或批次文字时会改用 `sendMessage`。编辑过的自定义模板请分别核对聊天 ID。

Yori 可以解码部分来源的加密图片并上传给 Telegram。Telegram 明确拒绝图片内容时，可以改发文字。若遇到鉴权失败、限流或超时，请先查看响应。测试时使用自己控制的机器人和聊天，核对模板和接收权限。

## 测试与保存

「预览」只生成内容。**「测试连接」会向填写的地址实际发送一次示例。** 请先看按钮旁的「将发送成功示例」或「将发送失败示例」，需要时展开「自定义测试变量」填写 `{"number":"ABC-123","title":"测试标题"}`。`event` 由所选模板决定。检查发送结果后点页底「保存更改」。

[通知 API](API接口#通知) 中的 `POST /api/config/webhook/preview` 和 `POST /api/config/webhook/test` 分别用于预览和实际测试。保存设置使用 `PUT /api/config/webhook`，请保留其他接收端。

测试通过只证明本次请求成功；实际任务还需要匹配启用状态、事件、分类和条件。模板生成无效 JSON、鉴权错误、超时或接收端拒绝均需按响应修正。

Webhook URL 或请求头可能包含凭据，分享日志和配置前应脱敏。

---

本页更新于 2026-12-17。功能适用版本见[版本适用范围](https://github.com/li-peifeng/Yori/wiki/%E7%89%88%E6%9C%AC%E9%80%82%E7%94%A8%E8%8C%83%E5%9B%B4)。
