# Docker 部署与日常管理

[Wiki 首页](https://github.com/li-peifeng/NGi/wiki/Home) · [完整目录](https://github.com/li-peifeng/NGi/wiki/Home#%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C%E7%9B%AE%E5%BD%95) · [常见问题](https://github.com/li-peifeng/NGi/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

## 镜像与端口

镜像为 `leolitaly/mdc-ngi`，`latest` 用于获取当前发布镜像，固定版本标签用于可重复部署。镜像提供 `linux/amd64` 与 `linux/arm64`，Docker 根据主机选择架构。应用 OTA 版本可能高于基础镜像内置版本。

2026-11-23 核对：公开应用 OTA 为 **26.11.23.1**，配套基础镜像为 **26.11.23**（AMD64／ARM64）。如果容器使用低于 `26.11.23` 的基础镜像，必须先拉取新版镜像，保留原 `/data` 挂载并重建容器，再安装应用更新。版本以[Docker Hub 标签](https://hub.docker.com/r/leolitaly/mdc-ngi/tags)和[公开 Releases](https://github.com/li-peifeng/NGi/releases)为准。

容器 Web 端口为 **19218**。宿主端口可自行指定，例如 `"19448:19218"`；此时浏览器访问宿主的 19448。后端服务由容器内部使用，普通部署无需额外暴露。

## 完整 Compose 示例

```yaml
services:
  ngi:
    image: leolitaly/mdc-ngi:latest
    container_name: ngi
    user: "10001:10001"
    ports:
      - "19218:19218"
    environment:
      TZ: Europe/Rome
    volumes:
      - ./data:/data
      # PRO 版挂载，启用前请先准备标识文件（见下文）
      - /id:/ngi-id:ro
      - /volume1/downloads:/downloads
      - /volume1/movies:/movies
    stop_grace_period: 40s
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
```

此时界面输入 `/downloads` 和 `/movies`。`./data` 相对于 Compose 文件位置解析。`TZ` 可更换为自己的时区。必须挂载并保留 `/data`；影片可使用示例中的独立挂载，也可放在 `/data/media` 与 `/data/output`。

默认镜像用户为 `10001:10001`，示例显式写出便于配置权限。对于新建空 `data`，可先执行 `mkdir -p data` 和 `sudo chown 10001:10001 data`。输入目录需要读取/遍历权限，输出目录需要写入权限，移动及源目录清理还需要源目录写权限。

## PRO 版设备标识

标准版可省略设备标识挂载。PRO 版使用示例中的 `/id:/ngi-id:ro` 时，先确认当前运行的 NGi 支持 `/ngi-id`，再在宿主机准备 `/id` 文件，并确保容器用户可读。首次激活可以用 `openssl rand -hex 16` 生成一次 32 位十六进制标识。以后重建容器时复用同一文件。

已激活的实例从 `/etc/machine-id:/run/ngi-host-id:ro` 迁移时，需要将原标识原样复制到 `/id`，并保留原 `/data` 挂载。旧版应用继续使用原挂载。新版也能读取原挂载，可以等当前运行的版本支持 `/ngi-id` 后再切换。

## 启动、查看与停止

```sh
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=200 ngi
docker compose logs -f ngi
docker compose stop ngi
docker compose start ngi
```

`stop_grace_period: 40s` 为后台工作提供正常退出时间。存在活动任务时，先从界面停止或等待任务完成，再维护容器。

`docker compose down` 会删除容器和项目网络；保留绑定挂载的宿主数据目录即可保留状态。历史命名卷部署在迁移完成前应保留原卷，不使用删除卷的选项。

## 更新基础镜像

```sh
docker compose pull ngi
docker compose up -d ngi
docker compose ps
docker compose logs --tail=200 ngi
```

保持相同 Compose 文件、项目名、挂载和数据目录。若历史部署使用 `docker compose -p my-ngi`，更新时继续使用相同 `-p`。

固定版本时将 `image` 改为已发布标签。可用标签和 OTA 所要求的最低基础镜像以 Docker Hub、对应 Release 说明及应用更新页面提示为准。

## 网页更新与镜像更新

兼容的应用代码更新可以在“更新”页面安装。启动器、系统依赖、公钥或数据库结构等基础运行环境变化时，需先更新镜像；不能用反复点击 OTA 代替基础镜像升级。详见[更新升级与回退](https://github.com/li-peifeng/NGi/wiki/%E6%9B%B4%E6%96%B0%E5%8D%87%E7%BA%A7%E4%B8%8E%E5%9B%9E%E9%80%80)。

Codex 功能使用同一个 `/data` 挂载保存登录凭证与托管 CLI，无需新增授权回调端口。已有镜像不能仅凭 Wiki 说明认定已内置 CLI；安装条件见[Codex 指南](https://github.com/li-peifeng/NGi/wiki/Codex登录与CLI更新)。

首次进入需创建账号。当前认证使用持久化账号文件，旧教程中的 `MDC_USERNAME`、`MDC_PASSWORD`、`MDC_SESSION_SECRET` 不再是当前账号配置方法。

---

文档核对：2026-11-14。功能适用版本见[版本适用范围](https://github.com/li-peifeng/NGi/wiki/%E7%89%88%E6%9C%AC%E9%80%82%E7%94%A8%E8%8C%83%E5%9B%B4)。
