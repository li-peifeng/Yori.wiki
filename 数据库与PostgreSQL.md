# SQLite、PostgreSQL 与数据库切换

[Wiki 首页](https://github.com/li-peifeng/Yori/wiki/Home) · [完整目录](https://github.com/li-peifeng/Yori/wiki/Home#%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C%E7%9B%AE%E5%BD%95) · [常见问题](https://github.com/li-peifeng/Yori/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

## 默认 SQLite

不配置远端数据库时使用配置目录下 `data/mdc_ng.db`，常见容器路径为 `/data/config/data/mdc_ng.db`。任务、手动批次、日志、会话、计数、整理检查点和任务文字归档存放在所选业务数据库。

数据库保存的是业务记录，视频、图片、字幕、NFO 等实际文件仍在相应目录中。删除数据库不能替代媒体文件管理。

## 配置 PostgreSQL

1. 在自己的 PostgreSQL 服务创建专用数据库和用户，授予所选 schema 建表/索引/序列及业务读写权限。
2. 在“设置 → 系统 → 设置 → 数据库”选择 PostgreSQL。
3. 填服务器地址、端口、数据库名、用户名、密码和 TLS 参数。页面密码按原文填写，无需 URL 编码。
4. 点击“测试数据库连接”。
5. 通过后保存；改过任一数据库参数需重新测试。
6. 在全部任务空闲后重启后端服务或容器。
7. 返回系统页核对“当前运行的数据库”和等待重启状态。

PostgreSQL 的「测试数据库连接」会连接所填数据库并执行 `SELECT 1`。若测试通过、重启后仍报权限错误，请检查该用户在目标 schema 中建表、建索引、使用序列和读写业务数据的权限。测试 SQLite 时会检查数据目录是否可写，以及已有数据库文件是否为可写的普通文件。

测试结果在当前后端进程内有效 **10 分钟**，过期或后端重启需重新测试；保存前还会复测。切回 SQLite 也需测试。只修改线程等无关参数且数据库配置不变时，无需重复测试。

## 保存与生效的区别

保存只写入独立 `database.json`，不立即切换连接池，也不取消当前任务。“重启刮削线程”不同于重启整个后端；切库必须重启后端/容器。

切换连接不会自动把旧数据库的全部任务复制到新库。需要保留任务历史时，按[备份恢复与迁移](https://github.com/li-peifeng/Yori/wiki/%E5%A4%87%E4%BB%BD%E6%81%A2%E5%A4%8D%E4%B8%8E%E8%BF%81%E7%A7%BB)规划恢复，在切换后的目标库中核对记录。

## 环境变量优先级

优先级：**非空 `NG_DATABASE_URL` → 保存的 `database.json` → 默认 SQLite**。环境变量存在时页面会提示覆盖；希望使用页面配置时移除非空覆盖变量。

```yaml
environment:
  NG_DATABASE_URL: "postgresql://yori_user:URL_ENCODED_PASSWORD@postgres:5432/yori?sslmode=prefer"
```

连接串中的用户名、密码和库名特殊字符需要 URL 编码。Docker 服务名 `postgres` 要能在同一网络解析；`127.0.0.1` 不是其它数据库容器。TLS 可按配置使用 `require` 或 `verify-full`，证书路径需在容器内存在。

## 仍需保留 `/data`

使用 PostgreSQL 后，配置、账号、文件映射、媒体、NFO、图片与 OTA 仍依赖持久目录。PostgreSQL 自身的数据卷或备份应单独维护。

PostgreSQL 的参考数据存储还可保存演员映射原文与别名查询。演员资料和补齐队列的操作说明见[演员管理与 Emby 自动补齐](PRO演员管理与Emby自动补齐)。

## 旧 JSON 后台迁移

旧任务私有输出、整理回执、已移除演员功能账本的 JSON 会在服务实际就绪后分批导入当前数据库。当前实现每批 25 份，批间短暂停顿；未迁移记录可按需读取。成功提交并回读核对后删除对应旧 JSON，损坏/冲突原件保留并记录警告。

文字历史保留元数据、路径、NFO 与哈希等，不将内嵌图片、视频或像素正文写入数据库。迁移不会重新下载或整理真实媒体；旧被动历史也不等同于可授权重放的新任务。

---

本页更新于 2026-12-11。功能适用版本见[版本适用范围](https://github.com/li-peifeng/Yori/wiki/%E7%89%88%E6%9C%AC%E9%80%82%E7%94%A8%E8%8C%83%E5%9B%B4)。
