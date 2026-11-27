# Docker 部署与日常管理

[Wiki 首页](https://github.com/li-peifeng/NGi/wiki/Home) · [完整目录](https://github.com/li-peifeng/NGi/wiki/Home#%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C%E7%9B%AE%E5%BD%95) · [常见问题](https://github.com/li-peifeng/NGi/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

## 镜像与端口

镜像为 `leolitaly/mdc-ngi`，`latest` 用于获取当前发布镜像，固定版本标签用于可重复部署。镜像提供 `linux/amd64` 与 `linux/arm64`，Docker 根据主机选择架构。应用 OTA 版本可能高于基础镜像内置版本。

截至 2026-11-27，最新公开应用 OTA 为 **26.11.27.2**，配套基础镜像为 **26.11.26**（AMD64／ARM64）。低于 26.11.26 的镜像需先升级，再安装应用更新。版本以[Docker Hub 标签](https://hub.docker.com/r/leolitaly/mdc-ngi/tags)和[公开 Releases](https://github.com/li-peifeng/NGi/releases)为准。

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
      # PRO 的 UUID 读取失败时，可使用下文的设备标识自动生成配置。
      - /volume1/downloads:/downloads
      - /volume1/movies:/movies
    stop_grace_period: 40s
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
```

此时界面输入 `/downloads` 和 `/movies`。`./data` 相对于 Compose 文件位置解析。`TZ` 可更换为自己的时区。必须挂载并保留 `/data`；影片可使用示例中的独立挂载，也可放在 `/data/media` 与 `/data/output`。

默认镜像用户为 `10001:10001`，示例显式写出便于配置权限。NAS 若希望减少宿主目录 UID/GID 不匹配造成的权限问题，可使用[公开 README 的 `user: "0:0"` 示例](https://github.com/li-peifeng/NGi#docker-compose)。已有部署升级时沿用原运行用户。对于新建空 `data`，可先执行 `mkdir -p data` 和 `sudo chown 10001:10001 data`。输入目录需要读取/遍历权限，输出目录需要写入权限，移动及源目录清理还需要源目录写权限。

## PRO 版设备标识

从应用版本 `26.11.23.3` 起，Docker 新激活 PRO 时会优先读取 NAS 的硬件 UUID（`/sys/class/dmi/id/product_uuid`）。能读到 UUID 时可以直接激活，标准版也可直接使用原 Compose。能否读取取决于 NAS 和容器运行用户。可以用 `user: "UID:GID"` 指定运行用户，调整时需要保证该用户仍能读写原 `/data`。

在 **设置 → 许可证** 查看设备识别号。26.11.24 默认仅显示头尾各 8 位，点击旁边的图标可查看完整号码。

### 无法读取硬件 UUID 时

26.11.24 可用下列 Compose 配置自动生成设备标识。支持 `/ngi-id` 的版本也可使用下文的手动方式。

1. 把 [compose.license-id.yaml](https://github.com/li-peifeng/NGi/blob/main/compose.license-id.yaml) 放在原 Compose 文件旁。保留原 `/data`，按实际的 Compose 文件名部署，例如 `docker compose -f compose.yaml -f compose.license-id.yaml up -d ngi`。
2. 初始化服务会在独立的 `ngi-license-id` 命名卷自动生成标识，并启动 NGi。打开「设置 → 许可证」，看到「已检测到挂载的设备标识」后即可激活 PRO。
3. 重建时沿用同一个 Compose 项目名并保留标识卷。通过 NAS 界面导入单一 YAML 时，可先在 NAS 项目目录运行 `docker compose -f compose.yaml -f compose.license-id.yaml config > compose.with-license-id.yaml`，再用合并后的配置部署同一项目。

### 可选的手动配置

在 NAS 的 Compose 项目目录下准备普通文件 `id`，与 `data` 目录并列，确保容器运行用户可读。**首次激活且尚未准备标识文件时**，可在该目录执行 `openssl rand -hex 16 > ./id` 生成一次。已有文件绑定请沿用原标识。

在 `ngi` 服务的 `volumes` 下添加 `- ./id:/ngi-id:ro`，保留原 `/data` 挂载，再重新部署容器。许可证页显示「已检测到挂载的设备标识」后即可激活 PRO。后续重建时复用同一个 `id` 文件。

### 已激活的实例

用文件标识激活的实例升级时，应保留原 `/data` 和原标识挂载。`/etc/machine-id:/run/ngi-host-id:ro` 仍然兼容。需要改挂为 `./id:/ngi-id:ro` 时，把旧标识文件内容原样复制到项目目录的 `id`。低于 `26.11.23.3` 的应用继续使用原容器路径 `/run/ngi-host-id`。

已用 UUID 激活的实例，应保证原 UUID 在容器重建或调整运行用户后仍可读取。需要在文件标识与硬件 UUID 之间切换时，按许可证页的换绑流程换发，再用新激活码激活。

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

文档核对：2026-11-27。功能适用版本见[版本适用范围](https://github.com/li-peifeng/NGi/wiki/%E7%89%88%E6%9C%AC%E9%80%82%E7%94%A8%E8%8C%83%E5%9B%B4)。
