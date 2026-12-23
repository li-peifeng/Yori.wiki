# Yori API 接口

[Wiki 首页](Home) · [番号查询与图片](番号刮削API) · [Emby 联动](Emby与Magic-Tools联动刮削) · [演员 Webhook](PRO演员管理与Emby自动补齐#配置-emby-webhook) · [Avdb API](https://github.com/li-peifeng/AVdb-Only/wiki/API接口)

按 Yori [2026.205](https://github.com/li-peifeng/Yori/releases/tag/v2026.205) 的接口目录核对。下表覆盖「设置 → 系统 → API → 接口目录」的 **295 个方法与路径组合**，另列 **5 个仅限网页登录的密钥管理操作** 和 **1 个图片 HEAD 请求**。目录中的一项命名用例查询固定返回 `404`，已在[命名与水印](#命名与水印)标明替代方法。数量按业务方法统计，同一路径的 GET 和 POST 分开计算，框架自动响应的 HEAD、OPTIONS 不单列。

本文示例使用 `/api/yori/` 访问媒体接口。旧媒体接口路径继续可用，所需权限、API Key 和返回格式保持不变。接口数量按功能计算，兼容路径只计一次。备份和更新的专用请求头仍须按下表原样发送。

## 选一个入口

[按功能查全部接口](#接口索引) · [创建密钥](#密钥与地址) · [curl 和 Python 示例](#第一次调用) · [错误处理](#错误处理)

| 目标 | 建议授权 | 如何取得结果 |
| --- | --- | --- |
| 查番号、封面和演员 | `POST /api/integrations/metadata/scrape` | [同步返回影片资料](番号刮削API)，无需视频文件 |
| 提交文件或目录 | `POST /api/manual-jobs`、`GET /api/manual-jobs` | [查批次](#手动任务)，按需另授详情、日志和任务列表权限 |
| 只读刮削进度 | `GET /api/tasks`、`GET /api/tasks/{id}/updates` | [读取任务和增量日志](#刮削记录) |
| 从 Magic Tools 提交视频 | `POST /api/integrations/emby/scrape` | [先保存目录和整理模式](Emby与Magic-Tools联动刮削)，收到 `202` 后查手动任务 |
| 收到 Emby 新增媒体事件后补齐演员 | `POST /api/integrations/emby/actor-webhook` | [先启用 Webhook](PRO演员管理与Emby自动补齐#配置-emby-webhook)，再看接收和处理状态 |

## 密钥与地址

1. 登录 Yori，打开 **设置 → 系统 → API → 新建 API Key**。为每个应用取一个名称，选「限定范围」，勾选用到的请求方法和路径。只有确实需要管理整台实例的应用才选择「全部接口」。
2. 点「生成密钥」，立即复制保存。以后可直接编辑权限或停用。重置会立即作废旧值，需同步更换调用端的密钥。创建和使用 API Key 需要有效的 [PRO 授权](许可证与PRO激活)。
3. 在页底「接口目录」按关键词、分类、方法查找。复制地址会带上当前网页的协议、主机和端口。将 `{id}` 等路径参数换成上一步返回的实际值，查询参数放在 `?` 后。同一个路径的读取、写入和删除需要分别授权。
4. 使用 HTTPS 或可信内网。请求头选 `X-API-Key: <密钥>` 或 `Authorization: Bearer <密钥>` 之一。API Key 不放进 URL，勿同时带两种请求头。服务端脚本可省略 `Origin`，浏览器请同源调用。

默认可用已登录的网页会话或已授权此操作的 API Key。以下情况需要另行区分。

- `GET /api/version` 公开返回版本文本。只查版本成功还无法确认密钥有效。
- 番号查询、Emby 提交和演员回调各自校验密钥，仅有网页登录状态无法代替。原有专用密钥仍可用于各自接口。标准版可使用 Emby 联动及演员 Webhook 的专用密钥。Emby 专用密钥走 Bearer，只有 Webhook 专用密钥可用回调地址的 `key` 参数。
- [密钥管理](#密钥管理)只接受网页登录会话。已登录的网页也请勿混入 API Key，修改时使用同源请求。

> [!WARNING]
> 「全部接口」可以读取敏感配置、导出备份、修改文件和安装更新。限定范围只限制方法与路径，授权 `GET /api/tasks/{id}` 后可读取不同 ID 的记录。不要把管理密钥交给只需查询影片的应用。

## 第一次调用

以下示例使用 Bash。把 `YORI_BASE` 设为 Yori 网页的基础地址，末尾不加斜杠。示例用同一 Docker 网络中的服务名。从宿主机调用时改成发布到宿主机的地址。第二条查询需要 `GET /api/manual-jobs` 权限。

```bash
export YORI_BASE='http://yori:19218'
read -rsp 'Yori API Key: ' YORI_API_KEY
printf '\n'
export YORI_API_KEY
```

```sh
curl -fsS "$YORI_BASE/api/version"
printf '\n'
curl -fsS -G "$YORI_BASE/api/manual-jobs" \
  -H "X-API-Key: $YORI_API_KEY" \
  --data-urlencode 'page=1' --data-urlencode 'page_size=10'
```

空列表的典型响应为 `{"data":[],"num_pages":0,"total_count":0}`。已有记录时从 `data` 取 `id`。下面按 ID 读取最近创建的一条手动任务，需要另外授予 `GET /api/manual-jobs/{id}`。

```python
import json
import os
from urllib.request import Request, urlopen

def read(path):
    req = Request(os.environ["YORI_BASE"] + path, headers={
        "Authorization": "Bearer " + os.environ["YORI_API_KEY"]
    })
    with urlopen(req, timeout=30) as response:
        return json.load(response)

page = read("/api/manual-jobs?page=1&page_size=1")
if page["data"]:
    job_id = page["data"][0]["id"]
    job = read(f"/api/manual-jobs/{job_id}")
    print(job["id"], job["status"])
else:
    print("暂无手动任务")
```

## 如何读表

- **输入**栏以 `?` 开头的是 URL 查询参数，表中用顿号分列字段，实际用 `&` 连接并对值编码。未标明格式的写请求使用 `Content-Type: application/json` 和 JSON 对象。`ids[]` 表示字段 `ids` 的值是数组。横线表示除路径和鉴权外不需额外参数。
- **结果**栏列出主要字段、文件类型或实际影响。先检查 HTTP 状态码和 `Content-Type`。部分写操作成功后只返回空响应或 `null`。接收入队后仍要查询状态。文件、日志和流式响应按对应格式读取。
- 文件和目录均用 **Yori 可访问的绝对路径**。Docker 用户填写容器内路径。`{id}`、`{file}`、`{token}` 等取自对应资源或预览，不要把磁盘路径直接拼到 ID 位置。

## 接口索引

括号内是 API 密钥权限目录的条目数。图片 HEAD 请求和密钥管理操作单独列出。

- [外部联动](#外部联动)（15） · [手动任务](#手动任务)（11） · [刮削记录](#刮削记录)（22） · [监控与洗版](#监控与洗版)（6）
- [媒体管理](#媒体管理)（19） · [文件与图片](#文件与图片)（9） · [演员管理](#演员管理)（45） · [系统设置](#系统设置)（31）
- [数据源](#数据源)（18） · [命名与水印](#命名与水印)（16） · [通知](#通知)（4） · [演员映射](#演员映射)（13）
- [元数据](#元数据)（12） · [自动刮削](#自动刮削)（13） · [多源刮削](#多源刮削)（12） · [批量整理](#批量整理)（10）
- [整理队列](#整理队列)（11） · [配置备份](#配置备份)（9） · [配置迁移](#配置迁移)（6） · [运行日志](#运行日志)（2）
- [应用更新](#应用更新)（5） · [授权管理](#授权管理)（6）

[登录后管理密钥](#密钥管理) · [错误处理](#错误处理)

## 外部联动

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `POST /api/integrations/metadata/scrape` | 按番号获取影片资料和图片 | `number`，可加 `sources[]`、`translate`、`include_images`、`include_hd_poster` | `metadata`、`images`、`warnings`，可含 `image_data` |
| `GET /api/integrations/metadata/settings` | 查看番号刮削 API 状态、并发数和数据源 | ? `provider` 可选，带此参数读取配置 | 状态、并发与 `available_sources`，或 `global`、`provider` |
| `POST /api/integrations/metadata/settings` | 生成仅限番号查询的兼容密钥 | — | 一次性显示 `token` |
| `PATCH /api/integrations/metadata/settings` | 修改番号刮削 API 的并发数或数据源 | 只传 `concurrency` 或 `provider`，后者传 `null` 跟随全局 | `concurrency`、`custom_provider` |
| `PUT /api/integrations/metadata/settings` | 重置番号刮削 API 专用密钥 | — | 新 `token`，原专用密钥失效 |
| `DELETE /api/integrations/metadata/settings` | 撤销番号刮削专用密钥 | — | `enabled`、`dedicated_key`，保留其他 API Key |
| `GET /api/integrations/emby/settings` | 查看 Emby 联动状态、目录和整理模式 | — | `enabled`、`dedicated_key`、`roots`、`mode`、`targets` |
| `POST /api/integrations/emby/settings` | 启用 Emby 联动或重置专用密钥 | 首次传 `roots[]`、`mode`、`targets`，重置传 `{}` | 专用 `token`，原专用密钥失效 |
| `PUT /api/integrations/emby/settings` | 启用或修改 Emby 联动目录和整理模式 | `roots[]`、`mode`、`targets`，首次启用加 `enable=true` | 已保存的联动配置 |
| `DELETE /api/integrations/emby/settings` | 关闭 Emby 联动 | — | `enabled=false`，已提交的任务继续执行 |
| `POST /api/integrations/emby/catalog` | 获取 Emby 用户或媒体库列表 | `kind`、`server_url`、`api_key`，查 `libraries` 加 `user_id`，查 `users` 可加 `page`、`search` | 用户分页或媒体库 `items` |
| `POST /api/integrations/emby/scrape` | 按 Emby 联动设置创建手动刮削任务 | `path` 或 `paths[]`，需联动权限 | 202 和 `accepted`、`mode`、`message` |
| `POST /api/integrations/emby/actor-webhook` | 接收 Emby 新增媒体事件并补齐演员资料 | `Emby` 新增媒体事件，`JSON` 或 `multipart` | 202 已接收，200 时检查 `accepted` |
| `GET /api/emby-actors/webhook` | 查看演员 Webhook 密钥及最近处理状态 | — | `Webhook` 专用密钥和近期状态，勿公开 |
| `POST /api/emby-actors/webhook` | 启用、重置或关闭演员 Webhook | `action`（`enable`、`rotate` 或 `disable`） | 更新后的 `Webhook` 状态 |

[番号刮削 API](番号刮削API) 提供请求、响应与图片解码示例。番号查询默认全实例并发 2，可设 1–16。`GET /api/integrations/metadata/settings?provider=1` 会返回详细配置，可能含站点凭据。只需查询影片时，给调用方授予 `POST /api/integrations/metadata/scrape` 即可。

**Emby 提交**先在网页保存设置。`roots` 是允许的媒体目录数组，`targets` 按媒体目录映射到整理目录。`mode` 可用 `in_place`、`hard_link`、`soft_link`、`copy`、`move` 或 `reorganize`。原地整理可省略 `targets`。每次提交一个 `path` 或同一目录下 1–64 个不重复的 `paths`。详见[联动提交示例](Emby与Magic-Tools联动刮削#9-专用提交-api)。

**演员回调**接受 JSON、含 JSON 的纯文本或 multipart 的 `data`、`payload`、`payload_json` 字段，最大 512 KiB。事件可用 `library.new`、`itemadded` 或 `media.added`，提供 `Item.Id` 等媒体标识。示例为 `{"Event":"library.new","Item":{"Id":"123"}}`。返回 `ignored` 表示忽略该事件，`duplicate` 表示此前已接收。

## 手动任务

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `POST /api/manual-jobs` | 按文件或目录创建手动任务并加入队列 | `pathes[]`、`target_folder`、`link_mode`、`delete_empty_parent_after_move`，可带 `ts_id`，复制监控配置时加 `copy_config_from` | 200 空响应，按路径查批次 |
| `GET /api/manual-jobs` | 分页查询手动任务 | ? `page=1`、`page_size=20`、`keyword`、`status`、`excluded_ids` | 手动任务分页 |
| `GET /api/manual-jobs/{id}` | 查看手动任务详情和进度 | — | 批次详情及计数 |
| `POST /api/manual-jobs/{id}` | 复制指定手动任务并加入队列 | — | 200，复制后重新排队 |
| `POST /api/manual-jobs/emby-sources` | 检查 Emby 源文件并展开分段文件 | `paths[]`、`link_mode`、`target_folder` | 核对后的文件路径数组 |
| `GET /api/manual-jobs/{ts_id}/config` | 读取手动任务的临时配置 | — | 临时配置对象 |
| `PUT /api/manual-jobs/{ts_id}/config` | 保存手动任务的临时配置 | 临时配置对象，字段见下文 | 200，保留至本次创建或服务重启 |
| `POST /api/manual-jobs/restart` | 重新启动选中的手动任务 | `ids[]` | 200，重置所选批次进度 |
| `POST /api/manual-jobs/stop` | 停止选中的手动任务 | `ids[]` | 200，停止所选批次 |
| `DELETE /api/manual-jobs/{id}` | 删除一条手动任务及其刮削记录 | — | 200，同时清除关联记录 |
| `DELETE /api/manual-jobs` | 按条件删除手动任务及其刮削记录 | ? `keyword`、`status`、`excluded_ids` | `total_count`，慎用空筛选 |

**提交复制任务。** 以下 JSON 用于 `POST /api/manual-jobs`，会实际扫描并整理文件。先确认源文件和目标目录已存在且挂载正确。字段名是 `pathes`。

```json
{
  "pathes": ["/media/in/ABC-001.strm"],
  "target_folder": "/output/library",
  "link_mode": 1,
  "delete_empty_parent_after_move": false
}
```

- `link_mode` 可填 `0` 硬链接、`1` 复制、`2` 移动、`3` 原地整理、`4` 软链接、`6` 重新整理。重新整理还可带布尔字段 `reorganize_redownload_images`、`reorganize_search_subtitles`、`reorganize_retranslate`、`reorganize_wash`。详见[整理模式与覆盖策略](整理模式与覆盖策略)。
- 需要独立配置时，自选不重复的 `ts_id`，先读同 ID 的临时配置，按需更新 `common`、`watermark`、`parser`、`naming`、`download`、`metadata`、`provider`、`nfo` 等分区后 PUT 回去，创建时带同一 `ts_id`。复制监控目录配置时，先核对从 0 开始的目录序号，将其作为 `copy_config_from`，同时传入唯一的 `ts_id`。此时优先使用监控目录配置。
- 当前版本只传 `copy_config_from` 时，部分请求可能在批次已创建后返回 `500`。请先查列表再决定是否重试。旧的专用入口已移除，迁移步骤见[通过 API 创建批次](手动任务与文件管理#通过-api-创建批次)。
- 创建成功返回 `200` 空响应。用 `keyword` 和时间、源路径确认新批次，再用 `GET /api/tasks?manual_job_id=批次ID` 查看刮削记录。批次 ID 和刮削记录 ID 各自独立。手动批次的状态值为 `-2` 已终止、`-1` 失败、`0` 等待、`1` 处理中、`2` 已完成、`3` 重新整理排队中、`4` 重新整理中。批量停止和重启传 `{"ids":[12,15]}`。筛选多个状态时重复参数，如 `?status=0&status=1`。

## 刮削记录

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/tasks` | 分页查询刮削记录摘要 | ? 任务筛选，可加 `include_images`、`group_parts` | 分页摘要，可附图片和分集 |
| `GET /api/tasks_full` | 分页查询完整刮削记录 | ? 任务筛选 | 完整任务分页 |
| `GET /api/tasks/{id}` | 查看单条刮削记录 | ? 任务筛选，可加 `group_parts` | 任务资料、相邻记录和水印 |
| `GET /api/tasks/{id}/updates` | 获取任务进度更新 | ? `part`、`parts`、`cursor` | 进度、`sessions`、`log` 和游标 |
| `GET /api/tasks/{id}/sessions` | 查询任务的历次执行记录 | — | 执行会话数组 |
| `GET /api/tasks/{id}/logs` | 读取任务执行日志 | ? `session_id` | 日志数组，省略查全部会话 |
| `GET /api/tasks/{id}/log-updates` | 获取任务增量日志 | ? `cursor` | `reset`、`cursor`、`logs` |
| `GET /api/tasks/custom-scrape/sources` | 列出自定义刮削可用的数据源 | ? `task_id`、`use_global_config` | 当前可选来源和字幕来源 |
| `POST /api/tasks/custom-scrape` | 提交自定义刮削 | 任务选择 + `items[]`，可指定 `sources[]`、`subtitle_sources[]` 和字幕选项 | 批量结果 |
| `POST /api/tasks/rescrape-in-place` | 在原目录重新刮削 | 任务选择 | 批量结果，原地更新 |
| `POST /api/tasks/reorganize` | 按规则重新整理文件 | 任务选择，可加 `translate_only` | 批量结果，可能移动文件 |
| `POST /api/tasks/retranslate` | 重新翻译已有的 NFO 内容 | 任务选择 | 批量结果，只处理译文 |
| `POST /api/tasks/rematch-subtitles` | 重新匹配字幕文件 | 任务选择，可加 `delete_external_subtitles`、`keep_if_no_match` | 批量结果，可替换外挂字幕 |
| `PUT /api/tasks/{id}/nfo` | 更新影片资料并写入 NFO | `metadata`、`metadata_provider_info`，可加 `image_uploads` | 成功返回 `null`，随后重新读取详情 |
| `POST /api/tasks/{id}/cover/preview` | 预览封面裁剪效果 | 封面参数 | `PNG` 预览图 |
| `PUT /api/tasks/{id}/cover` | 裁剪并保存任务封面 | 封面参数 | 写入图片，返回 `null` |
| `POST /api/tasks/{id}/restart` | 重试指定任务 | ? `group_parts`，`JSON` 可传 `{}` 或 `overwrite_id`、`url_override`、`add_tags[]` | 200，重新入队 |
| `POST /api/tasks/restart` | 批量重试任务 | ? 任务筛选，可附 `JSON` 指定 `add_tags[]` | `total_count` |
| `POST /api/tasks/{id}/stop` | 停止指定任务 | ? `group_parts` | 200，停止处理 |
| `POST /api/tasks/stop` | 批量停止任务 | ? 任务筛选 | `total_count` |
| `DELETE /api/tasks/{id}` | 删除指定刮削记录 | ? `group_parts` | 200，删除记录 |
| `DELETE /api/tasks` | 批量删除刮削记录 | ? 任务筛选 | `total_count`，慎用空筛选 |

**任务筛选。** 默认 `page=1&page_size=20`，按 ID 倒序。分页返回 `data`、`num_pages` 和 `total_count`。可按 `keyword`、`manual_job_id`、`trigger`、`link_mode`、`status`、`wash_status`、`poster_provider`、`subtitles`、`is_skipped` 过滤。用 `sort`、`order=asc` 调整顺序，`group_parts=true` 合并分集，`excluded_ids` 排除记录。`status`、`subtitles`、`excluded_ids` 可重复传。`status=5` 表示已跳过，`status=translation_failed` 或 `status=subtitle_failed` 可定位翻译或字幕问题。

| 常用筛选参数 | 可用值 |
| --- | --- |
| `trigger` | `0` 手动、`1` 监控 |
| `poster_provider` | `Amazon` 日亚、`NotAmazon` 其他来源 |
| `subtitles` | `external` 外挂、`embedded` 内嵌、`none` 无字幕 |
| `wash_status` | `pending` 待处理、`needs_retry` 待重试、`rolled_back` 已回滚、`lower_priority` 优先级较低 |
| `is_skipped` | 传 `manual_job_id` 和 `is_skipped=true`，查看该手动批次跳过的记录 |
| `sort` | `id`、`number`、`release`、`trigger`、`link_mode`、`created_at`、`end_at`、`status` |
| `order` | `asc` 升序、`desc` 降序 |

连续翻页时，首次请求 `GET /api/tasks?capture_page_anchor=true`，后续请求带上返回的 `max_task_id` 并保持筛选和排序不变，避免新任务挤动分页。详情若返回 `navigation_anchor`，浏览相邻记录时将其编码后作为同名查询参数传回。

**任务选择。** 指定 `{"task_ids":[12,15]}`，或传 `{"all":true}` 并把筛选条件放在 URL 中。`use_global_config=true` 强制使用全局设置。批量结果包含 `total`、`success`、`skipped`、`failed` 和 `details`。先核对每项的 `status` 和 `reason`，再查看执行进度。全选、批量停止、重试和删除可能覆盖筛选范围内的全部记录，不要用分页限制操作范围。

- 自定义刮削示例为 `{"task_ids":[12],"items":["poster","stills"]}`。`items` 可选 `poster`、`cover`、`stills`、`trailer`、`subtitles`。选源前先查可用来源。字幕可指定 `subtitle_sources`、`delete_external_subtitles` 和 `keep_if_no_match`，后两项默认分别为 `false` 和 `true`。
- 封面参数为 `pixels`、`watermarks`，可加 `source_url`、`source_upload`、`replace_thumb`、`super_resolution`。`pixels` 含 `x`、`y`、`width`、`height`。先预览，再保存。
- `add_tags` 可用 `subtitle`、`ltx`、`hack`、`leak`、`uncensored`。传 `["reset"]` 会明确清除标记。增量日志首查省略 `cursor`，以后回传收到的值。`reset=true` 时用本次结果替换本地日志。分集进度用 `parts` 传逗号分隔的 ID，`part` 指定读取日志的分集。参见[刮削记录与重试](刮削记录与重试)。

## 监控与洗版

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/system/monitor` | 查看系统、刮削及监控运行状态 | — | `scrape`、`manual`、`monitor`、`wash` |
| `POST /api/tasks/monitor/queue` | 统计监控范围内排队和处理中的任务 | `scope=all` 或 `scope=directory` 加 `path` | `waiting`、`processing`、`stopped` |
| `POST /api/tasks/monitor/stop` | 关闭监控后停止对应范围内的任务 | 同上，先关闭相应监控 | `waiting`、`processing`、`stopped` |
| `GET /api/tasks/{id}/wash` | 查看任务的洗版记录与替换结果 | — | `runs` 洗版记录、`replaced_by` 替换信息 |
| `POST /api/tasks/{id}/wash` | 重试任务的洗版清理操作 | — | `message`，可能移动或删除旧文件 |
| `POST /api/wash/recycle` | 列出、预览或确认清空洗版回收目录 | `action` 为 `list`、`review` 或 `clear`，见下文 | 目录、待清理清单和 `token`，或清理结果 |

查询队列时传 `{"scope":"all"}` 或 `{"scope":"directory","path":"/media/in"}`。先在[目录监控](目录监控)关闭对应范围，再决定是否停止现有任务。

**清空回收目录分三次调用同一接口。** 先传 `{"action":"list","scope":{"kind":"global"}}`，再以 `action=review`、相同 `scope` 和选中的 `directory` 核对清单。确认后才发送 `{"action":"clear","token":"预览返回的值"}`。监控独立配置用 `{"kind":"watch","index":0,"path":"/media/in"}`，手动草稿用 `{"kind":"manual","id":"草稿标识"}`。清理会实际删除文件，目录或清单有变化时请重新预览。[洗版旧资源管理](洗版旧资源管理)

## 媒体管理

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/media-library` | 查询媒体库列表 | ? `root`、`q`、`ltx`、`page`、`page_size`、`sort`、`order` | `items`、`total`、`page`、`pages`、`page_size`、`revision` |
| `GET /api/media-library/settings` | 读取媒体库目录与监控设置 | — | 目录、扩展名和监控状态 |
| `PUT /api/media-library/settings` | 保存媒体库目录设置 | `path`、`extensions[]`、`monitor`（`off`、`native` 或 `poll`） | 202，已受理 |
| `PUT /api/media-library/settings/monitor` | 更新媒体库监控状态 | `path`、`enabled` | 当前监控模式 |
| `DELETE /api/media-library/settings` | 移除媒体库目录和索引，保留媒体文件 | ? `path`（必填） | 204，移除索引，保留文件 |
| `POST /api/media-library/refresh` | 刷新媒体库索引 | — | 202，刷新后重查列表 |
| `POST /api/media-library/probe` | 探测媒体库视频中的 LTX 和 Lada 标记 | `missing` 布尔值，可用 `ids[]` 或 `root`、`q`、`ltx` 筛选 | 探测状态 |
| `GET /api/media-library/probe` | 查看媒体库视频探测进度 | — | `running`、`total`、`completed`、`matched`、`lada_matched`、`skipped`、`failed` |
| `DELETE /api/media-library/probe` | 取消媒体库视频探测 | — | 探测状态和取消标记 |
| `GET /api/media-library/items/{id}` | 查看媒体条目详情 | — | 条目、文件标识和版本信息 |
| `GET /api/media-library/items/{id}/files/{file}` | 读取媒体条目的指定文件 | ? `compatible`、`hevc`、`transcode`、`start`，可带 `Range` 请求头 | 媒体或图片字节，按需分段 |
| `GET /api/media-library/items/{id}/subtitles/{file}` | 读取字幕文件 | — | 字幕文本和版本信息 |
| `PUT /api/media-library/items/{id}/subtitles/{file}` | 保存字幕文件 | `revision`、`subtitle_revision`、`text` | 204，覆盖字幕内容 |
| `PUT /api/media-library/items/{id}/nfo` | 修改影片资料并写入 NFO | `revision`、`nfo_revision`、`metadata` | 204，更新 NFO |
| `PUT /api/media-library/items/{id}/artwork` | 更新媒体条目的图片 | ? `revision`、`kind`，可加 `x`、`y`、`width`、`height`，请求体为图片字节 | 204，替换图片 |
| `POST /api/media-library/items/{id}/watermark` | 为媒体图片添加水印 | `revision`、`kind`、`marks[]` | 204，写入水印图片 |
| `POST /api/media-library/items/{id}/download` | 下载剧照、预告片或字幕 | `revision`、`kind`（`stills`、`subtitles` 或 `trailer`） | 下载结果 |
| `POST /api/media-library/items/{id}/scrape` | 在媒体原目录刮削影片 | `revision`，可加 `overwrite_nfo` | 原地刮削进度 |
| `DELETE /api/media-library/items/{id}` | 删除影片文件，可同时删除关联文件 | `revision`，可加 `associated`（默认 `false`） | 204，删除视频，`true` 同时删关联文件 |

[媒体管理](PRO媒体管理)需要 PRO。分页默认 36 条，可设 `page_size=72`。`sort` 可选 `title`、`filename`、`added`、`modified`、`size`，`order` 可选 `asc` 或 `desc`。`ltx` 支持逗号分隔的筛选值，例如 `Lada` 包含同时识别出 LTX 的影片。探测请求中 `missing` 必填，按 ID 指定一组条目时用 `{"ids":["条目标识"],"missing":true}`。

编辑前从详情和字幕预览读取最新的 `revision`、`nfo_revision` 或 `subtitle_revision`。保存后重新读取，避免用旧版本覆盖新修改。图像 `kind` 为 `poster` 或 `cover`。文件和字幕的 `{file}` 使用条目返回的文件标识。**删除条目会删除实际视频**，只想撤销目录索引时用 `DELETE /api/media-library/settings?path=…`。

## 文件与图片

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/file_tree` | 浏览服务器上的目录和文件 | ? `root`（必填），可加 `filter_enabled`、`directories_only` | 目录及文件条目 |
| `POST /api/file_tree/scan/start` | 启动目录扫描 | ? `root`（必填） | `null`，开始扫描 |
| `GET /api/file_tree/scan/progress` | 查询目录扫描进度 | — | `path`、`is_finished`、`count`、`files` |
| `POST /api/file_tree/scan/stop` | 停止目录扫描 | — | `null`，结束扫描 |
| `POST /api/image/crop` | 裁剪图片，可选超分辨率处理 | `source`、`target`、`pixels`、`watermarks[]`，可加 `super_resolution` | 写出到 `target`，返回 `null` |
| `POST /api/image/crop/preview` | 预览图片裁剪和超分辨率效果 | 同裁剪请求 | `PNG` 预览图 |
| `GET /api/image/javdb` | 获取并解密 JavDB 图片 | ? `url`（必填） | 解密后的图片 |
| `GET /server/image` | 按路径读取服务器上的图片 | ? `path`（必填），支持 `If-None-Match` | 图片或 304 |
| `POST /server/image/preview` | 读取裁剪前的原图 | 请求头 `X-Yori-Crop-URL` 指定图片地址，最长 4096 个字符 | 图片或 204 空响应 |
| `HEAD /server/image` | 只查图片响应头（目录外） | ? `path`，必填 | 状态码与响应头，无正文 |

`root` 必填，路径作为查询参数时进行 URL 编码。扫描启动后轮询 `is_finished`。裁剪区域 `pixels` 使用 `x`、`y`、`width`、`height`，不加水印时用 `watermarks: []`。`source` 和 `target` 为可访问的路径。

`HEAD /server/image?path=…`，仅检查图片状态和响应头，不下载图片。须使用网页登录会话或「全部接口」密钥。限定范围的 `GET /server/image` 不会授予 HEAD 权限。

## 演员管理

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/emby-actors` | 分页搜索和筛选 Emby 演员 | ? `page`、`page_size`、`q`、`library`、`sort`、`missing`、`hidden` | 演员分页 |
| `POST /api/emby-actors/refresh` | 刷新 Emby 演员列表 | ? 同演员列表 | 刷新后的演员分页 |
| `GET /api/emby-actors/connection` | 检查 Emby 连接和媒体库访问权限 | — | `connected` |
| `GET /api/emby-actors/recent` | 获取最近新增的演员 | ? `page`、`page_size` | 指定分页返回分页对象，省略返回数组 |
| `GET /api/emby-actors/preferences/sort` | 查看演员排序方式 | — | `sort` |
| `POST /api/emby-actors/preferences/sort` | 保存演员排序方式 | `sort`（`name`、`works` 或 `updated`） | `sort` |
| `POST /api/emby-actors/visibility` | 批量隐藏或恢复显示演员 | `ids[]`、`hidden` 布尔值 | 隐藏或恢复结果 |
| `GET /api/emby-actors/{id}` | 获取演员资料和作品列表 | ? `page`、`queue=1` | 演员与作品，或 `queueEntry` |
| `POST /api/emby-actors/{id}/favorite` | 收藏或取消收藏演员 | `favorite` 布尔值 | 演员收藏状态 |
| `GET /api/emby-actors/{id}/deletion` | 查看演员关联删除进度 | — | 关联删除状态 |
| `POST /api/emby-actors/{id}/deletion` | 从影片和合集中移除演员关联 | `name`（当前演员名） | 202，随后查删除状态 |
| `GET /api/emby-actors/aliases/exclusions` | 读取本地排除的别名 | — | `names[]` |
| `POST /api/emby-actors/aliases/exclusions` | 排除或恢复完整别名 | `name`、`exclude`（排除传 `true`，恢复传 `false`） | 更新后的 `names[]` |
| `POST /api/emby-actors/identity/scan` | 核对演员身份及 NFO | 默认返回 JSON，可用 `Accept: application/x-ndjson` 获取进度 | 核对结果含 `token`、`rows[]` 和 `warnings` |
| `POST /api/emby-actors/identity/fill` | 补齐缺失的 TMDB ID | 核对 `token`、`ids[]`、`confirm: true` | `updated`、`errors[]` |
| `POST /api/emby-actors/identity/correct` | 更正已有 TMDB ID | 同补齐，另需 `confirmCorrection: true` | `updated`、`errors[]` |
| `POST /api/emby-actors/duplicates/scan` | 查找重复演员 | — | 扫描 `token` 和重名分组 |
| `POST /api/emby-actors/duplicates/preview` | 逐片预览合并 | 扫描 `token`、`choices[]`（`key`、`sources[]`、`targetName`、`targetId`），可指定 `mode` | 预览 `token`、`films[]`、`skipped[]` |
| `POST /api/emby-actors/duplicates/merge` | 合并所选演员 | 沿用预览请求，建议加 `previewToken`，按下文确认操作范围 | 合并结果、错误与跳过原因 |
| `GET /api/emby-actors/duplicates/history` | 查询合并记录 | — | 按操作分组的 `id`、`time`、`films[]` |
| `POST /api/emby-actors/duplicates/undo` | 撤销可安全恢复的出演关联转移 | `operation` 填历史记录的 `id`，另传 `confirm: true` | `updated`、`errors[]` |
| `GET /api/emby-actors/settings` | 检查演员 TMDB 密钥是否已配置 | — | `tmdbConfigured` |
| `POST /api/emby-actors/settings` | 保存演员 TMDB 密钥 | `tmdbKey` | `tmdbConfigured` |
| `GET /api/emby-actors/sources` | 查看演员数据源设置 | — | 来源、优先级及测试状态 |
| `POST /api/emby-actors/sources` | 修改演员数据源设置 | 需修改的来源设置，如 `avatarOrder`、`profileOrder`、`direct` | 更新后的来源设置 |
| `POST /api/emby-actors/sources/test` | 测试演员数据源 | `source`，可加 `connection` | 站点检测结果 |
| `GET /api/emby-actors/queue` | 查看演员补齐队列 | ? `page`、`page_size` | 队列分页 |
| `GET /api/emby-actors/batch` | 查看批量补齐进度 | — | 当前批次状态 |
| `POST /api/emby-actors/batch` | 为筛选出的无头像演员批量补齐资料 | ? `q`、`library` 等演员筛选 | 202，批量补齐状态 |
| `POST /api/emby-actors/{id}/completion` | 预览、核对并应用演员资料和头像 | `action` 和相应参数，见下文 | 预览、核对或应用结果 |
| `POST /api/emby-actors/{id}/completion/avatar` | 上传待确认的演员头像 | ? `token`，请求体为图片字节 | 待预览的上传标识 |
| `GET /api/emby-actors/preview-image/{token}` | 预览上传的头像或候选头像 | ? `candidate` 或 `upload` | 候选或上传的图片 |
| `GET /api/emby-actors/image/actors` | 按 ids 批量读取演员头像 | ? `ids`（逗号分隔） | `NDJSON` 头像流 |
| `GET /api/emby-actors/image/actor/{id}` | 获取演员头像 | — | 头像图片 |
| `GET /api/emby-actors/image/queue/{id}` | 获取补齐队列中的演员头像 | — | 队列头像图片 |
| `GET /api/emby-actors/{id}/photos` | 获取演员写真或相册列表 | ? `format=albums` | 相册或写真列表 |
| `GET /api/emby-actors/photos/image` | 按 path 读取写真图片 | ? `path`（来自写真列表） | 图片字节 |
| `GET /api/emby-actors/works/counts` | 按 ids 批量查询演员作品数量 | ? `ids`（逗号分隔） | 作品计数 |
| `GET /api/emby-actors/image/work/{work_id}` | 获取作品列表缩略图 | ? `actor`（所属演员 `ID`） | 作品缩略图 |
| `GET /api/emby-actors/{id}/works/{work_id}` | 查看演员作品详情 | — | 影片资料和播放信息 |
| `POST /api/emby-actors/{id}/works/{work_id}/favorite` | 收藏或取消收藏作品 | `favorite` 布尔值 | 作品收藏状态 |
| `GET /api/emby-actors/{id}/works/{work_id}/stream` | 播放演员作品视频流 | ? `compatible=1`，可带 `Range` 请求头 | 视频流 |
| `GET /api/emby-actors/{id}/works/{work_id}/image/poster` | 获取作品海报 | — | 海报图片 |
| `GET /api/emby-actors/{id}/works/{work_id}/image/thumb` | 获取作品封面 | — | 缩略图 |
| `GET /api/emby-actors/{id}/works/{work_id}/image/backdrop-{index}` | 按序号获取作品剧照，从 0 开始 | 路径中的 `index` 从 0 开始 | 指定背景图 |

先在「设置 → 连接 → Emby」配置服务器、用户和媒体库。[演员管理](PRO演员管理与Emby自动补齐)使用 Emby 的演员和作品 ID。`missing=1` 查无头像，`hidden=1` 查已隐藏。`ids` 查询参数按 `?ids=12,34` 传值。

**[核对演员身份](PRO演员管理与Emby自动补齐#核对演员身份)**　先请求 `identity/scan`。一次选择 1～100 个不同的演员 ID。只为 `ready` 项补齐，核实新旧值后才对 `correction` 项执行更正。核对结果有效期为 30 分钟，写入时会重新检查。下一批请重新核对。

**[预览和撤销合并](PRO演员管理与Emby自动补齐#预览和撤销合并)**　先调用 `duplicates/scan`。每组 `sources` 至少选择两名演员，`targetId` 有值时必须在所选演员中。用扫描的 `token` 预览，再将预览返回的 `token` 作为 `previewToken` 提交合并，保留原扫描 `token`。预览后范围有变会返回 409。

默认 `mode: "relations"` 只转移出演关联。选择 `metadata` 时，合并请求还需 `confirmMetadata: true`。缺少身份信息时先人工核实，确认后再传 `confirmMissing: true`。撤销只处理历史记录中状态为 `ready` 且复核通过的关联。

**补齐演员资料。** 先向 `POST /api/emby-actors/{id}/completion` 发送 `{"action":"preview"}`。可加 `mode` 为 `profile` 或 `avatar`，可用 `edit`、`progressive` 控制编辑和分步加载。之后带上同一预览的 `token`。

| action | 另传字段 | 用途 |
| --- | --- | --- |
| `recommendations` | 无 | 查看推荐 |
| `avatarGroup` | `source` | 查看指定来源的头像 |
| `verifyIdentity` | `name`、`tmdbId` | 核对身份 |
| `selectAvatar` | `candidateId` | 选择候选头像 |
| `apply` | `fields`、按需提供 `edits` | 将已确认的资料写回 Emby |

`fields` 是要写入的字段数组，可选 `name`、`tmdbId`、`overview`、`image`。上传头像支持 JPG、PNG 和 WebP，最大 8 MB。应用后检查 `updated` 列表，若另有 `error`，先刷新确认哪些字段已保存，再处理剩余项目。

## 系统设置

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/config/system` | 读取系统设置 | — | `system` 分区对象 |
| `PUT /api/config/system` | 保存系统设置 | `system` 完整配置对象 | 保存后重新读取确认 |
| `POST /api/config/system/test-database` | 测试数据库连接 | 用系统设置中的 `database` 对象作为请求体 | 连接测试结果 |
| `POST /api/config/system/test-openai` | 测试 OpenAI 兼容接口 | `api_key`，可加 `api_base`、`model` | `success`、`message`、`latency_ms`、`prompt`、`reply` |
| `GET /api/config/common` | 读取通用、监控和洗版设置 | — | `common` 分区对象 |
| `PUT /api/config/common` | 保存通用、监控和洗版设置 | `common` 完整配置对象 | 保存后重新读取确认 |
| `GET /api/config/subtitle-repository/status` | 查看官方字幕库 | — | 同步状态、数量、时间、离线可用性和占用空间 |
| `POST /api/config/subtitle-repository/sync` | 请求立即同步 | `{}` | `accepted` 表示本次请求是否被接受，请再查询状态 |
| `GET /api/config/system/file-permissions/roots` | 查询允许修正权限的媒体目录 | — | `roots` 和 `job` |
| `GET /api/config/system/file-permissions/status` | 查询权限预检或修正进度 | — | `job` |
| `POST /api/config/system/file-permissions/test` | 在临时目录测试权限 | `root_id`、`config` | 权限测试结果 |
| `POST /api/config/system/file-permissions/preview` | 预检现有媒体的权限 | `root_id`、`kind`、`recursive`、已保存的 `config` | 预检任务，记录其 `id` 并查询进度 |
| `POST /api/config/system/file-permissions/run` | 确认并执行修正 | 已完成的预检任务 `id`、`confirm: true` | 修正任务，会修改文件或目录权限 |
| `POST /api/config/system/file-permissions/cancel` | 请求停止预检或修正 | 任务 `id` | 任务状态 |
| `GET /api/config/download` | 读取下载设置 | — | `download` 分区对象 |
| `PUT /api/config/download` | 保存下载设置 | `download` 完整配置对象 | 保存后重新读取确认 |
| `GET /api/config/metadata` | 读取元数据设置 | — | `metadata` 分区对象 |
| `PUT /api/config/metadata` | 保存元数据设置 | `metadata` 完整配置对象 | 保存后重新读取确认 |
| `GET /api/config/nfo` | 读取 NFO 设置 | — | `nfo` 分区对象 |
| `PUT /api/config/nfo` | 保存 NFO 设置 | `nfo` 完整配置对象 | 保存后重新读取确认 |
| `GET /api/config/proxy` | 读取代理设置 | — | `proxy` 分区对象 |
| `PUT /api/config/proxy` | 保存代理设置 | `proxy` 完整配置对象 | 保存后重新读取确认 |
| `POST /api/config/system/openai-models` | 查询 OpenAI 兼容接口的模型列表 | `api_key`，可加 `api_base` | `models[]`（`id`、`name`） |
| `POST /api/config/system/codex-models` | 查询 Codex 可用模型和推理强度 | `path`（`CLI` 路径） | `models[]`，含 `reasoning_efforts` |
| `POST /api/config/system/codex-auth/start` | 发起 Codex 设备登录 | `path` | `phase`、`session_id`、`user_code` 等 |
| `POST /api/config/system/codex-auth/status` | 查询 Codex 登录状态 | `path`，可带 `session_id` | 登录阶段与提示 |
| `POST /api/config/system/codex-auth/cancel` | 取消本次 Codex 登录 | `path`、`session_id` | 取消后的状态 |
| `POST /api/config/system/codex-update/status` | 查询 Codex CLI 版本和更新进度 | `path` | 版本、`phase`、`progress` |
| `POST /api/config/system/codex-update/check` | 检查 Codex CLI 更新 | `path` | `latest_version`、`can_install` 等 |
| `POST /api/config/system/codex-update/install` | 安装或更新托管的 Codex CLI | `path`、`version`（上次检查返回值） | `job_id`、阶段和进度 |
| `POST /api/config/system/codex-update/rollback` | 回退托管的 Codex CLI | `path` | 回退阶段与版本 |

**配置写入通则。** 先 GET 同一路径，保留完整可编辑分区，修改目标字段后 PUT。省略字段可能恢复默认值。敏感分区请勿贴到日志或公开工单。保存后再次读取确认。`system` 中的 `database_runtime` 表示运行状态，测试连接时直接发送 `database` 的内容。[配置参数参考](配置参数参考) · [数据库与 PostgreSQL](数据库与PostgreSQL) · [Codex 登录与 CLI 更新](Codex登录与CLI更新)

`openai-models` 接收上游模型服务的 `api_key` 和可选 `api_base`，与请求头中的 Yori API Key 分开。Codex 请求的 `path` 是 CLI 路径。安装前先检查版本，随后原样传回 `latest_version` 作为 `version`。

## 数据源

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/config/provider` | 读取数据源设置 | — | `provider` 分区对象 |
| `PUT /api/config/provider` | 保存数据源设置 | `provider` 完整配置对象 | 保存后重新读取确认 |
| `GET /api/config/provider/catalog` | 查看数据源目录 | — | `sources` 等目录信息 |
| `GET /api/config/provider/default-priorities` | 读取数据源默认优先级 | — | 各分类默认顺序 |
| `GET /api/config/provider/default_priorities` | 读取数据源默认优先级（兼容路径） | — | 同上，兼容旧调用 |
| `POST /api/config/provider/test` | 测试指定数据源 | `name`，可加 `config` | 该站点测试结果 |
| `POST /api/config/provider/test_all` | 测试全部数据源 | 可提交 `{}` 或 `configs` 对象 | 各站点测试结果 |
| `GET /api/config/provider/test/latest` | 查询最近的数据源测试结果 | — | 最近测试状态和结果 |
| `POST /api/integrations/javdb/login/captcha` | 获取 JavDB 登录验证码 | `config`（`base_url`、`proxy`、`user_agent`） | `captcha_key`、`image`、`expires_in` |
| `POST /api/integrations/javdb/login` | 登录 JavDB 并获取令牌 | `config`、`username`、`password`、`captcha_key`、`captcha` | `token`，需单独保存到来源设置 |
| `GET /api/config/provider/plugins` | 查看本地源插件和加载状态 | — | 插件列表及状态 |
| `GET /api/config/provider/plugins/repository` | 获取插件仓库目录 | — | 可安装的仓库条目 |
| `POST /api/config/provider/plugins/repository-preview` | 预览仓库中的插件 | 选中的仓库条目，保留 `format` | `manifest`、`preview` |
| `POST /api/config/provider/plugins/validate` | 校验并预览待导入的插件 | `manifest` 字符串，可带 `expected_sha256` | 校验结果和预览 |
| `POST /api/config/provider/plugins/install` | 安装或更新源插件 | `manifest` 字符串，更新时带 `expected_sha256` | `success`、`activation`、`message` |
| `POST /api/config/provider/plugins/rollback` | 恢复插件的上一版本 | `file_name`、`expected_sha256`、`previous_sha256` | 回退状态和生效提示 |
| `POST /api/config/provider/plugins/remove` | 移除外置规则，重启后恢复内置规则 | `file_name`、`expected_sha256` | 移除状态和生效提示 |
| `POST /api/config/provider/plugins/delete` | 永久删除插件、历史版本和来源设置 | `file_name`、`expected_sha256`、`alternate_sha256` | 删除插件、可恢复版本及来源设置 |

`config` 在 JavDB 验证码和登录请求中是连接对象，包含 `base_url`、`proxy`、`user_agent` 三个字符串。将验证码响应的 `captcha_key` 与输入的 `captcha` 一起提交。登录返回的 `token` 应妥善保管。[数据源与优先级](数据源与优先级)

**插件**先查仓库或校验清单。`manifest` 为字符串，`expected_sha256` 等摘要取自本次读取的插件状态。按 `activation` 与 `message` 判断何时生效。移除和彻底删除影响不同，详见[源插件使用与规则](源插件使用与规则)。

## 命名与水印

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/config/naming` | 读取命名规则 | — | `naming` 分区对象 |
| `PUT /api/config/naming` | 保存命名规则 | `naming` 完整配置对象 | 保存后重新读取确认 |
| `GET /api/config/naming/variables` | 查看命名模板可用变量 | — | 变量及说明 |
| `POST /api/config/naming/validate-template` | 校验命名模板 | `template` | `valid`，失败时读 `error` |
| `POST /api/config/naming/preview` | 预览命名结果 | `test_case` 或 `test_case_id`，可加 `naming_override` | 按模板预览的名称与路径 |
| `GET /api/config/naming/test-cases` | 列出命名测试用例 | — | 测试用例列表 |
| `POST /api/config/naming/test-cases` | 新建命名测试用例 | `name`、`metadata`，可加 `description`、`derived_inputs` | 新建的用例 |
| `GET /api/config/naming/test-cases/{id}` | 按 ID 读取命名用例（保留路径） | — | 固定返回 404，请从列表按 `id` 查找 |
| `PUT /api/config/naming/test-cases/{id}` | 更新命名测试用例 | 同新建用例 | 更新后的用例 |
| `DELETE /api/config/naming/test-cases/{id}` | 删除命名测试用例 | — | 删除结果 |
| `POST /api/ai/generate-regex` | 使用 AI 生成分类正则表达式 | `prompt` | `regex` |
| `POST /api/ai/generate-template` | 使用 AI 生成命名模板 | `prompt`、`current_value` | `template` |
| `GET /api/config/watermark` | 读取水印设置 | — | `watermark` 分区对象 |
| `PUT /api/config/watermark` | 保存水印设置 | `watermark` 完整配置对象 | 保存后重新读取确认 |
| `GET /api/config/watermark/test.png` | 获取单个水印的预览图 | ? `landscape` | `PNG` 预览 |
| `GET /api/config/watermark/test_all.png` | 获取全部水印的预览图 | ? `landscape` | `PNG` 预览 |

命名预览只需选一种测试用例来源。`test_case_id` 从列表中取得。自建用例可提交 `{"name":"示例","metadata":{"number":"ABC-001"}}`。当前版本 `GET /api/config/naming/test-cases/{id}` 固定返回 `404`，请调用列表后按 `id` 查找。预设用例不支持修改和删除。[命名规则](命名规则) · [图片下载裁剪与水印](图片下载裁剪与水印)

## 通知

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/config/webhook` | 读取 Webhook 通知设置 | — | `webhook` 分区对象 |
| `PUT /api/config/webhook` | 保存 Webhook 通知设置 | `webhook` 完整配置对象 | 保存后重新读取确认 |
| `POST /api/config/webhook/preview` | 预览 Webhook 通知内容 | `body_template`、`batch_enabled`，可加 `event`、`test_vars` | `body` 或 `error`，不发送 |
| `POST /api/config/webhook/test` | 发送 Webhook 测试通知 | 展开的接收端字段，可加 `test_event`、`test_vars` | 实际发送后的测试结果 |

`event` 或 `test_event` 取 `finished`、`failed`。`test_vars` 是字符串到字符串的映射。预览示例为 `{"body_template":"{{ event }}","batch_enabled":false,"event":"finished"}`。预览只渲染文本，`test` 会向接收端真实发送消息。[通知与 Webhook](通知与Webhook)

## 演员映射

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/config/actor-mapping-source` | 读取演员映射数据源设置 | — | `actor_mapping_custom`、`actor_mapping_repository` |
| `PUT /api/config/actor-mapping-source` | 保存演员映射数据源设置 | `actor_mapping_custom`、`actor_mapping_repository` | 保存结果 |
| `POST /api/config/metadata/test-actor-mapping` | 验证演员映射地址和 XML 格式 | `actor_mapping_repository` | 仓库可用性 |
| `POST /api/config/metadata/update-actor-mapping` | 更新演员映射表 | — | `message` |
| `POST /api/config/metadata/actor-profile-match` | 匹配演员资料 | `names[]` | 姓名匹配结果 |
| `GET /api/config/metadata/actor-overrides` | 查询自定义演员映射 | ? `q`、`page`、`view`（`legacy`、`all` 或 `custom`） | 分页候选及自定义名称 |
| `PUT /api/config/metadata/actor-overrides` | 保存自定义演员映射 | `original_name`、`custom_name`，可传 `aliases[]` | `success`、`avdb_sync` |
| `DELETE /api/config/metadata/actor-overrides` | 删除本地自定义演员映射 | `original_name` | `success` |
| `GET /api/config/metadata/actor-overrides/export` | 导出自定义演员映射 | — | 自定义映射 `JSON` |
| `GET /api/config/metadata/actor-overrides/avdb/settings` | 读取 AVDB 映射同步设置 | — | `AVDB` 连接设置 |
| `PUT /api/config/metadata/actor-overrides/avdb/settings` | 保存 AVDB 映射同步设置 | `base_url`、`api_token` | 保存结果 |
| `POST /api/config/metadata/actor-overrides/avdb` | 将自定义演员映射同步至 AVDB | 可用 `{}` 沿用设置，或传 `base_url`、`api_token` | 远端接收和变更数量 |
| `DELETE /api/config/metadata/actor-overrides/avdb` | 清除 AVDB 中已导入的演员映射 | 可用 `{}` 沿用设置，或传 `base_url`、`api_token` | 删除 `AVDB` 端映射并返回数量 |

自定义仓库先调用 `test-actor-mapping` 验证，在返回的 `valid_for_seconds` 有效期内保存。`actor-overrides` 操作 Yori 的本地自定义映射，`actor-overrides/avdb` 操作远端 AVDB 的映射，执行 DELETE 前请核对目标。[映射设置与导出](自定义演员映射与AVDB)

## 元数据

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/yori/metadata/capabilities` | 查看单源刮削支持的数据源和功能 | — | 可用来源和功能 |
| `POST /api/yori/metadata/search` | 在指定数据源搜索影片 | `provider`、`number` | `candidates`、`warnings` |
| `POST /api/yori/metadata/fetch` | 从指定数据源获取影片资料 | 单源请求 | 影片资料，歧义时可返回候选 |
| `POST /api/yori/metadata/native/fetch` | 获取单源影片资料并保留原始评分 | 单源请求 | 含原始评分的资料 |
| `GET /api/yori/metadata-batches` | 列出单源刮削批次 | — | 批次列表 |
| `POST /api/yori/metadata-batches` | 创建单源刮削批次 | `scan_id`、`provider`、`items[]`（`item_id`、`number`） | 单源批次 |
| `POST /api/yori/metadata-batches/native` | 创建保留原始评分的单源刮削批次 | 同单源批次 | 保留原始评分的批次 |
| `GET /api/yori/metadata-batches/{id}` | 查看单源刮削批次进度和结果 | — | 批次状态和条目 |
| `POST /api/yori/metadata-batches/{id}/apply` | 校验并提取单源刮削批次结果 | `item_ids[]` | 通过校验的结果 |
| `POST /api/yori/metadata-batches/{id}/cancel` | 取消单源刮削批次 | — | 取消状态 |
| `POST /api/yori/metadata-batches/{id}/retry` | 重试单源刮削批次 | `item_ids[]`，可加 `choices[]`（`item_id`、`url`） | 重试状态 |
| `DELETE /api/yori/metadata-batches/{id}` | 删除单源刮削批次 | — | 删除结果 |

**单源请求**包含 `provider` 和 `number`，可带 `url`、`image_evidence` 和 `theporndb_context`。先查看 `capabilities`，再按返回的来源标识搜索。遇到多个候选时，核对候选详情地址再用 `url` 指定。只需要按番号返回结果的应用，建议用[番号刮削 API](番号刮削API)。

**三种元数据批次通用流程。** 先通过[批量整理](#批量整理)的 `batch/scan` 取得 `scan_id` 和各 `item_id`，再提交 `items`。各项可带 `draft_key`。用创建结果中的批次 ID 读取详情，对需要重试或提取的条目传 `item_ids` 数组。`apply` 提取已校验结果，写文件还需另行整理。带 `native` 的获取和创建入口保留原始评分。

## 自动刮削

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/yori/metadata/automatic/capabilities` | 查看自动刮削支持的功能 | — | 选源能力、来源上限及凭据有效期 |
| `POST /api/yori/metadata/automatic/selection` | 预览按当前规则选择的数据源 | `number`、`category`，可加 `detail_url` | 选源预览，不请求站点 |
| `POST /api/yori/metadata/automatic/fetch` | 按当前规则自动获取影片资料 | 自动请求 | 资料和结果凭据 |
| `POST /api/yori/metadata/automatic/native/fetch` | 自动获取影片资料并保留原始评分 | 自动请求 | 原始评分及结果凭据 |
| `GET /api/yori/metadata/automatic/receipts/{id}` | 读取自动刮削结果凭据 | — | 有效期内的结果凭据 |
| `GET /api/yori/metadata/automatic/batches` | 列出自动刮削批次 | — | 批次列表 |
| `POST /api/yori/metadata/automatic/batches` | 创建自动刮削批次 | `scan_id`、`items[]`（`item_id`、`input`） | 自动批次 |
| `POST /api/yori/metadata/automatic/batches/native` | 创建保留原始评分的自动刮削批次 | 同自动批次 | 保留原始评分的批次 |
| `GET /api/yori/metadata/automatic/batches/{id}` | 查看自动刮削批次进度和结果 | — | 批次状态和条目 |
| `POST /api/yori/metadata/automatic/batches/{id}/apply` | 校验并提取自动刮削批次结果 | `item_ids[]` | 通过校验的结果 |
| `POST /api/yori/metadata/automatic/batches/{id}/cancel` | 取消自动刮削批次 | — | 取消状态 |
| `POST /api/yori/metadata/automatic/batches/{id}/retry` | 重试自动刮削批次 | `item_ids[]` | 重试状态 |
| `DELETE /api/yori/metadata/automatic/batches/{id}` | 删除自动刮削批次 | — | 删除结果 |

**自动请求**以 `number` 和 `category` 为基础，可加 `detail_url`、`initial_dmm_cid`、`theporndb_context`。先以 `{"number":"ABC-001","category":"jav_censored"}` 预览选源。批次条目中的 `input` 也是该请求对象。有效期内用凭据 ID 取回结果。

## 多源刮削

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/yori/metadata/composite/capabilities` | 查看多源刮削支持的功能 | — | `sources`、`categories` 和凭据有效期 |
| `POST /api/yori/metadata/composite/fetch` | 合并指定数据源的影片资料 | 多源请求 | 合并资料和结果凭据 |
| `POST /api/yori/metadata/composite/native/fetch` | 合并多源影片资料并保留原始评分 | 多源请求 | 原始评分及结果凭据 |
| `GET /api/yori/metadata/composite/receipts/{id}` | 读取多源刮削结果凭据 | — | 有效期内的结果凭据 |
| `GET /api/yori/metadata/composite/batches` | 列出多源刮削批次 | — | 批次列表 |
| `POST /api/yori/metadata/composite/batches` | 创建多源刮削批次 | `scan_id`、`items[]`（`item_id`、`number`、`category`、`sources[]`） | 多源批次 |
| `POST /api/yori/metadata/composite/batches/native` | 创建保留原始评分的多源刮削批次 | 同多源批次 | 保留原始评分的批次 |
| `GET /api/yori/metadata/composite/batches/{id}` | 查看多源刮削批次进度和结果 | — | 批次状态和条目 |
| `POST /api/yori/metadata/composite/batches/{id}/apply` | 校验并提取多源刮削批次结果 | `item_ids[]` | 通过校验的结果 |
| `POST /api/yori/metadata/composite/batches/{id}/cancel` | 取消多源刮削批次 | — | 取消状态 |
| `POST /api/yori/metadata/composite/batches/{id}/retry` | 重试多源刮削批次 | `item_ids[]`，可加 `choices[]`（`item_id`、`source`、`url`） | 重试状态 |
| `DELETE /api/yori/metadata/composite/batches/{id}` | 删除多源刮削批次 | — | 删除结果 |

**多源请求**包含 `number`、`category` 和 `sources`，可加 `theporndb_context`。这里的 `sources` 是对象数组，每项有 `source` 和可选的 `url`。自动和多源共用的分类值见 `composite/capabilities` 的 `categories`。需要文件上下文的来源可传 `{"kind":"source","source":"/media/in/ABC-001.strm"}` 作为 `theporndb_context`。未选用这类来源时省略此字段。

## 批量整理

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `POST /api/yori/filename/parse` | 解析文件名中的番号等信息 | `source` | 文件名解析结果 |
| `POST /api/yori/media/probe` | 探测媒体文件信息 | `source`，可加 `replace_probe_id` | 探测标识和媒体信息 |
| `POST /api/yori/batch/scan` | 扫描待整理的媒体文件 | `directory`，可加 `recursive`、`apply_filters` | `scan_id` 和条目 |
| `POST /api/yori/batch/plan` | 生成批量整理计划 | `scan_id`、`items[]`（`item_id`、`test_case`），可加 `replace_plan_ids[]` | 逐项整理计划 |
| `POST /api/yori/batch/probes/apply` | 校验并应用批量媒体探测结果 | `scan_id`、`items[]`（`item_id`、`probe_id`） | 校验后的探测结果 |
| `GET /api/yori/organize/automatic/capabilities` | 查看自动整理支持的功能 | — | 自动整理能力及限制 |
| `GET /api/yori/organize/automatic/assets-capabilities` | 查看自动整理支持的资源类型 | — | 资源类型及限制 |
| `GET /api/yori/organize/automatic/batch-capabilities` | 查看自动批量整理支持的功能 | — | 批量整理能力及限制 |
| `POST /api/yori/organize/plan` | 预览单个文件的整理计划 | `source` 加 `test_case` 或 `test_case_id`，详见下文 | 预览结果和 `plan_id` |
| `POST /api/yori/organize/execute` | 执行整理计划并写入文件 | `plan_id` | 实际执行结果，可能改动文件 |

**计划再执行。** `source` 为单个文件路径，`directory` 为扫描目录。单项计划选择 `test_case` 或 `test_case_id`，可传 `extra_metadata`、`filename_parse_id`、`media_probe_id`、`copy_subtitles`、`overwrite_subtitles`、`download_images`、`download_sidecars`。按资料来源选用 `single_metadata_id`、`automatic_metadata_id` 或 `composite_metadata_id`，不要混用。先核对预览，确认目标路径和覆盖行为后再执行或送入[整理队列](#整理队列)。计划被使用或文件发生变化时重新规划。

## 整理队列

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/yori/organize/automatic/queue-capabilities` | 查看自动整理队列支持的功能 | — | 队列版本、批量与存储上限 |
| `GET /api/yori/jobs` | 列出整理队列中的任务 | ? `page`、`page_size`、`status`、`search` | `items`、`total`、`page`、`page_size`、`paused` |
| `POST /api/yori/jobs` | 提交单条整理计划 | `plan_id` | 队列任务 |
| `POST /api/yori/jobs/batch` | 批量提交整理计划 | `plan_ids[]` | `count`、`items` |
| `POST /api/yori/jobs/automatic` | 提交自动整理任务 | `plan_id`（自动整理计划） | 队列任务 |
| `POST /api/yori/jobs/automatic/batch` | 批量提交自动整理任务 | `plan_ids[]`（自动整理计划） | 批量入队结果 |
| `POST /api/yori/jobs/control` | 暂停或恢复整理队列 | `paused` 布尔值 | `paused` |
| `GET /api/yori/jobs/{id}` | 查看整理任务详情 | — | 状态、任务资料和执行结果 |
| `POST /api/yori/jobs/{id}/cancel` | 取消整理任务 | — | 取消结果 |
| `POST /api/yori/jobs/{id}/retry` | 重试整理任务 | — | 重试后的任务 |
| `DELETE /api/yori/jobs/{id}` | 删除整理任务 | — | `deleted` |

这里的 ID 属于整理队列。手动任务和刮削记录分别查 `/api/manual-jobs` 和 `/api/tasks`。先取得可执行的 `plan_id`，按计划类型选普通或自动入口。批量自动提交每次 1–50 个不同的计划。暂停使用 `{"paused":true}`，恢复改为 `false`。

## 配置备份

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `POST /api/config-backup` | 通过表单导出、预览或导入备份 | `multipart` 表单，见下文 | 加密文件、预览或导入结果 |
| `GET /api/config-backup/jobs` | 查看当前会话或密钥的备份任务 | — | `jobs[]`，含任务标识及进度 |
| `POST /api/config-backup/jobs` | 创建备份导出或分段上传任务 | `action=export` 加 `password`、`confirmation`、`selection`，或 `action=upload` 加 `size` | 备份任务标识及进度 |
| `GET /api/config-backup/jobs/{id}` | 查看备份任务状态和进度 | — | 任务状态、进度及结果 |
| `DELETE /api/config-backup/jobs/{id}` | 取消并清理备份任务 | — | `cancelled` |
| `POST /api/config-backup/jobs/{id}/chunk` | 按偏移量上传备份分段 | `X-NGi-Backup-Offset` 请求头和二进制分段 | 上传进度 |
| `POST /api/config-backup/jobs/{id}/preview` | 解密并预览待导入的备份 | `password` | 后台预览进度 |
| `POST /api/config-backup/jobs/{id}/import` | 恢复备份中选定的内容 | `password`、`revision`、`options` | 后台恢复进度 |
| `GET /api/config-backup/jobs/{id}/download` | 下载生成的加密备份 | — | 加密的 `.ngi-backup` 文件 |

`/api/config-backup` 及其子路径的所有写操作需带 `X-NGi-Config-Backup: 1`。同一任务始终使用同一密钥或会话。详见[备份恢复与迁移](备份恢复与迁移)。

1. **导出**用 `action=export`，`password` 和 `confirmation` 必须相同。`selection` 用布尔字段 `settings`、`account`、`database`、`history` 选择内容。轮询 `id` 对应的任务，检查 `busy`、`phase`、`error` 和 `result`。成功后下载，传输完成会清理临时文件。
2. **恢复**用 `action=upload`，`size` 按字节填写。按 `chunkBytes` 分段，每段不超过 4 MiB，偏移从 0 开始，后续使用 `uploaded`。上传完成后先预览，再用返回的 `revision` 导入。`options` 选要恢复的内容，`history_mode` 用 `append` 追加或 `overwrite` 覆盖。
3. **兼容表单**使用 `multipart/form-data`，提供 `action` 与 `password`。导出带 `confirmation`，预览和导入带 `file`，导入另带 `revision`、各选择字段及 `history_mode`。表单导出为 v2，表单预览与导入只读旧版 v1（文件最大 96 MiB）。**所有 v2 备份都应通过[分段任务](备份恢复与迁移#使用-api-分段备份与恢复)预览和恢复。**

## 配置迁移

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/config/transfer/snapshot` | 导出配置快照，包含敏感信息 | ? `settings`、`account`、`database`、`history` | `bundle`、`revision`，明文快照请妥善保管 |
| `POST /api/config/transfer/validate` | 校验配置快照并预览变更 | `bundle`、`options` | 预览及 `revision` |
| `POST /api/config/transfer/apply` | 导入并应用配置快照 | `bundle`、`options`、`expected_revision` | `applied`、`relogin`、`restart`、`warnings`、`message` |
| `GET /api/config/transfer/stream/export` | 流式导出配置，包含敏感信息 | ? `settings`、`account`、`database`、`history` | `NDJSON`，从 `manifest` 到 `end` |
| `POST /api/config/transfer/stream/validate` | 校验流式上传的配置并预览变更 | `NDJSON`，首行 `request`，随后为导出流 | 逐行读 `progress`、`complete` 或 `error` |
| `POST /api/config/transfer/stream/apply` | 导入并应用流式上传的配置 | 同校验，首行另带 `expected_revision` | 写入并逐行报告进度和结果 |

这里的快照包含明文配置和所选数据，日常备份请使用上面的加密接口。导出选项默认全选。`bundle` 使用快照中的原始对象，`options` 指定 `settings`、`account`、`database`、`history` 和 `history_mode`，`expected_revision` 使用校验返回的版本。流式导入以 `{"kind":"request","options":{"settings":true}}` 结构的独立一行开头，之后保持导出行的顺序和内容。实际导入时在首行加入 `expected_revision`。即使 HTTP 状态为 200 也应读到 `complete`，遇 `error` 时检查消息。

## 运行日志

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/runtime-logs` | 读取运行日志，支持 stream=1 实时订阅 | ? `source`（`backend` 或 `frontend`），实时加 `stream=1` | 日志快照或 `SSE` 事件流 |
| `GET /api/runtime-logs/export` | 按问题分类和任务导出诊断日志 | ? `category`，按类别加 `taskId` 或 `manualJobId` | 诊断日志文件 |

`source` 默认 `backend`。导出时 `category` 为 `scrape`、`downloads`、`subtitles`、`organize` 需指定 `taskId`，其中 `scrape` 也可单独指定 `manualJobId`。其余分类为 `monitor`、`network`、`system`、`errors`。分享前检查日志中保留的私人路径和影片信息。[日志与故障排查](日志与故障排查)

## 应用更新

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/version` | 查询当前版本（公开，无需密钥） | — | 版本号，纯文本 |
| `GET /api/updates/status` | 查看 OTA 更新状态 | — | 更新状态与进度 |
| `POST /api/updates/check` | 检查可用的 OTA 更新 | `X-NGi-Update` 请求头 | 可用版本、兼容性与更新说明 |
| `POST /api/updates/install` | 安装已检查的 OTA 更新 | `X-NGi-Update` 请求头 | 安装状态，应用可能重启 |
| `POST /api/updates/upload` | 上传本地 OTA 更新包 | 更新请求头，签名清单后紧接更新包字节 | 校验和更新状态 |

更新 POST 请求均需 `X-NGi-Update: 1`。在线安装前先检查更新，按提示核对镜像兼容性。离线上传还需要 `X-NGi-Manifest-Length`（清单字节数）和 `Content-Length`（总字节数）。清单最大 128 KiB，包体最大 512 MiB。重启后再次读取版本确认。[更新升级与回退](更新升级与回退)

## 授权管理

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/license/status` | 查询本机 PRO 授权状态 | — | 授权状态 |
| `POST /api/license/activate` | 使用激活码激活 PRO 版 | `code` | 激活结果 |
| `GET /api/license/transfer-request` | 查询剩余换绑次数 | — | 联网获取的剩余换绑次数 |
| `POST /api/license/transfer-request` | 申请换绑并解除本机授权 | — | 申请结果，成功将解除本机授权 |
| `POST /api/license/backup` | 导出加密的许可证备份 | `password` | 加密的许可证文件 |
| `PUT /api/license/backup` | 从备份恢复许可证 | `password`、`archive`（文件文本） | 导入与验证结果 |

只需查询次数时用 GET。POST 换绑会解除本机授权，调用前核对设备和次数。许可证备份只用于原设备恢复，跨设备请走换绑流程。[许可证与 PRO 激活](许可证与PRO激活)

## 密钥管理

仅可使用已登录的网页会话，不接受 API Key。写入需同源且有 PRO 授权，包含 DELETE 在内的写请求均发送 JSON。`id` 是密钥记录的标识。名称要求 1–64 个字符且不可重复，`scope` 是 `"all"` 或非空、无重复的操作数组，例如 `["GET /api/tasks","GET /api/tasks/{id}"]`。保存授权时保留花括号，实际发请求时才替换为具体 ID。

| 方法与路径 | 用途 | 输入 | 结果 |
| --- | --- | --- | --- |
| `GET /api/integrations/api-key/settings` | 查看密钥状态 | — | `enabled`、`pro`、`keys`，不含密钥明文 |
| `POST /api/integrations/api-key/settings` | 创建并启用 | `name`、`scope` | 更新后的列表和一次性显示的 `token` |
| `PATCH /api/integrations/api-key/settings` | 编辑或停用 | `id` 加需修改的 `name`、`scope`、`enabled` | 更新后的列表，原值按新权限生效 |
| `PUT /api/integrations/api-key/settings` | 重置 | `id` | 新 `token`，旧密钥作废，保留启停状态 |
| `DELETE /api/integrations/api-key/settings` | 删除 | `id` | 更新后的列表，无法恢复旧值 |

## 错误处理

| HTTP 状态 | 下一步 |
| --- | --- |
| `400`、`422` | 检查字段拼写、参数位置、JSON 类型、路径映射与筛选条件。部分接口直接返回错误文本。 |
| `401` | 检查密钥是否被停用或重置、代理是否转发请求头、接口是否要求网页登录或专用密钥。 |
| `403` | `insufficient_scope` 表示方法与路径未授权，`pro_required` 表示需恢复 PRO。也请核对同源检查、备份与更新专用请求头。 |
| `404`、`405` | 核对运行版本、路径、ID 和方法。预览凭据或临时任务可能已经失效。 |
| `409` | 重新读取状态、版本或候选。创建任务、执行计划、重试、删除和安装更新遇到超时时先核实结果，避免重复执行。 |
| `413`、`415` | 核对请求大小、媒体类型和上传方式。 |
| `429` | 降低并发，延迟重试。 |
| `5xx` | 查看 `message`、`code` 或错误文本。核对站点、网络、许可、应用状态和[运行日志](日志与故障排查)。 |

[回到接口索引](#接口索引) · [返回首页](Home)
