# RcHarness 官网

RcHarness 的官方网站，介绍首次使用向导、蓝牙遥控器的按住说话、按键映射、应用 Harness、常用语与组合动作，提供真实软件截图、使用指南和软硬件推荐。

[访问官网](https://rcharness.tokenzz.vip) · [RcHarness 最新发布页](https://github.com/tokenzz-vip/RcHarness/releases/latest)

使用原生 HTML、CSS 与 JavaScript，无生产依赖。下载入口统一指向 GitHub 的 `/releases/latest`，由 GitHub 自动跳转到最新版发布页，发布新版后无需修改官网链接。

首页、推荐页和使用指南的桌面导航在「常见问题」后提供「关注」入口，移动端在导航菜单内提供，可展开 Tokenzz 的抖音与小红书二维码，点击图片可保存。二维码素材由账号所有者提供。

```sh
# 本地预览（http://127.0.0.1:4173）
npm run dev

# 将公开文件整理到 _site，供 GitHub Pages 发布
npm run build
```

npm 脚本复用 Python 3，无需运行 `npm install`。也可直接执行 `python3 -m http.server 4173 --bind 127.0.0.1` 和 `python3 scripts/build.py`。

官网内容及页面截图对应 RcHarness v1.8.0（2026-12-01 发布）。`assets/latest/` 中的浅色和深色 WebP 图片由同级 RcHarness 的 v1.8.0 本地构建通过 `--render-settings`（深色附加 `--dark`）导出，覆盖按键映射、Harness、快速切换、连接与语音、常用语、快捷键浮窗和设置向导。素材中的连接和应用运行状态为演示数据。社交分享图使用同一版本的按键映射界面。

设计方向与核对记录见 [页面优化记录](docs/design-review.md)。设计检查采用 [unslop](https://heydamir.design/unslop)，作者为 [Damir Sokolovsky（@heydamir）](https://x.com/heydamir)，CC BY 4.0。

首次使用向导的介绍位于首页「使用方法」、产品界面标签与常见问题，以及使用指南的「首次使用」和「配置语音输入」章节。
