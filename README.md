[README.md](https://github.com/user-attachments/files/36238741/README.md)
# needs of nature — Minecraft 1.20.1 Forge 移植版

## 作者

- **原作者：L1Z0**（原版 *NeedsOfNature* 1.3.1 / *Animation Director* 1.3.1）
- **1.20.1 移植与中文化：feidi16**

> 本仓库为非官方移植，不代表原作者。使用与再分发请遵守原发布页许可、平台规则及当地法律。
> 
**内容提示**
本项目及默认内容涉及成人向玩法。仅应在符合法律、平台规则、服务器规则且所有参与者明确同意的环境中使用。
> 
> [!WARNING]
> **不保证任何稳定性。** 本移植的代码与改动由 **AI 生成（0 人工编写，甚至包括这个readme）**，未经过完整的回归测试，可能存在未发现的问题。
> 近乎百分百确认初次加入整合包时会导致不可玩的问题，请自行适配
> 使用前请务必备份存档与世界。

[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-green.svg)](https://minecraft.net)
[![Forge](https://img.shields.io/badge/Forge-47.3.0%2B-orange.svg)](https://files.minecraftforge.net)
[![Java](https://img.shields.io/badge/Java-17-blue.svg)](https://adoptium.net)
[![Build](https://img.shields.io/badge/build-b186-lightgrey.svg)]()
[![AI](https://img.shields.io/badge/made%20by-AI-red.svg)]()

---

## 简介

把 **needs of nature 1.6.2-r1**（原版面向 Minecraft 1.21.1 NeoForge）移植到 **Minecraft 1.20.1 Forge**。

移植采用**原生代码移植**路线：不是简单改元数据，而是逐处适配 1.20.1 与 1.21.x 的 API 差异
（渲染管线、注册表、数据包格式、GUI 列表控件、配方/成就格式等）。

## 功能状态

| 功能 | 状态 |
|---|---|
| 玩家 ↔ 生物 交互动画 | ✅ |
| 玩家 ↔ 玩家 交互动画（联机） | ✅ 含选择列表 + 对方同意界面 |
| 生物 GeckoLib 模型与动画 | ✅ |
| 动画期间朝向冻结（转视角不改变姿势） | ✅ |
| 饰品物品与配方 | ✅ 需可选依赖 Curios |
| 中文界面/配置文本 | ✅ 1377 条 |
| 命令系统 | ✅ `/needsofnature ...` |
| CEM 特征层（`*.jem`） | ❌ 已移除，避免与 ETF 冲突 |

## 环境要求与依赖

| 项目 | 版本 | 必要性 |
|---|---|---|
| Minecraft | 1.20.1 | **必需** |
| Forge | 47.3.0 及以上（实测 47.4.29） | **必需** |
| Java | 17 | **必需** |
| `needsofnature-1.6.2-r1+1.20.1-all.jar` | 本发布 | **必需** |
| `needsofnature_default_pack*.zip` | 本发布 | **必需**（模型/贴图/动画定义） |
| GeckoLib | **4.8.6**（Forge 1.20.1） | **必需**（缺失则模组无法加载） |
| Curios | **5.14.1+1.20.1** | **可选**（缺失时饰品槽与饰品物品不注册，对应配方不可用，其余功能正常） |

> 没有 GeckoLib 无法启动；没有 Curios 只是饰品相关内容缺失，不影响交互动画。

## 安装

### 客户端 / 单人

1. 安装 Forge 1.20.1
2. 把必需的 jar 放进 `.minecraft/mods/`
3. 把 `needsofnature/` 整个文件夹放进 `.minecraft/`（与 `mods` 同级）

```
.minecraft/
├── mods/
│   ├── needsofnature-1.6.2-r1+1.20.1-all.jar   ← 必需
│   ├── geckolib-forge-1.20.1-4.8.6.jar         ← 必需
│   └── curios-forge-5.14.1+1.20.1.jar          ← 可选
└── needsofnature/
    └── needs_of_nature_default_packv1.6.2-1.20.1.zip
```

> 数据包放在 `needsofnature/` 目录是模组的「外部包」机制，会自动同时作为
> 资源包（模型/贴图）与数据包（动画定义/饰品定义）注入，**不需要**放进 `resourcepacks/`。

### 服务器

1. Forge 1.20.1 服务端
2. `mods/` 放同样的 jar（Curios 可选但建议装，保持与客户端一致）
3. `needsofnature/` 放数据包 zip
4. 建议复制一份到 `world/datapacks/`（部分环境需要显式启用）
5. `config/needsofnature.json` 建议：

```json
{
  "playerRequestMinEnergy": 0,
  "forceVanillaEntityTextures": true
}
```

- `playerRequestMinEnergy: 0` — 否则发起交互的双方都要攒够能量
- `forceVanillaEntityTextures: true` — 避免 ETF 等材质包替换生物皮肤导致贴图错位

6. 启动参数：**无需任何 JVM 参数**

## 操作

| 操作 | 说明 |
|---|---|
| 对准目标按 `X` | 发起交互，弹出动画选择列表 |
| 选择动画 | 与玩家交互时，对方会收到同意界面 |
| 动画期间转视角 | 双方朝向固定在开局方向，不会跟随视角 |
| `/needsofnature energy get` | 查看能量 |
| `/needsofnature energy add <值>` | 增加能量（需要 OP） |
| `/needsofnature getplayerinfo` | 查看玩家状态 |

## 可选启动参数

| 参数 | 默认 | 说明 |
|---|---|---|
| `-Dnon.mob_gecko=false` | 生物动画开启 | 关闭生物 GeckoLib 渲染，退回原版模型 |
| `-Dnon.trace=true` | 关闭 | 输出完整诊断日志（问题排查用） |
| `-Dnon.enable_d_culling=true` | 关闭 | 恢复上游的 D 几何裁剪 |
| `-Dnon.respect_hide_children=true` | 关闭 | 恢复上游的子树截断行为 |

## 从源码构建

```bash
cd non-forge-1.20.1
# 依赖 jar 放到 libs/：
#   libs/geckolib-forge-1.20.1-4.8.6.jar
#   libs/mclib-20.jar
./gradlew build          # Windows: gradlew.bat build
# 产物：build/libs/needsofnature-1.6.2-r1+1.20.1-all.jar
```

> 只有带 `-all` 后缀的 jar 可用，它内嵌了 MixinExtras。

## 已知问题

- **不保证稳定性**：全部移植代码由 AI 生成，未经完整回归测试
- 约 270 条配置界面文本未翻译（原版上游本身缺少这部分中文）
- 原版 1.21 的 `copper_nugget` 在 1.20.1 不存在，相关配方已改用铜锭
- 数据包的版本覆盖层（`pre_1_21_5`）已展平，CEM 特征层（`*.jem`）已移除
- 未安装 Curios 时饰品物品不会注册，相关配方不可用（属预期行为）
- 不支持 NeoForge / Fabric / 1.21.x

## 移植改动概要

- **GeckoLib 4.8.6 渲染管线适配**：`renderRecursively` 由 11 参数改为 14 参数签名，
  修复此前自定义渲染管线失效导致的生物部件隐形
- **朝向系统**：改为动画开局快照冻结（原先跟随实体实时 yaw，导致动画期间跟随视角旋转）
- **双模型**：禁用发光层的整身重绘，消除玩家影子模型
- **GUI**：修复列表文字全绘制在 x=0、内容裁剪、滚动条位置
- **数据包**：版本覆盖层展平、`pack_format 15`、配方/成就 1.21 格式转换
- **配方转换器**：修复路径判断（`recipe/` → 兼容 `recipes/`），使 25 个配方正常加载
- **中文**：补充 49 条缺失键（共 1377）

详见 [CHANGELOG.md](CHANGELOG.md)。

## 致谢

- **L1Z0** — 原版 *NeedsOfNature* / *Animation Director* 作者
- **needs of nature 的动画作者**（Incarnadine、ChristmasPuffin、PercePerceiver 等）— 原始动画资源
- **GeckoLib** — 动画框架
- **Curios** — 饰品槽 API

## 免责声明

本仓库为非官方移植，不代表原作者。使用与再分发请遵守原发布页许可、平台规则及当地法律。

本移植的代码与改动由 AI 生成，按「现状」提供，不附带任何担保，**不保证任何稳定性**；
存档损坏、服务器异常、与其他模组冲突等问题由使用者自行承担，请务必备份。
