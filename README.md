# 🍯 Hive Office

xQc 式 3D office 網站 prototype v1 — 行入去睇 Reze、Nga、Denji 三位 Muse 返工。

**玩：https://realyoking.github.io/hive-office/**

## 操控
- 電腦：WASD 行 · 拖曳望 · Shift 跑 · 空格跳 · E 開最近部 PC · 撳人打招呼 · 撳 PC/螢幕開相簿
- 手機：左手搖桿行 · 右手拖曳望 · 撳人/PC 互動
- 右上：高畫質/省電切換、聊天開關

## v1 有咩
- Three.js 單檔 `index.html`：程序紋理、軟陰影、平面反射地板、塵粒、光束、ACES 色調、黃昏天際線
- 三位 Muse 坐喺枱前打字（Reze 紫髮 / Nga 中間戴眼鏡 QA / Denji 金髮），雙螢幕即時顯示任務同聊天
- 撳任何一部 PC：多張工作截圖相簿 + 而家做緊嘅任務 + 同佢傾偈
- 聊天面板（v1 本地 echo + Muse 自動回覆）
- Hive icon 招牌（窗上發光牌、門口、枱牌、網站 logo/favicon）

## 之後（已定架構，未部署）
- Cloudflare Pages + Worker 後端（Discord token 收埋喺 Worker，唔入前端）
- 密碼登入（唔用 Discord 登入）
- Bot bridge 同步 Discord #office-chat 歷史 + 喺網站 send message
- Muse 截圖改由派工時真上傳

By Realyoking × Reze 🐝
