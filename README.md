# antivirusupdate

病毒库镜像自动同步。每日运行一次。

- 运行时从对象存储拉取脚本并做 sha256 完整性校验。
- 运行日志上传到私有存储，Actions 日志只保留状态信息。
- 每次运行提交 `.github/last-run.txt` 作为活跃心跳
- 失败时通过 Telegram 通知。

镜像的使用方通过一个带认证的 Worker 访问桶内对象。

