# 顺手大匣 · UI 设计交付站

静态托管版，供开发按真实 UI 快照复原，不需要安装、不依赖后端。

## 在线地址

- 设计交付站：https://gxdbg27writing-studio.github.io/shunshoudaxia-handoff/
- 源仓库说明：https://github.com/gxdbg27writing-studio/shunshoudaxia/blob/feat/1.0.5-p0-loading/docs/design/UI设计交付站.md

## 包含什么

- 手机 390（28 页）、桌面 1100（23 页）、网页 1440（17 页），共 76 张真实渲染快照，另有 4 帧启动动画。
- 单位换算 10 个分类、设置 3 个子页、智能识别文字 / 语音两种模式、使用说明 / 问题反馈 / 服务条款 / 隐私政策 / 第三方许可。
- 左侧只列 4 个一级入口；悬浮或点击后在右侧弹出二级栏目与三级页，每行最多 4 栏、超出换行，二级只有一页时把自身补作三级；搜索为平铺结果弹层。
- 画布按住空格 + 左键拖动，不选中文字；支持缩放、8px 网格、标注读数、主题与字号回退说明。
- 交付站外壳默认浅色，可切深色；Logo 随底色转黑 / 白。

## 再生成

在源仓库根目录执行：

```powershell
npx vite build
node docs/design/handoff/capture.mjs
node docs/design/handoff/check.mjs
```

`capture.mjs` 会同时回写 HTML 内嵌数据；本仓库是发布产物，重新生成后用同样的目录覆盖即可。
