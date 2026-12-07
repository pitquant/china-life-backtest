# 人生回测：1978–2026（`apps/game`）

> 纯 AI 开发的回合制 Roguelike 策略人生游戏，归属 `pitquant/china-life-backtest` Monorepo，直接共用根目录 `../../data/` 历史真相源。

- 完整玩法、状态机、羊水抽卡、“红利废物”隐藏线、“一念神魔”换乘与通关结算海报设计详见 [DESIGN.md](DESIGN.md)。
- 架构纪律：`src/engine/` 保持纯 TypeScript 确定性状态机（支持固定随机种子与反事实平行宇宙重跑），与前端 UI 彻底解耦。
