# CV 测试一服 Agent 建号流程验证

> 验证日期：2026-12-04　环境：CV 测试一服（`cv-test1` MCP）、本地游戏页面 `localhost:3307`、Google Chrome 无痕模式

## 1. 结论

| 项目 | 结果 |
|---|---|
| 整个流程能否完成 | **能**。最终一轮（pid 9013）从冷启动到验收报告共 11 分 15 秒，一次走通 |
| 是否有卡点 | 有，共 12 类，均已找到对策（见第 5 节）；最大卡点是登录后的弹窗链和坐标点击，不是服务端或 MCP |
| 本次最终账号 | pid **9013**，`newLevel` 200 → 220，`chips` 999,999,999,999，`iapTotal` 10000，建号时间前推一年 |
| 沉淀物 | Skill `cv-new-account`（已集成到 Agent Workbench 源码），以及本文 |

## 2. Agent 建号的完整历程

共跑了三轮，每轮都按反馈调整了流程。

| 轮次 | pid | 与上一轮的差异 | 结果 |
|---|---|---|---|
| 第一轮（探索） | 9011 | 摸清登录、GM 指令、MCP 参数 | 走到 Spin，但 `newLevel=30` 下 Spin 不升级，且盲点坐标被 VIP 弹窗卡死，未完成 |
| 第二轮 | 9012 | Chrome 先退出再冷启动；`newLevel=250`；Debug 用「关闭Debug」收起；先补筹码再 Max Bet；筹码警告点 OK | 升级成功（250 → 251），验收通过 |
| 第三轮（计时） | 9013 | 首登后先完成新手引导再改数据；同时设 `newLevel=200`、`chips=999999999999`、`iapTotal=10000`；全程埋点计数 | 升级成功（200 → 220），验收通过 |

### 2.1 最终流程（第三轮）

| # | 阶段 | 做了什么 | 耗时 |
|---|---|---|---|
| 1 | 启动浏览器 | 退出 Chrome，`--incognito` 冷启动 `localhost:3307`，等待加载 | 51 秒 |
| 2 | 选服与首次登录 | 选「测试服」→ 隐私协议 I AGREE → 欢迎奖励 OK（自动游客登录） | 50 秒 |
| 3 | 大厅新手引导 | 点高亮机台 → 点 SPIN，余额变 1,990,000，只剩 "SPIN 5 TIMES" 提示 | 77 秒 |
| 4 | 取 pid | Debug 面板输入 `/run game.PlayerMan.getInstance().playerId` → Apply → 关闭Debug → 弹窗读出 **9013** → OK | 35 秒 |
| 5 | MCP 改数据 | `player_modify` 一次写入 `newLevel=200`、`chips=999999999999`、`iapTotal=10000`、`createTime=2025-12-04T05:15:28Z`，读回一致 | 19 秒 |
| 6 | 刷新重登 | 刷新页面，重新选「测试服」 | 55 秒 |
| 7 | 登录后弹窗链 | 依次关闭 8 类弹窗/引导（见 2.2） | 297 秒 |
| 8 | 进关卡并 Spin | `/go 276` → 关闭Debug → BET MAX → SPIN 一次，`newLevel` 200 → 220 → 点掉筹码警告 | 53 秒 |
| 9 | 刷新验收 | 刷新、选服，MCP 读回玩家和活动数据 | 38 秒 |

耗时是挂钟时间，包含模型推理和截图往返。MCP 调用本身很快：改前查询 1009 ms，写入 259 ms，读回 253 ms。

### 2.2 登录后的弹窗链（第 7 阶段）

改数据后重登，账号状态变了，大厅依次出现下列弹窗，需逐个处理：

