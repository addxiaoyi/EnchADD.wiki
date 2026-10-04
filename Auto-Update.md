# 自动更新

自动更新检查默认关闭：

```yaml
update-checker:
  enabled: false
  repository: addxiaoyi/EnchADD
  timeout-seconds: 8
  interval-hours: 12
  auto-download: false
```

## 仅通知模式

将 `enabled` 设为 `true` 后，插件会异步读取 GitHub 最新稳定 Release，并在日志中提示新版本，不会下载或替换文件。

## 安全下载模式

同时设置：

```yaml
update-checker:
  enabled: true
  auto-download: true
```

插件只接受与 Release 版本完全匹配的受保护 jar，并要求：

- 下载地址为 GitHub HTTPS 地址。
- 资产名称符合 `enchadd-plugin-版本-protected.jar`。
- Release 提供有效 SHA-256 digest。
- 下载大小不超过安全上限。
- 下载内容通过 SHA-256 校验。
- 文件写入 Paper 的 `plugins/update` 目录。
- 不覆盖当前正在运行的 jar，重启后才由 Paper 应用更新。

自动更新失败时，插件会保留当前版本并记录警告。