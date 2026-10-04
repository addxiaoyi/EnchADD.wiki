# 附魔总览与获取矩阵

本文按 EnchADD 2.1.0 当前源码、配置注册计划和获取策略 v5 整理。表中共列出当前注册的 102 个原有附魔与 9 个新增附魔。

## 权重与获取方式

- `TABLE_COMMON`：附魔台常见，当前自定义权重为 **1**。
- `TABLE_SPECIAL`：附魔台稀有，当前自定义权重为 **1**。
- `TREASURE_SPECIAL`：宝藏稀有，当前最低权重为 **1**，只保留宝藏/特殊交易等明确来源。
- `TREASURE_ONLY`：宝藏专属，当前最低权重为 **1**。
- `CURSE_TREASURE`：诅咒宝藏，当前最低权重为 **1**。
- 自定义附魔权重固定为最低层级 **1**；稀有性由获取标签和来源层级控制，避免权重为 0 导致完全无法抽取。

## 全量矩阵

| Key | 中文名 | 功能/触发 | 适用物品 | 获取方式 | 等级/核心参数 | 当前权重 |
| --- | --- | --- | --- | --- | --- | ---: |
| enchadd:soulbound | 灵魂绑定 | 触发事件：`PlayerDeathEvent` | 护甲、武器、工具 | 宝藏专属；仅战利品；随机权重为 0 | 固定1级 | 0 |
| enchadd:telepathy | 传心 | 触发事件: BlockDropItemEvent；核心参数: onlyUserCanPickupItems=false | 采掘工具（镐/斧/锹/锄等） | 附魔台常见；普通随机、普通交易 | 固定1级；onlyUserCanPickupItems=false | 1 |
| enchadd:replanting | 再植 | 触发事件: BlockDropItemEvent | 锄 | 附魔台常见；普通随机、普通交易 | 固定1级 | 1 |
| enchadd:irrigation | 润垄 | 触发事件: PlayerInteractEvent；核心参数: radius=1; bypassWhenSneaking=true | 锄 | 附魔台常见；普通随机、普通交易 | 固定1级；radius=1; bypassWhenSneaking=true | 1 |
| enchadd:arborist | 树艺 | 触发事件: PlayerInteractEvent；核心参数: extraBlocks=2; bypassWhenSneaking=true | 斧 | 附魔台常见；普通随机、普通交易 | 固定1级；extraBlocks=2; bypassWhenSneaking=true | 1 |
| enchadd:trailblazer | 拓径 | 触发事件: PlayerInteractEvent；核心参数: radius=1; bypassWhenSneaking=true | 锹 | 附魔台常见；普通随机、普通交易 | 固定1级；radius=1; bypassWhenSneaking=true | 1 |
| enchadd:furrow | 垄收 | 触发事件: BlockBreakEvent；核心参数: radius=1; bypassWhenSneaking=true; matureOnly=true | 锄 | 附魔台常见；普通随机、普通交易 | 固定1级；radius=1; bypassWhenSneaking=true; matureOnly=true | 1 |
| enchadd:executioner | 处刑者 | 触发事件: EntityDamageByEntityEvent；核心参数: damageMultiplierPerLevel=0.05; maxDamageHpThreshold=0.25 | 近战武器（剑/斧/三叉戟/狼牙棒等） | 宝藏专属；仅战利品；随机权重为 0 | 1-5级；damageMultiplierPerLevel=0.05; maxDamageHpThreshold=0.25 | 0 |
| enchadd:beheading | 斩首 | 触发事件: EntityDeathEvent；核心参数: chanceToDropHeadPerLevel=0.1 | 斧 | 附魔台常见；普通随机、普通交易 | 固定1级；chanceToDropHeadPerLevel=0.1 | 1 |
| enchadd:smelting | 熔炼 | 触发事件: BlockDropItemEvent | 采掘工具（镐/斧/锹/锄等） | 附魔台常见；普通随机、普通交易 | 固定1级 | 1 |
| enchadd:stonewake | 矿醒 | 触发事件: BlockBreakEvent；核心参数: durationSecondsPerLevel=1; hasteAmplifier=0 | 镐 | 附魔台常见；普通随机、普通交易 | 1-3级；durationSecondsPerLevel=1; hasteAmplifier=0 | 1 |
| enchadd:refine | 精研 | 触发事件: BlockDropItemEvent；核心参数: extraDropChancePerLevel=0.15 | 采掘工具（镐/斧/锹/锄等） | 附魔台常见；普通随机、普通交易 | 1-3级；extraDropChancePerLevel=0.15 | 1 |
| enchadd:rebound | 折返 | 触发事件: PlayerItemDamageEvent；核心参数: refundChancePerLevel=0.12 | 采掘工具与耐久物品 | 附魔台常见；普通随机、普通交易 | 1-3级；refundChancePerLevel=0.12 | 1 |
| enchadd:insight | 洞察 | 触发事件: BlockBreakEvent；核心参数: xpBonusPerLevel=0.3 | 采掘工具（镐/斧/锹/锄等） | 附魔台常见；普通随机、普通交易 | 1-3级；xpBonusPerLevel=0.3 | 1 |
| enchadd:airbag | 安全气囊 | 触发事件: EntityDamageEvent；核心参数: damageReductionPerLevel=0.2 | 鞘翅 | 宝藏专属；仅战利品；随机权重为 0 | 1-4级；damageReductionPerLevel=0.2 | 0 |
| enchadd:afterglide | 缓翼 | 触发事件: EntityToggleGlideEvent；核心参数: cooldownTicks=100; slowFallingSecondsPerLevel=2; slowFallingAmplifier=0 | 鞘翅 | 附魔台常见；普通随机、普通交易 | 1-3级；cooldownTicks=100; slowFallingSecondsPerLevel=2; slowFallingAmplifier=0 | 1 |
| enchadd:skim | 掠壁 | 触发事件: EntityDamageEvent；核心参数: flatDamageReductionPerLevel=1.0; maxDamageReduction=3.0 | 鞘翅 | 附魔台常见；普通随机、普通交易 | 1-3级；flatDamageReductionPerLevel=1.0; maxDamageReduction=3.0 | 1 |
| enchadd:homecoming | 归家 | 触发事件: EntityResurrectEvent | 不死图腾 | 宝藏专属；仅战利品；随机权重为 0 | 固定1级 | 0 |
| enchadd:volley | 齐射 | 触发事件: ProjectileLaunchEvent；核心参数: additionalArrowsPerLevel=1; spread=0.5 | 弓 | 宝藏专属；仅战利品；随机权重为 0 | 1-3级；additionalArrowsPerLevel=1; spread=0.5 | 0 |
| enchadd:ward | 守护 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=100; blockSound="minecraft:item.shield.block" | 盾牌 | 宝藏专属；仅战利品；随机权重为 0 | 固定1级；cooldownTicks=100; blockSound="minecraft:item.shield.block" | 0 |
| enchadd:holdfast | 固握 | 触发事件: PlayerShieldDisableEvent；核心参数: cooldownTicks=0; triggerChance=0.18; maxTriggerChance=0.54 | 盾牌 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=0; triggerChance=0.18; maxTriggerChance=0.54 | 1 |
| enchadd:brace | 稳架 | 触发事件: EntityKnockbackEvent；核心参数: knockbackReductionPerLevel=0.15; maxReduction=0.45 | 盾牌 | 附魔台常见；普通随机、普通交易 | 1-3级；knockbackReductionPerLevel=0.15; maxReduction=0.45 | 1 |
| enchadd:pivot | 转守 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=50; speedSecondsPerLevel=1; speedAmplifier=0 | 盾牌 | 附魔台稀有；普通随机、特殊交易 | 1-2级；cooldownTicks=50; speedSecondsPerLevel=1; speedAmplifier=0 | 1 |
| enchadd:momentum | 疾势 | 触发事件: EntityDeathEvent；核心参数: speedSecondsPerLevel=2; speedAmplifier=0 | 剑、斧、三叉戟 | 宝藏专属；仅战利品；随机权重为 0 | 1-3级；speedSecondsPerLevel=2; speedAmplifier=0 | 0 |
| enchadd:cadence | 节律 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=60; bonusDamagePerLevel=1.0; maxBonusDamage=3.5 | 剑、斧、三叉戟 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=60; bonusDamagePerLevel=1.0; maxBonusDamage=3.5 | 1 |
| enchadd:resonance | 共振 | 触发事件: EntityDamageByEntityEvent；核心参数: hitsPerProcBase=5; hitsPerProcReductionPerLevel=1; minHitsPerProc=2; bonusDamagePerLevel=0.9; maxBonusDamage=3.0 | 剑、斧、三叉戟 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；hitsPerProcBase=5; hitsPerProcReductionPerLevel=1; minHitsPerProc=2; bonusDamagePerLevel=0.9; maxBonusDamage=3.0 | 0 |
| enchadd:underdog | 逆势 | 触发事件: EntityDamageByEntityEvent；核心参数: requiredHealthGap=4.0; bonusDamagePerLevel=0.8; maxBonusDamage=2.5 | 剑、斧、三叉戟 | 附魔台稀有；普通随机、特殊交易 | 1-3级；requiredHealthGap=4.0; bonusDamagePerLevel=0.8; maxBonusDamage=2.5 | 1 |
| enchadd:poise | 定势 | 触发事件: EntityDamageByEntityEvent；核心参数: requireOnGround=true; disableWhileSprinting=true; movementThresholdSquared=0.04; bonusDamagePerLevel=0.7; maxBonusDamage=2.2 | 剑、斧、三叉戟 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；requireOnGround=true; disableWhileSprinting=true; movementThresholdSquared=0.04; bonusDamagePerLevel=0.7; maxBonusDamage=2.2 | 0 |
| enchadd:highground | 制高 | 触发事件: EntityDamageByEntityEvent；核心参数: requiredHeightAdvantage=1.25; bonusDamagePerLevel=0.75; maxBonusDamage=2.25 | 剑、斧、三叉戟 | 附魔台稀有；普通随机、特殊交易 | 1-3级；requiredHeightAdvantage=1.25; bonusDamagePerLevel=0.75; maxBonusDamage=2.25 | 1 |
| enchadd:measured | 蓄锋 | 触发事件: EntityDamageByEntityEvent；核心参数: requiredAttackCooldown=0.9; bonusDamagePerLevel=0.8; maxBonusDamage=2.4 | 剑、斧、三叉戟 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；requiredAttackCooldown=0.9; bonusDamagePerLevel=0.8; maxBonusDamage=2.4 | 0 |
| enchadd:rally | 奋起 | 触发事件: EntityDamageByEntityEvent；核心参数: retaliationWindowTicks=60; bonusDamagePerLevel=0.9; maxBonusDamage=2.7 | 胸甲 | 附魔台稀有；普通随机、特殊交易 | 1-3级；retaliationWindowTicks=60; bonusDamagePerLevel=0.9; maxBonusDamage=2.7 | 1 |
| enchadd:cinder | 余烬 | 触发事件: EntityDamageByEntityEvent；核心参数: requiredFireTicks=20; bonusDamagePerLevel=0.7; maxBonusDamage=2.3 | 剑、斧、三叉戟 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；requiredFireTicks=20; bonusDamagePerLevel=0.7; maxBonusDamage=2.3 | 0 |
| enchadd:lodestar | 舵星 | 触发事件: EntityDamageByEntityEvent；核心参数: focusWindowTicks=80; bonusDamagePerLevel=0.75; maxBonusDamage=2.25 | 剑、斧、三叉戟 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；focusWindowTicks=80; bonusDamagePerLevel=0.75; maxBonusDamage=2.25 | 0 |
| enchadd:starwish | 星愿 | 触发事件: PlayerInteractEvent；核心参数: cooldownTicks=1200; nightVisionSeconds=10; luckSeconds=6; lookUpPitchThreshold=-60.0 | 望远镜 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 固定1级；cooldownTicks=1200; nightVisionSeconds=10; luckSeconds=6; lookUpPitchThreshold=-60.0 | 0 |
| enchadd:waysong | 旅歌 | 触发事件: PlayerInteractEvent；核心参数: cooldownTicks=900; radius=8.0; speedSeconds=6; speedAmplifier=0 | 山羊角 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 固定1级；cooldownTicks=900; radius=8.0; speedSeconds=6; speedAmplifier=0 | 0 |
| enchadd:delvesense | 探幽 | 触发事件: PlayerInteractEvent；核心参数: cooldownTicks=600; radius=10.0; glowSeconds=6; nightVisionSeconds=4; maxActivationY=56.0 | 指南针 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 固定1级；cooldownTicks=600; radius=10.0; glowSeconds=6; nightVisionSeconds=4; maxActivationY=56.0 | 0 |
| enchadd:tideshell | 潮息 | 触发事件: PlayerInteractEvent；核心参数: cooldownTicks=700; waterBreathingSeconds=8; dolphinsGraceSeconds=5 | 鹦鹉螺壳 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 固定1级；cooldownTicks=700; waterBreathingSeconds=8; dolphinsGraceSeconds=5 | 0 |
| enchadd:homeward | 归途 | 触发事件: EntityDamageByEntityEvent / EntityDamageEvent；核心参数: cooldownTicks=80; escapeWindowTicks=60; speedSecondsPerLevel=1; speedAmplifier=0; fallDamageReductionPerLevel=0.20; maxFallDamageReduction=0.60 | 护腿 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=80; escapeWindowTicks=60; speedSecondsPerLevel=1; speedAmplifier=0; fallDamageReductionPerLevel=0.20; maxFallDamageReduction=0.60 | 1 |
| enchadd:parry | 借势 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=80; retaliationWindowTicks=60; bonusDamagePerLevel=1.0; maxBonusDamage=2.5 | 盾牌 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=80; retaliationWindowTicks=60; bonusDamagePerLevel=1.0; maxBonusDamage=2.5 | 1 |
| enchadd:initiative | 先机 | 触发事件: EntityDamageByEntityEvent；核心参数: requiredTargetHealthFraction=0.9; bonusDamagePerLevel=0.7; maxBonusDamage=2.1 | 剑、斧、三叉戟 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；requiredTargetHealthFraction=0.9; bonusDamagePerLevel=0.7; maxBonusDamage=2.1 | 0 |
| enchadd:wingclip | 折翼 | 触发事件: EntityDamageByEntityEvent；核心参数: bonusDamagePerLevel=0.75; maxBonusDamage=2.25 | 剑、斧、三叉戟 | 附魔台稀有；普通随机、特殊交易 | 1-3级；bonusDamagePerLevel=0.75; maxBonusDamage=2.25 | 1 |
| enchadd:tracer | 追光 | 触发事件: EntityDamageByEntityEvent；核心参数: bonusDamagePerLevel=0.7; maxBonusDamage=2.1 | 剑、斧、三叉戟 | 附魔台稀有；普通随机、特殊交易 | 1-3级；bonusDamagePerLevel=0.7; maxBonusDamage=2.1 | 1 |
| enchadd:breakguard | 破守 | 触发事件: EntityDamageByEntityEvent；核心参数: bonusDamagePerLevel=0.75; maxBonusDamage=2.25 | 剑、斧、三叉戟 | 附魔台稀有；普通随机、特殊交易 | 1-3级；bonusDamagePerLevel=0.75; maxBonusDamage=2.25 | 1 |
| enchadd:pursuit | 追袭 | 触发事件: EntityDamageByEntityEvent；核心参数: bonusDamagePerLevel=0.7; maxBonusDamage=2.1 | 剑、斧、三叉戟 | 附魔台稀有；普通随机、特殊交易 | 1-3级；bonusDamagePerLevel=0.7; maxBonusDamage=2.1 | 1 |
| enchadd:fortitude | 坚毅 | 触发事件: EntityDamageEvent；核心参数: heartsThresholdPerLevel=2; regenSecondsPerLevel=3; resistanceSecondsPerLevel=2; cooldownTicks=100 | 胸甲 | 宝藏专属；仅战利品；随机权重为 0 | 1-3级；heartsThresholdPerLevel=2; regenSecondsPerLevel=3; resistanceSecondsPerLevel=2; cooldownTicks=100 | 0 |
| enchadd:debilitate | 削弱 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=100; weaknessSecondsPerLevel=2; triggerChance=0.3 | 胸甲 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=100; weaknessSecondsPerLevel=2; triggerChance=0.3 | 1 |
| enchadd:nourish | 滋养 | 触发事件: PlayerItemConsumeEvent；核心参数: absorptionSecondsPerLevel=2; absorptionAmplifier=0; cooldownTicks=100 | 胸甲 | 宝藏专属；仅战利品；随机权重为 0 | 1-3级；absorptionSecondsPerLevel=2; absorptionAmplifier=0; cooldownTicks=100 | 0 |
| enchadd:fleetfoot | 疾行 | 触发事件: PlayerToggleSprintEvent；核心参数: speedSecondsPerLevel=2; speedAmplifier=0; cooldownTicks=60 | 靴子 | 附魔台常见；普通随机、普通交易 | 1-3级；speedSecondsPerLevel=2; speedAmplifier=0; cooldownTicks=60 | 1 |
| enchadd:tenderstep | 轻踏 | 触发事件: EntityChangeBlockEvent；核心参数: protectTurtleEggs=true | 靴子 | 附魔台常见；普通随机、普通交易 | 固定1级；protectTurtleEggs=true | 1 |
| enchadd:shadowstrike | 影袭 | 触发事件: EntityDamageByEntityEvent；核心参数: bonusDamagePerLevel=2.0; cooldownTicks=80 | 剑、斧、三叉戟 | 宝藏专属；仅战利品；随机权重为 0 | 1-3级；bonusDamagePerLevel=2.0; cooldownTicks=80 | 0 |
| enchadd:bulwark | 壁垒 | 触发事件: EntityDamageByEntityEvent；核心参数: resistanceSecondsPerLevel=2; resistanceAmplifier=0; cooldownTicks=80 | 盾牌 | 附魔台稀有；普通随机、特殊交易 | 1-3级；resistanceSecondsPerLevel=2; resistanceAmplifier=0; cooldownTicks=80 | 1 |
| enchadd:purify | 涤净 | 触发事件: PlayerItemConsumeEvent；核心参数: cooldownTicks=100; triggerChance=0.2 | 头盔（含海龟壳） | 附魔台稀有；普通随机、特殊交易 | 1-2级；cooldownTicks=100; triggerChance=0.2 | 1 |
| enchadd:lucidity | 定神 | 触发事件: EntityPotionEffectEvent；核心参数: durationReductionPerLevel=0.25; maxDurationReduction=0.75 | 头盔（含海龟壳） | 附魔台常见；普通随机、普通交易 | 1-3级；durationReductionPerLevel=0.25; maxDurationReduction=0.75 | 1 |
| enchadd:firebreak | 断焰 | 触发事件: EntityCombustEvent / EntityDamageEvent；核心参数: combustionReductionPerLevel=0.20; maxCombustionReduction=0.60; directDamageReductionPerLevel=0.08; maxDirectDamageReduction=0.24 | 胸甲 | 附魔台常见；普通随机、普通交易 | 1-3级；combustionReductionPerLevel=0.20; maxCombustionReduction=0.60; directDamageReductionPerLevel=0.08; maxDirectDamageReduction=0.24 | 1 |
| enchadd:frostbrand | 霜刃 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=40; slowSecondsPerLevel=2; slowAmplifier=0; triggerChance=0.2 | 剑、斧 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；cooldownTicks=40; slowSecondsPerLevel=2; slowAmplifier=0; triggerChance=0.2 | 0 |
| enchadd:dispel | 驱散 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=100; triggerChance=0.15 | 剑、斧 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；cooldownTicks=100; triggerChance=0.15 | 0 |
| enchadd:hunters_mark | 猎印 | 触发事件: ProjectileLaunchEvent / EntityDamageByEntityEvent；核心参数: cooldownTicks=60; markSecondsPerLevel=2; triggerChance=0.25 | 弓、弩 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=60; markSecondsPerLevel=2; triggerChance=0.25 | 1 |
| enchadd:undertow | 回涡 | 触发事件: ProjectileLaunchEvent / EntityDamageByEntityEvent；核心参数: cooldownTicks=80; triggerChance=0.25; pullStrengthBase=0.2 | 三叉戟 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；cooldownTicks=80; triggerChance=0.25; pullStrengthBase=0.2 | 0 |
| enchadd:ricochet | 弹返 | 触发事件: ProjectileLaunchEvent / EntityDamageByEntityEvent；核心参数: cooldownTicks=100; triggerChance=0.2; speedScale=0.7; radius=6.0 | 弓、弩 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-2级；cooldownTicks=100; triggerChance=0.2; speedScale=0.7; radius=6.0 | 0 |
| enchadd:clairvoyance | 明视 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=100; revealSecondsPerLevel=2; triggerChance=0.3 | 头盔（含海龟壳） | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=100; revealSecondsPerLevel=2; triggerChance=0.3 | 1 |
| enchadd:obscure | 蔽目 | 触发事件: ProjectileLaunchEvent / EntityDamageByEntityEvent；核心参数: cooldownTicks=120; triggerChance=0.15; blindSecondsPerLevel=2 | 弩 | 附魔台稀有；普通随机、特殊交易 | 1-2级；cooldownTicks=120; triggerChance=0.15; blindSecondsPerLevel=2 | 1 |
| enchadd:riposte | 回击 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=100; triggerChance=0.25; weaknessSecondsPerLevel=2 | 盾牌 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；cooldownTicks=100; triggerChance=0.25; weaknessSecondsPerLevel=2 | 0 |
| enchadd:tremor | 震荡 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=80; slowSecondsPerLevel=2; triggerChance=0.2; radiusPerLevel=1.5 | 狼牙棒 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；cooldownTicks=80; slowSecondsPerLevel=2; triggerChance=0.2; radiusPerLevel=1.5 | 0 |
| enchadd:meteor | 坠星 | 触发事件: EntityDamageByEntityEvent；核心参数: requiredFallDistance=1.5; bonusDamagePerLevel=0.9; maxBonusDamage=2.7 | 狼牙棒 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；requiredFallDistance=1.5; bonusDamagePerLevel=0.9; maxBonusDamage=2.7 | 0 |
| enchadd:updraft | 借风 | 触发事件: EntityDamageByEntityEvent；核心参数: slowFallingSecondsPerLevel=1; slowFallingAmplifier=0 | 狼牙棒 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；slowFallingSecondsPerLevel=1; slowFallingAmplifier=0 | 0 |
| enchadd:overwhelm | 镇岳 | 触发事件: EntityDamageByEntityEvent；核心参数: weaknessSecondsPerLevel=1; weaknessAmplifier=0 | 狼牙棒 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-2级；weaknessSecondsPerLevel=1; weaknessAmplifier=0 | 0 |
| enchadd:hemorrhage | 血蚀 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=60; witherSecondsPerLevel=2; witherAmplifier=0; triggerChance=0.15 | 剑、斧 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；cooldownTicks=60; witherSecondsPerLevel=2; witherAmplifier=0; triggerChance=0.15 | 0 |
| enchadd:mortal_wound | 致伤 | 触发事件: ProjectileLaunchEvent / EntityDamageByEntityEvent / EntityRegainHealthEvent；核心参数: cooldownTicks=80; antiHealSecondsPerLevel=3; antiHealScale=0.5; triggerChance=0.2 | 弓、弩 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；cooldownTicks=80; antiHealSecondsPerLevel=3; antiHealScale=0.5; triggerChance=0.2 | 0 |
| enchadd:decapitate | 断首 | 触发事件: EntityDeathEvent；核心参数: chancePerLevel=0.1 | 剑、斧 | 宝藏专属；仅战利品；随机权重为 0 | 1-3级；chancePerLevel=0.1 | 0 |
| enchadd:immolate | 焦灼 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=60; fireSecondsPerLevel=1; triggerChance=0.2 | 剑、斧 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；cooldownTicks=60; fireSecondsPerLevel=1; triggerChance=0.2 | 0 |
| enchadd:steadfast | 稳步 | 触发事件: EntityKnockbackEvent；核心参数: cooldownTicks=80; reductionPerLevel=0.15; triggerChance=0.3 | 靴子 | 附魔台常见；普通随机、普通交易 | 1-3级；cooldownTicks=80; reductionPerLevel=0.15; triggerChance=0.3 | 1 |
| enchadd:quell | 抑魔 | 触发事件: EntityDamageEvent；核心参数: cooldownTicks=80; reductionPerLevel=0.2; triggerChance=0.3 | 胸甲 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=80; reductionPerLevel=0.2; triggerChance=0.3 | 1 |
| enchadd:evasion | 闪避 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=100; triggerChance=0.15 | 靴子 | 附魔台常见；普通随机、普通交易 | 1-3级；cooldownTicks=100; triggerChance=0.15 | 1 |
| enchadd:shroud | 潜匿 | 触发事件: EntityTargetLivingEntityEvent；核心参数: cooldownTicks=160; triggerChance=0.25; maxTriggerChance=0.6 | 护腿 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=160; triggerChance=0.25; maxTriggerChance=0.6 | 1 |
| enchadd:bind | 束缚 | 触发事件: ProjectileLaunchEvent / EntityDamageByEntityEvent；核心参数: cooldownTicks=80; slowSecondsPerLevel=2; triggerChance=0.25 | 弓、弩 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=80; slowSecondsPerLevel=2; triggerChance=0.25 | 1 |
| enchadd:last_stand | 绝境 | 触发事件: EntityDamageEvent；核心参数: cooldownTicks=2400; triggerChance=0.15; maxTriggerChance=0.35 | 胸甲 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-2级；cooldownTicks=2400; triggerChance=0.15; maxTriggerChance=0.35 | 0 |
| enchadd:farshot | 远袭 | 触发事件: ProjectileLaunchEvent / EntityDamageByEntityEvent；核心参数: cooldownTicks=100; triggerChance=1.0; maxTriggerChance=1.0; bonusDamagePerLevel=0.18; minDistance=12.0; maxDistance=40.0 | 弓、弩 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=100; triggerChance=1.0; maxTriggerChance=1.0; bonusDamagePerLevel=0.18; minDistance=12.0; maxDistance=40.0 | 1 |
| enchadd:flare | 标焰 | 触发事件: ProjectileLaunchEvent / EntityDamageByEntityEvent；核心参数: cooldownTicks=100; triggerChance=0.25; maxTriggerChance=0.6; glowSecondsPerLevel=4 | 弩 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=100; triggerChance=0.25; maxTriggerChance=0.6; glowSecondsPerLevel=4 | 1 |
| enchadd:trawler | 拖网 | 触发事件: PlayerFishEvent；核心参数: cooldownTicks=80; triggerChance=0.3; maxTriggerChance=0.7; extraItemsPerLevel=1 | 钓鱼竿 | 附魔台常见；普通随机、普通交易 | 1-3级；cooldownTicks=80; triggerChance=0.3; maxTriggerChance=0.7; extraItemsPerLevel=1 | 1 |
| enchadd:freshcatch | 鲜获 | 触发事件: PlayerFishEvent；核心参数: foodLevelPerLevel=1; saturationPerLevel=0.5 | 钓鱼竿 | 附魔台常见；普通随机、普通交易 | 1-2级；foodLevelPerLevel=1; saturationPerLevel=0.5 | 1 |
| enchadd:wingguard | 羽护 | 触发事件: EntityDamageEvent；核心参数: cooldownTicks=1200; triggerChance=0.45; maxTriggerChance=0.9; safeSecondsPerLevel=4 | 鞘翅 | 宝藏专属；仅战利品；随机权重为 0 | 1-2级；cooldownTicks=1200; triggerChance=0.45; maxTriggerChance=0.9; safeSecondsPerLevel=4 | 0 |
| enchadd:barrier | 屏障 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=200; triggerChance=0.3; maxTriggerChance=0.6; knockbackRadiusPerLevel=2.0 | 盾牌 | 附魔台常见；普通随机、普通交易 | 1-2级；cooldownTicks=200; triggerChance=0.3; maxTriggerChance=0.6; knockbackRadiusPerLevel=2.0 | 1 |
| enchadd:tide_runner | 潮行 | 触发事件: PlayerMoveEvent；核心参数: cooldownTicks=200; graceTicksPerLevel=60; speedAmplifierPerLevel=0.3 | 靴子 | 附魔台常见；普通随机、普通交易 | 1-3级；cooldownTicks=200; graceTicksPerLevel=60; speedAmplifierPerLevel=0.3 | 1 |
| enchadd:sidestep | 侧闪 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=160; triggerChance=0.25; maxTriggerChance=0.65; damageReductionPerLevel=0.12; speedSecondsPerLevel=2 | 护腿 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=160; triggerChance=0.25; maxTriggerChance=0.65; damageReductionPerLevel=0.12; speedSecondsPerLevel=2 | 1 |
| enchadd:sunder | 碎甲 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=80; triggerChance=0.25; maxTriggerChance=0.65; bonusPerArmorPointPerLevel=0.01; maxBonusMultiplier=0.5 | 斧 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=80; triggerChance=0.25; maxTriggerChance=0.65; bonusPerArmorPointPerLevel=0.01; maxBonusMultiplier=0.5 | 1 |
| enchadd:steady_aim | 定准 | 触发事件: ProjectileLaunchEvent / EntityDamageByEntityEvent；核心参数: cooldownTicks=100; triggerChance=0.3; maxTriggerChance=0.6; bonusDamagePerLevel=0.20 | 弓、弩 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=100; triggerChance=0.3; maxTriggerChance=0.6; bonusDamagePerLevel=0.20 | 1 |
| enchadd:stillness | 静止 | 触发事件: ProjectileLaunchEvent / EntityDamageByEntityEvent；核心参数: cooldownTicks=80; triggerChance=0.25; maxTriggerChance=0.6; bonusDamagePerLevel=0.18; movementThreshold=0.05 | 弓、弩 | 附魔台稀有；普通随机、特殊交易 | 1-3级；cooldownTicks=80; triggerChance=0.25; maxTriggerChance=0.6; bonusDamagePerLevel=0.18; movementThreshold=0.05 | 1 |
| enchadd:panic_curse | 惊惧 | 触发事件: EntityDamageEvent；核心参数: panicChancePerLevel=0.025 | 全部护甲 | 诅咒宝藏；诅咒池；随机权重为 0 | 固定1级；panicChancePerLevel=0.025 | 0 |
| enchadd:gluttony_curse | 饕餮诅咒 | 触发事件: EnchantItemEvent / PrepareAnvilEvent / PrepareSmithingEvent / PrepareGrindstoneEvent / InventoryClickEvent / InventoryOpenEvent / PlayerJoinEvent / EntityPickupItemEvent | 几乎全部可附魔装备与工具（武器/工具/护甲/弓/弩/三叉戟/盾/鞘翅/钓鱼竿/剪刀） | 诅咒宝藏；诅咒池；随机权重为 0 | 固定1级 | 0 |
| enchadd:vampirism_curse | 嗜血 | 触发事件: PlayerJoinEvent / PlayerQuitEvent / PlayerRespawnEvent / PlayerItemHeldEvent / PlayerSwapHandItemsEvent / InventoryClickEvent | 全部护甲 | 诅咒宝藏；诅咒池；随机权重为 0 | 固定1级 | 0 |
| enchadd:insomnia_curse | 失眠 | 触发事件: PlayerDeepSleepEvent | 全部护甲 | 诅咒宝藏；诅咒池；随机权重为 0 | 固定1级 | 0 |
| enchadd:greed_curse | 贪婪诅咒 | 触发事件: EntityDeathEvent / EntityDamageEvent；核心参数: xpBonusPerLevel=0.3; maxXpMultiplier=3.0; vulnerabilityPerLevel=0.25; maxVulnerabilityMultiplier=1.0; vulnerabilitySecondsPerLevel=6 | 近战武器（剑/斧/三叉戟/狼牙棒等） | 诅咒宝藏；诅咒池；随机权重为 0 | 1-3级；xpBonusPerLevel=0.3; maxXpMultiplier=3.0; vulnerabilityPerLevel=0.25; maxVulnerabilityMultiplier=1.0; vulnerabilitySecondsPerLevel=6 | 0 |
| enchadd:rashness_curse | 躁进诅咒 | 触发事件: EntityDamageByEntityEvent；核心参数: requiredAttackCooldown=0.85; selfDamagePerLevel=0.5; maxSelfDamage=1.5 | 近战武器（剑/斧/三叉戟/狼牙棒等） | 诅咒宝藏；诅咒池；随机权重为 0 | 1-3级；requiredAttackCooldown=0.85; selfDamagePerLevel=0.5; maxSelfDamage=1.5 | 0 |
| enchadd:retching_curse | 呕吐诅咒 | 触发事件: FoodLevelChangeEvent；核心参数: foodGainReductionPerLevel=1; maxFoodGainReduction=3; nauseaSecondsPerLevel=2; nauseaAmplifier=0 | 头盔（含海龟壳） | 诅咒宝藏；诅咒池；随机权重为 0 | 1-3级；foodGainReductionPerLevel=1; maxFoodGainReduction=3; nauseaSecondsPerLevel=2; nauseaAmplifier=0 | 0 |
| enchadd:thirst_curse | 饥渴诅咒 | 触发事件: EntityDamageByEntityEvent / EntityRegainHealthEvent / FoodLevelChangeEvent；核心参数: combatWindowTicks=160; regenReductionPerLevel=0.3; extraHungerLossPerLevel=1 | 胸甲 | 诅咒宝藏；诅咒池；随机权重为 0 | 1-3级；combatWindowTicks=160; regenReductionPerLevel=0.3; extraHungerLossPerLevel=1 | 0 |
| enchadd:fragility_curse | 脆弱诅咒 | 触发事件: PlayerItemDamageEvent；核心参数: extraDurabilityPerLevel=0.5; maxDurabilityMultiplier=3.0 | 护甲、采掘工具与其他耐久物品 | 诅咒宝藏；诅咒池；随机权重为 0 | 1-3级；extraDurabilityPerLevel=0.5; maxDurabilityMultiplier=3.0 | 0 |
| enchadd:misfortune_curse | 厄运诅咒 | 触发事件: EntityDeathEvent；核心参数: xpPenaltyPerLevel=0.25; maxXpPenalty=0.9 | 武器与工具（近战武器 + 采掘工具） | 诅咒宝藏；诅咒池；随机权重为 0 | 1-3级；xpPenaltyPerLevel=0.25; maxXpPenalty=0.9 | 0 |
| enchadd:lethargy_curse | 惰性诅咒 | 触发事件: PlayerToggleSprintEvent；核心参数: slowSecondsPerLevel=2; slowAmplifier=0; cooldownTicks=60 | 靴子 | 诅咒宝藏；诅咒池；随机权重为 0 | 1-3级；slowSecondsPerLevel=2; slowAmplifier=0; cooldownTicks=60 | 0 |
| enchadd:gravitation_curse | 沉坠诅咒 | 触发事件: EntityDamageEvent；核心参数: extraFallDamagePerLevel=0.35; maxFallDamageMultiplier=2.0 | 靴子 | 诅咒宝藏；诅咒池；随机权重为 0 | 1-3级；extraFallDamagePerLevel=0.35; maxFallDamageMultiplier=2.0 | 0 |
| enchadd:brittle_curse | 脆骨诅咒 | 触发事件: 未在目录中标出；核心参数: extraMultiplierPerLevel=0.25; maxExtraMultiplier=1.0 | 护腿 | 诅咒宝藏；诅咒池；随机权重为 0 | 1-3级；extraMultiplierPerLevel=0.25; maxExtraMultiplier=1.0 | 0 |
| enchadd:backfire_curse | 反噬诅咒 | 触发事件: EntityDamageByEntityEvent；核心参数: cooldownTicks=100; triggerChancePerLevel=0.25; maxTriggerChance=0.6; selfDamageMultiplier=0.5 | 近战武器（剑/斧/三叉戟/狼牙棒等） | 诅咒宝藏；诅咒池；随机权重为 0 | 1-3级；cooldownTicks=100; triggerChancePerLevel=0.25; maxTriggerChance=0.6; selfDamageMultiplier=0.5 | 0 |
| enchadd:shatter_curse | 崩裂诅咒 | 触发事件: PlayerItemDamageEvent；核心参数: extraDamagePerLevel=1; triggerChancePerLevel=0.3; maxTriggerChance=0.8 | 武器与工具（近战武器 + 采掘工具） | 诅咒宝藏；诅咒池；随机权重为 0 | 1-3级；extraDamagePerLevel=1; triggerChancePerLevel=0.3; maxTriggerChance=0.8 | 0 |

