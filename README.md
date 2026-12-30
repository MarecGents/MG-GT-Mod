# MG-GT-Mod

**MG General Trader Mod** — 通用自定义商人框架（独立发布版）

[![SPT Version](https://img.shields.io/badge/SPT-5.0.x-blue)](https://dev.sp-tarkov.com/)
[![MG-GT-Mod Release](https://img.shields.io/badge/MGGTMod-Latest-green)](https://github.com/MarecGents/MG-GT-Mod/releases/latest)
[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey)](LICENSE)

---

## 📥 下载渠道

本仓库为 **MG-GT-Mod（MGGTMod）** 在 GitHub 的官方发布与下载渠道，仅提供整合后的 Mod 发行包，不包含源代码。

源代码、开发文档与更新日志已统一迁移至 **[MGModSeries-CSharp](https://github.com/MarecGents/MGModSeries-CSharp)**，其中 `MGGTMod/` 为服务端项目、`MGModClient/` 为客户端插件项目。

### 发布包组成

| 组件 | 来源 | 技术栈 | 职责 |
|------|------|--------|------|
| MGGTMod | [MGModSeries-CSharp](https://github.com/MarecGents/MGModSeries-CSharp) | C# (.NET 10.0) | 服务端通用自定义商人框架 |
| MGModClient | [MGModSeries-CSharp](https://github.com/MarecGents/MGModSeries-CSharp) | C# / BepInEx 6 IL2CPP | 自定义弹挂布局注入等客户端功能 |

> **仓库状态**：原 C# 子仓库 [MG-GT-Mod-CSharp](https://github.com/MarecGents/MG-GT-Mod-CSharp)、[MG-Mod-CSharp](https://github.com/MarecGents/MG-Mod-CSharp)、[MGModEditor](https://github.com/MarecGents/MGModEditor) 已归档，不再单独维护；相关源码已统一迁入 `MGModSeries-CSharp`。
>
> 当前最新发布包的具体版本与兼容的 SPT 小版本，请以 [Releases](https://github.com/MarecGents/MG-GT-Mod/releases/latest) 说明为准。

---

## 🎮 功能概览

MGGTMod 是一款面向 **SPT**（Single Player TKF）的通用自定义商人框架，允许用户通过简单的 JSON 配置快速创建自定义商人，而无需编写任何代码。

### 🏪 自定义商人
- **JSON 配置驱动** — 通过 `traderInfo.json` 即可定义商人 ID、名称、描述、位置与货币
- **商品与交易** — `assort.json` 出售商品清单、`traderData/` 交易数据
- **商人 Buff** — `globals.json` 商人全局设置
- **自动加载** — `traders/` 目录下的商人配置随服务器启动自动加载

### 📦 自定义内容
- **独立物品** — `items/` 自定义物品定义（如耐力针、止血剂、护甲等）
- **本地化** — `locales/` 中英文物品描述与邮件
- **模板数据** — `templates/` 手册、任务条目
- **战利品配置** — `location/` 地图散落战利品
- **弹挂布局** — `bundles/` 与 `bundles.json` 自定义 Rig Layout 资源

### 📁 商人配置结构
在 `traders/` 目录下新建一个商人文件夹（如 `MyTrader/`），包含以下文件：

| 文件 | 必须 | 说明 |
|------|:----:|------|
| `traderInfo.json` | ✅ | 商人核心信息（ID、名称、描述、位置、货币、保险/修理/忠诚度等） |
| 头像文件 (.jpg) | ✅ | 商人头像图片 |
| `assort.json` | ✅ | 出售商品清单 |
| `globals.json` | ✅ | 商人 Buff/全局设置 |
| `items/*.json` | ❌ | 自定义物品定义 |
| `locales/*.json` | ❌ | 本地化翻译（物品描述、邮件等） |
| `templates/*.json` | ❌ | 模板数据（手册、任务） |
| `traderData/*.json` | ❌ | 交易数据（商品清单、任务关联） |
| `location/*.json` | ❌ | 战利品配置 |
| `bundles.json` | ❌ | 资源包清单 |

### 🧪 示例商人
项目附带完整示例商人 **FlanrecGents**（`traders/FlanrecGents/`），包含：

- 完整商人配置（`traderInfo.json`，含保险、修理、忠诚度等级等完整字段）
- 自定义物品（如 `FG-Endurance1` 耐力针、`FG-Zagustin` 止血剂，以及护甲、弹挂等）
- 本地化文本（中英文物品描述、邮件）
- 商品清单、任务、手册条目
- 商人头像与自定义弹挂布局（FG_Alpha / FG_RBAV）

可直接复制该目录作为模板进行修改。

---

## 🔧 使用方式

1. 前往 [Releases](https://github.com/MarecGents/MG-GT-Mod/releases/latest) 下载最新发布包
2. 解压发布包，将 `SPT_Runtime/user/mods/MGGTMod/` 复制到 SPT 服务端的 `user/mods/` 目录
3. 将 `BepInEx/plugins/MGModClient/` 复制到游戏根目录的 `BepInEx/plugins/` 目录（用于自定义弹挂布局等客户端功能）
4. 启动游戏服务器，Mod 将自动加载
5. 在 `user/mods/MGGTMod/traders/` 下添加你的商人配置

> 发布包已包含 `MGModClient.dll`、FlanrecGents 示例商人与弹挂布局资源；具体版本与兼容的 SPT 小版本请以 Releases 说明为准。

### 创建自定义商人
1. 复制 `user/mods/MGGTMod/traders/FlanrecGents/` 目录，重命名为你的商人 ID（如 `MyTrader/`）
2. 编辑 `traderInfo.json`，修改商人 ID（`_id`）、名称与描述
3. 替换头像图片，编辑 `assort.json` 设置出售商品
4. 重启服务器，商人即自动加载

### 系统要求
- SPT **5.0.x**
- Windows x64

---

## 🔄 与 MG-Mod 的关系

```
MG-Mod（完整版）
├── 战局系统
├── 经济系统
├── 养成系统
├── 容器扩容
├── 特色功能
│   ├── 独立商人  ← 共享同一套核心商人加载逻辑
│   ├── 独立物品
│   └── ...

MG-GT-Mod（独立版）
└── 自定义商人框架  ← 专注商人功能
```

两者共享同一套核心商人加载逻辑，在整合仓中分别维护为 `MGModServer` 与 `MGGTMod` 两个项目。区别在于：
- **MG-Mod**：包含完整 MG-Mod 全部功能（战局/经济/养成/容器/特色）
- **MG-GT-Mod**：仅保留通用自定义商人框架，独立发布，减少依赖冲突

如需完整 Mod 体验，建议直接使用 [MG-Mod](https://github.com/MarecGents/MG-Mod)。

---

## ❤️ 支持作者

如果您喜欢 MGGTMod，欢迎通过以下方式支持作者：

- [爱发电](https://ifdian.net/a/MarecGents)
- [ODDBA 社区](https://sns.oddba.cn/author/92586)

---

## 📄 许可证

本项目采用 **CC BY-NC-ND 4.0** 协议。

**这意味着：**
- ✅ 可以免费下载、使用本 Mod
- ✅ 可以分享和转载（需署名原作者）
- ❌ **禁止任何形式的商业用途**
- ❌ **禁止修改后重新发布**

保留所有版权。详见 [LICENSE](LICENSE) 文件。

---

## 🔗 相关链接

- [MG-GT-Mod Releases](https://github.com/MarecGents/MG-GT-Mod/releases/latest)
- [MGModSeries-CSharp（源码与开发主线）](https://github.com/MarecGents/MGModSeries-CSharp)
- [MG-Mod（完整版发布仓库）](https://github.com/MarecGents/MG-Mod)
- [ODDBA 发布页](https://sns.oddba.cn/163982.html)
- 已归档仓库：[MG-GT-Mod-CSharp](https://github.com/MarecGents/MG-GT-Mod-CSharp)、[MG-Mod-CSharp](https://github.com/MarecGents/MG-Mod-CSharp)、[MGModEditor](https://github.com/MarecGents/MGModEditor)
