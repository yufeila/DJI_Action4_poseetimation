# D2.2 v2 状态快照

## 1. 当前结论

D2.2 v2 当前已经完成数据源补救阶段。  
当前阻塞点不再是 `scene_gt_info.json` 无效，而是 **D2.2 数据管线本身尚未正式启动**。

## 2. 已确认事实

### 2.1 本地代码状态

仓库当前已存在：

- `src/baseline_stage_2/__init__.py`
- `src/baseline_stage_2/geometry.py`
- `src/baseline_stage_2/stage2_data.py`
- `src/baseline_stage_2/stage2_train.py`
- `src/baseline_stage_2/prepare_dataset.py`

因此：

- 不需要再执行“把 `two_stage_baseline` 改名成 `baseline_stage_2`”

### 2.2 当前远程 D2.2 中断状态

远程 `src/baseline_stage_2/data/train` 当前状态：

- `train_bop`：已存在
- `train_yolo`：目录存在，但 `images/` 与 `labels/` 均为空
- `train_corner`：曾经只生成到部分 scenes，属于中断残留
- `train_roi`：尚未生成

结论：

- 上一版 D2.2 不能续跑
- 必须切换到新的 merged 多实例数据集后重新开始

### 2.3 当前补救进展

已确认新的多实例 shard 数据集：

- `demo-bin-picking_gpu0_multi_14x200_light`
- `demo-bin-picking_gpu1_multi_14x200_light`
- `demo-bin-picking_gpu3_multi_14x200_light`

它们的：

- `scene_gt.json` 正常
- `scene_camera.json` 正常
- corrected `finalize` 已完成
- `scene_gt_info.json` 已恢复为可用状态

已完成的代码修复：

- `mesh_as_trimesh()` 已补上对象 `scale`

已完成的 debug 结论：

- 修复前：单场景 `valid_bbox_count = 0`
- 修复后：单场景在 `object_unit=mm` 下提升到 `46`
- 修复后：单场景在原始 `object_unit=m` 下仍为 `0`
- 修复后：单场景在 `object_unit=m` 且 finalize 前临时将 `scene_gt.cam_t_m2c` 缩放到米单位后，提升到 `573`

当前判断：

- “对象尺度丢失”已经被确认是问题的一部分
- 当前正式 finalize 路径继续使用 `object_unit=m`
- standalone finalize 进入 `calc_gt_masks / calc_gt_info` 前，需要临时把 `scene_gt` 的平移量从毫米数值缩放到米单位
- 这个修复已经代码化，并通过单场景复验和三份 shard 的 corrected finalize 复验

## 3. 当前三卡多实例数据状态

正在使用的新数据来源为：

- `demo-bin-picking_gpu0_multi_14x200_light`
- `demo-bin-picking_gpu1_multi_14x200_light`
- `demo-bin-picking_gpu3_multi_14x200_light`

当前状态：

- 三份 shard 渲染完成
- 三份 shard corrected finalize 完成
- 三份 shard 已通过可用性验收
- 三份 shard 已 clean merge 成正式 detector 数据源

正式 merged 数据集：

- `/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light`

当前 merged 状态：

- `scene_count = 42`
- 主 YOLO 转换完成
- `images = 8396`
- `labels = 8396`
- 已生成 `d1_out_of_frame_standard/` 短期 D1 主训练集清单

实例数分布固定为：

- `1` 个：`40%`
- `2` 个：`35%`
- `3` 个：`15%`
- `4` 个：`10%`

## 4. D2.2 v2 启动条件

以下条件现在已经满足：

1. 三份 shard 数据全部完成渲染
2. 每个 chunk 都具备：
   - `render_done.json`
   - `finalize_done.json`
   - `scene_gt.json`
   - `scene_gt_info.json`
3. `scene_gt_info.json` 中的 `bbox_visib` 已确认有效
4. merged 数据集已生成
5. merged 数据集已通过 `D2.2-precheck`

结论：

- D2.2 v2 现在可以正式进入 `prepare_dataset.py` 阶段

## 5. 当前未完成项

- [x] 彻底修复 `finalize` 路径中的单位不一致
- [x] 在单场景上把 `valid_bbox_count` 提升到可接受水平
- [x] 三份 shard 的 corrected finalize 完成
- [x] 三份 shard 合并为 `demo-bin-picking_multi_42x200_light`
- [x] 对 merged 数据集执行 `D2.2-precheck`
- [x] 确认 `scene_gt_info.json` 可支持 `train_yolo`
- [ ] 正式启动 `prepare_dataset.py`
- [ ] 生成 `train_bop`
- [ ] 生成 `train_yolo`
- [ ] 生成 `train_corner`
- [ ] 生成 `train_roi`

## 6. 下一步

1. 以 `demo-bin-picking_multi_42x200_light` 为正式输入启动 `prepare_dataset.py`
2. 在 `src/baseline_stage_2/data/train` 下生成 `train_bop`
3. 生成 `train_yolo`、`train_corner`、`train_roi`
4. 输出 `train_roi/visualization/` 抽样结果，进入 D2.2 v2 正式验收
