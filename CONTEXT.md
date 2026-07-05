# TomatoTimer — 项目开发记录

## 项目路径

`C:/Users/TangY/Documents/TangYonjian/iCode/ClaudeCode/TomatoTimer/`

## GitHub

- 地址：https://github.com/tangyonjian/TomatoTimer.git
- 推送命令：`git add . && git commit -m "xxx" && git push`

## 项目文件

```
TomatoTimer/
├── README.md        ← 需求文档
├── CONTEXT.md       ← 本文件，开发记录
└── index.html       ← 全部代码（CSS/JS 内联，零依赖，双击即运行）
```

## 已实现功能

| 功能 | 说明 |
|------|------|
| 番茄倒计时 | 25 分钟，MM:SS 大字居中（12vw），tabular-nums 防数字跳动 |
| 开始/暂停/重置 | 按钮文字随状态切换：开 始 → 暂 停 → 继 续 |
| 完成提示音 | Web Audio API 合成 C5→E5→G5→C6 四音上行旋律 |
| 🍅 计数 | 每完成 +1，带 pop 弹跳动画，高亮显示 |
| 日/夜模式 | 默认跟随系统 prefers-color-scheme，点击右下角 🌙/☀️ 切换，0.3s 渐变 |
| 当前日期 | YYYY年MM月DD日 星期X，跨分钟自动更新 |
| 全屏切换 | 右上角 ⛶/⊞ 图标，hover 才显现（默认 opacity:0），Esc 原生退出 |
| 字体 | 全部 Microsoft YaHei |

## 设计决策

- **配色**：白天 `#f5f0eb` 米白，黑夜 `#1a1e2e` 深蓝灰，柔和不刺眼
- **按钮**：开始按钮红色圆角，重置按钮透明边框，hover 有 scale 微动效
- **角标按钮**：全屏（右上）与主题切换（右下）样式一致（1.4rem, padding:0.4rem, transition:opacity 0.2s），区别仅默认透明度
- **全屏**：浏览器安全策略不允许自动 requestFullscreen()，故设计为 hover 显示按钮手动触发
- **不做的事**：无自定义时长、无 localStorage 持久化、无后端、无第三方依赖

## 下次开发指引

1. 直接编辑 `index.html`（单文件，CSS/JS 全部内联）
2. 如新增功能，先更新 `README.md` 需求文档
3. 提交推送：`git add . && git commit -m "xxx" && git push`
