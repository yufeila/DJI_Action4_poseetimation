# D2.2 v2 执行指南

## 1. 用途

本文件用于本地维护 D2.2 v2 的执行顺序、检查点、恢复规则和命令模板。

目标：

- 避免服务器重启后丢失执行上下文
- 让 D2.2 可以按检查点续跑
- 固定“先 precheck，后 prepare_dataset”的流程

## 1.1 当前进度

截至当前：

- 三份 shard corrected finalize 已完成
- corrected shard 已 clean merge 为 `demo-bin-picking_multi_42x200_light`
- merged 数据集已完成主 YOLO 转换
- `images = 8396`
- `labels = 8396`
- `D2.2-precheck` 已通过

因此：

- 当前指南已进入“可以正式执行 `prepare_dataset.py`”状态

## 2. 前置检查

### 2.1 检查三份 shard 渲染状态

目标目录：

- `demo-bin-picking_gpu0_multi_14x200_light`
- `demo-bin-picking_gpu1_multi_14x200_light`
- `demo-bin-picking_gpu3_multi_14x200_light`

检查项：

- `train_pbr/`
- `scene_order.json`
- 每个 chunk 下：
  - `render_done.json`
  - `finalize_done.json`
  - `scene_gt.json`
  - `scene_gt_info.json`

### 2.2 检查 merged 数据集

目标目录：

- `/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light`

检查项：

- scene 数量是否为 `42`
- 每个 scene 是否都有：
  - `rgb/`
  - `scene_gt.json`
  - `scene_gt_info.json`
  - `scene_camera.json`

### 2.3 检查 `scene_gt_info.json` 是否有效

抽查至少 `3` 个 scenes，确认：

- `bbox_visib` 非全 `[-1,-1,-1,-1]`
- `visib_fract > 0`
- `px_count_visib > 0`

若不满足：

- 记录为 `D2.2-precheck failed`
- 不允许继续启动 `prepare_dataset.py`

### 2.4 检查是否命中“对象尺度丢失”补救分支

若出现以下现象：

- `scene_gt.json` 正常
- `RGB` 图像中肉眼可见目标
- 但 `scene_gt_info.json` 中大量出现：
  - `bbox_visib = [-1,-1,-1,-1]`
  - `px_count_visib = 0`
  - `px_count_all = 1/2`

则说明当前问题不再是普通渲染中断，而是进入了“对象尺度丢失 / finalize 单位链不一致”的补救分支。

处理规则：

- 不允许直接 merge
- 不允许直接执行 YOLO 转换
- 先修复 `mesh_as_trimesh()`
- 若当前数据链为 `object_unit=m` 的 standalone finalize，还必须在 finalize 前临时把 `scene_gt.cam_t_m2c` 缩放到米单位
- 先做单场景验证，再决定是否批量重跑

备注：

- 该补救分支在当前阶段已经执行完成
- 后续只有在重新渲染并再次出现无效 `scene_gt_info.json` 时才需要重启本分支

## 3. `prepare_dataset.py` 预期参数

正式数据源：

- `--dataset-root /workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light`

模型信息：

- `--models-info /workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/models/output/models_info.json`

默认输出根：

- `src/baseline_stage_2/data/train`

核心约束：

- `train_roi` 必须依赖 `train_yolo/labels`
- 不允许直接用 `corners_2d` 反推 ROI

## 4. 执行顺序

### 步骤 0：若命中补救分支，先做单场景验证

目标：

- 在批量重跑前确认 `finalize` 修复方向正确

完成标志：

- 单场景 `valid_bbox_count` 提升到可接受水平
  - 当前已验证参考值：`573 / 800`
- `bbox_visib` 不再全为 `[-1,-1,-1,-1]`
- `px_count_all` 不再只有 `1/2`

若该步骤未通过：

- 不允许进入后续批量 finalize
- 先继续排查单位链问题

备注：

- 当前仓库状态下，步骤 0 已完成并通过

### 步骤 A：建立 `train_bop`

完成标志：

- `src/baseline_stage_2/data/train/train_bop` 为有效软链接

### 步骤 B：生成 `train_yolo`

完成标志：

- `train_yolo/images`
- `train_yolo/labels`
- `autosplit_train.txt`
- `autosplit_val.txt`
- `yolo_configs/data_objs.yaml`

必须额外检查：

- `images/` 与 `labels/` 数量一致
- 至少存在多框样本

当前预检查参考：

