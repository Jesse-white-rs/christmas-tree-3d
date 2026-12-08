# 3D 圣诞树

一棵用 Three.js 制作的可交互圣诞树：彩灯闪烁、星星旋转、雪花飘落，支持拖拽旋转、滚轮缩放，还能输入名字生成专属祝福。

- 新版（积雪 + 松果）：https://jesse-white-rs.github.io/christmas-tree-3d/
- 版本对比（左右并排）：https://jesse-white-rs.github.io/christmas-tree-3d/compare.html
- 旧版（松针树冠）：https://jesse-white-rs.github.io/christmas-tree-3d/v1.html

## 技术要点

- Three.js 0.170.0（importmap + ES Module）
- 连续起伏的 LatheGeometry 树冠 + 程序化松针纹理（CanvasTexture + bumpMap）+ 2800 簇实例化松针
- 520 簇枝头积雪 + 30 枚带鳞片纹理的松果 + 地面薄雪
- 螺旋彩灯（自定义 ShaderMaterial 闪烁）
- UnrealBloomPass 辉光后处理
- OrbitControls 交互、Clock 动画循环、窗口自适应

## 本地预览

需要通过本地服务器打开（ES Module 不支持 file:// 协议）：

```bash
npx serve .
```

然后访问 `http://localhost:3000/compare.html` 查看对比。

## 部署

推送到 `main` 分支后，GitHub Actions 自动发布到 `gh-pages` 分支并更新 GitHub Pages。
