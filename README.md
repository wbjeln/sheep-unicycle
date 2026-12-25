# 小羊踩独轮车 · 竖屏极限挑战（PWA 版）

纯移动端竖屏主视角（伪 3D 背后追尾）独轮车平衡跳跃小游戏，已完整支持 **PWA（渐进式网页应用）**，部署到任意 HTTPS 静态托管后可**添加到手机主屏幕、全屏启动、离线游玩**，并支持 iOS / Android 陀螺仪平衡控制。

## 玩法与难度
- **长按屏幕空白处蓄力，松开起跳**：蓄力越久，地面绿色落点光圈越远；满力 `MAX!` 保持过久会颤抖强制弹起。
- **底部 `往左扶` / `往右扶` 按钮或手机陀螺仪**：控制独轮车左右倾角；危险倾斜时对应一侧按钮会亮起红框提示。
- **纯硬核挑战（无星星）**：随距离持续提速、强侧风扰动频繁、倾斜会导致横向漂移；包含横木栅栏、高栏、立体干草垛、宽水洼、断桥深沟和窄木桥组合。

## PWA 安装方法
1. 将本目录部署到任意 **HTTPS** 托管（如 GitHub Pages、Cloudflare Pages、EdgeOne Pages、Netlify）。
2. 手机浏览器打开链接后：
   - **Android (Chrome / Edge)**：点击封面「安装到主屏幕」或浏览器菜单 → 安装应用。
   - **iPhone (Safari)**：点击底部分享图标 `↑` → 添加到主屏幕。
3. 之后即可像原生 App 一样从桌面全屏打开，断网也能秒玩！

## 文件说明
- `index.html`：游戏主页面（注册 Service Worker + 安装提示）
- `manifest.webmanifest`：PWA 应用清单（名称、竖屏锁定、主题色、图标）
- `sw.js`：离线缓存 Service Worker（版本更新自动清理旧缓存）
- `icon-192.png` / `icon-512.png` / `icon-maskable-512.png` / `apple-touch-icon.png`：应用图标
- `.nojekyll`：避免 GitHub Pages 误用 Jekyll 处理静态文件
