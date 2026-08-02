# MG-GT-Mod

**MG General Trader Mod** — 通用自定义商人框架（独立发布版）

[![SPT Version](https://img.shields.io/badge/SPT-4.1.0-blue)](https://dev.sp-tarkov.com/)
[![MGGTMod Version](https://img.shields.io/badge/MGGTMod-v0.4.0-green)]()
[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey)](LICENSE)

---

## 📥 下载渠道

本仓库为 **MGGTMod** 在 GitHub 的官方发布与下载渠道。

所有 Release 版本均整合了以下子项目的编译产出：

| 子项目 | 技术栈 | 职能 |
|--------|--------|------|
| [MGGTMod-CSharp](https://github.com/MarecGents/MGGTMod-CSharp) | C# (.NET 10.0) | 服务端 Mod 核心逻辑（通用自定义商人框架） |

> **注意**：本仓库不包含源代码，仅为整合后 Mod 的二进制发布渠道。源码请访问上方子项目仓库。

---

## 🎮 功能概览

MGGTMod 是一款面向 **SPTarkov**（Single Player Tarkov）的通用自定义商人框架，允许用户通过简单的 JSON 配置快速创建自定义商人，而无需编写任何代码。

### 🏪 自定义商人
- **JSON 配置驱动** — 通过 `traderInfo.json` 即可定义商人 ID、名称、描述、位置与货币
- **商品与交易** — `assort.json` 出售商品清单、`traderData/` 交易数据
- **商人 Buff** — `globals.json` 商人全局设置
- **热加载** — `traders/` 目录下的商人配置随服务器启动自动加载

### 📦 自定义内容
- **独立物品** — `items/` 自定义物品定义（如耐力针、止血剂）
- **本地化** — `locales/` 中英文物品描述与邮件
- **模板数据** — `templates/` 手册、任务条目
- **战利品配置** — `location/` 地图散落战利品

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
- 自定义物品（`FG-Endurance1` 耐力针、`FG-Zagustin` 止血剂）
- 本地化文本（中英文物品描述、邮件）
- 商品清单、任务、手册条目
- 商人头像

可直接复制该目录作为模板进行修改。

---

## 🔧 使用方式

1. 前往 [Releases](../../releases) 下载最新版本
2. 将解压后的 `MGGTMod` 文件夹放入 `user/mods/` 目录
3. 启动游戏服务器，Mod 将自动加载
4. 在 `user/mods/MGGTMod/traders/` 下添加你的商人配置

### 创建自定义商人
1. 复制 `user/mods/MGGTMod/traders/FlanrecGents/` 目录，重命名为你的商人 ID（如 `MyTrader/`）
2. 编辑 `traderInfo.json`，修改商人 ID（`_id`）、名称与描述
3. 替换头像图片，编辑 `assort.json` 设置出售商品
4. 重启服务器，商人即自动加载

### 系统要求
- SPTarkov **4.1.0**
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
│   ├── 独立商人  ← 共享同一商人逻辑
│   ├── 独立物品
│   └── ...

MGGTMod（独立版）
└── 自定义商人框架  ← 专注商人功能
```

两者**共享完全相同的独立商人加载逻辑**，区别在于：
- **MG-Mod**：包含完整 MG-Mod 全部功能（战局/经济/养成/容器/特色）
- **MGGTMod**：仅保留自定义商人框架，独立发布，减少依赖冲突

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

- [ODDBA 发布页](https://sns.oddba.cn/163982.html)
- [MGGTMod-CSharp（核心逻辑库）](https://github.com/MarecGents/MGGTMod-CSharp)
- [MG-Mod（主仓库）](https://github.com/MarecGents/MG-Mod)
- [MG-Mod-CSharp（核心逻辑库）](https://github.com/MarecGents/MG-Mod-CSharp)
- [MGModEditor（配置编辑器）](https://github.com/MarecGents/MGModEditor)
- [MG-FleaMarket（实时跳蚤同步）](https://github.com/MarecGents/MG-FleaMarket)
