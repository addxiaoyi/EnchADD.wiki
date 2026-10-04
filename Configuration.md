# 配置说明

配置文件位置：`plugins/EnchADD/config.yml`。

配置由插件首次启动时生成。每个附魔位于 `enchants` 或 `curses` 下，常用字段包括：

```yaml
enchants:
  example:
    enabled: true
    rarity: COMMON
    weight: 1
    maxLevel: 3
    anvilCost: 2
    minimumCost:
      base: 24
      additionalPerLevel: 3
    maximumCost:
      base: 52
      additionalPerLevel: 2
    enchantmentTags:
      - '#in_enchanting_table'
    supportedItemTags:
      - '#minecraft:enchantable/armor'
    activeSlots:
      - ARMOR
```

## 权重规则

获取策略 v5 会在配置迁移时重新设置自定义附魔权重：

- 附魔台常见：权重 1。
- 附魔台稀有：权重 1。
- 宝藏稀有：权重 0。
- 宝藏专属：权重 0。
- 诅咒：权重 0。

权重 0 的附魔仍可通过管理员、战利品或其他明确的服务器逻辑使用，但不会进入普通随机权重池。

插件运行时还会限制异常等级、概率、倍率、范围、持续时间和伤害值，防止配置把效果调到失衡范围。

## 重载

```text
/enchadd reload
```

重载后会重新读取运行时设置，并按启用状态管理监听器。涉及注册表结构的变更建议重启服务器。