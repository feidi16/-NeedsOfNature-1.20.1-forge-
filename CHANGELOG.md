# Changelog

本项目遵循语义化版本；构建号 `bNNN` 为移植迭代序号。

## [1.6.2-r1+1.20.1-forge / b186] — 2026-12-12

首个公开可用的 1.20.1 Forge 移植版。

### Added
- 玩家 ↔ 玩家 交互动画（联机）：动画选择列表、对方同意界面、双端同步播放
- `/needsofnature` 命令体系：`energy get/set/add`、`pregnancy`、`skin`、`getplayerinfo`
- 补齐 49 条中文翻译（累计 1377 条）
- 运行时配方格式转换器支持 1.20.1 的 `recipes/` 目录（原仅匹配 1.21 的 `recipe/`）

### Fixed
- **生物动画期间部件隐形**：GeckoLib 4.8.6 的 `renderRecursively` 为 14 参数
  （`red/green/blue/alpha`），原 11 参数覆盖无效导致整套自定义渲染管线成为死代码
- **动画期间模型跟随视角旋转**：改为动画开局时冻结每个参与者的朝向快照，
  不再读取实体实时 yaw
- **玩家双模型**：禁用 `LivingEntityRenderer` 发光层的整身重绘
- **GUI 文字全部绘制在 x=0**：`NonSelectionMarqueeText.draw` 三元表达式错误
- **列表内容被裁剪 / 滚动条位置错误**：`setX` 同步 `x1`，`getScrollbarPosition()`
  改为 `rowLeft + rowWidth + 4`
- **25 个配方与 1 个成就解析失败**：1.21 ingredient 格式未转换、
  `#tag` 写法被误转、`copper_nugget` 在 1.20.1 不存在
- **渲染去重按 tick 判断**导致每 tick 只绘制 1/3 帧（闪烁），改为按渲染帧号
- **生物纹理叠加骨骼**的基础渲染缺失，恢复基础贴图后叠加特征纹理
- 若干 1.20.1 API 差异：`AbstractSelectionList` 无 `renderListItems`/`getX`、
  无 `gui` 图集、`PotionUtils`/`PlayerSkin`/`finalizeSpawn`/`changeDimension` 签名、
  `recipes/`、`advancements/` 复数目录、`result.item` / `icon.item`

### Changed
- **生物 GeckoLib 渲染默认开启**（无需 `-Dnon.mob_gecko=true`；
  写 `=false` 可退回原版模型）
- 诊断日志默认收敛：`gecko-render` / `bone-uv` / `leg-bone` / `bone-skip` 各限 20 行，
  骨架转储仅在 `-Dnon.trace=true` 输出
- 数据包 `pre_1_21_5` 版本层展平为顶层，`pack_format` 改为 15，移除全部 CEM `.jem`
- 依赖升级：GeckoLib 4.2.3 → **4.8.6**，新增 Curios **5.14.1** 支持

### Known Issues
- 约 270 条配置界面文本未翻译（上游原版缺失）
- `copper_nugget` 相关配方改用铜锭替代
- CEM 特征层（`*.jem`）未启用，避免与 Entity Texture Features 冲突
- 不支持 NeoForge / Fabric / 1.21.x

## [1.6.2-r1+1.21.1-neoforge]
上游原始版本，未包含在本仓库中。
