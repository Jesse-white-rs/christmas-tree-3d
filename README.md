# 3D 照片圣诞树

一棵用 Three.js 制作的可交互照片墙圣诞树：树上挂着 128 张照片，支持上传自己的照片（最多 60 张）、点击看大图、星星旋转、雪花飘落、拖拽旋转、滚轮缩放，还能输入名字生成专属祝福。

在线地址：https://jesse-white-rs.github.io/christmas-tree-3d/

## 使用方式

- 点击「上传照片」或直接把图片拖到页面里，即可替换默认照片卡
- 点击树上的任意照片可查看大图，按 Esc 或点击空白处关闭
- 「飘雪」「微光」「旋转」三个开关可分别控制对应效果
- 双击页面进入全屏

> 上传的照片只在浏览器本地处理，不会上传到任何服务器。

## 技术要点

- Three.js 0.170.0（importmap + ES Module）
- 分层圆锥树体 + 螺旋金线 + 照片卡片（CanvasTexture）
- 照片始终朝向相机（billboard），带轻微上下浮动
- UnrealBloomPass 辉光、OrbitControls 交互、Clock 动画循环、窗口自适应

## 本地预览

需要通过本地服务器打开（ES Module 不支持 file:// 协议）：

```bash
npx serve .
```

## 部署

推送到 `main` 分支后，GitHub Actions 自动发布到 `gh-pages` 分支并更新 GitHub Pages。