| 顺序 | 弹窗 | 处理 |
|---|---|---|
| 1 | Collect your free coins 引导 | 点 Free Coins |
| 2 | Bonus Reward | 点 HOURLY BONUS 的 COLLECT，再点 X |
| 3 | Daily Bonus 日历 | 点 X（会触发领取） |
| 4 | Daily Bonus Congrats（9M） | COLLECT |
| 5 | Once In A Lifetime 促销 | 点 X |
| 6 | Invitation Letter（Royal Club） | OPEN |
| 7 | Exclusive Offer（含 Are you sure 二次确认） | No, Thanks，点两次 |
| 8 | 侧边快捷栏新手引导 | 点手指指向的高亮图标 |

第 7 阶段耗时占全程 44%，是最值得后续自动化的部分。

## 3. 最终账号验收

| 项目 | 值 |
|---|---|
| pid | 9013 |
| 等级（`newLevel`） | 220（设 200，Max Bet 一次 Spin 升 20 级）；旧 `level` 仍为 1 |
| 筹码 | 992,584,899,999 |
| `iapTotal` / `purchaseCount` / `vipPoints` | 10000 / 1 / 400 |
| 建号时间 | 2025-12-04T05:15:28Z（前推一年） |
| `spinTimes` | 2 |
| 客户端核对 | 升级后客户端星级显示 220；验收登录成功并弹出 Fortune's Favor Box 促销 |

### 激活的活动（玩家身上 27 个活动组）

| 类别 | 活动（groupId） |
|---|---|
| 限时活动（`disableGlobal=0`） | CloverClash (330)、OceanAdventure (369)、OdysseyMythic (360)、OdysseySparkle (361)、OdysseyWonder (362)、OdysseyFlame (363)、OdysseyGlitz (364) |
| 限时促销 | FortunesFavorBox (307)、DessertBonus (283) |
| 新手类 | NewUserTask (502)、NewUserQuest (503)、WelcomeBackDeal (253)、WelcomeBackV3 (358) |
| 系统常驻 | XmasBag (157)、PosterCenter (190)、CashVault (233)、QuickBonus (237)、TargetPickBonus (238)、SystemDailyMission (240)、SystemCasinoChallenge (241)、SystemMedalRush (242)、LevelUpBlast (245)、BoomBlast (275)、MagicWheel (289)、CoinsCatcher (302)、Badges (309)、CoinsRefill (329) |

所有活动进度均在起点。

## 4. 操作次数、刷新次数、耗时统计（第三轮，已埋点）

### 4.1 汇总

| 指标 | 次数 |
|---|---|
| 点击 | 31（另有 1 次因坐标越界报错，未发出） |
| 键入 | 2 |
| 页面刷新 | 2 |
| 浏览器启停 | 2（退出 + 无痕启动） |
| **前端操作合计（不含截图）** | **37** |
| 截图 | 55（其中 31 次是点击前的确认截图，24 次是查看结果） |
| MCP 调用 | 8（`player_query` 5、`player_modify` 1、`player_activity_state` 1、`activity_group_time` 1） |
| 挂钟总耗时 | 675 秒（11 分 15 秒） |

### 4.2 前端操作明细

| 操作 | 次数 |
|---|---|
| 选服「测试服」Select | 3 |
| 隐私协议 I AGREE | 1 |
| 欢迎奖励 OK | 1 |
| 新手引导（点机台、点 SPIN） | 2 |
| Debug：打开面板 / 点输入框 / Apply / 关闭Debug | 各 2 |
| Debug：键入指令（`/run`、`/go 276`） | 2 |
| `/run` 结果弹窗 OK | 1 |
| 登录后弹窗链 | 12（Free Coins 1、Bonus Reward COLLECT 1 + X 3、Daily Bonus X 1 + COLLECT 1、促销 X 1、Invitation OPEN 1、No, Thanks 2、快捷栏引导 1） |
| BET MAX | 1 |
| SPIN | 1 |
| 筹码不一致警告 OK | 1 |
| 刷新页面 | 2（改数据后、验收时） |

其中 Bonus Reward 的关闭 X 点了 3 次才生效，有 2 次是坐标换算错误导致的无效点击。

### 4.3 前两轮（未埋点，估算）

