# 通知与 Webhook

[Wiki 首页](https://github.com/li-peifeng/NGi/wiki/Home) · [完整目录](https://github.com/li-peifeng/NGi/wiki/Home#%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C%E7%9B%AE%E5%BD%95) · [常见问题](https://github.com/li-peifeng/NGi/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

## 设置接收端

进入“设置 → 连接 → 通知”，开启 Webhook 通知，可添加多个 Endpoint。每个接收端可独立设置名称、URL、请求方式、请求头、事件、分类过滤、条件、Body 模板和超时。

关闭“启用 Webhook 通知”时，接收端及模板设置会隐藏，已有值继续保留；重新开启后可继续编辑。切换后仍需保存页面，删除接收端才会移除对应配置。

请求方式支持 `POST`、`GET`、`PUT`、`PATCH`。默认新接收端为 POST，默认超时 10 秒。名称便于辨识，不决定远端接口行为。

## 触发范围

- `finished`：刮削成功。
- `failed`：刮削失败。
- 分类不勾选：所有分类可触发。
- 选择分类：按任务分类过滤；分类名称来源于命名分类配置与自定义规则。
- 额外条件：按页面提供的条件模板判断。

URL 与 Body 支持模板变量，例如 `{{number}}`。编写时使用该页变量帮助和测试结果，不要假定命名模板的全部上下文都等同于通知上下文。

## 通知变量

| 变量 | 含义 |
| --- | --- |
| `event`、`task_id` | 事件名与任务编号；测试默认事件为 test |
| `duration`、`started_at`、`timestamp` | 任务耗时和时间信息 |
| `number`、`publish_number` | 番号与发行码 |
| `series_name`、`serial_number`、`first_letter` | 番号前缀、数字部分与首字母 |
| `series`、`category` | 系列与任务分类 |
| `actor`、`first_actor` | 演员文本与首位演员 |
| `title`、`originaltitle`、`outline` | 标题、原标题、简介 |
| `year`、`release`、`runtime` | 年份、发行日期、影片时长 |
| `director`、`studio`、`publisher` | 导演、片商与发行方 |
| `subtitle`、`mosaic`、`resolution`、`tags` | 字幕、马赛克、分辨率与标签文本 |
| `thumb`、`poster` | 来源图片地址；是否可由接收端读取取决于来源 |
| `source_path`、`target_path` | 源媒体和目标媒体路径 |
| `error_message` | 失败原因；成功或测试时可能为空 |

实际任务可能缺少某些元数据字段，不应把测试样本的完整字段当作所有任务都有。请求体会按 JSON 字符串语境处理变量，URL 的特殊字符编码仍需按目标接口设计。

## 通用 JSON 示例

下面仅适用于自己控制且接受此 JSON 的普通接收端，替换域名后使用：

```text
名称：我的接收端
请求方式：POST
URL：https://example.com/ngi-hook
请求头：Content-Type = application/json
事件：finished、failed
```

```json
{"number":"{{number}}","title":"{{title}}"}
```

远端需要 Authorization 或其它字段时，按其真实接口填写请求头和 Body。Telegram 等服务有自己的接口格式和图片要求，不是填一个频道网址就能发送通知。

Telegram 图片通知的适配流程可处理部分来源的加密图片：向 Telegram sendPhoto 发送时准备可上传图片，而不是要求 Telegram 直接解码来源 URL。对于明确的图片内容拒绝，可按实现降级为文字通知；鉴权、限流和不明确超时不应被当作图片错误反复补发。测试时应使用自己控制的 Bot/聊天，先验证模板和接收权限。

## 测试与保存

“测试连接”会实际向所填接收端发请求。可展开“自定义测试变量”，填写 JSON，如 `{"number":"ABC-123","title":"测试标题"}`，覆盖内置样本。先核对测试状态码和响应正文，再保存整页。

测试通过只证明本次请求成功；实际任务还需要匹配启用状态、事件、分类和条件。模板生成无效 JSON、鉴权错误、超时或接收端拒绝均需按响应修正。

Webhook URL 或请求头可能包含凭据，分享日志和配置前应脱敏。

---

本页更新于 2026-12-11。功能适用版本见[版本适用范围](https://github.com/li-peifeng/NGi/wiki/%E7%89%88%E6%9C%AC%E9%80%82%E7%94%A8%E8%8C%83%E5%9B%B4)。
