# NGi 中文使用手册

欢迎使用 **MDC-NGi（NGi，Next Generation innovation）**。NGi 用于识别影片、从多个来源获取元数据、整理媒体文件，并生成供媒体库使用的 NFO、海报、背景图和字幕。

本 Wiki 按实际操作组织，既可以从零开始部署，也可以按问题查找设置。内容核对日期：**2026-11-09**。本地源码已准备 26.4.3 更新摘要，但摘要不代表 Release/OTA 已公开；安装版本和基础镜像边界见[版本适用范围](https://github.com/li-peifeng/NGi/wiki/%E7%89%88%E6%9C%AC%E9%80%82%E7%94%A8%E8%8C%83%E5%9B%B4)。

2026-11-06 补充：[Emby / Magic Tools 联动刮削指南](https://github.com/li-peifeng/NGi/wiki/Emby与Magic-Tools联动刮削)，包含安装、地址与路径映射、密钥管理、任务查看及排错；功能适用构建见该页说明。

2026-11-09 补充：[洗版旧资源管理](https://github.com/li-peifeng/NGi/wiki/洗版旧资源管理)，说明保留条件、优先级排序、Emby 查询、回收与恢复。功能入口按实际安装版本提供。

## 近期更新与常用指南
- **洗版指南**：[旧资源查找、保留条件与优先级、Emby 查询及回收恢复](https://github.com/li-peifeng/NGi/wiki/洗版旧资源管理)；具体功能入口以安装版本为准。

- **26.3.1**：[Emby 联动提交影片刮削](https://github.com/li-peifeng/NGi/wiki/Emby与Magic-Tools联动刮削)、[分集合并与整组操作](https://github.com/li-peifeng/NGi/wiki/刮削记录与重试)。
- **26.3.0**：[监控目录冲突和独立输出目录](https://github.com/li-peifeng/NGi/wiki/目录监控)、[中文片名与 Madouqu 搜索](https://github.com/li-peifeng/NGi/wiki/数据源与优先级)。
- **26.2.9**：[日亚商品码 OCR 与高清搜索](https://github.com/li-peifeng/NGi/wiki/日亚商品码OCR与高清搜索)。
- **开发新增，待发布**：[重新整理使用指南](https://github.com/li-peifeng/NGi/wiki/重新整理使用指南)，包含按已有记录整理及可选图片重下。

## 第一次使用

1. 阅读[功能特点](https://github.com/li-peifeng/NGi/wiki/%E5%8A%9F%E8%83%BD%E7%89%B9%E7%82%B9)，了解能完成哪些工作。
2. 按[Docker 部署](https://github.com/li-peifeng/NGi/wiki/Docker%E9%83%A8%E7%BD%B2)安装，或直接跟随[快速开始](https://github.com/li-peifeng/NGi/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)。
3. 配置[目录挂载与权限](https://github.com/li-peifeng/NGi/wiki/%E7%9B%AE%E5%BD%95%E6%8C%82%E8%BD%BD%E4%B8%8E%E6%9D%83%E9%99%90)，创建登录账号。
4. 按[首次配置与界面](https://github.com/li-peifeng/NGi/wiki/%E9%A6%96%E6%AC%A1%E9%85%8D%E7%BD%AE%E4%B8%8E%E7%95%8C%E9%9D%A2)设置整理目录、来源、图片和命名。
5. 先用少量样本创建[手动任务](https://github.com/li-peifeng/NGi/wiki/%E6%89%8B%E5%8A%A8%E4%BB%BB%E5%8A%A1%E4%B8%8E%E6%96%87%E4%BB%B6%E7%AE%A1%E7%90%86)，核对结果。
6. 需要自动处理新文件时，再配置[目录监控](https://github.com/li-peifeng/NGi/wiki/%E7%9B%AE%E5%BD%95%E7%9B%91%E6%8E%A7)。

## 使用手册目录

| 主题 | 内容 |
| --- | --- |
| [功能特点](https://github.com/li-peifeng/NGi/wiki/%E5%8A%9F%E8%83%BD%E7%89%B9%E7%82%B9) | 功能范围、处理流程、适用场景与技术组成 |
| [快速开始](https://github.com/li-peifeng/NGi/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B) | 从 Compose 到第一条成功记录 |
| [Docker 部署](https://github.com/li-peifeng/NGi/wiki/Docker%E9%83%A8%E7%BD%B2) | 完整 Compose、版本固定、启停和容器更新 |
| [目录挂载与权限](https://github.com/li-peifeng/NGi/wiki/%E7%9B%AE%E5%BD%95%E6%8C%82%E8%BD%BD%E4%B8%8E%E6%9D%83%E9%99%90) | 宿主与容器路径、持久目录、NAS、权限排查 |
| [首次配置与界面](https://github.com/li-peifeng/NGi/wiki/%E9%A6%96%E6%AC%A1%E9%85%8D%E7%BD%AE%E4%B8%8E%E7%95%8C%E9%9D%A2) | 登录、菜单、12 个设置标签与配置作用域 |
| [手动任务与文件管理](https://github.com/li-peifeng/NGi/wiki/%E6%89%8B%E5%8A%A8%E4%BB%BB%E5%8A%A1%E4%B8%8E%E6%96%87%E4%BB%B6%E7%AE%A1%E7%90%86) | 文件浏览、扫描、创建批次、独立配置 |
| [Emby / Magic Tools 联动刮削](https://github.com/li-peifeng/NGi/wiki/Emby与Magic-Tools联动刮削) | 从 Emby 影片菜单创建 NGi 任务、Docker/原生路径映射与独立密钥管理 |
| [目录监控](https://github.com/li-peifeng/NGi/wiki/%E7%9B%AE%E5%BD%95%E7%9B%91%E6%8E%A7) | 性能/兼容模式、检查周期、目录独立配置 |
| [刮削记录与重试](https://github.com/li-peifeng/NGi/wiki/%E5%88%AE%E5%89%8A%E8%AE%B0%E5%BD%95%E4%B8%8E%E9%87%8D%E8%AF%95) | 状态、详情、来源修正、重刮与重新整理 |
| [整理模式与覆盖策略](https://github.com/li-peifeng/NGi/wiki/%E6%95%B4%E7%90%86%E6%A8%A1%E5%BC%8F%E4%B8%8E%E8%A6%86%E7%9B%96%E7%AD%96%E7%95%A5) | 基础整理方式、新增重新整理模式、独立元数据目录、覆盖与失败处理 |
| [数据源与优先级](https://github.com/li-peifeng/NGi/wiki/%E6%95%B0%E6%8D%AE%E6%BA%90%E4%B8%8E%E4%BC%98%E5%85%88%E7%BA%A7) | 21 个来源、分类优先级、字段优先级与来源参数 |
| [元数据翻译与映射](https://github.com/li-peifeng/NGi/wiki/%E5%85%83%E6%95%B0%E6%8D%AE%E7%BF%BB%E8%AF%91%E4%B8%8E%E6%98%A0%E5%B0%84) | 字段校验、翻译、语言、演员表与标签表 |
| [自定义演员映射与 AVDB](https://github.com/li-peifeng/NGi/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E6%BC%94%E5%91%98%E6%98%A0%E5%B0%84%E4%B8%8EAVDB) | 自定义名字、别名、JSON 导出、AVDB 导入 |
| [命名规则](https://github.com/li-peifeng/NGi/wiki/%E5%91%BD%E5%90%8D%E8%A7%84%E5%88%99) | 完整变量表、Jinja2、分类、分集、分辨率与预览 |
| [日亚商品码 OCR 与高清搜索](https://github.com/li-peifeng/NGi/wiki/日亚商品码OCR与高清搜索) | 开启方法、查询顺序、数字校验、超时与回退 |
| [重新整理使用指南](https://github.com/li-peifeng/NGi/wiki/重新整理使用指南) | 记录操作与新模式的区别、文件移动及可选图片重下（待发布） |
| [图片下载裁剪与水印](https://github.com/li-peifeng/NGi/wiki/%E5%9B%BE%E7%89%87%E4%B8%8B%E8%BD%BD%E8%A3%81%E5%89%AA%E4%B8%8E%E6%B0%B4%E5%8D%B0) | 主图、高清海报、裁剪策略、水印与独立裁剪工具 |
| [字幕匹配与命名](https://github.com/li-peifeng/NGi/wiki/%E5%AD%97%E5%B9%95%E5%8C%B9%E9%85%8D%E4%B8%8E%E5%91%BD%E5%90%8D) | 同目录、本地库、在线下载、位置与覆盖 |
| [NFO 与媒体库](https://github.com/li-peifeng/NGi/wiki/NFO%E4%B8%8E%E5%AA%92%E4%BD%93%E5%BA%93) | NFO 字段、标签、合集和 Emby/Plex 对接 |
| [网络代理与反爬](https://github.com/li-peifeng/NGi/wiki/%E7%BD%91%E7%BB%9C%E4%BB%A3%E7%90%86%E4%B8%8E%E5%8F%8D%E7%88%AC) | 代理、Token、Cookie、FlareSolverr/Trawl |
| [通知与 Webhook](https://github.com/li-peifeng/NGi/wiki/%E9%80%9A%E7%9F%A5%E4%B8%8EWebhook) | 事件、分类过滤、模板、请求头和测试 |
| [数据库与 PostgreSQL](https://github.com/li-peifeng/NGi/wiki/%E6%95%B0%E6%8D%AE%E5%BA%93%E4%B8%8EPostgreSQL) | 连接测试、切库、持久存储和旧记录迁移 |
| [更新升级与回退](https://github.com/li-peifeng/NGi/wiki/%E6%9B%B4%E6%96%B0%E5%8D%87%E7%BA%A7%E4%B8%8E%E5%9B%9E%E9%80%80) | 应用 OTA、基础镜像、健康回退与版本规则 |
| [备份恢复与迁移](https://github.com/li-peifeng/NGi/wiki/%E5%A4%87%E4%BB%BD%E6%81%A2%E5%A4%8D%E4%B8%8E%E8%BF%81%E7%A7%BB) | 整目录备份、PostgreSQL、加密备份、跨库恢复 |
| [日志与故障排查](https://github.com/li-peifeng/NGi/wiki/%E6%97%A5%E5%BF%97%E4%B8%8E%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5) | 任务日志、运行日志、常见报错和反馈材料 |
| [常见问题](https://github.com/li-peifeng/NGi/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98) | 按现象快速找到处理办法 |
| [场景配置示例](https://github.com/li-peifeng/NGi/wiki/%E5%9C%BA%E6%99%AF%E9%85%8D%E7%BD%AE%E7%A4%BA%E4%BE%8B) | 做种、网盘、旧媒体库、分类整理、分离元数据 |
| [配置参数参考](https://github.com/li-peifeng/NGi/wiki/%E9%85%8D%E7%BD%AE%E5%8F%82%E6%95%B0%E5%8F%82%E8%80%83) | 内置初始配置字段索引与默认值 |
| [版本适用范围](https://github.com/li-peifeng/NGi/wiki/%E7%89%88%E6%9C%AC%E9%80%82%E7%94%A8%E8%8C%83%E5%9B%B4) | 公开版本与开发功能边界、历史说明纠正 |

## 官方入口

- [项目与问题反馈](https://github.com/li-peifeng/NGi)
- [应用更新与版本说明](https://github.com/li-peifeng/NGi/releases)
- [Docker Hub 镜像](https://hub.docker.com/r/leolitaly/mdc-ngi)
- [Telegram 发布频道](https://t.me/mdc_ngi)
- [支持维护者](https://ifdian.net/a/leoavdb)

NGi 是在原有 Movie Data Capture 工具基础上重构的项目。公开仓库主要承担更新、说明与问题反馈；安装包位于 Releases，Docker 镜像位于 Docker Hub。

---

文档核对：2026-11-06。功能可用性与开发新增项见[版本适用范围](https://github.com/li-peifeng/NGi/wiki/%E7%89%88%E6%9C%AC%E9%80%82%E7%94%A8%E8%8C%83%E5%9B%B4)。
