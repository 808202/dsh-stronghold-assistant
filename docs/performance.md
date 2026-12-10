# 性能设计

> 背景：用户在后台跑任务时再开「卫戍协议启动」，游戏明显卡顿，内存被吃满。  
> 这一页记录根因、收口方案、测量方法和仍然存在的风险。

## 1. 问题现象

- 后台已经有 DSH 会话 / 浏览器 / Node 沙盒在跑；
- 再开陪玩，游戏帧率下降，系统内存吃紧；
- 关掉陪玩后仍有残余进程（两个透明覆盖层、旧读屏）；
- 面板数据还在，但读屏已经停了，出现“半新半旧”。

## 2. 根因

### 2.1 两套完整读屏可能同时跑

```text
启动-阵容侧边栏
  → shop_live --watch --interval 0.8
  → assistant_panel:8765

右键卫戍协议启动
  → ws_pipeline --live --interval 6
  → route_overlay --watch
```

`companionOn()` 只会清理同类的 `ws_pipeline`，**不会停 `shop_live`**；启动脚本也不看 `companion.json.on`。先开侧边栏、再开陪玩，就是两套截图循环、两套 OCR、两套敌人/路线识别同时抢 CPU 和内存。

### 2.2 每个 reader 各有一个 RapidOCR

`shop_live` 导入 11 个 reader。旧代码每个 reader 的 `_engine()` 都：

```python
RapidOCR(intra_op_num_threads=2, inter_op_num_threads=1)
```

主循环 0.8 秒一轮，最坏情况下同时存在 6～8 个 ONNX Runtime session。每个 session 都有自己的模型、arena 和线程池；内存不是“一个模型 × 6”，但确实是多份模型 + 多份 arena。

### 2.3 ws_pipeline 也叠模型

`ws_pipeline` 启动时会加载 MAA `Resource/Tasker`；`sensor_worker` 在模块级又建一个 RapidOCR；敌人名单、路线模式名再各自建。最坏情况是 **MAA + 最多 3 个 RapidOCR**。

### 2.4 覆盖层残留

覆盖层用 PID 文件做单实例锁，但 uv Python 和 venv Python 两套解释器各起过一次时，旧 PID 文件没完全挡住，出现两个透明 Tk 窗口叠在一起。单个覆盖层不大，但会叠事件循环、叠窗口合成。

## 3. 收口方案

### 3.1 共享 OCR 单例

新增一个进程级 `shared_ocr`：

```python
_ENGINE = None
_LOCK = threading.Lock()

def get_engine():
    global _ENGINE
    if _ENGINE is not None:
        return _ENGINE
    with _LOCK:
        if _ENGINE is None:
            from rapidocr_onnxruntime import RapidOCR
            threads = max(1, int(os.environ.get("PAT_OCR_THREADS") or 1))
            _ENGINE = RapidOCR(intra_op_num_threads=threads, inter_op_num_threads=1)
    return _ENGINE
```

11 个 reader 的 `_engine()` 都改成 `get_engine()`，模块级 `_ENGINE` 只作为缓存；`sensor_worker.ENGINE` 改为懒加载代理：

```python
class _LazyEngine:
    def __call__(self, *args, **kwargs):
        return get_engine()(*args, **kwargs)

ENGINE = _LazyEngine()
```

这样 `ws_pipeline` 在 MAA 正常时不会为了“兜底”先把 RapidOCR 模型加载进来。

### 3.2 单读屏 owner

配置：

```json
{
  "singleReader": true,
  "ocrEngine": "maa"
}
```

- `singleReader:true`：陪玩在跑时，不再让 `shop_live` 另起一套全量读屏；
- `ocrEngine:"maa"`：`ws_pipeline` 默认用 MAA；改 `"rapidocr"` 可省内存，但慢；
- 环境变量 `PAT_OCR_ENGINE` 优先级高于配置，方便临时测试。

`companionOn()` 第一行检查 `singleReader`，需要时清理 `shop_live`；启动脚本在 `companion.json.on=true` 时只开面板，不再起读屏。

### 3.3 OCR 可注入

敌人名单、路线模式名原来各建 RapidOCR；现在可以传入 `ocr`：

```python
read_enemies(img, ocr=feed.economy_engine())
RoutePublisher(..., ocr=feed.economy_engine())
```

MAA 正常时复用 MAA；MAA 失败才回退到 `shared_ocr`。这样 `ws_pipeline` 不再为兜底先加载一份 RapidOCR。

### 3.4 敌人卡续命

`ws_pipeline` 把本回合敌人名单写进 `enemy.json`，只在“回合 + 名单”变化时写，不每帧 I/O。`shop_live` 被单读屏停掉后，面板“敌人/路线”卡仍有数据。

### 3.5 覆盖层单实例

- PID 文件 + 进程命令行双重校验；
- 活着的旧进程不重复启动；
- 退出时清理 PID；
- 测试后如果留下假游戏 / 覆盖层，手动清理，避免影响下一轮测量。

## 4. 测量

测试条件：

- 1280×720 假游戏窗口，标题“明日方舟”；
- 实拍棋盘帧作为输入；
- `ws_pipeline --live --interval 6`；
- `shop_live --watch --interval 0.8`；
- 同一台 Windows 机器，后台负载不作为严格控制变量。

参考结果（不是保证值）：

| 进程 / 模式 | Working Set | Private | 备注 |
|---|---:|---:|---|
| `ws_pipeline` + MAA（默认） | 459.7 MB | 1128.3 MB | MAA 首帧 1.44s，之后 0.26s |
| `ws_pipeline` + RapidOCR | 138.3 MB | 462.3 MB | 首帧 4.23s，慢但省内存 |
| `shop_live` + 共享 OCR | 665.7 MB | 1021.5 MB | 只加载 1 个 RapidOCR；旧代码未同条件复测 |

共享实例校验：同一进程导入 `sensor_worker`、`enemy_reader`、`routes`、`shop_reader`、`vitals_reader`、`strategy_reader`、`ban_reader`、`ban_covenant_reader`、`custom_pick_reader`、`covenant_reader`、`result_reader`、`roster_reader`，全部 `_engine() is shared_ocr.get_engine()`。

## 5. 怎么选

| 目标 | 配置 | 代价 |
|---|---|---|
| 想快、机器内存充足 | `ocrEngine:"maa"`、`singleReader:true` | private 占用高，MAA 首帧慢 |
| 想省内存 | `ocrEngine:"rapidocr"`、`singleReader:true` | 首帧约 4 秒，低配机器更稳 |
| 想同时看面板完整数据 | `singleReader:false` | 两套读屏可能同时跑，内存和 CPU 翻倍 |
| 只想看面板 | 双击启动脚本，不开陪玩 | 面板数据依赖 `shop_live` |

## 6. 仍然存在的风险

- **真机未验**：以上测量是假游戏窗口；真游戏 DPI、无边框、HDR、GPU 合成会影响截图和内存。
- **MAA private 仍高**：`ws_pipeline` 默认仍可能到 ~1.1GB private；低配机器优先 RapidOCR。
- **面板半新半旧**：陪玩接管后，`economy / covenant` 可能停在最后一次 `shop_live` 的值；面板标“快照过期”，不补算。
- **OCR 线程不是万能**：共享实例解决的是“多份模型”，不是“模型本身快”；低配机器仍要限制帧率。
- **单实例锁跨解释器**：uv / venv 两套 Python 的 PID 兼容性还需要在活窗口复测。

## 7. 相关文档

- [架构](architecture.md)
- [陪玩链路](companion.md)
- [路线覆盖层](route-overlay.md)
