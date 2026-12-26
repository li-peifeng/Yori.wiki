# Docker 部署与日常管理

[Wiki 首页](https://github.com/li-peifeng/Yori/wiki/Home) · [完整目录](https://github.com/li-peifeng/Yori/wiki/Home#%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C%E7%9B%AE%E5%BD%95) · [常见问题](https://github.com/li-peifeng/Yori/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

## 镜像与端口

镜像为 `leolitaly/yori`，`latest` 用于获取当前发布镜像，固定版本标签用于可重复部署。镜像提供 `linux/amd64` 与 `linux/arm64`，Docker 根据主机选择架构。应用 OTA 版本可能高于基础镜像内置版本。

2026-12-26 核对：公开应用 OTA 为 **[2026.219](https://github.com/li-peifeng/Yori/releases/tag/v2026.219)**，Docker `latest` 对应 **[2026.218](https://hub.docker.com/r/leolitaly/yori/tags?name=2026.218)**（AMD64／ARM64）。安装 OTA 前，以应用更新页显示的基础镜像兼容性提示为准。

**已有部署先核对镜像仓库。** 原仓库最后同步到 `2026.195`。请在原 Compose 项目中将应用的 `image` 改为 `leolitaly/yori:latest` 或固定版本，再按[更新基础镜像](#更新基础镜像)操作。安装 [2026.205](https://github.com/li-peifeng/Yori/releases/tag/v2026.205) 前，低于 `2026.201` 的镜像需要更新。

容器 Web 端口为 **19218**。宿主端口可自行指定，例如 `"19448:19218"`；此时浏览器访问宿主的 19448。后端服务由容器内部使用，普通部署无需额外暴露。

## 完整 Compose 示例

```yaml
services:
  yori:
    image: leolitaly/yori:latest
    container_name: yori
    user: "10001:10001"
    ports:
      - "19218:19218"
    environment:
      TZ: Europe/Rome
    volumes:
      - ./data:/data
      - /volume1/downloads:/downloads
      - /volume1/movies:/movies
    stop_grace_period: 40s
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
```

此时界面输入 `/downloads` 和 `/movies`。`./data` 相对于 Compose 文件位置解析。`TZ` 可更换为自己的时区。必须挂载并保留 `/data`；影片可使用示例中的独立挂载，也可放在 `/data/media` 与 `/data/output`。

默认镜像用户为 `10001:10001`，示例显式写出便于配置权限。NAS 若希望减少宿主目录 UID/GID 不匹配造成的权限问题，可使用[公开 README 的 `user: "0:0"` 示例](https://github.com/li-peifeng/Yori#docker-compose)。已有部署升级时沿用原运行用户。对于新建空 `data`，可先执行 `mkdir -p data` 和 `sudo chown 10001:10001 data`。输入目录需要读取/遍历权限，输出目录需要写入权限，移动及源目录清理还需要源目录写权限。

## 环境变量

新部署优先使用 `YORI_` 开头的运行设置，例如 [`YORI_DATABASE_URL`](数据库与PostgreSQL#环境变量优先级) 和 [`YORI_TRUSTED_PROXIES`](网络代理与反爬)。原有配置可以沿用。对支持新旧名称的同一项设置，程序优先读取新名称，即使它的值为空。未使用的变量请直接省略。

## PRO 版设备标识

新安装可直接使用上面的 Compose。Yori 优先读取硬件 UUID。无法读取时，如果当前部署没有可用的旧标识，Yori 会使用持久数据目录中的安装身份，可直接在「设置 → 系统 → 许可证」激活 PRO。请保留原 `/data`，以便重建容器后沿用同一安装身份。

已激活的旧实例继续保留原数据目录和当前授权所用的设备标识。需要迁往其他设备时，使用[许可证页的换绑流程](许可证与PRO激活#换绑机器)。

## 启动、查看与停止

```sh
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=200 yori
docker compose logs -f yori
docker compose stop yori
docker compose start yori
```

`stop_grace_period: 40s` 为后台工作提供正常退出时间。存在活动任务时，先从界面停止或等待任务完成，再维护容器。

`docker compose down` 会删除容器和项目网络；保留绑定挂载的宿主数据目录即可保留状态。历史命名卷部署在迁移完成前应保留原卷，不使用删除卷的选项。

## 更新基础镜像

下面的示例服务名为 `yori`。已有实例请把命令中的 `yori` 换成原服务名，继续使用原目录、同一组 Compose 文件和项目名。不要另起一套实例。升级前等待任务结束，记录原镜像摘要并备份完整数据目录和外部数据库。保留原服务名、端口、运行用户、全部挂载和设备标识。若使用许可证叠加文件，也要检查初始化服务的镜像地址。

```sh
docker compose config --images
docker compose pull yori
docker compose up -d --no-deps yori
docker compose ps
docker compose logs --tail=200 yori
```

用原地址登录，核对授权、任务、媒体目录和字幕库，再到「更新」安装兼容的 OTA。如已有账号却出现创建账号页面，先停止写入并检查项目名和挂载。详见[首次升级到 Yori](更新升级与回退#首次升级到-yori)。

固定版本时将 `image` 改为已发布标签。可用标签和 OTA 所要求的最低基础镜像以 Docker Hub、对应 Release 说明及应用更新页面提示为准。

## 网页更新与镜像更新

兼容的应用代码更新可以在“更新”页面安装。启动器、系统依赖、公钥或数据库结构等基础运行环境变化时，需先更新镜像；不能用反复点击 OTA 代替基础镜像升级。详见[更新升级与回退](https://github.com/li-peifeng/Yori/wiki/%E6%9B%B4%E6%96%B0%E5%8D%87%E7%BA%A7%E4%B8%8E%E5%9B%9E%E9%80%80)。

Codex 功能使用同一个 `/data` 挂载保存登录凭证与托管 CLI，无需新增授权回调端口。已有镜像不能仅凭 Wiki 说明认定已内置 CLI；安装条件见[Codex 指南](https://github.com/li-peifeng/Yori/wiki/Codex登录与CLI更新)。

当前认证使用持久化账号文件，首次进入需创建账号。

---

本页更新于 2026-12-23。功能适用版本见[版本适用范围](https://github.com/li-peifeng/Yori/wiki/%E7%89%88%E6%9C%AC%E9%80%82%E7%94%A8%E8%8C%83%E5%9B%B4)。
