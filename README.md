# Park City 滑雪导引图（手机友好版 · 扩展联通网 & 最大坡度着色）

专为 Park City Mountain 滑手打造的交互式雪道导引图，支持手机端单手操作（可添加到 iOS 主屏幕）与桌面端全屏浏览。

## 在线访问（GitHub Pages）
https://ziikki.github.io/park-city-ski-map/

## 核心特性
- **正确左右视角**：左侧为 **Mountain Village（Park City 老城区）**，中间为 **Quicksilver 双向翻山走廊**，右侧为 **Canyons Village（Waldorf Astoria 住处直达）**。
- **➕ 扩展雪道与联通网 Toggle（默认收起保持清爽）**：
  - 一键展开 16 条额外联通道/进阶道与 9 条缆车，涵盖：
    - **Canyons 蓝道滑回山脚**：`Raptor Way` → `Sun Peak / Lookout` → `Doc's Run` → `Retreat`，以及 `Super Condor` 返程道 `Willow Draw`
    - **老城区直滑历史主街**：`Quit'N Time` → `Town Lift (Main Street)`
    - **跨区快捷联通**：`Claimjumper`、`Broadway`、`Drift`、`Crescent Express`、`Bonanza Express`、`Another World`、`Day Break (Dreamscape)`
    - **高阶黑/双黑区**：`Single Jack (Motherlode)`、`McConkey's Bowl`、`Peak 5 (Harmony)`、`9990 Chutes`
- **📐 最大坡度热力着色（Max Pitch Color Mode）**：
  - 一键在「标准难度色」与「最大坡度热力色」之间切换，按 5 档估算最大坡度着色（`≤12°` / `13–17°` / `18–22°` / `23–28°` / `≥29°`），沿线文字自动附加最大坡度度数，详情抽屉提供度数与百分比可视化进度条。
- **双向翻山一目了然**：明确区分老城区 → Canyons（出 Quicksilver 直接滑进 Tombstone）与 Canyons → 老城区（需先坐 Timberline + Iron Mountain 上山），按真实行进方向播放流光动画与步骤序号。
- **沿线文字排版 & 实时雪道开关灰显**：所有雪道/缆车均采用 SVG `<textPath>` 沿曲线排版；支持灰显/隐藏未开放雪道，并支持粘贴官网 `FR.TerrainStatusFeed` JSON 同步当日实时开放与压雪状态。
