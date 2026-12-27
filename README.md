# Process Simulate 模型库

**齿轮分拣 · 三种规格 · 六个独立组件**  
Three spur gears and matching twin-position nests for Siemens Tecnomatix Process Simulate.

[下载全部组件 / Download ZIP](https://github.com/corven66/Process-Simulate-Model-Library/archive/refs/heads/main.zip) · [English](#english) · [CC BY 4.0](LICENSE)

| 16 齿 · 蓝色 | 22 齿 · 绿色 | 28 齿 · 金色 |
| :---: | :---: | :---: |
| ![16 齿齿轮和双工位料座](previews/pair-16.jpg) | ![22 齿齿轮和双工位料座](previews/pair-22.jpg) | ![28 齿齿轮和双工位料座](previews/pair-28.jpg) |
| [G16_Blue](models/G16_Blue.cojt) · [Nest_S16](models/Nest_S16.cojt) | [G22_Jade](models/G22_Jade.cojt) · [Nest_M22](models/Nest_M22.cojt) | [G28_Bronze](models/G28_Bronze.cojt) · [Nest_L28](models/Nest_L28.cojt) |

图中齿轮已放大，便于查看齿形和键槽。下载解压后，用浏览器打开 **viewer.html**，选择「配对」即可按实际比例查看。支持拖动旋转、滚轮缩放和俯视，无需联网或安装插件。

## 选型与放置

单位为毫米。孔径采用建模标称值。每个料座有两个放置位，中心距为 560，台面高度为 880。数字牌标注对应齿数。

| 齿数 / Teeth | 齿顶圆直径 / OD | 齿宽 / Width | 孔径 / Bore | 定位环内径 / Ring ID |
| ---: | ---: | ---: | ---: | ---: |
| 16 | 180 | 30 | 44 | 206 |
| 22 | 240 | 36 | 60 | 266 |
| 28 | 300 | 42 | 78 | 326 |

例如，搭建 22 齿分拣工位时，复制完整的 `G22_Jade.cojt` 和 `Nest_M22.cojt` 文件夹到自己的资源库，保留目录名和内部文件。将两个组件插入研究后，以料座局部坐标系为基准，把齿轮底面中心对准 `(-280, 0, 880)` 或 `(280, 0, 880)`。在目标环境中复核单位、原点和朝向。

## 文件与验证

- 每个 `.cojt` 目录包含 JT 10.0 几何、`TuneData.xml` 和 `preview.bmp`。只看几何时可用支持 JT 10.0 的查看器打开 `.jt` 文件。
- 六件模型均已独立解码，核对了齿数、齿顶圆直径、厚度和定位环尺寸。[SHA256SUMS](SHA256SUMS) 可用于检查文件完整性。
- 公开副本使用独立的 XML 项目和组件标识。未对这些新标识逐件完成 Process Simulate 导入测试。模型用于仿真布局与教学，不含完整研究、控制程序、运动轨迹或生产验证。

## English

Download the ZIP and open **viewer.html** locally in a browser. Select **English** and switch between Pair, Gear and Nest. Pair view uses the same scale for both components. The cover images enlarge the gears for clarity.

Copy each complete `.cojt` folder into your resource library, keeping its name and contents intact. Insert the components into a study. In the local nest frame, align the bottom center of the gear with `(-280, 0, 880)` or `(280, 0, 880)` mm. Confirm units and orientation after insertion. Both positions are 560 mm apart. Bore diameters in the table are nominal.

All six JT 10.0 meshes were decoded independently. The public copies have fresh XML identifiers. Import with those identifiers has not been verified in Process Simulate. This library contains geometry for simulation and teaching. It includes no study, control logic or validated motion.

## 署名 / Attribution

© corven66 · [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) · [许可全文 / License text](LICENSE)

引用示例 / Suggested credit

> [Process Simulate Model Library](https://github.com/corven66/Process-Simulate-Model-Library) by [corven66](https://github.com/corven66), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

修改后请标注变更内容。If you modify the models, indicate what you changed.
