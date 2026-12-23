# JavaScript 源插件示例

[安装与规则](源插件使用与规则) · [数据源与优先级](数据源与优先级) · [版本适用范围](版本适用范围)

以下示例使用当前 Yori 支持的 `Yori-provider` 标记。若早期版本无法识别此标记，请先按[升级指南](更新升级与回退)更新。脚本由 Yori 内嵌的 QuickJS 执行，无需安装 Node.js 或额外依赖。

## 从示例到可用插件

1. 选择下面一个完整 JS 代码块，保存为 UTF-8 `.js` 文件，文件名与元数据 `id` 一致，例如 `plugin_html_demo.js`。不要复制 Markdown 的三个反引号。
2. 将 `base_url` 改为目标网站地址，并按网站实际结构修改路径、选择器或 JSON 属性。三个示例的 `example.invalid` 都是占位域名，未接入真实站点。
3. 在 **数据源 → 影片数据源 → 管理源插件 → 导入插件** 校验、确认安装。等待活动任务结束后正常重启应用服务或容器。
4. 返回数据源管理，启用该来源，配置并保存地址、Cookie、User-Agent 和代理等；在管理页分别测试搜索、获取以及指定详情链接。
5. 测试成功后，加入实际任务使用的类别／字段优先级。管理页测试采用已保存的全局来源配置；监控和手动任务的独立设置需要分别启用并排序。