- merged 根目录主 YOLO 转换结果：`8396` 张图、`8396` 个标签
- 这说明 `scene_gt_info.json` 已能够稳定支撑 `train_yolo`

### 步骤 C：生成 `train_corner`

完成标志：

- `42/42` scenes 都有：
  - `corner_heatmaps/`
  - `corner_targets.json`
- `summary.json` 存在

### 步骤 D：生成 `train_roi`

完成标志：

- `train_roi/images`
- `train_roi/labels`
- `roi_index.json`
- `split_train.json`
- `split_val.json`

必须额外检查：

- `roi_index.json` 记录数与文件数一致
- ROI 图像尺寸为 `256x256`
- heatmap 尺寸为 `[8,64,64]`

### 步骤 E：生成可视化

输出目录：

- `train_roi/visualization/`

第一版最低要求：

- `20` 张 train 抽样
- `10` 张 val 抽样

## 5. 中断恢复规则

1. 若 shard 渲染中断
- 先检查 `render_done.json` / `finalize_done.json`
- 只补跑未完成 chunk

2. 若 merged 尚未生成
- 不允许提前执行 D2.2

2.1 若 shard 的 `scene_gt_info.json` 已生成但无效
- 不要只看 `finalize_done.json`
- 必须抽查 `bbox_visib`、`px_count_visib`
- 若无效，先进入补救分支，不允许继续 merge

3. 若 `train_yolo` 为空
- 优先检查 merged 数据集的 `scene_gt_info.json`
- 不要直接跳到 `train_corner` 或 `train_roi`

3.1 若 merged 已完成主 YOLO 转换，但 `train_yolo` 仍为空
- 优先确认 `prepare_dataset.py` 使用的输入根目录是否确实指向 merged
- 不要误用已废弃的 `gpu3_reverse_20x100`

4. 若 `train_corner` 部分完成
- 只补缺失 scenes
- 不要整目录删除重跑，除非 summary 与实际目录严重不一致

5. 若 `train_roi` 部分完成
- 先核对 `roi_index.json` 与文件数是否一致
- 若不一致，记录缺失范围，再决定是否局部重建

## 6. 常见故障与排查

### 故障 1：`train_yolo/images` 和 `labels` 为空

高概率原因：

- `scene_gt_info.json` 无效
- `bbox_visib` 全为 `[-1,-1,-1,-1]`

处理：

- 停止 D2.2
- 回到 merged 数据集 precheck

备注：

- 当前 merged 主 YOLO 转换已经通过，因此后续若再出现该故障，优先怀疑 `prepare_dataset.py` 的输入路径或输出路径配置错误

### 故障 1.1：`scene_gt_info.json` 存在，但几乎全是无效 bbox

高概率原因：

- `finalize` 路径重载对象后尺寸不对
- `mesh_as_trimesh()` 丢失对象 `scale`
- `scene_gt.cam_t_m2c` 仍是 BOP 毫米数值，但 standalone finalize 用米单位 mesh 直接重渲

当前正式补救：

- `object_unit` 固定用 `m`
- 在 standalone finalize 进入 `calc_gt_masks / calc_gt_info` 前，临时将 `scene_gt.cam_t_m2c` 乘 `0.001`
- 仍存在 `object_unit` 链路不一致

处理：

- 先修复 `mesh_as_trimesh()` 的 `scale` 导出
- 先做单场景 debug finalize
- 不要直接批量重跑三份 shard

### 故障 2：`train_corner` 只生成部分 scenes

高概率原因：

- 服务器重启或远程进程中断

处理：

- 统计缺失 scenes
- 仅补缺失 scenes

### 故障 3：ROI 可视化显示裁剪不正确

高概率原因：

- bbox 与 corner 实例顺序不对齐
- padding 太小或太大

处理：

- 先检查实例对齐
- 再调整 `padding_scale`

## 7. 当前默认参数

- merged 数据集：`demo-bin-picking_multi_42x200_light`
- ROI padding：`1.20`
- ROI image size：`256`
- ROI heatmap size：`64`
- split：`scene-level 90/10`

## 8. 当前补救状态

截至当前版本：

- `mesh_as_trimesh()` 已补上对象 `scale`
- 单场景 debug 在 `object_unit=mm` 下从 `valid_bbox_count=0` 提升到 `46`
- 但仍未达到可批量重跑的程度

因此当前默认策略是：

- 继续单场景排查
- 暂不批量重跑三份 shard
