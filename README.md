# 🖼️ 小小画廊

一个用 **Three.js + MediaPipe** 做的「孩子画作 3D 小画廊」。

摄像头会看懂你的手势：**张开手掌**，满墙的画作和彩纸散开；**握紧拳头**，所有光点重新聚成一面弧形展墙，孩子的画就挂在墙上；**捏合手指**，随机抽出一幅画，放大给你看。也可以用鼠标/手指拖拽、点击，或者直接上传新的画作。

![小小画廊](preview.png)

## ✨ 有什么

- **弧形展墙**：暖色墙板、金色墙沿，画作按网格挂在墙上。
- **粒子**：彩纸片、颜料点、短蜡笔组成的光点墙；握拳聚拢，张手散开。
- **画框**：奶油色木框、金色内边、白色卡纸，自动适配画作比例。
- **小彩旗**：墙头一串彩色三角旗，散开时淡出。
- **示例画作**：第一次打开会先挂 6 幅用代码画的小画；上传真实画作后会自动撤下。
- **全中文界面**，手机竖屏也做了适配。
- **资源本地化**：Three.js、MediaPipe 引擎和手势模型都随站点一起托管，不依赖 Google Storage 或外部 CDN。

## 🎮 怎么玩

- 点右上角「开启手势」，允许摄像头后：
  - 🖐️ 张开手掌：画作散开，手移动可以带着画面转；
  - ✊ 握紧拳头：重新聚合成展墙；
  - 🤏 捏合手指：随机放大一幅画。
- 鼠标 / 触屏：拖拽旋转，点击画作放大，双击切换「散开 / 展墙」。
- 底部：展墙 / 散开 / 随机看画。
- H 键：收起所有界面，方便截图。

## 🖼️ 换成自己孩子的画

1. 点「选择照片」，一次选一张或几张（最多 60 幅）。
2. 或者点「选择文件夹」，一次挂上整本画册。
3. 也可以把画作放进同目录的 `images/` 文件夹（`1.jpg` 起，支持 jpg / png），刷新自动扫描。

上传和显示都在浏览器本地完成，画作不会上传到 GitHub 或任何服务器。

## 🚀 运行 / 部署

这是纯静态页面，不需要构建。因为用了 ES Modules 和摄像头权限，需要通过 HTTP(S) 打开，不能直接双击 HTML：

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

部署到 GitHub Pages 后即可通过 HTTPS 访问；摄像头手势需要 HTTPS 或 localhost。

> 第一次点「开启手势」会从本站加载约 16MB 的手势引擎和模型（`vendor/` + `models/`），建议用 Wi-Fi，加载完成后浏览器会缓存。

## 🛠️ 技术

- **Three.js**：3D 渲染、粒子、Bloom 后期
- **MediaPipe Hand Landmarker**：手势识别
- **原生 JS（ES Modules）**：一个 HTML 文件就是全部逻辑
- **Canvas 2D**：生成示例小画和墙面纹理

## 📦 目录

| 路径 | 说明 |
| --- | --- |
| `index.html` | 页面和全部交互逻辑 |
| `models/hand_landmarker.task` | 手势模型（约 7.8MB，Apache-2.0） |
| `models/LICENSE` | 手势模型的许可证 |
| `vendor/three/` | Three.js 及后期处理 |
| `vendor/mediapipe/` | MediaPipe 引擎（JS + wasm） |
| `preview.png` | 预览图 |

## 💛 致谢

本项目由 [electronicminer/gesture-Christmas_tree-3d_with_photo](https://github.com/electronicminer/gesture-Christmas_tree-3d_with_photo) 改造而来，保留原项目的手势识别与粒子交互思路，把圣诞树换成了孩子的画作展墙。

- 原项目：MIT License，Copyright (c) 2025 Pan Wang
- 手势识别：[MediaPipe](https://developers.google.com/mediapipe)（Apache-2.0）
- 手势模型：Google MediaPipe，通过 npm 镜像 [`ptmaker-vision-models`](https://www.npmjs.com/package/ptmaker-vision-models) 获取
- 3D 引擎：[Three.js](https://threejs.org/)

孩子的画，值得一面墙。
