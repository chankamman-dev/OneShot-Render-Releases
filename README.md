<p align="center">
  <picture><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/cover-mobile.webp"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/cover.webp" width="100%" alt="OneShot Render · Windows x64 3D 模型预览与渲染。封面为同一机位下的月白石和青铜包浆实渲对照。"></picture>
</p>

<p align="center">
  <a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v2.14.3/OneShot-Render-2.14.3-Setup-x64.exe"><picture><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/get-stable-sm.webp"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/get-stable.webp" width="32%" alt="下载 2.14.3 稳定版安装包，EXE，143 MiB"></picture></a> <a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-3.0.0-Preview.5-AI-x64.zip"><picture><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/get-ai-sm.webp"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/get-ai.webp" width="32%" alt="下载 3.0 Preview 5 AI 完整版，ZIP，405 MiB"></picture></a> <a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-3.0.0-Preview.5-Portable-x64.zip"><picture><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/get-portable-sm.webp"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/get-portable.webp" width="32%" alt="下载 3.0 Preview 5 轻量版，ZIP，291 MiB"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/latest">稳定版说明</a> · <a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/tag/v3.0.0-preview.5">预览版说明</a> · <a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-P5-Aphrodite.zip">雕像工程</a> · <a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases">全部版本</a>
</p>

把 STL、OBJ 或 3MF 模型拖进 **OneShot Render**，选材质、摆灯，按 `F12` 出图。也可以从 ZBrush 直接发送模型。

日常使用建议选 **2.14.3 稳定版**。下方的材质节点和视口布光需要 **3.0 Preview 5**。两个便携包都支持光追，AI 完整版另含社区修改的静帧增强运行库。试用时请**另存工程副本**。

<details>
<summary><strong>下载、安装与显卡要求</strong></summary>

- **[稳定版 2.14.3](https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v2.14.3/OneShot-Render-2.14.3-Setup-x64.exe)**　保存作品，退出 OneShot Render 和 ZBrush，再运行安装包。默认安装到当前用户的应用程序目录。
- **[3.0 AI 完整版](https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-3.0.0-Preview.5-AI-x64.zip)** 或 **[3.0 轻量版](https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-3.0.0-Preview.5-Portable-x64.zip)**　任选一个 ZIP，完整解压到新的可写目录，运行 `OneShot Render.exe`，可与稳定版并存。[校验下载文件](https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/SHA256SUMS.txt)
- **显卡**　普通视口可独立使用。3.0 的视口光追和路径追踪需要支持 DXR 1.1 的显卡。AI 增强另需兼容的 NVIDIA 显卡和驱动，使用的[社区修改版 DLSS NR](https://github.com/RankFTW/rhi-repo/releases/tag/dlssnr-310.8.SF-v2) 没有 NVIDIA 数字签名。
- **工程兼容性**　含节点的 v12 工程和 v7 材质无法用 Preview 4 及更早版本打开。

GitHub 自动生成的 `Source code` 压缩包不含程序。

</details>

## 同一个模型，六种材质

<picture><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/materials-mobile.webp"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/materials.webp" width="100%" alt="同一个模型的六款节点材质，依次为青瓷金缮、酸枝木、潮汐釉、棋盘珐琅、暮色渐变和点阵铝。"></picture>

在 3.0 的「库 → 场景库」打开「节点材质练习」，用顶栏的「方案」切换材质。选中青瓷，进入「材质 → 编辑材质节点」，拖动「区间映射」的黑色标，就能改变金线的宽度。

[查看节点编辑器](https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/nodes.webp)　·　[下载青瓷金缮 8K 原图](https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-P5-Porcelain-Gold-8K.png)

## 在模型上移动高光

<a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-P5-Lighting.png"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/light.webp" width="100%" alt="在 OneShot Render 视口里拖动灯位和灯面，右侧可以精确调整参数。点击下载原尺寸截图。"></a>

在「灯光 → 布光」开启「视口布光」。点「定位高光」，在模型表面拖出想要的反光位置。拉动方块改变灯面大小，滚动滚轮调节亮度。

## 用雕像练习布光

<picture><source media="(min-width: 641px) and (prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/studio.webp"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/studio-still.webp" width="100%" alt="同一机位与布光下的月白石、青铜包浆和绛红釉。动图中主灯从左侧移到右侧再返回。"></picture>

从左到右是月白石、青铜包浆和绛红釉。打开 `Aphrodite-P5.mpscene`，切换到「五官」机位。对比方案 **01 和 02**，看灯面缩小后鼻梁的投影如何变硬。换到 **03**，观察主灯移到右侧后脸颊的明暗。

[**下载雕像工程 · 49 MiB**](https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-P5-Aphrodite.zip)　·　[仅下载离线演示 · 33 MiB](https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-Preview-5.html)　·　[查看布光动图](https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/studio.webp)

<details>
<summary><strong>首次使用与 ZBrush 联动</strong></summary>

- 按 `F1` 打开操作指南。3.0 支持 STL、OBJ、PLY、3MF、FBX、GLB、glTF 和 DAE。
- 在「设置 → ZBrush 联动」选择对应版本并安装插件。首次使用可运行双向测试。
- 在「设置 → 关于与更新」管理 GitHub 自动检查。程序只提示新版本，下载和安装由你决定。
- 雕像工程包已经包含离线演示页。只想看效果时，单独下载 HTML 文件，用浏览器打开即可比较九套方案、切换材质和慢放操作录屏。

</details>

---

雕像扫描来自 The Usher Gallery，Oliver Laric / [Lincoln 3D Scans](https://threedscans.com/lincoln/aphrodite/)，2013。
