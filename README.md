# Process Simulate 模型库

**30 件静态组件** · 24 件网络收集模型，6 件齿轮与配套料座。适用于工位布局、分拣演示和教学。

[下载全部 30 件](https://github.com/corven66/Process-Simulate-Model-Library/archive/refs/heads/main.zip) · [逐件来源与许可](SOURCES.md) · [English](#english) · [侵权反馈与删除申请](https://github.com/corven66/Process-Simulate-Model-Library/issues/new?title=%5BRights%5D%20)

> **网络来源声明**　其中 24 件模型通过网络查找，取自 [FreeCAD 社区零件库](https://github.com/FreeCAD/FreeCAD-library)，原模型版权归各自作者所有。本仓库将 STEP 文件转换为 JT，按原资产许可 [CC BY 3.0](LICENSES/FreeCAD-CC-BY-3.0.txt) 分享。原有 6 件由 corven66 以 [CC BY 4.0](LICENSES/CC-BY-4.0.txt) 发布。
>
> **如有侵权，请联系删除。** 请在 [GitHub Issues](https://github.com/corven66/Process-Simulate-Model-Library/issues/new?title=%5BRights%5D%20) 中提供模型编号、原作链接和权属说明。核实后将按需删除相关模型或更正署名。请勿公开个人证件或敏感信息。

解压后用浏览器打开 **viewer.html**，可离线切换模型、旋转、缩放和查看尺寸。使用时复制完整的 `.cojt` 文件夹，保留其中的 `.jt`、`TuneData.xml` 和 `preview.bmp`。只查看几何时可以直接打开 JT 文件。

## 网络收集 · 24 件

下图从左至右与表格各行一一对应。点击型号可进入组件目录。

![托盘、气缸、导轨、轴承座、传动与安装件](previews/FreeCAD.png)

| 类别 | ① | ② | ③ | ④ |
| --- | --- | --- | --- | --- |
| 工位配件 | [欧标托盘 1 型](models/FreeCAD/EP01.cojt) | [PM 16 AB 气缸支架](models/FreeCAD/PM16_AB.cojt) | [电缆拖链单节](models/FreeCAD/ChainLink.cojt) | [MB1010 超声波传感器](models/FreeCAD/MB1010.cojt) |
| 气缸 | [PM 8-50 气缸](models/FreeCAD/PM08.cojt) | [PM 16-100 气缸](models/FreeCAD/PM16.cojt) | [PM 25-80 气缸](models/FreeCAD/PM25.cojt) | [PTR 32-50 气缸](models/FreeCAD/PTR32.cojt) |
| 直线导向 | [MGN12 直线导轨](models/FreeCAD/MGN12.cojt) | [MGN12H 滑块](models/FreeCAD/MGN12H.cojt) | [LM12UU 直线轴承](models/FreeCAD/LM12UU.cojt) | [LMK10LUU 法兰直线轴承](models/FreeCAD/LMK10LUU.cojt) |
| 轴承座与支座 | [KFL08 菱形轴承座](models/FreeCAD/KFL08.cojt) | [KP08 立式轴承座](models/FreeCAD/KP08.cojt) | [SC8UU 直线轴承座](models/FreeCAD/SC8UU.cojt) | [SK08 光轴支座](models/FreeCAD/SK08.cojt) |
| 传动 | [GT2 16 齿同步轮](models/FreeCAD/GT2_16T.cojt) | [GT2 光面惰轮](models/FreeCAD/GT2_Idler.cojt) | [T8 法兰螺母](models/FreeCAD/T8_Flange.cojt) | [T8 螺母支架](models/FreeCAD/T8_Mount.cojt) |
| 安装件 | [2020 V 槽型材](models/FreeCAD/V2020.cojt) | [2020 直角连接件](models/FreeCAD/VCorner.cojt) | [V 槽滑台安装板](models/FreeCAD/Gantry.cojt) | [DIN 安装导轨](models/FreeCAD/DIN35.cojt) |

## 齿轮与双工位料座 · 6 件

| 16 齿 · 蓝色 | 22 齿 · 绿色 | 28 齿 · 金色 |
| :---: | :---: | :---: |
| ![16 齿齿轮和双工位料座](previews/pair-16.jpg) | ![22 齿齿轮和双工位料座](previews/pair-22.jpg) | ![28 齿齿轮和双工位料座](previews/pair-28.jpg) |
| [G16_Blue](models/G16_Blue.cojt) · [Nest_S16](models/Nest_S16.cojt) | [G22_Jade](models/G22_Jade.cojt) · [Nest_M22](models/Nest_M22.cojt) | [G28_Bronze](models/G28_Bronze.cojt) · [Nest_L28](models/Nest_L28.cojt) |

图中齿轮已放大，便于查看齿形和键槽。下载解压后，用浏览器打开 **viewer.html**，选择「配对」即可按实际比例查看。支持拖动旋转、滚轮缩放和俯视，无需联网或安装插件。

### 选型与放置

单位为毫米。孔径采用建模标称值。每个料座有两个放置位，中心距为 560，台面高度为 880。数字牌标注对应齿数。

| 齿数 / Teeth | 齿顶圆直径 / OD | 齿宽 / Width | 孔径 / Bore | 定位环内径 / Ring ID |
| ---: | ---: | ---: | ---: | ---: |
| 16 | 180 | 30 | 44 | 206 |
| 22 | 240 | 36 | 60 | 266 |
| 28 | 300 | 42 | 78 | 326 |

例如，搭建 22 齿分拣工位时，复制完整的 `G22_Jade.cojt` 和 `Nest_M22.cojt` 文件夹到自己的资源库，保留目录名和内部文件。将两个组件插入研究后，以料座局部坐标系为基准，把齿轮底面中心对准 `(-280, 0, 880)` 或 `(280, 0, 880)`。在目标环境中复核单位、原点和朝向。

## 使用与验证

- 网络模型使用 JT 8.1 静态三角网格，保留源文件轴向。底面包围盒中心为原点，单位为毫米。气缸、滑块和轴承不含运动副。
- 齿轮和料座保留 JT 10.0 几何。所有 30 个 JT 均已独立解码。可用 [SHA256SUMS](SHA256SUMS) 核对下载文件。
- 尚未在 Process Simulate 中逐件验证组件导入。使用前请在自己的研究副本中检查尺寸、朝向和装配关系。仓库不含完整仿真研究、机器人程序或经验证的生产参数。

## English

[Download the library](https://github.com/corven66/Process-Simulate-Model-Library/archive/refs/heads/main.zip) and open **viewer.html** offline. Select **English** to browse 30 static components. Copy complete `.cojt` folders into your resource library and verify units and placement in a study copy.

**24 models were found online** in the [FreeCAD Parts Library](https://github.com/FreeCAD/FreeCAD-library). Their authors retain copyright. These JT 8.1 mesh conversions are licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). See [individual credits and changes](SOURCES.md). The six JT 10.0 gears and nests by corven66 are shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

All 30 JT files were independently decoded. Individual Process Simulate imports have not been verified. No joint definitions or motion programs are included. The cover enlarges the gears for clarity. Pair view uses a common scale, with seats at `(-280, 0, 880)` and `(280, 0, 880)` mm in the nest frame.

**Rights and takedown requests** · [Open an issue](https://github.com/corven66/Process-Simulate-Model-Library/issues/new?title=%5BRights%5D%20) with the model ID, original source and a brief explanation. Verified concerns will be addressed by removal or corrected attribution.
