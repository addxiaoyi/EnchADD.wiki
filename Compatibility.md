# 服务器兼容性

## 支持范围

EnchADD 2.1.0 的编译和运行基线是 Paper 1.21.11，并针对 Paper 26.3+ 保留现代版本兼容模式。

插件启动时会读取：

- `Server#getMinecraftVersion()`
- `Server#getBukkitVersion()`
- `Server#getVersion()`

如果能识别版本，日志会显示检测结果和兼容模式。

## 版本行为

- `1.21.11` 及更高的 `1.x` 版本：使用 Paper 1.21+ 模式。
- `26.x` 及更高主版本：使用现代 Paper 26+ 模式。
- 明确低于 `1.21.11`：插件拒绝启动，避免 API/注册表不兼容。
- 无法解析版本：使用保守兼容模式继续启动，并记录警告。

## 注意事项

Paper API 的注册表、物品和事件接口可能随版本变化。遇到启动失败时，请提供：

1. Paper 完整版本号。
2. Java 版本。
3. `logs/latest.log` 中 EnchADD 的启动段落。
4. 插件版本和使用的 jar 文件名。