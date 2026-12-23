# 番号刮削 API（PRO 版）

[Wiki 首页](Home) · [全部 API 接口](API接口) · [数据源与优先级](数据源与优先级) · [PRO 激活](许可证与PRO激活)

> **适用版本**　从 **[26.12.14.1](https://github.com/li-peifeng/Yori/releases/tag/v26.12.14.1)** 起可用，启用与调用需要 PRO 授权。找不到入口时，先[检查更新](更新升级与回退)。

把一个番号发给 `POST /api/integrations/metadata/scrape`，Yori 在同一次请求里返回影片资料、图片地址和可选的图片内容。调用方无需挂载视频目录，也无需轮询。每次查询都会重新获取影片资料。

| 你想做什么 | 使用哪个入口 | 去哪里看结果 |
| --- | --- | --- |
| 输入番号，给自己的应用取标题、演员、封面等 | 本页的番号刮削 API | 直接读 HTTP 响应中的 JSON |
| 在 Emby 里选中视频，交给 Yori 整理 | [Emby / Magic Tools 联动](Emby与Magic-Tools联动刮削) | Yori 手动任务和刮削记录 |
| 给已完成的影片更新海报、字幕或预告片 | [自定义刮削](刮削记录与重试#自定义刮削) | 原文件目录及刮削记录 |

## 启用

启用、管理密钥和调用接口均需 PRO 版。标准版仍可查看接口地址与使用说明。PRO 授权失效时，接口会暂停，已生成的密钥会保留。恢复授权后，调用方可继续使用原密钥。

1. 从 **2026.186** 起，打开「设置 → 系统 → API」。点「新建 API Key」，填写应用名称，选「限定范围」并勾选「番号刮削」即 `POST /api/integrations/metadata/scrape`。
2. 点「生成密钥」，立即复制保存。**只需授权这一个接口即可查番号。** 关闭弹窗后不能再查看明文。要更换密钥，重置后同步更新调用端。
3. 在「番号刮削 API」卡片复制接口地址。两个容器在同一 Docker 网络、Yori 服务名为 `yori` 时，可用 `http://yori:19218` 作为基础地址。示例 Compose 映射到宿主机的地址为 `http://127.0.0.1:19448`。容器内的 `127.0.0.1` 指向容器自身。
4. 请求头二选一，使用 `Authorization: Bearer <密钥>` 或 `X-API-Key: <密钥>`。不要同时发送，也不要把密钥放进 URL。

**旧版迁移。** 早期版本在「设置 → 系统 → 设置」生成的番号专用密钥仍可查询影片。重置或关闭专用密钥只影响该密钥。若要停止全部查询，还需停用或收回其他 API Key 的番号查询权限，包括「全部接口」密钥。

## 并发与数据源

- **并发数**默认为 2，可设 1–16。点「保存并发数」后对新请求生效。所有调用方共享同一上限，超出时返回 `429`，不排队。
- **数据源设置**可跟随[全局数据源](数据源与优先级)，也可单独设置开关、分类顺序和字段优先级。请启用目标站点、将它加入相应分类的优先级并完成必要的登录。API 的独立配置不会改动全局设置。
- 点卡片旁的问号查看可用 ID。已授权 `GET /api/integrations/metadata/settings` 的管理应用也可读取 `available_sources`。这是所有分类的候选集合，实际查询仍按本次番号的分类筛选。
- 本次只想按指定顺序查询时，可传 `{"number":"ABC-001","sources":["Javdb","Javbus"],"translate":false}`。系统只选其中已启用且在对应分类优先级里的站点。没有可用来源时不会自行切换到列表外的站点。

## 发起查询

先将完整接口地址和密钥分别放入调用环境的 `YORI_URL` 和 `YORI_API_KEY`。以下 Bash 示例按同一 Docker 网络中的服务名填写地址。在宿主机运行时，请把 `http://yori:19218` 换成实际的网页地址，例如 `http://127.0.0.1:19448`。终端读取密钥时不会回显。把 `ABC-001` 换成数据源能查到的番号。

```bash
export YORI_URL='http://yori:19218/api/integrations/metadata/scrape'
read -rsp 'Yori API Key: ' YORI_API_KEY
printf '\n'
export YORI_API_KEY
```

### 用 curl 查询一个番号

```sh
curl -sS "$YORI_URL" \
  -H "Authorization: Bearer $YORI_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"number":"ABC-001"}'
```

### 请求参数

| JSON 字段 | 用法 |
| --- | --- |
| `number` | 必填字符串，每次一个番号。支持普通番号、FC2、欧美日期番号等。由 Yori 识别分类。 |
| `sources` | 可选字符串数组，最多 32 个不同的来源 ID。省略或传空数组时沿用 API 的来源顺序。 |
| `include_images` | 可选布尔值，默认 `false`。设为 `true` 时，Yori 下载并校验图片，将图片内容一并放进 JSON。 |
| `include_hd_poster` | 可选布尔值，默认 `false`。设为 `true` 时额外查询高清海报，普通海报仍保留。 |
| `translate` | 可选布尔值，默认 `true`。按照全局设置翻译标题和简介。设为 `false` 可跳过本次翻译。 |

当前版本只接受这五个字段，不能传文件路径、详情链接、站点凭据或整理选项。请求体最大 4 KiB。番号规范化后最多 80 个字符，至少包含一位数字，可使用字母、数字、横线、下划线和分隔点。点号不能连续或位于首尾。请勿拼接多个番号。布尔值写成 `true` 或 `false`，不要加引号。

只需原文时发送 `{"number":"ABC-001","translate":false}`。只想多拿一个高清海报地址时发送 `{"number":"ABC-001","include_hd_poster":true}`。

## 读取结果

成功时返回 HTTP 200。下面的示例省略了部分元数据字段，图片地址仅用于展示格式。

```json
{
  "number": "ABC-001",
  "metadata": {
    "title": "影片标题",
    "original_title": "Movie title",
    "outline": "影片简介",
    "original_plot": "Movie synopsis",
    "translated_by": {
      "title": "DeepL",
      "outline": "DeepL"
    },
    "actors": ["演员名"],
    "tags": ["标签"],
    "release": "2025-01-02",
    "runtime": "118",
    "studio": "制作公司",
    "rating": 4.5,
    "votes": 42
  },
  "images": {
    "cover": "https://images.example.com/cover.jpg",
    "poster": null,
    "hd_poster": null,
    "stills": ["https://images.example.com/still.jpg"]
  },
  "warnings": []
}
```

- `number` 是确认后的番号。简介等可选标量缺失时为 `null`，列表缺失时为 `[]`。
- `metadata` 还包括原始演员名 `original_actors`，以及 `category`、`year`、`director`、`series`、`publisher`、`source`、`website`、`trailer`、`javdb_id`、`dmm_cid`。评分和票数是数字，时长和年份是字符串。
- `images.cover` 为封面，`images.poster` 为独立海报，`images.stills` 为剧照列表。只提供来源给出的图片。没有独立海报时，可按需使用封面。部分站点的图片地址有访问限制或需要解密。
- 发送 `{"number":"ABC-001","include_images":true}` 可额外取得 `image_data`，结构与 `images` 相同。每张图片为 `data:image/jpeg;base64,...` 这类 Data URL，逗号后为 Base64 内容。需要原始文件时，取逗号后的部分解码。Yori 会处理支持的 JavDB 加密图片。
- 每次最多内嵌封面、普通海报、高清海报和前 12 张剧照，合计限额 20 MiB（Base64 编码前）。图片超限、超时或无效时，相关位置为 `null`，剧照顺序保持，`warnings` 给出提示，已获取的资料仍会返回。

### 用 Python 取得图片内容

以下示例使用 Python 3 标准库和上面的两个环境变量。程序先检查 HTTP 错误，再从已返回的图片中依次选高清海报、普通海报、封面。示例只打印图片类型和字节数。

```python
import base64
import json
import os
from urllib.error import HTTPError, URLError
from urllib.request import Request, urlopen

payload = {"number": "ABC-001", "include_hd_poster": True, "include_images": True}
request = Request(
    os.environ["YORI_URL"],
    data=json.dumps(payload).encode(),
    headers={
        "Authorization": "Bearer " + os.environ["YORI_API_KEY"],
        "Content-Type": "application/json",
    },
)
try:
    with urlopen(request, timeout=630) as response:
        movie = json.load(response)
except HTTPError as error:
    detail = error.read().decode("utf-8", errors="replace")
    raise SystemExit(f"HTTP {error.code} {detail}")
except (URLError, TimeoutError) as error:
    raise SystemExit(f"请求失败 {error}")

print(movie["number"], movie["metadata"]["title"])
for message in movie["warnings"]:
    print(message)

images = movie.get("image_data") or {}
picture = images.get("hd_poster") or images.get("poster") or images.get("cover")
if picture:
    header, encoded = picture.split(",", 1)
    content = base64.b64decode(encoded, validate=True)
    print(header, len(content))
```

如果只需要图片地址，省略 `include_images`，从 `images` 中按相同顺序选择。读取剧照时，`image_data.stills[i]` 对应 `images.stills[i]`，遇到 `null` 跳过该项即可。

## 可选高清海报

在「设置 → 刮削 → 下载 → 高清海报」中启用 Tenhow 或 Amazon。将 `include_hd_poster` 设为 `true` 才会发起额外查询。只需地址时可以省略 `include_images`。需要图片内容时可按以下示例请求。

```json
{
  "number": "ABC-001",
  "include_hd_poster": true,
  "include_images": true
}
```

- `images.hd_poster` 返回高清原图地址，`image_data.hd_poster` 返回已核对的同一张图片内容。下载设置中的来源开关、海报最低尺寸和日亚发行日期限制均生效。
- 命中时，`metadata.hd_poster` 给出来源和原图宽高，例如 `{"source":"Tenhow","width":800,"height":1200}`。保留原图方向，不做裁剪。
- 未启用来源、未找到合适的海报、核对未通过或搜索超时时，`images.hd_poster` 为 `null`，`metadata` 中没有 `hd_poster` 字段，`warnings` 给出提示。调用方可依次选用 `images.hd_poster`、`images.poster`、`images.cover`。
- 即使只请求地址，Yori 也会按需读取图片进行尺寸和内容核对。补查到的 Tenhow 演员目录只用于本次请求，不写回本地。省略 `include_hd_poster` 时不会触发这些操作。

## 标题和简介翻译

只传番号即可沿用 Yori 的[全局标题和简介翻译开关](元数据翻译与映射#自动翻译)、语言判断、主备引擎和各字段的提示词。即使传入 `"translate":true`，已关闭的字段也不会请求翻译。需要原文时发送 `{"number":"ABC-001","translate":false}`，不会调用翻译引擎。

- `metadata.title` 和 `metadata.outline` 返回处理后的文字。来源提供的原始标题和简介保留在 `original_title` 和 `original_plot`。
- `metadata.translated_by.title` 和 `metadata.translated_by.outline` 分别给出最终提供译文的引擎。未启用、无需翻译、缺少原文或翻译失败时对应值为 `null`。
- 翻译失败或超时时，该字段保留翻译前的文字，`warnings` 标明失败的字段。其他已取得的译文、资料和图片仍会返回。
- 与已有普通刮削的原文、字段和翻译设置完全匹配时，可只读复用已有译文。接口不会创建、更新或清理翻译缓存。未命中时会请求已配置的引擎，重复查询可能再次消耗翻译额度。

## 刮削范围

接口按本页的[并发与数据源](#并发与数据源)设置选源，沿用字段优先级、演员和标签映射等规则。仅按番号查询，不读取视频、计算文件指纹或使用监控目录的独立设置。不调用裁剪、水印、字幕、整理或通知流程。

查询结果只在本次响应中返回。Yori 不创建手动批次或刮削记录，也不把影片资料、图片或 NFO 写入媒体目录。响应带有 `Cache-Control: no-store`。需要保留内容时由调用方自行保存。

## 失败处理

**HTTP 200 也要读 `warnings`**。翻译、高清海报或部分图片缺失时，可以先使用其余资料。

接口的错误响应包含 `code` 和 `message`，例如 `{"code":"not_found","message":"未找到该番号的影片资料"}`。

| HTTP | code | 处理方式 |
| --- | --- | --- |
| 400 | `invalid_request` / `invalid_number` | 检查请求格式和番号。 |
| 400 | `invalid_sources` | 检查来源 ID、数量及重复项。 |
| 401 | `unauthorized` | 检查密钥是否启用、请求头是否唯一。 |
| 403 | `pro_required` | 请先激活或恢复 Yori 的 PRO 版授权。 |
| 403 | `insufficient_scope` | 为这把密钥授予番号刮削的 POST 权限。 |
| 404 | `not_found` | 所有来源都未匹配该番号。 |
| 409 | `config_changed` | 刮削期间配置发生变化，请重试。 |
| 413 / 415 | `too_large` / `content_type` | 缩小请求或使用 `application/json`。 |
| 429 | `busy` | 达到当前实例的并发上限。稍后重试，超出部分不会排队。 |
| 502 | `scrape_failed` | 来源异常、未能确定影片或资料不完整。 |
| 503 | `source_config` | 核对 API 选源、分类开关、优先级和登录配置。 |
| 503 | `api_config` / `key_unavailable` | 检查 API 并发数、独立数据源和密钥设置能否正常读取。 |
| 504 | `timeout` | 获取元数据超时。沿用全局刮削超时时间，限制在 1 至 600 秒。 |

元数据、翻译、高清海报搜索和图片下载共用一次请求的超时上限。反向代理和调用方应预留足够的等待和传输时间。

### 常见问题

- **收到 404，如何判断原因？** JSON 中的 `code` 为 `not_found` 说明已进入刮削流程。若返回网页、登录页或代理的 404，请核对应用版本、网页端口、完整路径及 POST 方法。
- **在网页里能刮削，API 却查不到？** 对照 API 使用的分类和来源顺序，确认网页任务是否用了独立设置、指定链接或文件指纹。API 只有番号可用。
- **一批番号如何处理？** 在调用方逐个发送，所有调用方共享「并发数」上限。遇到 `429` 应降低并发并稍后重试。遇到 `409` 等配置保存完再重试。密钥、授权或参数错误先按表中提示修正。
- **Emby 能用，API 却报 401？** Emby 联动专用密钥不能查询番号。请用已授权番号查询的 API Key 或原番号专用密钥，确认反向代理传递了所选请求头。
