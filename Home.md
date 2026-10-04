# EnchADD Wiki

EnchADD 是面向现代 Paper 服务器的自定义附魔插件，包含平衡控制、运行时保护、版本兼容和安全更新能力。

## 文档导航

- [[Installation|安装与兼容版本]]
- [[Configuration|配置说明]]
- [[Enchantments|附魔总览]]
- [[Compatibility|服务器兼容性]]
- [[Auto-Update|自动更新]]
- [[Development|开发与构建]]

## 当前版本

当前公开版本：**2.1.0**

支持基线：Paper 1.21.11 及更高兼容版本，包括 Paper 26.3+。Paper 1.21.11 使用 Java 21；Paper 26.3+ 使用该版本 Paper 要求的 Java 运行时。

## 下载

请从 [GitHub Releases](https://github.com/addxiaoyi/EnchADD/releases) 下载受保护版本的插件 jar。发布包包含 SHA-256 校验文件，不应使用源码目录或未保护的构建 jar 作为生产部署包。

## 项目原则

- 自定义附魔默认保持低权重，避免压过原版附魔。
- 效果带有等级、概率、伤害、减伤、范围或冷却上限。
- 自动更新默认关闭，不在线覆盖正在运行的插件。
- 发现异常时优先安全降级，不静默吞掉错误。