<p align="center">  
  <img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:3b5bfd,100:7c8cff&text=Hi%2C%20I%27m%20Kk&fontSize=30&fontColor=ffffff&animation=fadeIn" alt="Hi, I'm Kk" />
</p>

## 我的贡献：

腾讯 [TDesign MiniProgram](https://github.com/Tencent/tdesign-miniprogram)，随 [1.18.0](https://github.com/Tencent/tdesign-miniprogram/releases/tag/tdesign-miniprogram%401.18.0) 正式发布，npm `latest` 现在就是 1.18.0。

- [PR #4711](https://github.com/Tencent/tdesign-miniprogram/pull/4711)：Icon 指定 size 后首帧字号跳变，[issue #4706](https://github.com/Tencent/tdesign-miniprogram/issues/4706) 已关闭。
- [PR #4713](https://github.com/Tencent/tdesign-miniprogram/pull/4713)：TabBar 四个标签首帧内边距跳变，[issue #4707](https://github.com/Tencent/tdesign-miniprogram/issues/4707) 已关闭。按 review 意见把 crowded 同步并进 `updateChildren()`；维护者 APPROVED 之后自己补了子项移除时的边界修复。
- [PR #4745](https://github.com/Tencent/tdesign-miniprogram/pull/4745)：PullDownRefresh 在测量位置 `top` 为 `undefined` 时回退 `distanceTop`，避免 `max-height` 计算失效；[issue #4744](https://github.com/Tencent/tdesign-miniprogram/issues/4744) 已关闭，维护者 APPROVED 后合并。
- [PR #4748](https://github.com/Tencent/tdesign-miniprogram/pull/4748)：Toast `--td-toast-max-width` 大于 375rpx 时 `max-width` 不生效；根因是 `left: 50%` 压缩 fixed 根节点可用宽度，根节点补 `margin-right: -50vw` 把宽度补回，内容和文本节点保留收缩约束，miniprogram 与 uniapp 两边样式同步；[issue #3813](https://github.com/Tencent/tdesign-miniprogram/issues/3813) 已关闭，维护者 APPROVED 后合并。

待续.....

## 自己在维护的

[ai-memlint](https://github.com/Kk25380/ai-memlint)：本地只读审计 AI coding agent 的 memory 文件和 skill 目录，零依赖、不联网、不写任何平台的 memory 目录。CLI、loopback web viewer、JSON 报告三种输出。

[v0.1.0](https://github.com/Kk25380/ai-memlint/releases/tag/v0.1.0) 有 tag 和 Release；[CI](https://github.com/Kk25380/ai-memlint/actions/workflows/test.yml) 在 Node 18 / 20 / 22 三个版本跑 `npm test`，全绿。

## 现在在做什么

- 一个微信小程序工具合集：OCR、图片压缩、二维码、证件照换背景、PDF、工时计算这类小工具，纯前端，不依赖 API key
- 写能复用的 AI Skill：cinematic「自由感」摄影语法、高端香水与护肤海报的灯光方法论
- 用单文件 HTML 做 16:9 的概念动画，讲一个知识点就把真实数字讲透
- 【权臣】小游戏制作中....
- 地理教学工具制作中....

<p>  
  <img src="https://skillicons.dev/icons?i=js,ts,node,css,html,git,github,md&theme=light" alt="常用技术栈" height="36" />  
</p>

![ai-memlint stars](https://img.shields.io/github/stars/Kk25380/ai-memlint?style=flat-square&color=3b5bfd)

![TDesign 1.18.0](https://img.shields.io/badge/TDesign-1.18.0-3b5bfd?style=flat-square)

![node 18+](https://img.shields.io/badge/node-18%2B-3b5bfd?style=flat-square)

![MIT](https://img.shields.io/badge/license-MIT-3b5bfd?style=flat-square)

## 一些数字

![open issues](https://img.shields.io/github/issues/Kk25380/ai-memlint?style=flat-square&color=3b5bfd)

![commits this year](https://img.shields.io/github/commit-activity/y/Kk25380/ai-memlint?style=flat-square&color=3b5bfd)

<p>  
  <img src="https://ghchart.rshah.org/Kk25380" alt="贡献图" />  
</p>
