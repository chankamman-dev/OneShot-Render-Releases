<p align="center">
  <picture><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/cover-mobile.webp"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/cover.webp" width="100%" alt="OneShot Render · Windows x64 3D 模型预览与渲染。封面为同一机位下的月白石和青铜包浆实渲对照。"></picture>
</p>

<p align="center">
  <a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.1/OneShot-Render-3.0.1-Setup-x64.exe"><strong>下载 OneShot Render 3.0.1 正式版　·　Windows x64　·　556 MiB</strong></a>
</p>

<p align="center">
  <a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/tag/v3.0.1">更新说明</a>　·　<a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.1/SHA256SUMS.txt">SHA-256 校验</a>　·　<a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-P5-Aphrodite.zip">雕像工程</a>　·　<a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases">历史版本</a>
</p>

把 STL、OBJ 或 3MF 模型拖进 **OneShot Render**，选材质、摆灯，按 `F12` 出图。也可以从 ZBrush 直接发送模型。

**3.0.1 正式版** 可以直接在模型上画遮罩，混合两种材质或局部擦出透明效果。打开「Lumen 布光棚」调整灯位、光斑和轮廓光。按 `K` 打开资源库，试试内置的 12 个示例工程。安装包包含 16 张 2K HDR 和默认安装的 AI 静帧增强运行库。

<details>
<summary><strong>下载、安装与显卡要求</strong></summary>

- [**下载 3.0.1 安装包**](https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.1/OneShot-Render-3.0.1-Setup-x64.exe)　先保存作品并退出旧版 OneShot，用日常 Windows 账户运行安装程序。升级请沿用正式版目录，避开预览版解压目录。
- **按需选择**　AI 静帧增强默认勾选，可取消。预览完成后点「AI增强」查看分屏对比。常规渲染无需 AI 模块。
- **离线环境图库**　在「灯光 → 环境 → HDR 环境图库」直接切换 16 张来自 [Poly Haven 的 CC0 环境图](https://polyhaven.com/license)，保留已有个人图库。
- **显卡**　普通视口可独立使用。3.0 的视口光追和路径追踪需要支持 DXR 1.1 的显卡。AI 增强另需兼容的 NVIDIA 显卡和驱动，使用的[社区修改版 DLSS NR](https://github.com/RankFTW/rhi-repo/releases/tag/dlssnr-310.8.SF-v2) 没有 NVIDIA 数字签名。
- **工程兼容性**　含手绘遮罩或遮罩节点的工程使用 v15 格式。旧版无法打开，首次保存请另存副本。

GitHub 自动生成的 `Source code` 压缩包不含程序。

</details>

## 同一笔，金箔与镂空

<p align="center"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/df9ffe9712d62650a93d364c13f43e5d41d5a6e9/media/david-gold-301.png" width="49%" alt="大卫雕像的金箔材质遮罩"> <img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/df9ffe9712d62650a93d364c13f43e5d41d5a6e9/media/david-cut-301.png" width="49%" alt="同一遮罩切到透明度后的开口"></p>

打开「大卫 · 金箔遮罩」，按 `V` 查看黑白覆盖范围。把「作用于」从「材质混合」切到「透明度」，就能看到右图的开口。想自己试一笔，选中部件后按 `Shift + B`，模型无需 UV。

在「大卫 · 逆光日照」里，分别关闭背景灯和逆光，观察背景光斑与发梢亮边各由哪盏灯控制。

## 同一个模型，六种材质

<picture><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/materials-mobile.webp"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/materials.webp" width="100%" alt="同一个模型的六款节点材质，依次为青瓷金缮、酸枝木、潮汐釉、棋盘珐琅、暮色渐变和点阵铝。"></picture>

在 3.0 的「库 → 场景库」打开「节点材质练习」，用顶栏的「方案」切换材质。选中青瓷，进入「材质 → 节点」，拖动「区间映射」的黑色标，就能改变金线的宽度。

[节点编辑器](https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/nodes.webp) · [下载 8K 原图](https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-P5-Porcelain-Gold-8K.png)

## 在模型上移动高光

<a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-P5-Lighting.png"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/light.webp" width="100%" alt="在 OneShot Render 视口里拖动灯位和灯面，右侧可以精确调整参数。点击下载原尺寸截图。"></a>

在「灯光 → 布光」开启「视口布光」。点「定位高光」，在模型表面拖出想要的反光位置。拖动方块改变灯面大小，用滚轮调节亮度。

## 用雕像练习布光

<picture><source media="(min-width: 641px) and (prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/studio.webp"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/studio-still.webp" width="100%" alt="同一机位与布光下的月白石、青铜包浆和绛红釉。动图中主灯从左侧移到右侧再返回。"></picture>

从左到右是月白石、青铜包浆和绛红釉。打开 `Aphrodite-P5.mpscene`，切换到「五官」机位。对比方案 **01 和 02**，看灯面缩小后鼻梁的投影如何变硬。换到 **03**，观察主灯移到右侧后脸颊的明暗。

[**下载工程**](https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-P5-Aphrodite.zip) · [离线演示](https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-Preview-5.html) · [布光动图](https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/studio.webp)

<details>
<summary><strong>首次使用与 ZBrush 联动</strong></summary>

- 按 `F1` 打开操作指南。3.0 支持 STL、OBJ、PLY、3MF、FBX、GLB、glTF 和 DAE。
- 在安装向导中核对 ZBrush 2022–2026 的版本。已有的官方插件会自动更新绑定。安装完成后保存并重启 ZBrush，选「同步 → 发送当前」核对 OneShot 窗口显示 v3.0.1。
- 联动异常时，到新版「设置 → ZBrush 联动」核对路径并修复。可在「设置 → 系统诊断」查看或导出日志，日志不会自动上传。
- 在「设置 → 关于与更新」管理 GitHub 自动检查。程序只提示新版本，下载和安装由你决定。
- 雕像工程包（49 MiB）含三款独立材质和离线演示页。只想看效果时，单独下载演示页（33 MiB），用浏览器打开即可比较九套方案、切换材质和慢放操作录屏。

</details>

---

雕像扫描来自 The Usher Gallery，Oliver Laric / [Lincoln 3D Scans](https://threedscans.com/lincoln/aphrodite/)，2013。

大卫头像来自丹麦国家美术馆 [SMK · KAS2232](https://open.smk.dk/en/artwork/image/KAS2232)，公共领域。