新脚本以 `/* Yori-provider` 元数据注释开头，注释内使用严格 JSON，后面是 `export default` 对象。已安装的旧脚本仍可使用原标记。`search` 和 `detail` 两个函数都必须提供，即使主要使用指定详情链接。元数据公共字段要求与 [规则指南](源插件使用与规则#顶层字段)一致；不要在 JS 元数据中混入 JSON 的搜索、选择器和字段提取规则。

## 示例一：HTML 搜索与详情

保存为 `plugin_html_demo.js`。此例读取网页上的番号、标题、演员、标签、封面和剧照；缺少可选图片时不提交该字段。

```js
/* Yori-provider
{
  "api_version": 1,
  "id": "plugin_html_demo",
  "name": "HTML 示例源",
  "version": "1.0.0",
  "description": "从搜索列表和详情网页提取影片信息",
  "base_url": "https://example.invalid",
  "categories": ["jav_censored"]
}
*/
export default {
  async search(ctx, number) {
    const html = await ctx.http.get(`/search?q=${encodeURIComponent(number)}`);
    const page = ctx.html.parse(html);
    return page.selectAll('main .results .movie').map(item => ({
      number: item.select('.number').text().trim(),
      url: item.select('a').attr('href') || '',
    })).filter(item => item.number && item.url);
  },
  async detail(ctx, url) {
    const page = ctx.html.parse(await ctx.http.get(url));
    const number = page.select('main .catalog-number').text().trim();
    const title = page.select('main h1').text().trim();
    if (!number || !title) throw new Error('详情缺少番号或标题，请检查网页结构');
    const result = {
      Number: number,
      Title: title,
      Actors: page.selectAll('main .actors a').map(item => item.text().trim()).filter(Boolean),
      Tags: page.selectAll('main .tags a').map(item => item.text().trim()).filter(Boolean),
    };
    const cover = page.select('main img.cover').attr('src');
    if (cover && cover.trim()) result.Cover = cover.trim();
    const stills = page.selectAll('main .gallery a').map(item => item.attr('href'))
      .filter(value => typeof value === 'string' && value.trim()).map(value => value.trim());
    if (stills.length) result.ExtraFanart = stills;
    ctx.log('详情字段解析完成');
    return result;
  },
};
```

假设搜索页与详情页分别包含以下结构。搜索卡片中的 `.number` 应只包含完整番号，不含标题、评分或其他文字。

```html
<main><div class="results"><div class="movie">
  <span class="number">ABC-001</span><a href="/movie/abc-001">查看详情</a>
</div></div></main>
```

```html
<main class="movie-detail">
  <span class="catalog-number">ABC-001</span><h1>示例影片</h1>
  <div class="actors"><a>演员甲</a><a>演员乙</a></div>
  <div class="tags"><a>示例标签</a></div>
  <img class="cover" src="/images/cover.jpg">
  <div class="gallery"><a href="/images/still-1.jpg">剧照</a></div>
</main>
```

对应详情字段：`Number` 为 `ABC-001`，`Title` 为“示例影片”，`Actors` 为演员数组。宿主将封面和剧照的相对地址按**当前来源配置的网站地址**补为 HTTP(S) 地址，数组合并为英文逗号分隔的字段值。

## 示例二：JSON 接口与可选补充请求

保存为 `plugin_api_demo.js`。适用于目标网站提供同源 GET JSON 接口的情况。返回给宿主的详情 URL 在此例中直接是 JSON 详情接口地址。

```js
/* Yori-provider
{
  "api_version": 1,
  "id": "plugin_api_demo",
  "name": "JSON 接口示例源",
  "version": "1.0.0",
  "description": "同源 JSON 搜索与详情接口",
  "base_url": "https://example.invalid",
  "categories": ["jav_censored"]
}
*/
export default {
  async search(ctx, number) {
    const data = await ctx.http.json(`/api/search?q=${encodeURIComponent(number)}`);
    if (!Array.isArray(data.results)) throw new Error('搜索接口缺少 results 数组');
    return data.results.filter(item => typeof item.number === 'string' && typeof item.id === 'string')
      .map(item => ({number: item.number, url: `/api/movie?id=${encodeURIComponent(item.id)}`}));
  },
  async detail(ctx, url) {
    const movie = await ctx.http.json(url);
    const result = {
      Number: movie.number,
      Title: movie.title,
      Actors: movie.actors,
      Release: movie.release,
      Runtime: movie.runtime_minutes,
    };
    if (typeof movie.cover === 'string' && movie.cover.trim()) result.Cover = movie.cover.trim();
    // 可选简介失败不影响已有的番号与标题；关键字段失败应直接抛错。
    if (typeof movie.description_url === 'string' && movie.description_url) {
      try {
        const extra = await ctx.http.json(movie.description_url);
        if (typeof extra.description === 'string') result.Outline = extra.description;
      } catch (error) {
        ctx.log('可选简介接口失败，保留其余详情字段');
      }
    }
    return result;
  },
};
```

此例假设搜索 `/api/search?q=ABC-001` 返回：

```json
{"results":[{"id":"abc-001","number":"ABC-001"}]}
```

详情 `/api/movie?id=abc-001` 返回：

```json
{
  "number": "ABC-001",
  "title": "接口示例影片",
  "actors": ["演员甲", "演员乙"],
  "release": "2026-11-17",
  "runtime_minutes": 90,
  "cover": "/images/cover.jpg",
  "description_url": "/api/description?id=abc-001"
}
```

补充接口返回 `{"description":"示例简介"}`。每次详情调用重新获取自己的数据；不要把搜索结果保存在模块全局变量中供详情使用，两次调用的 JS 环境彼此独立。日期和分钟数在脚本中整理为最终值，JS 不会自动应用 JSON 规则的 `date`、`duration` 等转换。

## 示例三：读取网页内嵌 JSON

保存为 `plugin_embedded_demo.js`。搜索结构与示例一相同，详情页把影片数据放在 `<script type="application/json" id="movie-data">` 中时，可以直接解析其文本。

```js
/* Yori-provider
{
  "api_version": 1,
  "id": "plugin_embedded_demo",
  "name": "内嵌 JSON 示例源",
  "version": "1.0.0",
  "description": "读取详情页 script 中的 JSON 数据",
  "base_url": "https://example.invalid",
  "categories": ["jav_censored"]
}
*/
export default {
  async search(ctx, number) {
    const page = ctx.html.parse(await ctx.http.get(`/search?q=${encodeURIComponent(number)}`));
    return page.selectAll('main .results .movie').map(item => ({
      number: item.select('.number').text().trim(),
      url: item.select('a').attr('href') || '',
    })).filter(item => item.number && item.url);
  },
  async detail(ctx, url) {
    const page = ctx.html.parse(await ctx.http.get(url));
    const raw = page.select('script#movie-data').text();
    if (!raw) throw new Error('详情页没有 movie-data 数据');
    const movie = JSON.parse(raw);
    const result = {Number: movie.number, Title: movie.title, Actors: movie.actors};
    if (typeof movie.cover === 'string' && movie.cover.trim()) result.Cover = movie.cover.trim();
    return result;
  },
};
```

对应详情页样本：

```html
<script type="application/json" id="movie-data">
{"number":"ABC-001","title":"内嵌数据示例影片","actors":["演员甲"],"cover":"/images/cover.jpg"}
</script>
```

`ctx.http.get` 返回原始文本，保留内嵌 JSON。`ctx.html.parse` 只解析 HTML，不执行网页脚本；若内容需要浏览器运行 JS 后才出现，须找到同源数据接口或网页已有的数据，不能使用 `window`、`document` 或浏览器自动化。

## 宿主接口速查

| 接口 | 结果与用途 |
| --- | --- |
| `await ctx.http.get(url)` | GET 响应原始文本，支持相对地址 |
| `await ctx.http.json(url)` | GET 并将响应解析为 JSON |
| `ctx.html.parse(html)` | 创建 HTML 文档对象 |
| `document.select(css)` / `node.select(css)` | 取首个匹配节点，未找到时返回空节点 |
| `document.selectAll(css)` / `node.selectAll(css)` | 返回节点数组，最多 1000 项，可用 `map`、`filter` |
| `node.text()` | 文本；空节点返回空字符串 |
| `node.attr(name)` | 属性；没有该属性时返回 `null` |
| `ctx.baseUrl` | 当前作用域保存的来源地址 |
| `ctx.api_key` | 26.12.01.1 起，当前来源生效的 API Key，未配置时为 `""` |
| `ctx.log(message)` | 写入后端运行日志，每次调用最多 20 条，每条 500 字符；避免输出 Cookie、Token 或账号信息 |

上述 `document` 和 `node` 是表格中的变量名称；并不存在浏览器的全局 `document`。不支持 `querySelector`、`innerHTML`、DOM 事件或页面脚本执行。

### 返回值与番号核对

- `search(ctx, number)` 返回 `{number, url}` 数组，最多 1000 项；没有候选时返回 `[]`。`number` 使用完整番号，宿主按番号规则核对并选择第一个匹配项，再验证详情番号；不能用部分数字匹配代替完整身份。
- `detail(ctx, url)` 返回字段对象，**Number、Title 必填**。普通字段接受字符串、数字或这些值的数组。评分对象和演员详情数组使用下方示例的专用格式。
- 常用字段有 `Actors`、`Director`、`Studio`、`Publisher`、`Series`、`Release`、`Year`、`Runtime`、`Outline`、`Tags`、`Cover`、`Poster`、`ExtraFanart`、`Trailer`。字段详情见 [JSON 规则指南](源插件使用与规则#字段提取规则)。
- `Source`、`Website` 和本地路径字段由宿主填写，脚本不能写入；链接只允许 HTTP(S)。可选图片为空时省略字段，避免把空地址当作当前网站地址。
- 明确填写详情链接时跳过搜索，采用成功解析的网页番号；只填写番号时，搜索与详情都需通过身份核对。

### 返回评分和评分人数

从 **26.11.29.3** 起，`detail` 可在已有的 `Number`、`Title` 等字段旁返回评分和评分人数。以下示例中原站满分为 10，Yori 会将 8.4 换算为 5 分制的 4.2。

```js
return {
  Number: number,
  Title: title,
  UserRating: {value: 8.4, max: 10},
  UserVotes: 125,
};
```

若接口已经返回 5 分制，可直接写 `UserRating: 4.2`。评分来自独立接口时，可以在 `detail` 中通过 `ctx.http.json` 读取。缺失或无效的评分会跳过。[评分规则与 NFO 设置](源插件使用与规则#提供评分)

### 返回演员姓名和性别

若插件的演员名单始终只有女演员或只有男演员，在开头的 `Yori-provider` 元数据分别填写 `"actor_gender": "F"` 或 `"actor_gender": "M"`。继续在 `detail` 中返回 `Actors`。

若名单包含不同性别，可从页面逐人读取并返回 `ActorDetails`。以下代码放在 `detail` 内，沿用该函数已有的 `page`、`number` 和 `title`。示例假设演员链接使用 `.cast a`，其中 `data-gender` 为 `F` 或 `M`。

```js
const cast = page.selectAll('.cast a').map(item => ({
  name: item.text().trim(),
  gender: (item.attr('data-gender') || '').trim().toUpperCase(),
})).filter(actor => actor.name);

return {
  Number: number,
  Title: title,
  Actors: cast.map(actor => actor.name),
  ActorDetails: cast.filter(actor => actor.gender === 'F' || actor.gender === 'M'),
};
```

演员姓名沿用同一份名单，缺少可确认性别的演员仍留在 `Actors`，按性别未知处理。请按目标网站实际返回的值调整映射。测试获取成功后，核对 NFO 的「女演员」和「男演员和未知」开关。[JSON 规则和筛选说明](源插件使用与规则#标记演员性别)

### 使用来源的 API Key

在[来源设置](源插件使用与规则#配置插件-api-key)保存密钥后，`ctx.http.get` 和 `ctx.http.json` 会通过同源请求自动发送 `X-API-Key`。如果来源接口必须使用密钥，可以在现有 `search` 或 `detail` 中先检查配置。下面的路径是示例，请换成目标来源实际提供的路径。

```js
if (!ctx.api_key) {
  throw new Error('请先在此来源的设置中填写 API Key');
}
const data = await ctx.http.json('/api/works');
```

### 网络与运行限制

HTTP 请求只开放 GET，沿用来源的 Cookie、User-Agent、代理和超时配置。未设置 API Key 时可按来源设置使用验证服务。只允许请求已配置来源的**同源地址**，即协议、主机、端口一致；不开放自定义请求头、POST 或跨域凭据。图片字段可返回独立 CDN 的 HTTP(S) 地址，图片由宿主下载；不能用 `ctx.http` 跨域获取 CDN 数据。

没有 `fetch`、`require`、Node.js、文件系统、进程或任意模块导入。不要依赖 `URL`、浏览器 DOM 等未提供的 Web API；拼接查询可使用 `encodeURIComponent`。每次搜索／详情调用各自最多 12 次 HTTP 请求、60 秒总耗时、10 秒脚本执行预算（不计宿主 HTTP 等待），JS 内存 32 MiB、栈 512 KiB。单响应及 HTML 选择结果最多 3 MiB，返回结果最多 1 MiB、64 个字段，每字段最多 256 KiB。

## 常见问题与更新

| 现象 | 检查方法 |
| --- | --- |
| 导入提示元数据无效 | 保留开头标记和结束注释，元数据使用严格 JSON；核对 `api_version: 1`、`plugin_` ID 与三段插件版本号 |
| 导入成功，测试提示缺少函数 | 使用 `export default { async search(...) {...}, async detail(...) {...} }`；导入只编译语法，函数接口在执行时检查 |
| 搜索有卡片却找不到影片 | 返回的 `number` 应为完整番号，`url` 应为非空同源地址；检查是否把标题、推荐影片或长一位的番号当作候选 |
| JSON 解析失败 | 确认请求确实返回 JSON，而非登录页、验证页或错误页面；不要用 `eval` 解析网页脚本 |
| 提示详情必须有 Number 和 Title | 核对字段大小写、实际页面结构与上游登录状态 |
| 显示旧结果 | 测试使用当前运行快照；安装更新后正常重启，再确认“当前运行”版本 |

更新保持 ID 不变，修改插件 `version` 后导入新文件；回退、移除和格式切换参见 [安装与维护](源插件使用与规则)。新插件不需要重新编译 Yori，但新增宿主接口能力仍需要升级应用。

文档核对：2026-12-23。示例用于说明接口和解析方式，需按目标网站修改后测试。
