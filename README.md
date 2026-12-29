<p align="center">
  <picture><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/cover-mobile.webp"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/dc48b1da2eec42a91050b38d98fae8ca21992b82/media/cover.webp" width="100%" alt="OneShot Render · Windows x64 3D 模型预览与渲染。封面为同一机位下的月白石和青铜包浆实渲对照。"></picture>
</p>

<p align="center">
  <a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.2/OneShot-Render-3.0.2-Setup-x64.exe"><strong>下载 OneShot Render 3.0.2 正式版　·　Windows x64　·　556 MiB</strong></a>
</p>

<p align="center">
  <a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/tag/v3.0.2">更新说明</a>　·　<a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.2/SHA256SUMS.txt">SHA-256 校验</a>　·　<a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.0-preview.5/OneShot-Render-P5-Aphrodite.zip">雕像工程</a>　·　<a href="https://github.com/chankamman-dev/OneShot-Render-Releases/releases">历史版本</a>
</p>

把 STL、OBJ 或 3MF 模型拖进 **OneShot Render**，选材质、摆灯，按 `F12` 出图。也可以从 ZBrush 直接发送模型。

**3.0.2 正式版** 支持同步编辑共享材质，也能随时把单个部件分出来。顶栏拨轮可调焦距，新增的「无影棚」保留灯光并移除棚纸和地面。安装包内含 12 个示例工程、16 张 2K HDR 和可选的 AI 静帧增强组件。

