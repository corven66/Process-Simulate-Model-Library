# 逐件来源与署名 · Sources and credits

以下 24 件模型均通过网络查找，来源为 [FreeCAD 社区零件库](https://github.com/FreeCAD/FreeCAD-library/tree/398e28462638aa1ce4d234d187b169a271d557bf) 的 STEP 文件。原模型版权归各自作者所有。每件的来源链接固定到本次使用的上游版本，署名依据提交记录及可用的作者元数据整理。上游仓库的[资产许可](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/LICENSE-Assets)明确涵盖 STEP 文件。随包附[许可原文](LICENSES/FreeCAD-CC-BY-3.0.txt)。

All 24 models below were found online in the FreeCAD Parts Library. The source STEP files and these adaptations are shared under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Credits list authors and contributors from the repository history and available document metadata. Each original file is linked at the exact revision used.

## 改动 · Changes

corven66 将 STEP 曲面离散成毫米制三角网格，合并成静态单件，平移至包围盒底面中心为原点，设置分类配色，生成 JT 8.1、组件目录和预览。Gantry 安装板另移除了一套完全重合的重复三角面。所有尺寸均为网格包围盒近似值，保留文件的原轴向。

corven66 tessellated the STEP files in millimetres, flattened each assembly into one static mesh, centered its bounding box in X and Y, set the lowest Z to zero, assigned display colors and created JT 8.1 files, component folders and previews. Duplicate coincident triangles were removed from Gantry. Dimensions are approximate mesh extents along the original axes.

## 工位配件 · Station accessories

| 组件 / Component | 原始文件 / Original STEP | 作者及贡献者 / Credits | 记录 / History |
|---|---|---|---|
| [EP01](models/FreeCAD/EP01.cojt) | [Pallet_EUR_1.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Logistics/Shipping%20Containers/Euro%20Palettes/Type%201/Pallet_EUR_1.step) | Sebastian Hoogen · Jeff Hayes | [71fb774](https://github.com/FreeCAD/FreeCAD-library/commit/71fb77430a7a49eb56747823c6035cc7ab96b4cc) · [21abae4](https://github.com/FreeCAD/FreeCAD-library/commit/21abae471c0b7715e6385e5f5e2f3fb2d8fe30f1) |
| [PM16_AB](models/FreeCAD/PM16_AB.cojt) | [PM-16-AB.STEP](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Electro-pneumatic/Fixings/PM-16-AB.STEP) | berserkdesign | [9360a5e](https://github.com/FreeCAD/FreeCAD-library/commit/9360a5e66f5c8c92590aa066bfde9f852515c10d) |
| [ChainLink](models/FreeCAD/ChainLink.cojt) | [cable-chain-link-25_5x16x12_5mm.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/cable-chain-links/cable-chain-link-25_5x16x12_5mm.step) | obijuan · WladIMirG | [6f071a4](https://github.com/FreeCAD/FreeCAD-library/commit/6f071a4bab37fff7784092548e6dbff21499b751) · [08f4c41](https://github.com/FreeCAD/FreeCAD-library/commit/08f4c41e15396cf5e7904997cb3713bd9c763378) |
| [MB1010](models/FreeCAD/MB1010.cojt) | [MaxSonar-MB1010.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Sensors/Ultrasonic%20Sensors/MaxSonar/MB1010/MaxSonar-MB1010.step) | Charles Fox | [71fae7e](https://github.com/FreeCAD/FreeCAD-library/commit/71fae7e9bd207078f3dc27efadd7a02da7e2efee) |

## 气缸 · Pneumatic cylinders

| 组件 / Component | 原始文件 / Original STEP | 作者及贡献者 / Credits | 记录 / History |
|---|---|---|---|
| [PM08](models/FreeCAD/PM08.cojt) | [PM-8-50-CYLINDER.STEP](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Electro-pneumatic/Cylinders/PM-8-50-CYLINDER.STEP) | berserkdesign | [9360a5e](https://github.com/FreeCAD/FreeCAD-library/commit/9360a5e66f5c8c92590aa066bfde9f852515c10d) |
| [PM16](models/FreeCAD/PM16.cojt) | [PM-16-100-CYLINDER.STEP](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Electro-pneumatic/Cylinders/PM-16-100-CYLINDER.STEP) | berserkdesign | [9360a5e](https://github.com/FreeCAD/FreeCAD-library/commit/9360a5e66f5c8c92590aa066bfde9f852515c10d) |
| [PM25](models/FreeCAD/PM25.cojt) | [PM-25-80-CYLINDER.STEP](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Electro-pneumatic/Cylinders/PM-25-80-CYLINDER.STEP) | berserkdesign | [9360a5e](https://github.com/FreeCAD/FreeCAD-library/commit/9360a5e66f5c8c92590aa066bfde9f852515c10d) |
| [PTR32](models/FreeCAD/PTR32.cojt) | [PTR-32-50-CYLINDER.STEP](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Electro-pneumatic/Cylinders/PTR-32-50-CYLINDER.STEP) | berserkdesign | [9360a5e](https://github.com/FreeCAD/FreeCAD-library/commit/9360a5e66f5c8c92590aa066bfde9f852515c10d) |

## 直线导向 · Linear motion

| 组件 / Component | 原始文件 / Original STEP | 作者及贡献者 / Credits | 记录 / History |
|---|---|---|---|
| [MGN12](models/FreeCAD/MGN12.cojt) | [LinearSlide-MGN12-Rail.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Bearings/linear_bearings/LinearSlide-MGN12-Rail.step) | Adrian McEwen | [4accf6e](https://github.com/FreeCAD/FreeCAD-library/commit/4accf6e0bd3b23bb8d9e7a55666628be761c3600) |
| [MGN12H](models/FreeCAD/MGN12H.cojt) | [LinearSlide-MGN12H.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Bearings/linear_bearings/LinearSlide-MGN12H.step) | Adrian McEwen | [4accf6e](https://github.com/FreeCAD/FreeCAD-library/commit/4accf6e0bd3b23bb8d9e7a55666628be761c3600) |
| [LM12UU](models/FreeCAD/LM12UU.cojt) | [LM12uu.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Bearings/linear_bearings/LM12uu.step) | Juan Gonzalez-Gomez (Obijuan) · Francisco · WladIMirG | [6f071a4](https://github.com/FreeCAD/FreeCAD-library/commit/6f071a4bab37fff7784092548e6dbff21499b751) · [7f6c942](https://github.com/FreeCAD/FreeCAD-library/commit/7f6c9424807aed71a6289e89337c48e3c27221dc) |
| [LMK10LUU](models/FreeCAD/LMK10LUU.cojt) | [LMK10luu.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Bearings/linear_bearings/LMK10luu.step) | Juan Gonzalez-Gomez (Obijuan) · diegotrap · WladIMirG | [6f071a4](https://github.com/FreeCAD/FreeCAD-library/commit/6f071a4bab37fff7784092548e6dbff21499b751) · [fd24c86](https://github.com/FreeCAD/FreeCAD-library/commit/fd24c868742a953b2652451eca47470c32931d4b) |

## 轴承座与支座 · Bearing and shaft supports

| 组件 / Component | 原始文件 / Original STEP | 作者及贡献者 / Credits | 记录 / History |
|---|---|---|---|
| [KFL08](models/FreeCAD/KFL08.cojt) | [KFL08.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Mountings/KFL08/KFL08.step) | hasecilu | [b7b292a](https://github.com/FreeCAD/FreeCAD-library/commit/b7b292a78388e117d7ac1ff9d9b7ee529a750fdd) |
| [KP08](models/FreeCAD/KP08.cojt) | [KP08.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Mountings/KP08/KP08.step) | hasecilu | [ca10f59](https://github.com/FreeCAD/FreeCAD-library/commit/ca10f59ea0bd20fc3aef493fca1974c70928b27c) |
| [SC8UU](models/FreeCAD/SC8UU.cojt) | [SC8UU.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Mountings/SC8UU/SC8UU.step) | hasecilu | [6dffa8e](https://github.com/FreeCAD/FreeCAD-library/commit/6dffa8e9586ccd6ce91c6061727bb9490fccc453) · [f6b82a3](https://github.com/FreeCAD/FreeCAD-library/commit/f6b82a3be91057bcb008a8de2ef6f60a50b2d9eb) · [b3ee3ae](https://github.com/FreeCAD/FreeCAD-library/commit/b3ee3aec4c213e53e2af2c8ebf936b94e17d89c2) |
| [SK08](models/FreeCAD/SK08.cojt) | [SK08-SK08.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Mountings/SK08/SK08-SK08.step) | hasecilu | [b342740](https://github.com/FreeCAD/FreeCAD-library/commit/b342740f9b9ecc63dab5855bab3b9fdf3e3e3488) |

## 传动 · Power transmission

| 组件 / Component | 原始文件 / Original STEP | 作者及贡献者 / Credits | 记录 / History |
|---|---|---|---|
| [GT2_16T](models/FreeCAD/GT2_16T.cojt) | [GT2_16T.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Pulleys/GT2_16T.step) | Daniel Stauffer · WladIMirG | [6f071a4](https://github.com/FreeCAD/FreeCAD-library/commit/6f071a4bab37fff7784092548e6dbff21499b751) · [745dd40](https://github.com/FreeCAD/FreeCAD-library/commit/745dd40d4c121d101512af2eef12b531f97f292b) |
| [GT2_Idler](models/FreeCAD/GT2_Idler.cojt) | [GT2_20T_Smooth_5mm_Bore.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Pulleys/GT2_20T_Smooth_5mm_Bore.step) | Márcio Pessoa · WladIMirG | [6f071a4](https://github.com/FreeCAD/FreeCAD-library/commit/6f071a4bab37fff7784092548e6dbff21499b751) · [2c128da](https://github.com/FreeCAD/FreeCAD-library/commit/2c128da9e2e22944ed68c54f42964cd8ea1ebddf) · [d9eb63b](https://github.com/FreeCAD/FreeCAD-library/commit/d9eb63b9709fd11ff20e12431905ab874eee9b14) |
| [T8_Flange](models/FreeCAD/T8_Flange.cojt) | [T8_Flange_nut.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Mountings/T8_screw_nut/Flange_nut/T8_Flange_nut.step) | hasecilu | [f3fc5ff](https://github.com/FreeCAD/FreeCAD-library/commit/f3fc5ffa6cb5972bea2be98f835cd3375db6dc33) · [792be62](https://github.com/FreeCAD/FreeCAD-library/commit/792be62dda7e8a711d3d046137405cf5b7f0eda7) |
| [T8_Mount](models/FreeCAD/T8_Mount.cojt) | [T8_housing_bracket.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Mountings/T8_housing_bracket/T8_housing_bracket.step) | hasecilu | [f3b1956](https://github.com/FreeCAD/FreeCAD-library/commit/f3b1956f06115e53e465b1411b5364d78a32b8b6) |

## 安装件 · Mounting hardware

| 组件 / Component | 原始文件 / Original STEP | 作者及贡献者 / Credits | 记录 / History |
|---|---|---|---|
| [V2020](models/FreeCAD/V2020.cojt) | [2020x50_V_slot_profile-Part.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Mountings/2020_V-slot_Al_extrusion/2020x50_V_slot_profile-Part.step) | hasecilu | [96d05f3](https://github.com/FreeCAD/FreeCAD-library/commit/96d05f357a2ac1fa4b98d01ed6b05e5e0ce8926c) |
| [VCorner](models/FreeCAD/VCorner.cojt) | [2020_corner_bracket-Corner.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Mountings/Corner/2020_corner_bracket-Corner.step) | hasecilu | [b342740](https://github.com/FreeCAD/FreeCAD-library/commit/b342740f9b9ecc63dab5855bab3b9fdf3e3e3488) |
| [Gantry](models/FreeCAD/Gantry.cojt) | [Gantry_plate_20mm_v_slot.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Mountings/Gantry_plate/Gantry_plate_20mm_v_slot.step) | hasecilu | [32e90f3](https://github.com/FreeCAD/FreeCAD-library/commit/32e90f3b554231f1c5c2e4251f8ebdaba3f3ebd6) |
| [DIN35](models/FreeCAD/DIN35.cojt) | [din_rail.step](https://github.com/FreeCAD/FreeCAD-library/blob/398e28462638aa1ce4d234d187b169a271d557bf/Mechanical%20Parts/Mountings/DIN%20rail%20EN60715/din_rail.step) | Charles Fox | [4ac697d](https://github.com/FreeCAD/FreeCAD-library/commit/4ac697daeacaff35e43889cff6da0816ebd91d6f) |

## 原有六件 · Original set

[G16_Blue](models/G16_Blue.cojt), [G22_Jade](models/G22_Jade.cojt), [G28_Bronze](models/G28_Bronze.cojt), [Nest_S16](models/Nest_S16.cojt), [Nest_M22](models/Nest_M22.cojt), [Nest_L28](models/Nest_L28.cojt) · [corven66](https://github.com/corven66/Process-Simulate-Model-Library) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## 权利反馈 · Rights requests

如有侵权或署名问题，请[提交反馈](https://github.com/corven66/Process-Simulate-Model-Library/issues/new?title=%5BRights%5D%20)，提供模型编号、原作链接和权属说明。核实后将按需删除相关模型或更正署名。请勿在公开 Issue 中提交私人证件或联系方式。

For attribution or infringement concerns, [open an issue](https://github.com/corven66/Process-Simulate-Model-Library/issues/new?title=%5BRights%5D%20) with the model ID, original source and a brief explanation. Verified issues will be addressed by removing the affected model or correcting its credit as appropriate. Do not post private documents in public issues.
