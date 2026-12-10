<div align="center">

<img src="assets/hero.jpg" alt="DSH 卫戍助手概念主视觉：桌宠、战术棋盘与路线覆盖层" width="100%">

# DSH 卫戍助手

**让桌宠陪你看《明日方舟》卫戍协议，而不是替你打游戏。**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-docs%20%2B%20demo-orange.svg)](docs/roadmap.md)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4.svg)](docs/faq.md)
[![DSH](https://img.shields.io/badge/DSH-DeepSeek%20Harness-6b4cff.svg)](https://github.com/PC2005-cloud/dsh-pet)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-在线演示-38e8ff.svg)](https://808202.github.io/dsh-stronghold-assistant/)

[项目介绍](#项目介绍) · [功能](#它现在能做什么) · [路线规则](#路线覆盖层为什么不是一条线) · [演示](#演示) · [文档](#文档地图) · [路线图](docs/roadmap.md)

</div>

> **仓库状态：文档与演示版（docs + demo）。**  
> 这里公开的是设计文档、交互示意、验收记录和问题边界，**暂不包含运行源码**。读屏、透明置顶、OCR 与第三方数据仍在做开源前的清理和真机验证；先把“它怎么工作、为什么这样设计、哪里还不靠谱”讲清楚，再放代码。

---

## 项目介绍

DSH 卫戍助手是 **DSH（DeepSeek Harness）桌宠插件**里的一个子项目，面向《明日方舟》的“卫戍协议”玩法。

它不接管游戏，也不替你决策。它做的事情只有三件：

1. **看**：只读屏幕，识别回合、阶段、生命、资金、敌人名单、路线和商店等画面信息；
2. **说**：把“开局了”“掉血了”“对面来了飞行单位”这类事件，交给桌宠用气泡或语音说一句；
3. **画**：在游戏客户区上方叠一层透明路线，把本回合的出怪路线画出来，休整期看路线，战斗时自动收起。

设计口径是 **“陪玩，不是代打”**：

- 不向游戏发送鼠标、键盘或触控输入；
- 不读游戏内存，不注入进程，不修改游戏文件；
- 不评价你的站位、不推荐买什么、不教你该怎么打；
- 面板只呈现事实，判断留给玩家。

> 这是一个非官方玩家项目。《明日方舟》及相关素材、商标归鹰角网络所有；本项目与鹰角网络无关联。

---

## 它现在能做什么

| 模块 | 能力 | 入口 |
|---|---|---|
| **桌宠陪玩** | 开局 / 回合 / 休整 / 开打 / 结算 / 完美 / BOSS / 掉血 / 出局 / 盟约 / 机变等事件提醒；可切“回复到 DSH 会话”或“回复到桌宠” | 桌宠右键「卫戍协议启动」 |
| **敌人分类提醒** | 领袖 / 高强敌人报名字；飞行 / 远程敌人报类别；不逐只播报，不刷屏 | 陪玩主循环自动触发 |
| **路线覆盖层** | 透明置顶、鼠标穿透、跟随游戏客户区；休整 / 机变 / 开局显示，战斗 / BOSS / 结算收起；`Alt+R` 临时显隐 | 右键启动时随陪玩一起拉起 |
| **路线动画** | 从敌方出口沿折线划到蓝门：**2 秒划完，停 3 秒，循环**；识别刷新不重置动画 | 覆盖层自动播放 |
| **飞行路线分色** | 每条飞行路线单独颜色 + 怪种/数量标签；默认 `all`，可切 `main`（只留最多一条）/ `off`（不显示） | 配置 `overlay.flyMode` |
| **只读助手面板** | 本局 / 阵容 / 图鉴 / 历史 / 功能 / 设置；卡名、价格、敌人、生命、回合等事实 | 浏览器打开 `127.0.0.1:8765` |
| **功能一览** | 把桌宠、陪玩、助手、工具、入口合成一张清单 | 右键「🧩 功能一览」/ `pat_features` |
| **性能收口** | 单读屏 owner、共享 OCR、敌人/路线 OCR 可注入；减少后台任务与陪玩同时跑时的内存叠加 | 配置 `singleReader` / `ocrEngine` |

更完整的模块说明见 [陪玩链路](docs/companion.md)、[路线覆盖层](docs/route-overlay.md) 和 [性能设计](docs/performance.md)。

---

## 它是怎么跑的

```mermaid
flowchart LR
    G[明日方舟客户区] -->|只读截图| R[读屏进程<br/>ws_pipeline / shop_live]
    R -->|OCR + 状态| B[(本地 bus/*.json)]
    B --> P[DSH 桌宠插件]
    B --> A[只读助手面板<br/>127.0.0.1:8765]
    B --> O[透明置顶路线层]
    P -->|气泡 / 语音| U[玩家]
    A -->|事实卡片| U
    O -->|路线折线| G
```

三层职责：

- **DSH / 桌宠**：负责“陪”的体验，立绘、气泡、语音、右键菜单；
- **dsh-pat 插件**：陪玩总开关、事件限流、唤醒会话、拉起读屏和覆盖层；
- **pat 识别层**：截图、OCR、状态机、路线取数、面板数据。

所有中间数据都落在本机 `bus/` 目录的 JSON 里，默认不联网上传。面板是本地 HTTP 服务，只绑定 `127.0.0.1`。

---

## 路线覆盖层为什么不是一条线

这是这个项目里最容易被误解的一部分。

很多演示会把所有飞行路线画成同一种颜色，看起来像“所有飞行怪只有一条路”。实际规则不是这样：

- 路线由关卡里每个出怪动作的 **`routeIndex`** 决定；
- **同一条几何路线可以被多个飞行怪共用**；
- 同一种怪在不同关卡可能换路；
- 不同种怪也可能共用一条；
- 波次只决定 `preDelay / interval / count`，不直接决定折线；
- 路线形状受地图通道限制，通常是 **N 形 / 反 N 形**，特殊单位“惊喜赞助无人机”是 **S 形**。

PRTS 的《卫戍协议：盟约/战场一览》也写明：“在所有地图中，空中敌人的路线为 N 形或反 N 形。”[^prts] 2024 版战场一览补充了 S 形特例和地面敌人的通道走法。[^prts2024]

### 一个可核对的小例子

m02 第 4 回合的原始关卡里，飞行动作是：

| routeIndex | 怪种 | 数量 |
|---|---|---:|
| 4 | 妖怪 | 2 |
| 5 | 妖怪 | 3 |
| 6 | 寒霜 | 3 |
| 7 | 暴鸰 | 2 |
| 8 | 妖怪 | 3 |

4～7 的折线坐标完全相同，所以实际只有 **一条线、10 只**，怪组是“妖怪5 + 寒霜3 + 暴鸰2”；8 是另一条线、3 只妖怪。

因此覆盖层现在做的是：

- 每条飞行路线分色；
- 在路线起点标“妖怪5 寒霜3 暴鸰2”这样的怪组标签；
- 同一几何被多怪共用时，只画一条线，不虚构第二条；
- 默认 `all` 显示全部路线，不再用 `main` 把其他路线藏掉。

数据侧，当前版本从官方关卡原始动作还原了 **49 个有飞行路线的关卡、900 条飞行路线**，全部挂上怪种/数量；0 条未匹配、0 条数量不一致。更完整的推导、数据格式、过滤规则和未验项见 [路线覆盖层](docs/route-overlay.md)。

---

## 演示

> 下面是**概念演示**，不是实机录屏。  
> 真实游戏画面、账号信息和本机路径不会进仓库；示意图只表达交互和路线层级。

**在线打开：** <https://808202.github.io/dsh-stronghold-assistant/demo/>

![路线覆盖层概念演示](assets/demo-route.gif)

静态预览：

![路线覆盖层静态示意](assets/demo-route.png)

演示里可以看到：

- 两条飞行路线用青色 / 品红色区分；
- 路线从右侧敌方入口出发，沿折线划向左侧蓝门；
- 顶部状态条写“第 4 回合 / 地面 6 · 飞行 13（2条）”；
- 标签写怪组，而不是只写“飞行”；
- 桌宠在角落用气泡说一句，不遮挡棋盘。

---

## 设计边界

| 做 | 不做 |
|---|---|
| 只读屏幕 | 不读内存、不注入、不改游戏文件 |
| 只读本地 JSON | 不上传截图、账号、对局数据 |
| 只报事实 | 不评价、不推荐站位、不建议买什么 |
| 透明覆盖层 | 不拦截鼠标、不遮挡操作 |
| 可关闭、可降级 | 不把“辅助”做成“代打” |

这些边界也决定了性能取舍：陪玩主循环和面板读屏不能同时各跑一套 OCR；路线覆盖层不能每帧重画整张画布；识别失败时要能退回“没有数据”，而不是卡住游戏。

---

## 性能：为什么后台任务和陪玩一起开会很卡

早期版本有三个叠加问题：

1. 右键启动陪玩只起 `ws_pipeline`，不会停掉阵容侧边栏的 `shop_live`；两套截图循环 + 两套 OCR 同时跑；
2. 每个 reader 各自 `RapidOCR(...)`，一个 `shop_live` 进程里最多同时存在 6～8 个 ONNX 引擎；
3. `ws_pipeline` 里 MAA + 多个 RapidOCR 兜底，模型和 arena 叠在一起。

收口后的做法：

- **单读屏 owner**：陪玩在跑时，`shop_live` 被停掉或跳过；面板只读已有数据；
- **共享 OCR 单例**：11 个 reader + `sensor_worker` 共用同一个 RapidOCR；
- **OCR 可注入**：敌人名单、路线模式名可以复用 MAA，不再为了兜底先加载一份 RapidOCR；
- **敌人卡续命**：`ws_pipeline` 把本回合敌人名单写进 `enemy.json`，面板仍有数据；
- **覆盖层单实例**：`route-overlay.pid` + 进程校验，避免两个透明层叠在一起。

在 1280×720 假游戏窗口上的参考测量（不是保证值）：

| 进程 / 模式 | Working Set | Private |
|---|---:|---:|
| `ws_pipeline` + MAA（默认） | 459.7 MB | 1128.3 MB |
| `ws_pipeline` + RapidOCR（省内存） | 138.3 MB | 462.3 MB |
| `shop_live` + 共享 OCR | 665.7 MB | 1021.5 MB |

结论：**想省内存，优先 `ocrEngine=rapidocr`，并保持 `singleReader=true`；想快，保留 MAA，但要接受更高的 private 占用。** 详细拆解见 [性能设计](docs/performance.md)。

---

## 文档地图

| 文档 | 内容 |
|---|---|
| [架构](docs/architecture.md) | 三层结构、数据流、目录约定、启动顺序 |
| [陪玩链路](docs/companion.md) | 右键总开关、事件限流、回复模式、工具清单、排障顺序 |
| [路线覆盖层](docs/route-overlay.md) | 路线规则、900 条数据、动画、分色、过滤、失败模式 |
| [性能设计](docs/performance.md) | 双读屏根因、共享 OCR、单 owner、测量与取舍 |
| [常见问题](docs/faq.md) | 是不是外挂、为什么只有文档、会不会封号、支持哪些模式 |
| [路线图](docs/roadmap.md) | 源码开源前还要做什么、真机验证清单、已知限制 |

---

## 快速开始（等源码版）

当前仓库没有运行源码，不能直接安装。源码版发布后，预期路径是：

1. Windows 10/11 + DSH + dsh-pet；
2. Python 3.11 环境，安装 OCR / 截图依赖；
3. 把 `dsh-pat` 作为 DSH profile 插件加载；
4. 桌宠右键「卫戍协议启动」；
5. 进一局卫戍协议，在休整期看路线覆盖层，在设置里调 `flyMode`。

在那之前，你可以先读文档、看演示，或者在 Issues 里告诉我你最想先看到哪一部分。

---

## 已知限制

- **真机未完全验证**：当前公开的验收主要是 1280×720 假游戏窗口；真游戏 DPI、无边框、HDR、真实敌人面板 OCR 仍需实机确认。
- **多飞行路线标签可能挤**：一关 4～5 条 fly 时，标签会按 slot 上下错开，极端情况下可能压到路线；后续考虑图例或只标前两条。
- **颜色按路线顺序分配**：同一种怪在不同关卡可能换色，标签才是主要识别依据。
- **源码未开源**：本仓库是 docs + demo，不包含 `dsh-pat` / `pat` 的运行代码。
- **不保证所有关卡**：路线 sidecar 当前覆盖 `act3autochess` 的 49 个有关卡；官方新增/改关卡需要重新生成。
- **第三方依赖**：MAA、RapidOCR、DSH、dsh-pet 的版本兼容性以各自项目为准。

---

## 参与

现在最适合的参与方式是：

- 指出文档里的规则错误或遗漏；
- 提供真机截图/复现步骤（请先打码账号、UID、聊天和本机路径）；
- 对新版路线标签的可读性提意见；
- 在 Issues 里投票“下一步先开源哪一块”。

提交前请读 [CONTRIBUTING.md](CONTRIBUTING.md)。请不要在 Issue 里贴账号密码、Cookie、Token 或未打码的完整桌面截图。

---

## 致谢

- [DSH / dsh-pet](https://github.com/PC2005-cloud/dsh-pet)：桌宠本体与插件宿主；
- [StrongholdAssistant / 高效雅雅](https://github.com/LBEILC/StrongholdAssistant)：卫戍协议路线与数据格式的公开参考（Apache-2.0）；
- [PRTS](https://prts.wiki/)：卫戍协议地图与路线规则资料；
- [arknights-data-pipeline](https://github.com/3aKHP/arknights-data-pipeline)：官方关卡原始数据整理；
- 所有在 Issues 里帮忙核对规则、截图和文案的玩家。

第三方许可见 [NOTICE.md](NOTICE.md)。本项目代码与文档以 [Apache-2.0](LICENSE) 发布；《明日方舟》游戏素材、商标与角色版权不在此许可范围内。

---

<details>
<summary>English summary</summary>

**DSH Stronghold Assistant** is a docs-and-demo release for a DSH (DeepSeek Harness) desktop-pet companion targeting *Arknights*' Stronghold Protocol.

It reads the game screen, emits short event bubbles, draws a transparent route overlay above the game client, and exposes a local read-only assistant panel. It does **not** read game memory, inject into the process, modify game files, or send mouse/keyboard input.

This repository currently contains design docs, a conceptual demo, and verification notes — **no runtime source code yet**. The source release is gated on real-game verification, configuration cleanup, and third-party license review.

License: Apache-2.0 for original docs/demo; Arknights assets and trademarks belong to Hypergryph. This is an unofficial fan project.

</details>

[^prts]: PRTS《卫戍协议：盟约/战场一览》：<https://prts.wiki/w/%E5%8D%AB%E6%88%8D%E5%8D%8F%E8%AE%AE%EF%BC%9A%E7%9B%9F%E7%BA%A6/%E6%88%98%E5%9C%BA%E4%B8%80%E8%A7%88>
[^prts2024]: PRTS《卫戍协议/2024/战场一览》：<https://m.prts.wiki/w/%E5%8D%AB%E6%88%8D%E5%8D%8F%E8%AE%AE/2024/%E6%88%98%E5%9C%BA%E4%B8%80%E8%A7%88>
