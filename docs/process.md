# 项目进度报告（Process）

本文档用于记录各个 Milestone 阶段的：

- 目标
- 实际完成情况
- 关键坑点
- 最终产出
- 对下一阶段的影响

当前时间节点已完成：

- `Milestone A: Task clarification`
- `Milestone B: Object-specific 3D asset construction`

当前正在执行：

- `Milestone C: Data pipeline`

---

## Milestone A: Task Clarification

### 目标

明确当前真实任务，而不是沿用旧的单实例假设。

### 最终结论

1. 输入必须是整张 RGB 图像，而不是默认单实例 ROI
2. 一张图中可能同时出现多个目标实例
3. 目标是操作者左右手腕上的两个 DJI Action 4
4. 多实例处理主参考是 `HCCEPose`
5. `BoxDreamer` 只作为次级参考，主要用于：
   - 8 角点表示
   - 阶段 2 网络设计灵感

### 对后续阶段的影响

- 旧的 `scenario1_single_instance` 不能再被误当成整个系统主线
- 后续基线必须支持 full-image multi-instance 任务设定

---

## Milestone B: Object-specific 3D Asset Construction

### 目标

构建一个能进入后续 Blender / BOP / render 数据链路的高保真 DJI Action 4 资产，使其尽量匹配真实视频中的：

- 几何比例
- 颜色
- 材质
- 反射
- 实例级标签
- 二维码 / fiducial 风格标识

### 关键输入

#### 真实视频证据

- `data/head_left_rgb_raw.mp4`

对应的视频分析结果已整理在：

- [docs/video_asset_audit/head_left_rgb_raw/asset_audit.md](/Users/yufei/claude_code/Coding_test/docs/video_asset_audit/head_left_rgb_raw/asset_audit.md)
- [docs/video_asset_audit/head_left_rgb_raw/asset_audit.json](/Users/yufei/claude_code/Coding_test/docs/video_asset_audit/head_left_rgb_raw/asset_audit.json)

#### 候选基模来源

本阶段实际使用的 Blender 工作目录为：

- `data/DJI_Action_4_3D_model/blender/Osmo Action 4 - Blender/`

当前目录下的主要文件包括：

1. `Osmo Action 4.blend`
   - 当前最终 Blender 主工作文件
   - 作用：Milestone B 的主要成果文件，后续贴标签、补二维码、导出 render 资产都应以此为中心

2. `Osmo Action 4.blend1`
   - Blender 自动备份文件
   - 作用：用于回退最近一次编辑，不作为正式交付资产

3. `Osmo_Action_4_Back_Screen.png`
   - 模型背屏相关贴图
   - 作用：用于背部显示面 / 屏幕区域材质

4. `Osmo_Action_4_Screen.png`
   - 正面或显示面相关贴图
   - 作用：用于屏幕相关视觉层

5. `Osmo_Action_4_Camera_Frame.png`
   - 镜头区 / 边框相关贴图
   - 作用：用于镜头区域或框体外观细节

6. `Osmo_Action_4_Black_Bump.png`
   - 黑色机身区域 bump 贴图
   - 作用：增强黑色机身表面微结构

7. `Osmo_Action_4_Frame_Bump.png`
   - 框体 bump 贴图
   - 作用：增强边框或外壳局部结构细节

8. `Osmo_Action_4_Matte_Gray02_Bump.png`
   - 哑光灰材质 bump 贴图
   - 作用：辅助塑料 / 边缘材质表现

9. `Osmo_Action_4_Noise_Bump.png`
   - 噪声 bump 贴图
   - 作用：用于避免表面过于光滑和计算机感

10. `decals/dji_004_labe.png`
   - `DJI-004` 标签贴花图
   - 作用：实例级标签恢复
   - 备注：文件名当前看起来可能少了一个字母 `l`，后续建议确认是否需要重命名为更规范的 `dji_004_label.png`

11. `decals/qr_marker.png`
   - 二维码 / fiducial 风格贴花图
   - 作用：实例级标记恢复

12. `uploads_files_5271164_Osmo+Action+4+-+Blender.zip`
   - 下载原包
   - 作用：保留原始来源与备份，不作为日常编辑入口

### 本阶段踩过的关键坑

#### 坑 1：把卖家交换格式误当成最终工程资产

早期拿到的格式包括：

- `FBX`
- `OBJ`
- `3DS`
- `3DM`
- `BIP`

后来确认：

- `OBJ` 引用了缺失的 `.mtl`，材质链路不完整
- `FBX` 导入 Blender 后几何可见，但材质/贴图关系丢失严重
- 卖家原始工作流更可能是：
  - `Rhino` 做几何
  - `KeyShot` 做渲染与材质
- 因此：
  - `FBX/OBJ` 只能视为交换格式
  - 不应误当成最终项目资产

#### 坑 2：错误理解屏幕显示内容

真实视频中两台相机都处于开机状态，屏幕内容会动态变化。  
最初容易误以为：

- 必须把真实视频中的动态画面完整复刻进 3D 模型

最终结论是：

