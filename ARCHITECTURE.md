# 多仓协同架构（China Life Backtest Ecosystem）

为了支撑 **开源书（Book）+ 交互网页（Web）+ AI 原生策略游戏（Game）** 三条线并行迭代、同时避免多仓库之间数据口径漂移，整个系列采用 **「单一真相源（SSOT）+ 下游只读消费」** 的三仓架构。

```mermaid
flowchart TD
    SSOT["pitquant/china-life-backtest\n(核心书库 + 唯一历史数据真相源 SSOT)"]
    DATA["data/\n- schema/*.schema.json\n- elevators.json\n- profiles.json\n- macro-benchmarks.json"]
    BOOK["book/ & profiles/\n七卷正文 + 匿名档案 (Markdown)"]

    WEB["pitquant/china-life-backtest-web\n交互式网页书 + 人生净值回测仪表盘"]
    GAME["pitquant/china-life-backtest-game\nAI 原生回合制策略游戏 (1978–2026)"]

    SSOT --> DATA
    SSOT --> BOOK
    DATA -->|"sync-data 脚本 / 版本锁定"| WEB
    BOOK -->|"静态渲染 / 索引构建"| WEB
    DATA -->|"sync-data 脚本 / 数值与事件引擎"| GAME
```

---

## 一、三个仓库的严格边界

### 1. `pitquant/china-life-backtest`（本仓：内容与数据真相源）
- **拥有权**：
  - 全书 Markdown 正文（`book/00-*.md` ~ `book/07-*.md`）；
  - 匿名人物命运回测档案（`profiles/NNN-*.md`）；
  - 全系列唯一结构化历史数据集与契约（`data/schema/*.json`、`data/elevators.json`、`data/profiles.json`、`data/macro-benchmarks.json`）；
  - 原始灵感实录与写作宪法（`docs/origin-story.md`、`AGENTS.md`）。
- **绝不放这里的东西**：前端打包产物（`node_modules`、`dist`）、游戏引擎代码、页面样式与动画框架。

### 2. `pitquant/china-life-backtest-web`（网页阅读器 + 回测可视化）
- **拥有权**：
  - 静态可部署 Web 应用（GitHub Pages / Cloudflare Pages 零后端直出）；
  - 交互式电梯筛选器（按年代、启动资金、学历、关系杠杆、红利“废物”标签实时过滤）；
  - 《人生净值回测仪表盘》：可视化渲染净值曲线、历史大顶虚线残影、一念神魔平行分叉虚线与 Alpha/Beta 归因图；
  - 匿名人物盲盒交互阅读器。
- **数据消费方式**：通过 `scripts/sync-data.mjs` 从 `china-life-backtest` 同步（本地同级目录优先，CI/远端走 GitHub Raw 或 pinned commit），**禁止在 Web 仓手改历史统计数字**。

### 3. `pitquant/china-life-backtest-game`（纯 AI 开发的策略人生游戏）
- **拥有权**：
  - 1978–2026 回合制 Roguelike 策略游戏引擎（纯前端 TypeScript + Canvas/HTML，打开浏览器即玩）；
  - 核心玩法状态机：羊水开局抽卡、每年时代电梯事件池、不可止损按揭杠杆系统、币安合约/炒股止损对照彩蛋、隐藏“红利废物”成就系统、一念神魔换乘判定；
  - 通关结算海报生成器（输出量化私募风格的人生净值曲线 + 平行宇宙分叉长图，供玩家分享）。
- **数据消费方式**：同样只读消费 `china-life-backtest/data/` 的基础宏微观参数与电梯元数据；游戏独有的随机事件文案、数值平衡系数、成就表与 UI 资产归 Game 仓独立维护。

---

## 二、为什么拆三仓而不是全塞进一个仓？

1. **并行 AI 开发不撞车**：写书与数据考据 Agent 只改 `china-life-backtest`，做网页可视化 Agent 只改 `-web`，做游戏状态机与玩法 Agent 只改 `-game`——天然隔离工作树与依赖，互不污染 git 历史；
2. **传播与定位清晰**：读 Markdown 的人 Star 书库，想在线测命运的直达 Web，爱玩文字 Roguelike 模拟器的直接玩 Game，三仓在 README 互相导流；
3. **单一真相源防扯皮**：任何统计局年薪、房价倍数或电梯窗口期的修正，只需在 `china-life-backtest/data/` 改一次，`-web` 与 `-game` 重新拉取同步即全端生效。

---

## 三、本地多仓并排目录约定

推荐将三个仓库放在同一个父目录下并排开发，下游仓库的同步脚本会自动优先读取本地兄弟目录 `../pitquant-china-life-backtest/data/`（或标准目录名 `../china-life-backtest/data/`）：

```text
workspace/
├── pitquant-china-life-backtest/       # 书 + 数据真相源
├── pitquant-china-life-backtest-web/   # 交互式网页与回测仪表盘
└── pitquant-china-life-backtest-game/  # AI 原生策略人生游戏
```