## 2.1.0 新增附魔

| Key | 中文名 | 功能/触发 | 适用物品 | 获取方式 | 等级/核心参数 | 当前权重 |
| --- | --- | --- | --- | --- | --- | ---: |

## 使用命令

```text
/enchadd list
/enchadd info <附魔名>
/enchadd find <关键词>
/enchadd balance
```

功能描述和数值以当前发布包源码、服务器生成配置和运行时安全上限为准。

## 2.1.0 新增附魔

| Key | 中文名 | 功能/触发 | 适用物品 | 获取方式 | 等级/核心参数 | 当前权重 |
| --- | --- | --- | --- | --- | --- | ---: |
| enchadd:lancer | 冲锋 | 玩家冲刺时的直接矛攻击 | 矛、三叉戟 | 附魔台稀有；普通随机、特殊交易 | 1-3级；每级伤害加成约 0.08，最高约 0.24；冷却 24 tick | 1 |
| enchadd:reach | 长锋 | 直接矛攻击距离超过 3.5 格后获得距离缩放伤害 | 矛、三叉戟 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；3.5-7 格线性缩放；最高约 0.18；冷却 18 tick | 0 |
| enchadd:skewer | 穿刺 | 命中后概率施加短时间缓慢 | 矛、三叉戟 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；触发概率按等级增长并封顶；缓慢最多 40 tick；冷却 60 tick | 0 |
| enchadd:counterthrust | 逆刺 | 潜行持矛时降低直接近战伤害 | 矛、三叉戟 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；每级减伤约 0.06，最高约 0.18；冷却 30 tick | 0 |
| enchadd:arrowguard | 御矢 | 降低投射物伤害 | 护甲 | 附魔台稀有；普通随机、特殊交易 | 1-3级；每级减伤约 0.07，最高约 0.21 | 1 |
| enchadd:blastguard | 御爆 | 降低方块爆炸和实体爆炸伤害 | 护甲 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；每级减伤约 0.08，最高约 0.24 | 0 |
| enchadd:fireguard | 御焰 | 降低火焰、岩浆、持续燃烧和热地面伤害 | 护甲 | 附魔台稀有；普通随机、特殊交易 | 1-3级；每级减伤约 0.08，最高约 0.24 | 1 |
| enchadd:featherstep | 羽步 | 降低摔落伤害 | 靴子 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；每级减伤约 0.12，最高约 0.36 | 0 |
| enchadd:frostguard | 霜卫 | 降低冻结伤害 | 护甲 | 宝藏稀有；战利品、特殊交易；随机权重为 0 | 1-3级；每级减伤约 0.10，最高约 0.30 | 0 |

## 使用命令

```text
/enchadd list
/enchadd info <附魔名>
/enchadd find <关键词>
/enchadd balance
```

功能描述和数值以当前发布包源码、服务器生成配置和运行时安全上限为准。