- 屏幕几何必须保留
- 但错误的固定静态屏幕图比“黑屏 / 弱亮屏”更有害
- 对训练资产而言，当前阶段无需强行恢复真实动态画面
- 最稳妥策略是：
  - 保留屏幕外层材质
  - 内容层后续可做黑屏、弱亮屏或随机化

#### 坑 3：KeyShot 数值不能直接照抄到 Blender

实际迁移过程中发现：

- KeyShot 与 Blender 的粗糙度、颜色空间和材质模型并不一一对应
- 例如：
  - KeyShot 的 `RGB(57,57,57)` 在 Blender 的线性模式里直接输入会偏白
  - KeyShot 塑料粗糙度 `0` 在 Blender 里不应该机械设成 `0`

最终形成的方法是：

- KeyShot 只作为材质参考源
- Blender 中用 `Principled BSDF` 重建项目可用的材质系统
- 按“视觉等价”而不是“数值照抄”做映射

#### 坑 4：实例级标签不能再后拖

起初模型虽然有主几何和主材质，但缺：

- `DJI-004`
- 二维码 / fiducial

后续明确：

- 这些不是锦上添花，而是 sim-to-real 资产的重要组成部分
- 必须在 Milestone B 中作为正式组成部分补入

### 本阶段最终形成的成果

1. 已形成基于 Blender 的主工作资产：
   - `data/DJI_Action_4_3D_model/blender/Osmo Action 4 - Blender/Osmo Action 4.blend`

2. 已形成与视频证据对齐的建模原则：
   - 保留几何外形
   - 还原黑色机身与屏幕/镜头材质差异
   - 通过贴花方式补 `DJI-004` 与二维码

3. 已明确后续资产链路：
   - `Blender .blend` 是当前主编辑资产
   - 后续进入 render / BOP 链路前，需要导出：
     - `PLY`
     - `models_info.json`

### 当前状态判断

可以正式进入：

- `Milestone C: Data pipeline`

当前里程碑状态补充确认：

1. 当前主工作文件
   - `data/DJI_Action_4_3D_model/blender/Osmo Action 4 - Blender/Osmo Action 4.blend`
   已完成：
   - 材质整理
   - `DJI-004` 标签贴花
   - 二维码 / fiducial 贴花
2. 后续用于 render 的导出规范需要先定义：
   - 导出到 BlenderProc / HCCEPose 所需格式
   - 生成 `models_info.json`
   - 验证单位与 bounding box

### 对下一阶段的影响

Milestone C 不再应继续纠结：

- Rhino / KeyShot / 旧 `FBX/OBJ` 材质问题

后续应统一以：

- `data/DJI_Action_4_3D_model/blender/Osmo Action 4 - Blender/Osmo Action 4.blend`

作为当前高可信资产入口，开始：

- 模型导出
- BOP 接入
- synthetic render
- label validation

---

## Milestone C: Data Pipeline

### 当前状态

已开始执行 `Milestone C`，当前结论如下：

1. 已完成 `C1`
   - 已形成导出契约与目录契约文档：
     - [docs/Milestone_C_Data_Pipeline_Contract.md](/Users/yufei/claude_code/Coding_test/docs/Milestone_C_Data_Pipeline_Contract.md)
2. 已确认当前 `.blend` 是唯一高可信源资产
3. 已确认 Milestone C 最终模型交付应为：
   - `obj_000001.ply`
   - `models_info.json`
4. 已确认当前 `output/models/*` 早于最终 `.blend`，不能默认复用
5. 已完成 `C2`
   - 当前最终 `.blend` 已导出新 mesh：
     - `data/DJI_Action_4_3D_model/blender/Osmo Action 4 - Blender/Osmo Action 4.ply`
   - 已通过 `remote-workflow` 同步到远程：
     - `/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/code/models/obj_000001.ply`
6. 已完成 `C3`
   - 已在远程重新生成：
     - `/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/code/models/models_info.json`
   - 当前尺寸为：
     - `size_x = 0.07066458463668823`
     - `size_y = 0.032800016924738884`
     - `size_z = 0.044245630502700806`
   - 尺寸与 DJI Action 4 的真实物理尺度一致，可继续进入 render smoke test

### 本阶段新增坑点

1. Blender 新导出的 PLY 顶点不只包含 `x/y/z`，还包含 `s/t` UV 属性
2. 旧版 `extract_ply_bounds.py` 假定每个顶点只有 `12` 字节的 `xyz`
3. 因此首次远程生成的 `models_info.json` 出现错误结果：
   - `max_x/max_y/max_z = 1.0`
   - 尺寸错误膨胀到约 `1.035m`
4. 已修复方式：
   - 按 PLY header 动态解析 vertex properties
   - 正确计算 vertex stride 与 `x/y/z` 偏移
5. 修复后的脚本已同步到远程并完成重新生成

### 下一步

1. 进入 `C6`：
   - 最小 render smoke test
2. 检查 render 输出是否保留：
   - 标签
   - 二维码
   - 屏幕 / 镜头 / 机身材质
3. 继续推进：
   - `C7-C9`
   - image/label pair loading
   - 8 角点标签生成
   - heatmap 和 corner 可视化
