# 换账号后继续这个项目

对话记录跟着 Claude 账号走，换账号后看不到旧对话。但项目所需的一切都存在这个仓库里，新账号按下面做就能接着干。

## 东西都在哪

| 内容 | 位置 | 换账号后 |
|---|---|---|
| 设计决定、链接、流程说明 | `source/README.md`（最重要） | 跟仓库走，不受影响 |
| 画布全部画板 | `source/canvas/project/`（`*.dc.html` + `canvas.json` + `img/`） | 用这些文件可以在新账号里重建画布 |
| 交互 Demo 源码 | `source/demo/`、`source/tools/`；成品是根目录的 `index.html` | 不受影响，GitHub Pages 继续可用：https://sharonhuang777.github.io/POPUP/ |
| 开发交付（动效 Lottie / WebP、原生珍珠球等） | `source/handoff/`、`source/native/` | 不受影响 |
| Figma 设计稿 | Popup 北美：https://www.figma.com/design/inGVkstbsBcINjIRbensA5 | 属于 Figma 账号，和 Claude 账号无关，新账号重新连接 Figma 即可 |
| Claude 上的画布 / Demo 页面 | 画布 https://claude.ai/artifact/9zrdKt4LmmsFAKuxXrW3Y1 、Demo https://claude.ai/artifact/LK8xvNTr5zYUSJSfMW1Hih | 属于旧账号。旧账号还在时，可以在页面的「分享」里把编辑权限给新账号；否则在新账号里用仓库文件重新发布一份 |

## 新账号第一次对话怎么开头

1. 在新账号里连接 GitHub（能访问 `sharonhuang777/POPUP`），需要改设计稿的话也连接 Figma。
2. 新建一个 Project（比如「北美PopUP」），把下面这段放进 Project 的说明或一个文档里：

> 这是 POPUP 北美版本的设计与交互 demo 项目，我用中文沟通。
> 每次开始工作前，先通过 GitHub 打开仓库 sharonhuang777/POPUP，阅读 source/README.md 和 source/HANDOFF_新账号继续.md，里面有全部链接、demo 构建流程和已确定的设计决定。
> 画布源文件在 source/canvas/project/；如果旧画布链接打不开，就用这些文件重新发布一个设计画布，再把新链接写回 README。
> 修改画布前先读取画布最新版本（我会同时在上面编辑）；改完 demo 要同步推送到 GitHub 并更新 demo 页面。

3. 第一句话可以直接说：「读一下仓库的 README 和 HANDOFF，然后把画布在我这个账号里重新建出来」。

## 保持仓库是最新的

画布是在 Claude 页面上编辑的，仓库里是某一时刻的快照（见下方日期）。换账号前，在旧账号里说一句「把画布最新版本同步到 GitHub」，确保仓库里是最新的。

- 画布快照日期：2026-12-03（画布版本 1796283962-c493，39 个画板）
