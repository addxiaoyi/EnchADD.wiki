# 安装与兼容版本

## 安装

1. 从 [Releases](https://github.com/addxiaoyi/EnchADD/releases) 下载 `enchadd-plugin-2.1.0-protected.jar`。
2. 将 jar 放入服务器的 `plugins/` 目录。
3. 启动服务器，让插件生成 `plugins/EnchADD/config.yml`。
4. 按需修改配置后执行 `/enchadd reload`，或重启服务器。

生产环境应使用 `-protected.jar`，不要使用源码目录、未混淆 jar 或临时构建产物。

## 运行要求

- Paper 1.21.11 或更高兼容版本。
- Paper 1.21.11 使用 Java 21。
- Paper 26.3+ 使用对应 Paper 版本要求的 Java 运行时，通常为 Java 25。
- PlaceholderAPI 为可选依赖。

## 校验发布包

Release 同时提供 `.sha256` 文件。Windows PowerShell：

```powershell
(Get-FileHash .\enchadd-plugin-2.1.0-protected.jar -Algorithm SHA256).Hash
```

Linux：

```bash
sha256sum enchadd-plugin-2.1.0-protected.jar
```

插件发布保护会检查关键资源、Maven 元数据和可选的运行时 SHA-256 绑定。