[**试用 3.1 Preview 1**](https://github.com/chankamman-dev/OneShot-Render-Releases/releases/tag/v3.1.0-preview.1)　可与正式版并存。欢迎页可以转动光圈、换材质，安装结束后点「体验材质节点」直接打开极光示例。

<details>
<summary><strong>看看 3.1 的节点、光追和安装界面</strong></summary>

打开材质节点，按 `Shift + A` 或在空白处点右键。悬停看节点的效果和用途，按住 `Ctrl + Shift` 点一个输出口，单独检查这条分支。

![节点分类、搜索和悬停预览](media/node-guide-310.png)

用 `Shift + F12` 在节点工作台打开光追，可以切换预览模型和材质球。点「应用」会同步当前材质的所有关联部件。

![多输出纹理节点和光追预览](media/node-ports-310.png)

点顶栏太阳切换亮色，`F8` 固定当前画面做前后对照。

![亮色工作区和光圈示例](media/iris-light-310.png)

安装时可拖动光圈，点击下方三颗色球分别看橙釉、白瓷和变彩。预览版使用独立目录和偏好设置，保留现有 ZBrush 绑定。试用旧工程请另存副本。

![3.1 安装器](media/iris-setup-310.png)

</details>

<details>
<summary><strong>下载、安装与显卡要求</strong></summary>

- [**下载 3.0.2 安装包**](https://github.com/chankamman-dev/OneShot-Render-Releases/releases/download/v3.0.2/OneShot-Render-3.0.2-Setup-x64.exe)　先保存作品并退出旧版 OneShot，用日常 Windows 账户运行安装程序。升级请沿用正式版目录，避开预览版解压目录。
- **按需选择**　AI 静帧增强默认勾选，可取消。预览完成后点「AI增强」查看分屏对比。常规渲染无需 AI 模块。
- **离线环境图库**　在「灯光 → 环境」点当前环境图，可切换 16 张来自 [Poly Haven 的 CC0 环境图](https://polyhaven.com/license)，保留已有个人图库。
- **显卡**　普通视口可独立使用。3.0 的视口光追和路径追踪需要支持 DXR 1.1 的显卡。AI 增强另需兼容的 NVIDIA 显卡和驱动，使用的[社区修改版 DLSS NR](https://github.com/RankFTW/rhi-repo/releases/tag/dlssnr-310.8.SF-v2) 没有 NVIDIA 数字签名。
- **工程兼容性**　手绘遮罩至少需要 v15。无影棚、统一棚光和多视图外边距至少需要 v16。自定义场景材质名需要 v17。旧版无法打开新格式，请按提示另存副本。

GitHub 自动生成的 `Source code` 压缩包不含程序。

</details>

## 盒盖和盒身，一起改还是分开改？

按 `K`，从「场景库」打开「工艺漆盒」，选中盒盖。材质面板显示「共享 2 件」。拖动粗糙度，盒盖和盒身的高光会一起变化。

[![工艺漆盒的盒盖与盒身共用星砂蓝漆。右键盒盖可以解除材质链接。](https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/c22dd783d95efb631f4de23799184660959304c4/media/craft-linked-302.png)](https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/c22dd783d95efb631f4de23799184660959304c4/media/craft-linked-302.png)

- **只改盒盖**　右键盒盖，选「解除链接材质」。这一步保留原来的外观，接下来调参数只影响盒盖。按 `Ctrl + Z` 可撤销。
- **给材质起名**　右键「场景材质」里的材质球，选「[重命名材质…](https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/c22dd783d95efb631f4de23799184660959304c4/media/craft-rename-302.png)」，输入名称后按 `Enter`。名称随工程保存，库里的预设名保持不变。

## 镜头、布光与资源库

- **焦距拨轮**　横拖顶栏焦距或在拨轮上滚动，靠近 24、35、50、85 mm 时会吸附。按住 `Shift` 可微调。
- **无影棚**　在「场景环境」选择「无影棚」。需要纯白背景时，在「灯光 → 环境」选择白色，关闭「背景参与照明」。
- **统一棚光**　在「多视图 → 画布与排版」应用「手办八视图 · 统一棚光」。各视图转动模型，机位和灯光保持固定。
- **资源库**　用滚轮逐行浏览，`Ctrl + 滚轮` 缩放缩略图，`Shift + 滚轮` 翻页。材质、模型和场景都可切换小图、缩略图与列表。

## 同一笔，金箔与镂空

<p align="center"><img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/df9ffe9712d62650a93d364c13f43e5d41d5a6e9/media/david-gold-301.png" width="49%" alt="大卫雕像的金箔材质遮罩"> <img src="https://raw.githubusercontent.com/chankamman-dev/OneShot-Render-Releases/df9ffe9712d62650a93d364c13f43e5d41d5a6e9/media/david-cut-301.png" width="49%" alt="同一遮罩切到透明度后的开口"></p>

打开「大卫 · 金箔遮罩」，按 `V` 查看黑白覆盖范围。把「遮罩效果」从「材质混合」切到「透明度」，就能看到右图的开口。想自己试一笔，选中部件后按 `Shift + B`，模型无需 UV。可以从材质库直接拖到「上层材质」，点视口上方「完成」或按 `Esc` 退出绘制。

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
- 在安装向导中核对 ZBrush 2022–2026 的版本。已有的官方插件会自动更新绑定。安装完成后保存并重启 ZBrush，选「同步 → 发送当前」核对 OneShot 窗口显示 v3.0.2。
- ZBrush 2026 默认按子工具传送。需要给多边形组分别上材质时，勾选「按多边形组拆分」再发送。已有材质需要保留时，先用「仅新增」试发。
- 联动异常时，到新版「设置 → ZBrush 联动」核对路径并修复。可在「设置 → 系统诊断」查看或导出日志，日志不会自动上传。
- 在「设置 → 关于与更新」管理 GitHub 自动检查。程序只提示新版本，下载和安装由你决定。
- 雕像工程包（49 MiB）含三款独立材质和离线演示页。只想看效果时，单独下载演示页（33 MiB），用浏览器打开即可比较九套方案、切换材质和慢放操作录屏。

</details>

---

雕像扫描来自 The Usher Gallery，Oliver Laric / [Lincoln 3D Scans](https://threedscans.com/lincoln/aphrodite/)，2013。

大卫头像来自丹麦国家美术馆 [SMK · KAS2232](https://open.smk.dk/en/artwork/image/KAS2232)，公共领域。
