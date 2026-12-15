# 白玫瑰 · 专升本倒计时（Web App / PWA）

一款暗黑精密仪器风格的专升本（专插本）倒计时与每日任务移动端 Web App，融合 3D 纯粒子高杯状白玫瑰、机械表滚动倒计时、游标刻度进度阵与书桌 StandBy 模式。所有数据本地保存，**零外部 CDN 依赖**，开箱即用离线 PWA。

- **在线预览（GitHub Pages）**：https://alex-create88.github.io/zsb-countdown/

## 核心特性

- **3D 纯粒子高杯状白玫瑰**：28 片斐波那契黄金角（`137.508°`）宽圆花瓣，采用 Halton 低差异丝绒光雾采样与柔和的高斯羽化光斑；支持单指拖拽旋转、双指捏合缩放、滚轮缩放、暂停自转与重播绽放；内置本地 `three.min.js` 及 Canvas 2D 兜底渲染。
- **精密倒计时与游标刻度阵**：默认按广东 2027 年专升本预估开考时间（`2027-03-27 08:30:00`）倒计时，时分秒支持机械表垂直滚动数字切换，辅以 40 格备考推进游标刻度阵与 20 格今日任务刻度阵。
- **极简任务体验**：内置快捷科目色条标签（政治、英语、高数、专业课、错题）；双击或长按任务即可原地编辑；昨日未完成项支持一键移入今天；勾选完成支持从左到右划除动画、自动沉底与全部完成致意；删除支持撤销。
- **昼夜光影微调 & 书桌 StandBy 模式**：按本地时间自动切换清晨/白昼/傍晚/极夜 OLED 纯黑（`22:00–05:00`）氛围光；支持一键进入或横屏自动触发 StandBy 桌面摆件模式。
- **全本地离线与 JSON 剪贴板同步**：Service Worker 预缓存全部静态资源与本地 `three.min.js`；右上角设置弹窗支持一键复制 JSON 备份 / 粘贴导入恢复，方便在 iPhone Safari PWA 与安卓 WebView 间同步数据。

## 目录结构

```text
zsb-countdown/
├── web-app/                    # 主项目目录（可直接独立部署）
│   ├── index.html
│   ├── sw.js
│   ├── manifest.webmanifest
│   └── assets/
│       ├── three.min.js        # 本地化 Three.js r128，零外链离线运行
│       ├── icon-192.png
│       └── icon-512.png
├── index.html                  # GitHub Pages 根入口（与 web-app/index.html 同步）
├── preview.html                # 本地预览副本
├── sw.js                       # 根目录 Service Worker
├── manifest.webmanifest
├── assets/
└── README.md
```

## 本地预览与部署

1. **本地静态服务预览**：
   ```bash
   npx serve web-app -l 8080
   ```
   浏览器打开 `http://localhost:8080` 即可预览。
2. **GitHub Pages**：
   仓库设置 `Settings → Pages → Branch: main / (root)` 即可自动发布；iPhone 使用 Safari 打开后点击「分享 → 添加到主屏幕」即可作为全屏离线 PWA 使用。
