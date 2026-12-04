# Christmas Tree · Grand Luxury Tree v17.6.5

单文件（`index.html`）的 3D 粒子圣诞树：Three.js 0.160 + MediaPipe Hands 手势控制，支持照片定格、雪花、背景音乐与 UI 面板。

在线体验：https://caoyunbiao.github.io/christmas-tree/

## 来源

代码源自 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)（从飞书文档《12.13号圣诞树代码🎄V17.6版本》抓取并修复了 5 处被吞掉的换行）。
本仓库仅做 GitHub Pages 托管部署，未修改代码逻辑。

## 使用

- 必须走 https 或 http（`file://` 拿不到摄像头），Pages 已满足条件。
- 依赖外网 CDN：`three@0.160`、`@mediapipe/tasks-vision@0.10.3`（jsDelivr）、Google Fonts、MediaPipe 手势模型。
  国内网络若加载慢，圣诞树主体可能延迟出现。
- 手势需允许摄像头：距离 20–30cm、手倾斜约 45°、光线充足。
- 键盘快捷键：`空格` 聚合 / `Z` 散开 / `X` 抓照片 / 方向键旋转；鼠标拖动标题、滑块调密度与雪花。

## 部署

GitHub Pages：`main` 分支 / 根目录，直接托管 `index.html`。
