# coopanion-figures · 老孙 × 思语 桌宠形象包与提示词算法体系

![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-blue)
![Figure pack](https://img.shields.io/badge/laosun_v1.7%20%2B%20siyu_v4.1-figure%20packs-pink)
![Algorithm](https://img.shields.io/badge/prompt%20algorithm-v3%20四路互斥-teal)
![License](https://img.shields.io/badge/assets-non--commercial-orange)

这里是 Coopanion 桌宠「思语」与「老孙」的官方形象包仓库，同时完整公开支撑这两个角色运行的一套 **AI 智能体提示词算法体系**（v3 · 任务连贯性 + 四路互斥路由）。

角色形象由 老孙不会拍 原创设计、即梦 AI 辅助生成；桌宠运行时基于开源项目 [Coopanion](https://github.com/Pal-AI-Lab/Coopanion)（Pal-AI-Lab）的 figure kit 格式。

## 📦 仓库结构

```
coopanion-figures/
├── laosun_figure_pack_v1.7.zip   老孙形象包（v1.7）
├── siyu_figure_pack_v4.1.zip     思语形象包（v4.1）
├── firmware/（docs 内）           FoloToy AI Passport 固件 bin + 技术文档
└── docs/                         提示词算法体系（全部脱敏公开）
    ├── algorithm.md              算法总文档：问题诊断 → v3 设计 → 验证清单
    ├── mindmap.md                思维导图 86 节点全展开（Xmind 同源）
    ├── CONSTITUTION.md           运行时提示词①：总则 + 四路互斥表 + 边界豁免
    ├── ORIENTATION.md            运行时提示词②：存在与记忆机制
    ├── PARTNER.md                运行时提示词③：主人速写与应答口径
    └── workbuddy-env.md          运行时提示词④：助理转交通道
```

---

## 一、桌宠形象包

### 下载

| 文件 | 角色 | 大小 | 版本 |
|---|---|---|---|
| [laosun_figure_pack_v1.7.zip](laosun_figure_pack_v1.7.zip) | 老孙（渔夫帽 · 圆框眼镜 · 复古相机） | 0.8 MB | v1.7 |
| [siyu_figure_pack_v4.1.zip](siyu_figure_pack_v4.1.zip) | 思语（米白发箍 · 圆框眼镜 · 头顶气泡） | 6.4 MB | v4.1 |

点击文件名即可直接下载（或用 `curl -O` 拉取）。

### 导入方法

1. 安装 Coopanion 桌宠软件：https://coo.palailab.org/
2. 打开设置 →「装扮」→ 导入形象包
3. 选择下载的 zip，形象立刻生效

### 包内容

- `figure.js` — 桌宠引擎驱动（SVG 分层渲染，表情/动作由 kit 驱动）
- `figure.json` — 元数据（manifest / vocab / api）
- `tex*/` — 分层贴图（PNG，透明底）
- `thumb.png` — 缩略图

---

## 二、提示词算法体系（v3 全公开）

这套算法解决的是 AI 桌宠智能体在真实使用中暴露的两个顽疾：

**问题 1 · 回合被切碎** — 让它干活时一句话要说三次「继续」才推进一步。根因是「聊天一句一收」的回合经济学被泛化到了「干活」场景上，四条规则互相提供"可以收了"的合法性，却没有一条反着说「目标没完成不许走」。

**问题 2 · 双通道互压** — 让它「把消息发给微信」，实测被连转 7 次助理转交工具、微信直发一次没调；改成「微信绝对优先」后，提到助理的请求又被微信抢走。单通道优先注定按下葫芦浮起瓢。

### v3 的核心设计

| 机制 | 一句话解释 |
|---|---|
| **两套经济学分开** | 聊天一句一收，干活做完了才收——是否结束回合由目标状态决定，不由说没说话决定 |
| **end_turn 三态判定** | ① 目标完成 → 汇报后结束 ② 缺独有信息 → 提问后结束 ③ 需确认的对外动作 → 请求确认后结束 |
| **四路互斥** | 只判一次：只有微信信号 → 直发；只有助理信号 → 转交；两个信号都有 → 只反问；都没有 → 正常对话 |
| **记账统一后置** | todo / 记忆写入都在目标完成后、end_turn 前一次做完，不切碎回合 |

### 文档导航

| 文档 | 内容 |
|---|---|
| [docs/algorithm.md](docs/algorithm.md) | **算法总文档**：问题诊断、两套经济学、判定伪代码、三态判定、四路互斥表、加固九项、15 步验证清单 |
| [docs/mindmap.md](docs/mindmap.md) | 思维导图 86 节点全展开，七大脑图分支与 algorithm.md 同源 |
| [docs/CONSTITUTION.md](docs/CONSTITUTION.md) | 运行时提示词①：每轮进系统前缀，总则 + 四路互斥表 + 边界豁免 |
| [docs/ORIENTATION.md](docs/ORIENTATION.md) | 运行时提示词②：跨回合存在机制、工作区即记忆、external_event_frame |
| [docs/PARTNER.md](docs/PARTNER.md) | 运行时提示词③：主人速写、答「A 是谁」口径、边界题红线 |
| [docs/workbuddy-env.md](docs/workbuddy-env.md) | 运行时提示词④：助理转交通道一眼分流规则 |

> **隐私说明**：docs/ 全部为脱敏公开版——不含真名、账号、本机路径与内部知识库标识，"主人"泛指智能体的使用者。

---

## 三、FoloToy AI Passport 固件归档（Release）

Coopanion 桌宠的硬件形态：ESP32-C3 可穿戴 AI 工牌上的桌宠固件（Coopanion 桌宠 v3）。

**版本标签：[`firmware-passport-v3`](https://github.com/MR-TianYuSun/coopanion-figures/releases/tag/firmware-passport-v3)**

| 资产 | 内容 | 大小 | SHA256 |
|---|---|---|---|
| [FoloToy-AI-Passport.bin](https://github.com/MR-TianYuSun/coopanion-figures/releases/download/firmware-passport-v3/FoloToy-AI-Passport.bin) | 可直接烧录的固件镜像（APP-only） | 2.3 MB | `3a6645092c5258227010a5a3626c72e8dccb77e9e37fc8759c8d0073c72c09fa` |
| [passport_firmware_pack.zip](https://github.com/MR-TianYuSun/coopanion-figures/releases/download/firmware-passport-v3/passport_firmware_pack.zip) | 技术总览（947 行）+ 11 篇深度分册 Markdown | 0.13 MB | `ca07de71cae984c87b82585e3ef8badde75ec59fc49769a08c22b613d92889d2` |

**更新版本：[`firmware-passport-fullbeta2.0`](https://github.com/MR-TianYuSun/coopanion-figures/releases/tag/firmware-passport-fullbeta2.0)**（2026-12-03 构建，prerelease）

| 资产 | 大小 | SHA256 |
|---|---|---|
| [FoloToy-AI-Passport-fullbeta2.0.bin](https://github.com/MR-TianYuSun/coopanion-figures/releases/download/firmware-passport-fullbeta2.0/FoloToy-AI-Passport-fullbeta2.0.bin) | 2.81 MB | `3aa7abe752d325eb6abf1737e181c6bf20401f3295067fae561472bc3172e380` |

**完整烧录镜像：[`firmware-passport-full-v1`](https://github.com/MR-TianYuSun/coopanion-figures/releases/tag/firmware-passport-full-v1)**（bootloader + 分区表 + 应用，0x0 一次烧入，3.68 MB）

| 资产 | 大小 | SHA256 |
|---|---|---|
| [FoloToy-AI-Passport-full.bin](https://github.com/MR-TianYuSun/coopanion-figures/releases/download/firmware-passport-full-v1/FoloToy-AI-Passport-full.bin) | 3.68 MB | `ca9251490f6b71a3b2afe7df5a3bafd992b74532e415713bb691da66e712d26a` |

**更新版本：[`firmware-passport-fullBeta3.0`](https://github.com/MR-TianYuSun/coopanion-figures/releases/tag/firmware-passport-fullBeta3.0)**（2026-12-03 构建，prerelease）

| 资产 | 大小 | SHA256 |
|---|---|---|
| [FoloToy-AI-Passport-fullBeta3.0.bin](https://github.com/MR-TianYuSun/coopanion-figures/releases/download/firmware-passport-fullBeta3.0/FoloToy-AI-Passport-fullBeta3.0.bin) | 2.81 MB | `3aa7abe752d325eb6abf1737e181c6bf20401f3295067fae561472bc3172e380` |

> 如实说明：fullBeta3.0 与 fullbeta2.0 的 SHA256 一致（同一构建的版本命名归档）。

刷机：浏览器打开 [官方 Web 刷机工具](https://ai-passport.folotoy.cn/tools/web-flasher/)（或 [tool.folotoy.cn](https://tool.folotoy.cn/)），本地写入 bin，固件不经过服务器。技术文档也可在[装扮小站固件板块](https://mr-tianyusun.github.io/coopanion-figures/)在线浏览入口获取。

---

## SHA256

```
ca9251490f6b71a3b2afe7df5a3bafd992b74532e415713bb691da66e712d26a  FoloToy-AI-Passport-full.bin
2e27005e1adc3c9baa897c1ce06063efc75d8359fe7dcb8c4ba61bdb148421e4  laosun_figure_pack_v1.7.zip
0de2db471f05038800937b063809cf6053223e9a42e8d84e4a82e84a3242c9d1  siyu_figure_pack_v4.1.zip
3a6645092c5258227010a5a3626c72e8dccb77e9e37fc8759c8d0073c72c09fa  FoloToy-AI-Passport.bin
ca07de71cae984c87b82585e3ef8badde75ec59fc49769a08c22b613d92889d2  passport_firmware_pack.zip
```

## 授权

角色形象由 老孙不会拍 原创，即梦 AI 辅助生成；桌宠运行时使用 Coopanion 开源项目（Pal-AI-Lab，AGPL-3.0）的 kit。仅限非商业使用，转载请保留角色名。
