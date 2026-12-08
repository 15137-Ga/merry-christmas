# Grand Luxury Tree v17.6.5

单文件 3D 粒子圣诞树 —— Three.js + MediaPipe 手势控制。

## 演示

开启 GitHub Pages 后访问：`https://<你的用户名>.github.io/<仓库名>/`

## 使用

直接用浏览器打开 `index.html` 即可，无需构建、无依赖安装。

- **画面**：Three.js 0.160 渲染的金色粒子圣诞树，缓慢流动的星空背景
- **手势控制**：基于 MediaPipe Hand Landmarker，需要摄像头权限
- **字体**：Google Fonts（Cinzel / Great Vibes / Monoton / Abril Fatface / Ma Shan Zheng）

## 注意

| 项目 | 说明 |
|---|---|
| 摄像头 | 手势功能需授权摄像头；不授权时树照常显示，只是手势无效 |
| HTTPS | 浏览器只在 HTTPS 或 localhost 下允许调用摄像头 —— 用 GitHub Pages 访问即可满足 |
| 网络 | Three.js / MediaPipe / 字体从 CDN 加载，需要联网 |
| 移动端 | 已做 viewport 适配，手机浏览器可直接看 |

## 来源

原始版本来自 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)（该仓库未声明许可证，如需商用请自行确认授权）。