| 轮次 | 估算 |
|---|---|
| 第一轮（9011） | 点击超过 100 次，绝大多数是盲点 Spin 被弹窗挡住后的无效点击；刷新 2 次 |
| 第二轮（9012） | 点击约 40 次（Spin 阶段 ≈ 10 次）；刷新 3 次 |

## 5. 遇到过的卡点

| # | 卡点 | 现象 | 对策 | 状态 |
|---|---|---|---|---|
| 1 | 无痕模式打不开 | Chrome 已运行时，`open --args --incognito` 被已有实例吞掉 | 先 `quit` 再冷启动；热启动时用 AppleScript 新建无痕窗口 | 已解决 |
| 2 | 无痕窗口消失 | AppleScript 创建的窗口丢失一次 | 创建后立刻核对窗口模式和 URL，必要时重建 | 已规避 |
| 3 | 没有浏览器自动化 | 桌面控制报告 `browser:false`，只能坐标点击和截图，读不到 DOM 和弹窗文字 | 用相对坐标；你们后续出专门方案 | 待后续方案 |
| 4 | 坐标越界或点不中 | 相对坐标超过 999 直接报错；用错分母点不中关闭 X | 以截图中窗口可见区域换算；点击前先截图 | 已规避 |
| 5 | Debug 面板盖住结果弹窗 | `/run` 的 pid 弹窗只露出一半 | Apply 后点右上角「关闭Debug」 | 已解决 |
| 6 | 新手引导阻塞 | 引导未完成就无法正常操作 | 首登后必须先点完引导，再改数据和刷新 | 已解决 |
| 7 | 登录后弹窗链很长 | 8 类弹窗，占全程 44% | 写成清单逐个处理（见 Skill 参考文档） | 待自动化 |
| 8 | Max Bet 点了不动 | `spinTimes` 不涨 | 余额不够，把 `chips` 设到 999999999999 | 已解决 |
| 9 | 筹码不一致警告 | MCP 改筹码后，Spin 时弹 "Client chips is not equal to server chips" | 直接点 OK | 已解决 |
| 10 | 刷新后不自动登录 | 每次刷新都回到服务器列表 | 每次刷新后重选「测试服」 | 已规避 |
| 11 | 低等级 Spin 不升级 | `newLevel=30` 下 Spin 十几次经验仍不够 | 把 `newLevel` 设到 200 以上，Max Bet 一次 Spin 即可升级 | 已解决 |
| 12 | MCP 小问题 | 偶发 "no available server"；`player_query` 参数名是 `id`；`activity_group_time.get` 返回被截断 | 重试；用 `id`；改用 `get_open` | 已规避 |

## 6. 副作用提示

| 字段 | 副作用 |
|---|---|
| `newLevel` | 玩家不在 3100 分组时会被强制加入 3100 的 b 组并移出 3700 分组，同时清空 transitLevelState 和 bonusRatioInfo；旧 `level` 不变 |
| `iapTotal` | 付费次数 ≤ 0 时会被置为 1，之后 `vipPoints` 随之增加 |
| `chips` | 绝对值；与客户端显示不一致会触发警告弹窗 |

## 7. Skill 集成

流程已沉淀为 Skill `cv-new-account`，源码在 Agent Workbench 仓库的 `src/capabilities/skills/cv-new-account/`，已登记到 `src/capabilities/catalog.json`，提示词快照和能力声明测试已通过。

| 内容 | 位置（相对该 Skill 目录） |
|---|---|
| 流程、默认参数、硬规则、报告模板 | `skill/cv-new-account/SKILL.md` |
| 全部前端操作、坐标、弹窗链、统计方法 | `skill/cv-new-account/references/frontend-ops.md` |
| MCP 参数、副作用、等级与 Spin 关系 | `skill/cv-new-account/references/mcp-ops.md` |
| 卡点与对策 | `skill/cv-new-account/references/pitfalls.md` |

该改动目前只在工作区，尚未提交；要让本机 Agent Workbench 的目录里出现这个能力，需要重新构建并启动应用。
