# 架构

> 这一页回答三个问题：谁在跑、数据怎么流、为什么拆成三层。

## 1. 三层，不是一个大程序

```text
DSH（DeepSeek Harness）
├─ dsh-pat 插件
│   ├─ 陪玩总开关 / 右键菜单
│   ├─ 事件限流与唤醒
│   ├─ 拉起读屏、路线覆盖层
│   └─ 桌宠气泡 / 语音通道
├─ dsh-pet 桌宠本体
│   ├─ 立绘、气泡、语音
│   └─ 右键菜单宿主
└─ pat 子项目
    ├─ 读屏：ws_pipeline / shop_live
    ├─ OCR 与各种 reader
    ├─ 本地 JSON 总线 bus/
    ├─ 路线覆盖层 route_overlay
    └─ 只读面板 assistant_panel（127.0.0.1:8765）
```

拆开的原因：

- **桌宠不该背 OCR**：桌宠负责表现，识别失败不能把桌宠拖死；
- **读屏不该依赖面板**：没有面板也要能陪玩；
- **面板不该截屏**：面板只读 JSON，避免第二个截图循环；
- **覆盖层不该管识别**：它只消费路线数据，算错了容易定位。

## 2. 两条链路

### A. 陪玩链路

```text
右键「卫戍协议启动」
  → companionOn()
      → 单读屏检查：必要时停掉 shop_live
      → 启动 ws_pipeline --live --interval 6
      → 启动 route_overlay --watch（overlay.routes=true）
      → 写 companion.json
      → 叫醒一次（DSH 会话或桌宠）
```

`ws_pipeline` 的职责：

- 定时截取游戏客户区；
- 识别回合、阶段、生命、资金、盟约、敌人面板等；
- 写 `snapshot.json`、`events.json`、`enemy.json`、`routes.json`；
- 产生敌人分类提醒；
- 路线数据过期时接手写 `routes.json`。

`dsh-pat` 的 ticker 每 3 秒读一次事件，和本地 watermark 比较，只处理新的；再按档位和最小间隔限流，决定“说不说”。

### B. 助手面板链路

```text
双击「启动-阵容侧边栏」
  → 如果 companion.json.on=true：只开面板，不再起 shop_live
  → 否则启动 shop_live --watch --interval 0.8
  → assistant.py --watch --interval 2
  → assistant_panel.py --port 8765
  → 浏览器打开 127.0.0.1:8765
```

`shop_live` 是面板读屏；`assistant.py` 不截屏、不 OCR、不调模型，只把 JSON 派生为面板数据；`assistant_panel.py` 是本地只读 HTTP 服务。

两条链路只有两个交叉点：

1. `enemy-alert.json`：陪玩链路产，ticker 消费；
2. `assistant.json`：面板链路产，插件按需读。

## 3. 数据总线

所有中间数据都是本地 JSON，默认在 `bus/`：

| 文件 | 生产者 | 消费者 | 说明 |
|---|---|---|---|
| `snapshot.json` | ws_pipeline | 插件、面板 | 当前局面快照 |
| `events.json` | ws_pipeline | 插件 ticker | 事件队列 |
| `enemy.json` | ws_pipeline / shop_live | 面板 | 本回合敌人名单 |
| `enemy-alert.json` | ws_pipeline | 插件 ticker | 分类提醒，带去重 |
| `routes.json` | ws_pipeline / shop_live | 覆盖层 | 路线折线、怪种、状态 |
| `assistant.json` | assistant.py | 面板、插件 | 面板分节数据 |
| `companion.json` | dsh-pat | 启动脚本、面板 | 陪玩开关、PID、回复模式 |
| `plugin-watermark.json` | dsh-pat | dsh-pat | 已播报事件水位 |

写入约定：

- 先写临时文件，再原子替换，避免覆盖层读到半截 JSON；
- 所有数据带 `at` 时间戳，消费端自己判断过期；
- 不把截图、原始 OCR 文本框、账号信息写进总线；
- 进程退出时清理 PID 文件；单实例锁用 PID + 进程命令行双重校验。

## 4. 启动顺序与退出

启动：

1. 确保 DSH / dsh-pet 在跑；
2. 右键「卫戍协议启动」；
3. 插件检查 `singleReader`：陪玩接管时停掉 `shop_live`；
4. 启动 `ws_pipeline`；
5. 启动 `route_overlay`；
6. 写 `companion.json`，叫醒一次。

退出：

1. 右键「收工」；
2. 杀 `readerPid` / `overlayPid`；
3. 把 watermark 推到最新，避免下次开播旧事件；
4. 写 `on:false`，清 PID；
5. 面板不自动重启 `shop_live`；需要看面板时重新双击启动脚本。

## 5. 设计取舍

### 为什么不用一个进程全包

一个进程全包看起来简单，但会把“截图 / OCR / 面板 HTTP / 透明窗口”绑在同一个 GIL 和同一个崩溃域里；桌面宠物场景下，任何一块卡住都会让气泡不说话。拆开后，覆盖层崩了不影响陪玩，面板崩了不影响路线。

### 为什么面板只读 JSON

面板如果自己截屏，就会变成第二套读屏；两套读屏同时跑正是内存爆掉的主因。面板只读总线，数据旧了就标“快照过期”，不补算、不猜。

### 为什么不把路线画成游戏内 UI

覆盖层是独立透明窗口，不注入游戏、不修改游戏资源；游戏更新或反作弊变化时，最坏情况是覆盖层失配，而不是游戏文件被改。

## 6. 相关文档

- [陪玩链路](companion.md)
- [路线覆盖层](route-overlay.md)
- [性能设计](performance.md)
- [常见问题](faq.md)
