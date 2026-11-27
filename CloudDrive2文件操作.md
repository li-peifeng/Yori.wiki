# 使用 CloudDrive2 挂载目录

从 [26.11.27.1](https://github.com/li-peifeng/NGi/releases/tag/v26.11.27.1) 起，NGi 通过运行环境可见的文件系统访问网盘。整理、洗版、回收和文件管理都使用挂载路径。升级后，旧版 CD2 文件操作的服务地址、Token、接口路径映射和接口操作记录将退出使用。已有任务记录和旧暂存文件可以通过原位置查看。

## Docker 挂载

确认宿主机已经挂载网盘。把挂载目录的父目录绑定到 NGi 容器，并在 NGi 设置中使用**容器内路径**。下面是一个 Linux NAS 示例，宿主机源目录所在挂载需要支持共享传播。

```yaml
volumes:
  - /volume5/Down_Temp:/Down_Temp:rslave
```

用 `docker exec ngi stat -f -c '%T' /Down_Temp/CD2/115open` 检查容器内的实际文件系统。对于 Linux 上的 CloudDrive2 FUSE，通常显示 `fuseblk`。如果显示父目录的本机文件系统，先检查宿主机的挂载状态和 Docker 挂载传播。

Windows 或 NAS 的具体挂载方式取决于部署环境。选目录时请使用 NGi 内实际可读写的路径，见[目录挂载与权限](目录挂载与权限)。

## 整理与洗版

- 同一挂载内的移动优先直接改名或移动。移动失败会保留源文件，避免在同一 FUSE 挂载内退化为整片复制。
- 硬链接和软链接由挂载文件系统提供。洗版回收要求原文件和对应回收位置位于同一文件系统。
- 挂载可见与网盘上传完成存在时间差。上传进度可在 CloudDrive2 中查看。
- STRM 原片关联仍使用 STRM 链接或目录映射定位实体文件，见 [洗版原片联动说明](洗版旧资源管理#strm-原视频联动cd2-挂载)。

## 自动清理空目录

本机文件系统按普通判空规则清理。对于可识别的 Linux CloudDrive2 FUSE，NGi 先在同一挂载上新建专用测试目录，用一个测试文件验证挂载会拒绝删除非空目录。只有通过检查才会对业务空目录调用 `rmdir`。同一挂载根的后续清理复用检查结果。支持唯一挂载 ID 的 Linux 可在 NGi 重启后继续使用记录。旧内核在运行期间复用，NGi 重启或挂载表发生变化时重新检查。不认识的挂载、检查失败、只读挂载、挂载根、监控根、回收目录和符号链接继续受到保护。

CloudDrive2 1.0.19 修复了挂载上的 `rmdir` 可能递归删除非空目录的问题。较旧版本无法通过检查时，NGi 会在任务日志说明原因。 [CloudDrive2 1.0.19 发布说明](https://github.com/cloud-fs/cloud-fs.github.io/releases/tag/v1.0.19)

使用 **26.11.27 或更早且带 CD2 文件操作接口的版本**，可查看[升级前的接口说明](https://github.com/li-peifeng/NGi/wiki/CloudDrive2文件操作/fbd884aa2947b476bc8d097385bf9e0d2cf2f781)。
