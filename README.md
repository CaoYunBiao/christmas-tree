# Christmas Tree · Grand Luxury Tree v17.6.5

单文件（`index.html`）的 3D 粒子圣诞树：Three.js 0.160 + MediaPipe Hands 手势控制，支持照片定格、雪花、背景音乐与 UI 面板。

在线体验：https://caoyunbiao.github.io/christmas-tree/

## 来源

代码源自 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)（从飞书文档《12.13号圣诞树代码🎄V17.6版本》抓取并修复了 5 处被吞掉的换行）。
本仓库在其基础上增加了一个「📦 导出打包」按钮（逻辑见 `exportPackage`），其余代码逻辑未改动。

## 照片为什么不会跟着 HTML 走

页面把上传的照片、背景音乐存在**浏览器本地 IndexedDB**（库名 `GrandTreeDB_v17_Clean`），不写进 HTML 文件。
所以直接转发 `index.html` 给别人，对方打开是一棵没有照片的空树；换浏览器 / 清缓存后照片也会消失。

## 打包带照片给别人

1. 在**上传照片的那个浏览器**里打开线上版页面（不要换浏览器、不要清缓存）。
2. 左侧「资源管理」里点 **📦 导出打包**。
3. 会自动下载 `christmas-tree-photos-<日期>.html`，照片（压缩到最长边 1024 / JPEG 0.85）、背景音乐、祝福文字、场景参数都内嵌在里面。
4. 把这个文件直接发给对方，双击打开即可看到同样带照片的圣诞树。

注意：打包文件仍然需要联网加载 jsDelivr 上的 three.js 与 MediaPipe；对方离线时页面会白屏。

## 使用

- 必须走 https 或 http（`file://` 拿不到摄像头），Pages 已满足条件。
- 依赖外网 CDN：`three@0.160`、`@mediapipe/tasks-vision@0.10.3`（jsDelivr）、Google Fonts、MediaPipe 手势模型。
  国内网络若加载慢，圣诞树主体可能延迟出现。
- 手势需允许摄像头：距离 20–30cm、手倾斜约 45°、光线充足。
- 键盘快捷键：`空格` 聚合 / `Z` 散开 / `X` 抓照片 / 方向键旋转；鼠标拖动标题、滑块调密度与雪花。

## 部署

GitHub Pages：`main` 分支 / 根目录，直接托管 `index.html`。
