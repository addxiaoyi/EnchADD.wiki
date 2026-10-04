# 开发与构建

## 本地测试

```bash
mvn -pl plugin -am test
```

完整插件测试应全部通过后再发布。

## 受保护构建

```bash
mvn -pl plugin -am -Pprotected-release -DskipTests verify
```

输出文件位于：

```text
plugin/target/enchadd-plugin-2.1.0-protected.jar
plugin/target/enchadd-plugin-2.1.0-protected.jar.sha256
```

## 代码结构

- `plugin/src/main/java/net/enchadd/enchants/`：附魔配置和注册对象。
- `plugin/src/main/java/net/enchadd/listeners/`：事件监听器。
- `plugin/src/main/java/net/enchadd/listeners/support/`：数值上限和效果计算规则。
- `plugin/src/main/java/net/enchadd/config/`：配置加载、迁移和获取策略。
- `plugin/src/main/java/net/enchadd/utils/`：更新检查、版本识别、缓存和运行时安全工具。
- `plugin/src/test/`：核心单元测试。
- `tests/mockbukkit/src/test/`：Paper/MockBukkit 行为和配置合约测试。

## 发布原则

- 不提交 jar、target、缓存、运行日志、内部报告或本地工具链。
- 发布 jar 必须使用 protected-release profile。
- Release 必须同时上传 jar 和 SHA-256 文件。
- 新增附魔必须加入配置注册计划、监听器注册计划、翻译资源和测试。