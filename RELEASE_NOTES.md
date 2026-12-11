# Release Notes — needs of nature 1.6.2-r1 for Minecraft 1.20.1 Forge

## 作者

- **原作者：L1Z0**（原版 *NeedsOfNature* 1.3.1 / *Animation Director* 1.3.1）
- **1.20.1 移植与中文化：feidi16**
- **原始发布页：Minecraft Needs of Nature**

> 本仓库为非官方移植，不代表原作者。使用与再分发请遵守原发布页许可、平台规则及当地法律。

> **不保证任何稳定性。** 本移植全部代码由 **AI 生成（0 人工编写）**，请务必备份存档。

---

## 下载内容

| 文件 | 必要性 | 说明 |
|---|---|---|
| `mods/needsofnature-1.6.2-r1+1.20.1-all.jar` | **必需** | 主模组（内嵌 MixinExtras） |
| `mods/geckolib-forge-1.20.1-4.8.6.jar` | **必需** | 动画框架（缺失无法启动） |
| `mods/curios-forge-5.14.1+1.20.1.jar` | **可选** | 饰品槽 API；缺失时仅饰品物品/配方不可用 |
| `needsofnature/needs_of_nature_default_packv1.6.2-1.20.1.zip` | **必需** | 模型 / 贴图 / 动画定义 / 饰品定义 |

## 环境要求

- Minecraft **1.20.1**
- Forge **47.3.0+**（实测 47.4.29）
- Java **17**

## 安装

```
.minecraft/
├── mods/
│   ├── needsofnature-1.6.2-r1+1.20.1-all.jar
│   ├── geckolib-forge-1.20.1-4.8.6.jar
│   └── curios-forge-5.14.1+1.20.1.jar        (可选)
└── needsofnature/
    └── needs_of_nature_default_packv1.6.2-1.20.1.zip
```

数据包必须放在 `needsofnature/` 目录（模组的「外部包」机制会自动注入资源包与数据包），
**不要**放进 `resourcepacks/`。

启动参数：**无需任何 JVM 参数**（生物动画默认开启）。

## 本版修复的关键问题

- **生物动画期间部件隐形** — GeckoLib 4.8.6 的 `renderRecursively` 由 11 参数改为 14 参数，
  原覆盖签名失效导致整套自定义渲染管线未执行
- **动画期间模型跟随视角旋转** — 改为动画开局冻结朝向快照，双方朝向不随视角变化
- **玩家双模型** — 禁用发光层整身重绘
- **界面文字/滚动条/裁剪错位** — 修正列表布局与文字绘制坐标
- **25 个配方 + 1 个成就解析失败** — 修复 1.21 配方格式转换器的路径判断（`recipes/`）

完整列表见 `CHANGELOG.md`。

## 服务器部署

服务端需要同样的 jar 与 `needsofnature/` 目录，并建议在
`config/needsofnature.json` 中设置：

```json
{
  "playerRequestMinEnergy": 0,
  "forceVanillaEntityTextures": true
}
```

## 已知问题

- **不保证稳定性**：移植代码全部由 AI 生成，未经完整回归测试
- 约 270 条配置界面文本未翻译（上游原版缺失）
- `copper_nugget` 在 1.20.1 不存在，相关配方改用铜锭
- CEM 特征层（`*.jem`）未启用，避免与 ETF 冲突
- 未安装 Curios 时饰品相关功能不可用（预期行为）
- 不支持 NeoForge / Fabric / 1.21.x
