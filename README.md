# Process Simulate 模型库

30 件静态 JT / COJT 组件，可用于工位布局、分拣演示和教学。包含 3 组齿轮与双工位料座，以及 24 件由 FreeCAD 社区 STEP 文件转换的工位零件。

[**在线旋转预览**](https://corven66.github.io/showcase/model-library/index.html) · [下载全部 30 件](https://github.com/corven66/Process-Simulate-Model-Library/archive/refs/heads/main.zip) · [逐件来源与许可](SOURCES.md) · [English](#english) · [侵权反馈与删除申请](https://github.com/corven66/Process-Simulate-Model-Library/issues/new?title=%5BRights%5D%20)

## 齿轮与双工位料座 · 6 件

<p><a href="previews/pair-16.jpg"><img src="previews/pair-16.jpg" width="32%" alt="蓝色 16 齿齿轮与料座"></a> <a href="previews/pair-22.jpg"><img src="previews/pair-22.jpg" width="32%" alt="绿色 22 齿齿轮与料座"></a> <a href="previews/pair-28.jpg"><img src="previews/pair-28.jpg" width="32%" alt="金色 28 齿齿轮与料座"></a></p>

- **蓝色 16 齿**　[G16_Blue](models/G16_Blue.cojt) · [Nest_S16](models/Nest_S16.cojt)
- **绿色 22 齿**　[G22_Jade](models/G22_Jade.cojt) · [Nest_M22](models/Nest_M22.cojt)
- **金色 28 齿**　[G28_Bronze](models/G28_Bronze.cojt) · [Nest_L28](models/Nest_L28.cojt)

预览图放大了齿轮，便于查看齿形和键槽。要看实际比例，请解压 ZIP，用浏览器打开根目录的 `viewer.html`，选择「配对」。可离线旋转、缩放、切换俯视图和查看尺寸。

### 选型与放置

尺寸单位为毫米，孔径为建模标称值。每个料座有两个放置位，中心距 560，台面高度 880，数字牌标明配套齿数。

| 齿数 | 齿顶圆直径 | 齿宽 | 孔径 | 定位环内径 |
| ---: | ---: | ---: | ---: | ---: |
| 16 | 180 | 30 | 44 | 206 |
| 22 | 240 | 36 | 60 | 266 |
| 28 | 300 | 42 | 78 | 326 |

**以 22 齿工位为例**

1. 复制完整的 `G22_Jade.cojt` 和 `Nest_M22.cojt` 文件夹，保留原目录名以及内部的 `.jt`、`TuneData.xml` 和 `preview.bmp`。只看几何时可以直接打开 JT。
2. 将两个组件插入研究副本，以料座局部坐标系为基准，将齿轮底面中心对准左侧 `(-280, 0, 880)` 或右侧 `(280, 0, 880)`。
3. 在目标环境中复核单位、原点、朝向与装配关系。下方列出了已验证的范围。

## 网络收集 · 24 件

> **网络来源声明**　其中 24 件模型通过网络查找，取自 [FreeCAD 社区零件库](https://github.com/FreeCAD/FreeCAD-library)，原模型版权归各自作者所有。本仓库将 STEP 文件转换为 JT，按原资产许可 [CC BY 3.0](LICENSES/FreeCAD-CC-BY-3.0.txt) 分享。原有 6 件由 corven66 以 [CC BY 4.0](LICENSES/CC-BY-4.0.txt) 发布。
>
> **如有侵权，请联系删除。** 请在 [GitHub Issues](https://github.com/corven66/Process-Simulate-Model-Library/issues/new?title=%5BRights%5D%20) 中提供模型编号、原作链接和权属说明。核实后将按需删除相关模型或更正署名。请勿公开个人证件或敏感信息。

[![24 件 FreeCAD 社区组件，按下方六类排列](previews/FreeCAD.png)](previews/FreeCAD.png)

每行从左到右依次对应下列型号。点击型号可打开完整组件目录。

- **工位配件**　[欧标托盘 1 型](models/FreeCAD/EP01.cojt) · [PM 16 AB 气缸支架](models/FreeCAD/PM16_AB.cojt) · [电缆拖链单节](models/FreeCAD/ChainLink.cojt) · [MB1010 超声波传感器](models/FreeCAD/MB1010.cojt)
- **气缸**　[PM 8-50 气缸](models/FreeCAD/PM08.cojt) · [PM 16-100 气缸](models/FreeCAD/PM16.cojt) · [PM 25-80 气缸](models/FreeCAD/PM25.cojt) · [PTR 32-50 气缸](models/FreeCAD/PTR32.cojt)
- **直线导向**　[MGN12 直线导轨](models/FreeCAD/MGN12.cojt) · [MGN12H 滑块](models/FreeCAD/MGN12H.cojt) · [LM12UU 直线轴承](models/FreeCAD/LM12UU.cojt) · [LMK10LUU 法兰直线轴承](models/FreeCAD/LMK10LUU.cojt)
- **轴承座与支座**　[KFL08 菱形轴承座](models/FreeCAD/KFL08.cojt) · [KP08 立式轴承座](models/FreeCAD/KP08.cojt) · [SC8UU 直线轴承座](models/FreeCAD/SC8UU.cojt) · [SK08 光轴支座](models/FreeCAD/SK08.cojt)
- **传动**　[GT2 16 齿同步轮](models/FreeCAD/GT2_16T.cojt) · [GT2 光面惰轮](models/FreeCAD/GT2_Idler.cojt) · [T8 法兰螺母](models/FreeCAD/T8_Flange.cojt) · [T8 螺母支架](models/FreeCAD/T8_Mount.cojt)
- **安装件**　[2020 V 槽型材](models/FreeCAD/V2020.cojt) · [2020 直角连接件](models/FreeCAD/VCorner.cojt) · [V 槽滑台安装板](models/FreeCAD/Gantry.cojt) · [DIN 安装导轨](models/FreeCAD/DIN35.cojt)

## 使用与验证

- 网络模型使用 JT 8.1 静态三角网格，保留源文件轴向。底面包围盒中心为原点，单位为毫米。气缸、滑块和轴承不含运动副。
- 齿轮和料座保留 JT 10.0 几何。所有 30 个 JT 均已独立解码。可用 [SHA256SUMS](SHA256SUMS) 核对下载文件。
- 尚未在 Process Simulate 中逐件验证组件导入。使用前请在自己的研究副本中检查尺寸、朝向和装配关系。仓库不含完整仿真研究、机器人程序或经验证的生产参数。

## English

[Preview in 3D](https://corven66.github.io/showcase/model-library/index.html) or [download the library](https://github.com/corven66/Process-Simulate-Model-Library/archive/refs/heads/main.zip) and open **viewer.html** offline. Select **English** to browse 30 static components. Copy complete `.cojt` folders into your resource library and verify units and placement in a study copy.

**24 components** come from the [FreeCAD Parts Library](https://github.com/FreeCAD/FreeCAD-library). Their authors retain copyright. These JT 8.1 mesh conversions are licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). See [individual credits and changes](SOURCES.md). The six JT 10.0 gears and nests by corven66 are shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

All 30 JT files were independently decoded. Individual Process Simulate imports have not been verified. No joint definitions or motion programs are included. The previews enlarge the gears for clarity. Pair view uses a common scale, with placement points at `(-280, 0, 880)` and `(280, 0, 880)` mm in the nest frame.

**Rights and takedown requests** · [Open an issue](https://github.com/corven66/Process-Simulate-Model-Library/issues/new?title=%5BRights%5D%20) with the model ID, original source and a brief explanation. Verified concerns will be addressed by removal or corrected attribution.

[工程作品集](https://corven66.github.io/) · [工程复验工具](https://github.com/corven66/process-simulate-workflow) · [GitHub 主页](https://github.com/corven66)
