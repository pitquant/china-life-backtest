# Monorepo 架构说明（china-life-backtest）

本项目采用极简 **单仓 Monorepo** 架构，把 **开源书（Book）+ 唯一历史数据真相源（Data）+ 交互网页（Web）+ 纯 AI 策略游戏（Game）** 统一收拢在 `pitquant/china-life-backtest` 这一个仓库里——所有 Star 聚合一处、零跨仓同步脚本、改一次历史数据全端实时生效。

```text
china-life-backtest/
├── book/                     # 开源书正文（00-写在前面 ~ 07-2026门还没彻底关上的电梯）
├── profiles/                 # 匿名人物命运回测档案（盲盒揭晓）
├── data/                     # 唯一历史数据真相源（SSOT）
│   ├── schema/               # JSON Schema 数据契约
│   ├── elevators.json        # 时代电梯结构化参数
│   ├── profiles.json         # 人物净值轨迹与“一念神魔”分叉树
│   └── macro-benchmarks.json # 历年平均年薪与宏观基准
├── docs/
│   └── origin-story.md       # 凌晨两点原始脑暴实录（脱敏版）
├── apps/
│   ├── web/                  # 交互式网页书 + 人生净值回测仪表盘（直读 ../../data）
│   └── game/                 # 纯 AI 开发的 1978–2026 策略人生游戏（直读 ../../data）
├── package.json              # npm workspaces (apps/*)
├── AGENTS.md                 # 统一写作、数据、网页与游戏工程宪法
└── README.md
```

## 目录职责边界（防 AI 并行开发撞车）

1. **写书与考据**：只改 `book/`、`profiles/`、`data/`；任何未完成一手统计局/年鉴核验的数值一律标注 `verified: false` / `[待核实]`；
2. **做网页**：只改 `apps/web/`，直接导入 `../../data/*.json` 与 `../../book/*.md`，绝不在前端手写硬编码历史数据；
3. **做游戏**：只改 `apps/game/`，游戏引擎 `apps/game/src/engine/` 与 UI 解耦，历史基准直接消费 `../../data/*.json`，文案层原生支持 `github`（币安合约）与 `cn_safe`（炒股止损）双口径切换。
