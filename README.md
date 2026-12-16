# Park City 滑雪导引图（手机友好版）

专为 Park City Mountain 新手与进阶蓝道滑手打造的轻量交互式雪道导引图，支持手机端单手操作（可添加到 iOS 主屏幕）与桌面端全屏浏览。

## 在线访问（GitHub Pages）
https://ziikki.github.io/park-city-ski-map/

## 核心特性
- **正确左右视角**：左侧为 **Mountain Village（Park City 老城区）**，中间为 **Quicksilver 双向翻山走廊**，右侧为 **Canyons Village（Waldorf Astoria 住处直达）**，与官方雪道图方向一致。
- **双向翻山一目了然**：
  - **老城区 (左) → Canyons (右)**：在 Miners Camp 直接坐 Quicksilver Gondola，出站后沿蓝道直滑进 Tombstone。
  - **Canyons (右) → 老城区 (左)**：从 Tombstone 先坐 Timberline + Iron Mountain Express 上山，滑一小段 Chrome Alley 进 Quicksilver 站。
  - 选中路线后按真实行进方向播放流光动画，并在地图上标出步骤序号。
- **沿线文字排版**：所有雪道与缆车文字使用 SVG `<textPath>` 沿真实曲线排版，无标注位移、自动防倒置。
- **手机端专属优化**：
  - 底部三标签导航（🗺️ 雪道地图 / 🧭 翻山路线 / ❄️ 开放状态）
  - 顶部一键分区视角缩放（全景 / 老城区 / 翻山走廊 / Canyons），无需费力捏合即可看清文字
  - 适配 iPhone 刘海屏 / 底部安全区与 `100dvh`，支持双击放大与双指捏合缩放
- **雪道开放状态灰显（Grey Out）**：
  - 内置 12 月中旬早雪季实况与盛雪季全开预设，支持逐条手动切换（自动保存至本地）
  - 支持从 [Park City 官网实时状态页](https://www.parkcitymountain.com/the-mountain/mountain-conditions/terrain-and-lift-status.aspx) 控制台复制 `FR.TerrainStatusFeed` JSON 一键同步当日实时开放与压雪状态。
