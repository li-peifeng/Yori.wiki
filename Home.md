<p align="center"><img src="https://raw.githubusercontent.com/li-peifeng/Yori/main/assets/Yori.svg" width="112" alt="Yori"></p>

<h1 align="center">Yori 中文使用手册</h1>

<p align="center"><strong>Media, Made Better.</strong><br>Your Own Resource Index<br>你的专属智能媒体资源库。</p>

[Yori](https://github.com/li-peifeng/Yori) · [使用指南](https://github.com/li-peifeng/Yori/wiki) · [Telegram 交流群 @yorionly](https://t.me/yorionly) · [发布频道 @yori_releases](https://t.me/yori_releases)

Yori 用于识别影片、从多个来源获取元数据、整理媒体文件，并生成供媒体库使用的 NFO、海报、背景图和字幕。

截至 **2026-12-25**，最新公开 OTA 为 **[2026.211](https://github.com/li-peifeng/Yori/releases/tag/v2026.211)**，Docker `latest` 对应 **[2026.207](https://hub.docker.com/r/leolitaly/yori/tags?name=2026.207)**。安装 OTA 前，以应用更新页显示的基础镜像兼容性提示为准。详见[版本适用范围](版本适用范围)。

**应用接入**　[API 接口总表](API接口) 可按功能查找方法、路径、输入和返回值。首次使用请先[配置密钥](API接口#密钥与地址)，再用 [curl 或 Python 读取手动任务](API接口#第一次调用)。按番号获取资料和图片见[番号刮削 API](番号刮削API)。从 Emby 提交实际视频任务见[Emby 联动](Emby与Magic-Tools联动刮削)。

## 近期更新与常用指南

- **升级到 Yori**　原镜像仓库已停止更新。请在原项目中[更新基础镜像](Docker部署#更新基础镜像)，保留账号、许可证和原数据挂载。[首次安装](快速开始) · [旧版升级与回退](更新升级与回退#首次升级到-yori)
- **[2026.205](https://github.com/li-peifeng/Yori/releases/tag/v2026.205)**　影片和演员数据源卡片显示网站图标。展开[来源优先级](数据源与优先级)可用上下箭头调整顺序，序号越小越优先。
- **[2026.204](https://github.com/li-peifeng/Yori/releases/tag/v2026.204)**　洗版时可[保留校对过的标题和简介](洗版旧资源管理#保留校对过的标题和简介)。两项可独立选择，缺失内容仍会补齐。
- **[2026.201](https://github.com/li-peifeng/Yori/releases/tag/v2026.201)**　可[排除易混淆的别名](自定义演员映射与AVDB#排除容易误认的别名)、[核对演员身份](PRO演员管理与Emby自动补齐#核对演员身份)和[预览或撤销合并](PRO演员管理与Emby自动补齐#预览和撤销合并)。
- **联动设置**　从 Emby 提交影片请安装 [Magic Tools 并启用「使用 Yori 刮削」](Emby与Magic-Tools联动刮削)。同步自定义演员名请在 Yori 中[导出到 AVDB](自定义演员映射与AVDB#导出到-avdb)。
- **[2026.193](https://github.com/li-peifeng/Yori/releases/tag/v2026.193) 应用** 官方字幕首次同步后可离线检索，在[字幕设置](字幕匹配与命名#在线字幕)查看同步状态、占用空间和上次更新时间。

- **[2026.186](https://github.com/li-peifeng/Yori/releases/tag/v2026.186)** 在「设置 → 系统 → API」集中管理密钥和联动。可[按应用限制权限](API接口#密钥与地址)，为[番号查询指定来源和并发数](番号刮削API#并发与数据源)，在页底搜索并复制接口地址。
- 近期版本支持[逐条通知与批次汇总](通知与Webhook#逐条通知与批次汇总)、[共用和额外回收目录](洗版旧资源管理#共用和额外回收目录)和 [Lada 与 LTX 画质探测](PRO媒体管理#jasna-ltx-画质)。保留旧版时查看[已跳过及重试说明](洗版旧资源管理#已跳过失败和回滚怎么处理)。从旧版升级请先核对[基础镜像](更新升级与回退)。

- **26.12.14** 调整明暗主题和自定义分类规则的编辑界面。[分类与自定义规则](命名规则#分类与自定义规则)
- **26.12.13 系列** 支持[批量探测 Jasna LTX 画质](PRO媒体管理#jasna-ltx-画质)、[按画质比较洗版](洗版旧资源管理#比较-ltx-画质)和[媒体排序](PRO媒体管理#浏览与播放)。[关闭目录监控](目录监控#停止与维护)时可选择是否停止已提交的任务。
- **26.12.12 系列** 可用[自定义刮削](刮削记录与重试#自定义刮削)批量更新图片、预告片和字幕，支持[本地字幕库自动补齐](字幕匹配与命名#本地字幕库自动补齐)和[标题与简介分开设置提示词](元数据翻译与映射#自动翻译)。
- **26.12.11.2** 修复了部分欧美影片已匹配到资料、生成海报时仍要求确认分类的问题。[欧美封面裁剪](图片下载裁剪与水印#欧美封面生成海报)
- **26.12.11.1** 新增海报最低宽度和高度。日亚与 Tenhow 同时提供竖版海报时比较原图像素。重新整理 LTX 影片并补字幕时会沿用已确认的 LTX 标记。[海报最低分辨率](图片下载裁剪与水印#海报最低分辨率) · [LTX 重新整理](重新整理使用指南#给-ltx-影片重新整理并补字幕)
- **26.12.11** 起，迅雷字幕文件名缺少语言标记时会检查对白，识别出的外语字幕会跳过。[迅雷字幕的语言与分集](字幕匹配与命名#迅雷字幕的语言与分集)
- **26.12.10.3** 可在监控目录的「排除」标签跳过下载暂存目录。StashDB 用片名未匹配时可按文件名中的厂牌和发行日继续查找。[排除子目录](目录监控#排除子目录) · [StashDB 日期匹配](数据源与优先级#按厂牌和发行日查找)
- **26.12.10.2** 可用洗版白名单保留特定视频或附件，也可将日亚海报搜索限于指定日期前的影片。[洗版白名单](洗版旧资源管理#洗版白名单) · [日亚发行日期限制](日亚商品码OCR与高清搜索#仅搜索较早发行的影片)
- **26.12.10.1** 修复了 T28 系列番号识别，例如 `t2800586` 现在按日系有码影片 `T28-586` 刮削。批量整理后，Emby 可同时查询多个影片路径。[T28 文件名示例](命名规则#t28-系列番号) · [Emby 刷新](Emby与Magic-Tools联动刮削#刮削后自动通知-emby-刷新)
- **26.12.10** 在「演员管理」可查[映射表](自定义演员映射与AVDB#从演员管理打开映射表)、改自定义名。在「洗版」可设[回收期限或立即清空所选目录](洗版旧资源管理#回收文件的保留期限和立即清空)。刮削详情新增[重新翻译快捷按钮](刮削记录与重试#仅更新译文)。
- **26.12.07 至 26.12.09.3** 标准版也可[管理 Emby 演员](PRO演员管理与Emby自动补齐)和设置头像、资料的补齐顺序。影片剧照可按原比例浏览。监控及手动任务使用全局 ThePornDB 密钥的条件见[数据源设置](数据源与优先级)。
- **26.12.05 至 26.12.06.2** 欧美影片可用 [StashDB 和视频指纹](数据源与优先级#欧美影片的指纹与片名匹配)匹配。启用[按需刮削](数据源与优先级#按需刮削)可在资料齐全后跳过后续站点，排查单次任务可按问题[导出日志](日志与故障排查#分析导出)。[日亚高清海报](日亚商品码OCR与高清搜索)改用 ASIN 或片名和演员查找。

- **[26.12.04.1](https://github.com/li-peifeng/Yori/releases/tag/v26.12.04.1)** 厂商数字前缀统一按[短番号整理目录](命名规则#番号与输出身份)，修复[视频覆盖](整理模式与覆盖策略#覆盖开关相互独立)。[洗版](洗版旧资源管理#选择要替换的附属文件)可将未勾选的图片、剧照、预告片和字幕随新版复用，并清理已空的旧目录。
- **[26.12.04](https://github.com/li-peifeng/Yori/releases/tag/v26.12.04)** [STRM 洗版](洗版旧资源管理#同名不同后缀的原视频)会核对旧目录内同名的 MP4、MKV 等原片；大型 Emby 库[删除演员关联](PRO演员管理与Emby自动补齐#删除演员与关联)时按页核对。
- **[26.12.03.3](https://github.com/li-peifeng/Yori/releases/tag/v26.12.03.3)** 新增[自动补齐历史字幕](字幕匹配与命名#yori-字幕仓库自动补齐)开关和[日志分析导出](日志与故障排查#分析导出)，改进[同名 NFO 写入](NFO与媒体库#修改现有结果)与[小体积原图兜底](图片下载裁剪与水印#缩略图下载策略)。
- **[26.12.03.2](https://github.com/li-peifeng/Yori/releases/tag/v26.12.03.2)** 修复 [Emby 演员合并](PRO演员管理与Emby自动补齐#tmdb-id-冲突与合并结果)漏处理部分作品，以及同源目录不同影片因[清理设置](整理模式与覆盖策略#自动清理源目录)相互等待的问题。
- **[26.12.03.1](https://github.com/li-peifeng/Yori/releases/tag/v26.12.03.1)** 源插件可设置[兜底整理分类](源插件使用与规则#配置兜底整理分类)，普通番号序号不足三位会[补零](命名规则#番号与输出身份)，[原地重刮](刮削记录与重试#重刮已有影片时的洗版与-nfo)用新资料覆盖 NFO。
- **[26.12.03](https://github.com/li-peifeng/Yori/releases/tag/v26.12.03)** 重刮已有整理结果会[跳过洗版](洗版旧资源管理#触发和保留范围)，优化 [STRM 旧附属文件清理](洗版旧资源管理#strm-挂载刷新与旧附属文件)和 [Emby 别名合并](PRO演员管理与Emby自动补齐#tmdb-id-冲突与合并结果)，命名的「字段 - 分类」恢复「里番」。
- **[26.12.02.4](https://github.com/li-peifeng/Yori/releases/tag/v26.12.02.4)** 修复 [Madouqu](数据源与优先级#中文片名与-madouqu)测试、刮削和封面下载报 HTTP 520 的问题。
- **[26.12.02.3](https://github.com/li-peifeng/Yori/releases/tag/v26.12.02.3)** 修复 [Emby 合并别名](PRO演员管理与Emby自动补齐#tmdb-id-冲突与合并结果)后旧演员署名残留的问题。
- **[26.12.02.2](https://github.com/li-peifeng/Yori/releases/tag/v26.12.02.2)** [账号头像](首次配置与界面#创建账号和登录)可按主题分别设置，并修复 [CloudDrive2 挂载内的失败影片移动](CloudDrive2文件操作#整理与洗版)。
- **[26.12.02.1](https://github.com/li-peifeng/Yori/releases/tag/v26.12.02.1)** 修复 [STRM 洗版](洗版旧资源管理#选择要替换的附属文件)在元数据另存时漏清理原片旁旧图片的问题。
- **[26.12.02](https://github.com/li-peifeng/Yori/releases/tag/v26.12.02)** 可在[演员详情直接编辑姓名、TMDB ID 和简介](PRO演员管理与Emby自动补齐#编辑演员资料)，[重名检测](自定义演员映射与AVDB#用于重名演员检测)会优先推荐已保存的自定义名称。应用与主屏幕图标已换成新版橙白徽标，[账号头像](首次配置与界面#创建账号和登录)上传上限提高到 5 MB。
- **[26.12.01.2](https://github.com/li-peifeng/Yori/releases/tag/v26.12.01.2)** 正片和预告片直接播放失败时会[自动切换兼容模式](PRO媒体管理#浏览与播放)；[重名合并](PRO演员管理与Emby自动补齐#tmdb-id-冲突与合并结果)保留同片不同角色，并列出需复核的作品。
- **[26.12.01.1](https://github.com/li-peifeng/Yori/releases/tag/v26.12.01.1)** [自定义源可单独设置 API Key](源插件使用与规则#配置插件-api-key)，新增 5 种 [PRO 配色](PRO演员管理与Emby自动补齐#pro-主题)；[挂载的空目录检查](CloudDrive2文件操作#自动清理空目录)遇临时错误可重试。
- **[26.12.01](https://github.com/li-peifeng/Yori/releases/tag/v26.12.01)** PRO 演员管理新增[重名演员管理](PRO演员管理与Emby自动补齐#重名演员管理)，也可从演员的[库内作品打开详情并播放正片](PRO演员管理与Emby自动补齐#查看库内作品并播放)。
- **[26.11.30.2](https://github.com/li-peifeng/Yori/releases/tag/v26.11.30.2)** [手动任务高级设置](手动任务与文件管理#任务独立配置)可放弃未保存的修改并返回创建任务，同时修复了部分独立监控的[源目录清理](整理模式与覆盖策略#自动清理源目录)。
- **[26.11.30.1](https://github.com/li-peifeng/Yori/releases/tag/v26.11.30.1)** [设置重新分组](首次配置与界面#设置标签)；[洗版](洗版旧资源管理#选择要替换的附属文件)可按类型替换，未勾选的已有图片复用，缺失图片按下载设置补齐。
- **[26.11.30](https://github.com/li-peifeng/Yori/releases/tag/v26.11.30)** [许可证页](许可证与PRO激活#换绑机器)显示已保存的换绑次数，打开换绑弹窗时联网核对。[LitePan 挂载](CloudDrive2文件操作#自动清理空目录)通过检查后可自动清理空目录。
- **[26.11.29.3（已发布）](https://github.com/li-peifeng/Yori/releases/tag/v26.11.29.3)** [自定义源评分](源插件使用与规则#提供评分)可换算 10 分制或百分制并写入 NFO。[许可证页](许可证与PRO激活#换绑机器)显示随心跳同步的换绑余量。
- **26.11.29.1** [洗版](洗版旧资源管理#选择要替换的附属文件)可按类型选取要处理的附属文件。
- **26.11.29** [自动翻译](元数据翻译与映射#自动翻译)支持首选与备选引擎；刮削时可[保存演员头像](图片下载裁剪与水印#刮削时下载演员头像)。

- **26.11.27.2** 刮削或重新翻译后可刷新 Emby 已入库影片的演员等资料。详见[自动刷新](Emby与Magic-Tools联动刮削#刮削后自动通知-emby-刷新)。
- **26.11.27.1** 整理和洗版改用容器可见的网盘挂载目录；已有 CD2 用户可按[挂载说明](CloudDrive2文件操作)核对配置。
- **26.11.27** [文件管理](手动任务与文件管理#文件管理和扫描)显示完整路径并恢复上次浏览的目录。可在元数据设置[手动检查演员映射表](自定义演员映射与AVDB#检查演员映射表更新)，同时修复了 Emby 查询网盘旧版时的[文件变化误报](洗版旧资源管理#旧资源查找方式)。
- **26.11.26.1** [Emby 联动支持六种整理模式和分集提交](Emby与Magic-Tools联动刮削)，可[在刮削后自动通知 Emby 刷新](Emby与Magic-Tools联动刮削#刮削后自动通知-emby-刷新)，也可[从刮削记录原地更新 NFO](刮削记录与重试#常用操作的区别)。
- **26.11.26 PRO** [媒体管理](PRO媒体管理)可扫描本地媒体目录、编辑 NFO 与图片、原地快速刮削及下载附属资源。

> [!IMPORTANT]
> **标准版和 PRO 均可使用演员管理。** 要在 Emby 新增影片时自动补齐演员资料，需在 Emby 端手动添加「新增媒体」Webhook。首次成功处理回调后，回到 Yori 确认显示「已启用」。见[设置步骤](PRO演员管理与Emby自动补齐#配置-emby-webhook)。

- 近期版本修复了整文件夹移入时漏掉视频的问题，也支持字幕仓库自动补齐、Passkey 登录和翻译失败筛选。见[目录监控](目录监控)、[字幕匹配与命名](字幕匹配与命名)和[首次配置与界面](首次配置与界面)。

- [源插件使用与规则](https://github.com/li-peifeng/Yori/wiki/源插件使用与规则)：页面导入、启用、更新、回退和移除，以及 JSON 规则和[演员性别示例](源插件使用与规则#标记演员性别)；[JavaScript 完整示例](JavaScript源插件示例)提供 HTML、JSON 接口及内嵌数据三种写法（JS 需 26.7.5+）。
- [CloudDrive2 挂载](CloudDrive2文件操作)介绍容器路径、同挂载移动和空目录清理；[洗版](洗版旧资源管理)默认比较原片大小，分辨率和帧率可按需开启。
- 首次刮削想把视频留在原目录，请选择「原地整理」并关闭「重新翻译」。已刮削文件可复用记录重新整理、补图、补字幕或更新译文。详见[整理模式选择](重新整理使用指南#选择合适入口)。
- [洗版旧资源管理](https://github.com/li-peifeng/Yori/wiki/洗版旧资源管理)涵盖版本优先级、跨媒体库查找、STRM 原片联动、回收与重试。首页洗版数按实际处理过的旧版视频统计。
- [STRM 原片大小](https://github.com/li-peifeng/Yori/wiki/NFO与媒体库)：从挂载文件属性写入各分集 NFO，可导入已保存的 STRM 关联映射。
- [JavDB 登录与网页模式](https://github.com/li-peifeng/Yori/wiki/数据源与优先级)：App 登录同步、网页 Cookie、模式切换与独立来源配置。
- [监控目录独立设置](https://github.com/li-peifeng/Yori/wiki/目录监控)：每个标签独立选择“使用全局配置”，整理与洗版可分别继承。
- [Codex 登录与 CLI 更新](https://github.com/li-peifeng/Yori/wiki/Codex登录与CLI更新)（**26.7.3**）：网页登录 ChatGPT、账号模型列表、CLI 独立安装更新与回退。
- [Emby / Magic Tools 联动](https://github.com/li-peifeng/Yori/wiki/Emby与Magic-Tools联动刮削)与[日亚高清海报搜索](https://github.com/li-peifeng/Yori/wiki/日亚商品码OCR与高清搜索)：安装与配置专题。

## 第一次使用

1. 阅读[功能特点](https://github.com/li-peifeng/Yori/wiki/%E5%8A%9F%E8%83%BD%E7%89%B9%E7%82%B9)，了解能完成哪些工作。
2. 按[Docker 部署](https://github.com/li-peifeng/Yori/wiki/Docker%E9%83%A8%E7%BD%B2)安装，或直接跟随[快速开始](https://github.com/li-peifeng/Yori/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)。
3. 配置[目录挂载与权限](https://github.com/li-peifeng/Yori/wiki/%E7%9B%AE%E5%BD%95%E6%8C%82%E8%BD%BD%E4%B8%8E%E6%9D%83%E9%99%90)，创建登录账号。
4. 按[首次配置与界面](https://github.com/li-peifeng/Yori/wiki/%E9%A6%96%E6%AC%A1%E9%85%8D%E7%BD%AE%E4%B8%8E%E7%95%8C%E9%9D%A2)设置整理目录、来源、图片和命名。
5. 先用少量样本创建[手动任务](https://github.com/li-peifeng/Yori/wiki/%E6%89%8B%E5%8A%A8%E4%BB%BB%E5%8A%A1%E4%B8%8E%E6%96%87%E4%BB%B6%E7%AE%A1%E7%90%86)，核对结果。
6. 需要自动处理新文件时，再配置[目录监控](https://github.com/li-peifeng/Yori/wiki/%E7%9B%AE%E5%BD%95%E7%9B%91%E6%8E%A7)。

## 使用手册目录

| 主题 | 内容 |
| --- | --- |
| [功能特点](https://github.com/li-peifeng/Yori/wiki/%E5%8A%9F%E8%83%BD%E7%89%B9%E7%82%B9) | 功能范围、处理流程、适用场景与技术组成 |
| [快速开始](https://github.com/li-peifeng/Yori/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B) | 从 Compose 到第一条成功记录 |
| [Docker 部署](https://github.com/li-peifeng/Yori/wiki/Docker%E9%83%A8%E7%BD%B2) | 完整 Compose、版本固定、启停和容器更新 |
| [目录挂载与权限](https://github.com/li-peifeng/Yori/wiki/%E7%9B%AE%E5%BD%95%E6%8C%82%E8%BD%BD%E4%B8%8E%E6%9D%83%E9%99%90) | 宿主与容器路径、持久目录、NAS、权限排查 |
| [首次配置与界面](https://github.com/li-peifeng/Yori/wiki/%E9%A6%96%E6%AC%A1%E9%85%8D%E7%BD%AE%E4%B8%8E%E7%95%8C%E9%9D%A2) | 登录、菜单、设置标签与配置作用域 |
| [手动任务与文件管理](https://github.com/li-peifeng/Yori/wiki/%E6%89%8B%E5%8A%A8%E4%BB%BB%E5%8A%A1%E4%B8%8E%E6%96%87%E4%BB%B6%E7%AE%A1%E7%90%86) | 文件浏览、扫描、创建批次、独立配置 |
| [API 接口总表](API接口) | 配置密钥、按功能查找请求和返回值、排查权限或调用错误 |
| [番号刮削 API（PRO）](番号刮削API) | 通过番号同步查询元数据和图片，适用版本、密钥、请求示例与错误处理 |
| [Emby / Magic Tools 联动刮削](https://github.com/li-peifeng/Yori/wiki/Emby与Magic-Tools联动刮削) | 从 Emby 单个影片或跨目录多选视频提交 Yori 任务、设置路径映射与联动密钥 |
| [许可证与 PRO 激活](许可证与PRO激活) | 本机授权、心跳状态、激活与换绑 |
| [演员管理与 Emby 自动补齐](PRO演员管理与Emby自动补齐) | 配置演员来源、合并重名演员、补齐 Emby 人物资料 |
| [PRO 媒体管理](PRO媒体管理) | 媒体索引、影片资料、图片编辑、原地刮削与文件管理 |
| [目录监控](https://github.com/li-peifeng/Yori/wiki/%E7%9B%AE%E5%BD%95%E7%9B%91%E6%8E%A7) | 性能/兼容模式、检查周期、目录独立配置 |
| [刮削记录与重试](https://github.com/li-peifeng/Yori/wiki/%E5%88%AE%E5%89%8A%E8%AE%B0%E5%BD%95%E4%B8%8E%E9%87%8D%E8%AF%95) | 状态、详情、来源修正、重刮与重新整理 |
| [整理模式与覆盖策略](https://github.com/li-peifeng/Yori/wiki/%E6%95%B4%E7%90%86%E6%A8%A1%E5%BC%8F%E4%B8%8E%E8%A6%86%E7%9B%96%E7%AD%96%E7%95%A5) | 整理方式、重新整理、独立元数据目录、覆盖与失败处理 |
| [洗版旧资源管理](https://github.com/li-peifeng/Yori/wiki/洗版旧资源管理) | 旧版保留、版本排序、跨媒体库、STRM 原视频联动与回收 |
| [数据源与优先级](https://github.com/li-peifeng/Yori/wiki/%E6%95%B0%E6%8D%AE%E6%BA%90%E4%B8%8E%E4%BC%98%E5%85%88%E7%BA%A7) | 内置与插件来源、分类优先级、字段优先级与来源参数 |
| [元数据翻译与映射](https://github.com/li-peifeng/Yori/wiki/%E5%85%83%E6%95%B0%E6%8D%AE%E7%BF%BB%E8%AF%91%E4%B8%8E%E6%98%A0%E5%B0%84) | 字段校验、翻译、语言、演员表与标签表 |
| [自定义演员映射与 AVDB](https://github.com/li-peifeng/Yori/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E6%BC%94%E5%91%98%E6%98%A0%E5%B0%84%E4%B8%8EAVDB) | 自定义名字、别名、JSON 导出、AVDB 导入 |
| [Codex 登录与 CLI 更新](https://github.com/li-peifeng/Yori/wiki/Codex登录与CLI更新) | ChatGPT 授权、模型、CLI 安装更新与回退（26.7.3） |
| [命名规则](https://github.com/li-peifeng/Yori/wiki/%E5%91%BD%E5%90%8D%E8%A7%84%E5%88%99) | 完整变量表、Jinja2、分类、分集、分辨率与预览 |
| [日亚高清海报搜索](日亚商品码OCR与高清搜索) | Tenhow ASIN 直查、片名与演员搜索、高清海报回退 |
| [重新整理使用指南](https://github.com/li-peifeng/Yori/wiki/重新整理使用指南) | 记录操作与扫描模式、图片重下、字幕搜索、重新翻译及可选洗版 |
| [图片下载裁剪与水印](https://github.com/li-peifeng/Yori/wiki/%E5%9B%BE%E7%89%87%E4%B8%8B%E8%BD%BD%E8%A3%81%E5%89%AA%E4%B8%8E%E6%B0%B4%E5%8D%B0) | 主图、高清海报、裁剪策略、水印与独立裁剪工具 |
| [字幕匹配与命名](https://github.com/li-peifeng/Yori/wiki/%E5%AD%97%E5%B9%95%E5%8C%B9%E9%85%8D%E4%B8%8E%E5%91%BD%E5%90%8D) | 同目录、本地库、在线下载、位置与覆盖 |
| [NFO 与媒体库](https://github.com/li-peifeng/Yori/wiki/NFO%E4%B8%8E%E5%AA%92%E4%BD%93%E5%BA%93) | NFO 字段、标签、合集和 Emby/Plex 对接 |
| [网络代理与反爬](https://github.com/li-peifeng/Yori/wiki/%E7%BD%91%E7%BB%9C%E4%BB%A3%E7%90%86%E4%B8%8E%E5%8F%8D%E7%88%AC) | 代理、Token、Cookie、FlareSolverr/Trawl |
| [通知与 Webhook](https://github.com/li-peifeng/Yori/wiki/%E9%80%9A%E7%9F%A5%E4%B8%8EWebhook) | 事件、分类过滤、模板、请求头和测试 |
| [数据库与 PostgreSQL](https://github.com/li-peifeng/Yori/wiki/%E6%95%B0%E6%8D%AE%E5%BA%93%E4%B8%8EPostgreSQL) | 连接测试、切库、持久存储和旧记录迁移 |
| [更新升级与回退](https://github.com/li-peifeng/Yori/wiki/%E6%9B%B4%E6%96%B0%E5%8D%87%E7%BA%A7%E4%B8%8E%E5%9B%9E%E9%80%80) | 应用 OTA、基础镜像、健康回退与版本规则 |
| [备份恢复与迁移](https://github.com/li-peifeng/Yori/wiki/%E5%A4%87%E4%BB%BD%E6%81%A2%E5%A4%8D%E4%B8%8E%E8%BF%81%E7%A7%BB) | 整目录备份、PostgreSQL、加密备份、跨库恢复 |
| [日志与故障排查](https://github.com/li-peifeng/Yori/wiki/%E6%97%A5%E5%BF%97%E4%B8%8E%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5) | 任务日志、运行日志、常见报错和反馈材料 |
| [常见问题](https://github.com/li-peifeng/Yori/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98) | 按现象快速找到处理办法 |
| [场景配置示例](https://github.com/li-peifeng/Yori/wiki/%E5%9C%BA%E6%99%AF%E9%85%8D%E7%BD%AE%E7%A4%BA%E4%BE%8B) | 做种、网盘、旧媒体库、分类整理、分离元数据 |
| [配置参数参考](https://github.com/li-peifeng/Yori/wiki/%E9%85%8D%E7%BD%AE%E5%8F%82%E6%95%B0%E5%8F%82%E8%80%83) | 内置初始配置字段索引与默认值 |
| [版本适用范围](https://github.com/li-peifeng/Yori/wiki/%E7%89%88%E6%9C%AC%E9%80%82%E7%94%A8%E8%8C%83%E5%9B%B4) | 公开版本与镜像要求、历史说明纠正 |

## 官方入口

- [项目与问题反馈](https://github.com/li-peifeng/Yori)
- [应用更新与版本说明](https://github.com/li-peifeng/Yori/releases)
- [完整更新日志](https://github.com/li-peifeng/Yori/blob/main/CHANGELOG.md)
- [Docker Hub 镜像](https://hub.docker.com/r/leolitaly/yori)
- [源插件仓库](https://github.com/li-peifeng/Yori-Plugins)
- [Telegram 交流群 @yorionly](https://t.me/yorionly) · [发布频道 @yori_releases](https://t.me/yori_releases)
- [支持维护者](https://ifdian.net/a/leoavdb)

公开仓库提供使用说明、应用更新和问题反馈。镜像从 Docker Hub 下载，OTA 包及签名清单位于 GitHub Releases。
