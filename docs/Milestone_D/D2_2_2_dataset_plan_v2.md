# D2.2 v2 单实例 Estimate Network 数据集生成计划

## 1. 目标

- 为阶段 2 单实例角点热力图网络准备可训练的 ROI 数据集
- 严格保持数据链：`train_bop -> train_yolo -> train_corner -> train_roi`
- 明确约束：`train_roi` 必须严格依赖 `train_yolo/labels`，不能直接由 `corners_2d` 反推 ROI

## 2. 当前正式数据源

D2.2 v2 当前统一使用多实例正向渲染 merged 数据集，不再保留旧数据源分支。

## 3. 正式数据源细节

当前已完成三份 shard 的 corrected finalize，并已 clean merge 为正式总数据集：

- `demo-bin-picking_gpu0_multi_14x200_light`
- `demo-bin-picking_gpu1_multi_14x200_light`
- `demo-bin-picking_gpu3_multi_14x200_light`

默认 merged 根目录固定命名为：

- `/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light`

该数据集目标属性固定为：

- `42` 个 scenes
- 每个 scene `200` 帧
- 每个 scene 目标实例数分布：
  - `1` 个：`40%`
  - `2` 个：`35%`
  - `3` 个：`15%`
  - `4` 个：`10%`

## 4. 目录结构

```text
src/baseline_stage_2/
|--- __init__.py
|--- geometry.py
|--- stage2_data.py
|--- stage2_train.py
|--- prepare_dataset.py
|--- data/
     |--- train/
     |    |--- train_bop
     |    |--- train_yolo
     |    |--- train_corner
     |    |--- train_roi
     |--- test/
          |--- README.md
```

说明：

- 当前仓库已经存在 `src/baseline_stage_2/`
- 不再执行“把 `two_stage_baseline` 改名成 `baseline_stage_2`”

## 5. 数据生成顺序

### 5.1 `train_bop`

- 将 `train_bop` 软链接到 merged 多实例数据集根目录

### 5.2 `train_yolo`

- 复用 `s3_p1_prepare_yolo_label.py` / `yolo_train.label`
- 必须显式传 `models_info_path`
- 输出固定为：
  - `images/`
  - `labels/`
  - `autosplit_train.txt`
  - `autosplit_val.txt`
  - `yolo_configs/data_objs.yaml`

### 5.3 `train_corner`

- 由 `generate_corner_heatmaps.py` 从 `train_bop/train_pbr` 生成
- 输出固定为：
  - `<scene>/corner_heatmaps/*.npz`
  - `<scene>/corner_targets.json`
  - `summary.json`

### 5.4 `train_roi`

- 严格遍历 `train_yolo/images` 与同名 `train_yolo/labels`
- 每个 YOLO bbox 生成一个 ROI 样本
- ROI 裁剪规则固定：
  - 输入框：`yolo_bbox_xyxy`
  - 先扩成方形
  - `padding_scale = 1.20`
  - ROI 图像 resize 到 `256x256`
  - ROI heatmap resize 到 `64x64`

输出固定为：

- `images/<sample_id>.jpg`
- `labels/<sample_id>.npz`
  - `heatmaps [8,64,64]`
  - `corners_roi [8,2]`
  - `corner_visibility [8]`
  - `roi_box_xyxy [4]`
  - `yolo_bbox_xyxy [4]`
- `roi_index.json`
- `split_train.json`
- `split_val.json`

### 5.5 可视化

在 `train_roi/visualization/` 下输出抽样结果，第一版至少包含：

- `roi.jpg`
- `corners_overlay.jpg`
- `heatmap_overlay.jpg`
- `sample_record.json`

## 6. D2.2-precheck

正式启动 `prepare_dataset.py` 之前，必须通过以下检查：

1. 三份 shard 数据都已完成渲染
2. 每个 chunk 都具备：
   - `render_done.json`
   - `finalize_done.json`
   - `scene_gt.json`
   - `scene_gt_info.json`
3. 三份 shard 已合并为 merged 数据集
4. merged 数据集抽查确认：
   - `bbox_visib` 非全 `[-1,-1,-1,-1]`
   - `visib_fract > 0`
   - `px_count_visib > 0`

若 precheck 不通过：

- 不允许继续生成 `train_yolo`
- 不允许继续生成 `train_roi`

当前状态：

- 以上 precheck 已通过
- 当前可以正式进入 `prepare_dataset.py`

## 7. 验收标准

- `train_yolo/images` 与 `train_yolo/labels` 数量一致
- 至少存在多框样本
- `train_corner` 覆盖 `42/42` scenes
- `train_roi/images` 与 `train_roi/labels` 数量一致
- `roi_index.json` 记录数与文件数一致
- `image` shape 为 `[3, 256, 256]`
- `heatmaps` shape 为 `[8, 64, 64]`
- `train_roi/visualization/` 至少输出 `20 train + 10 val`

## 8. 风险点

1. merged 数据集若 `scene_gt_info.json` 仍不稳定，则 D2.2 v2 仍无法启动
2. 多实例样本中 YOLO bbox 与 `corner_targets.json` 的实例顺序可能不一致，需要在 ROI 生成前校验实例对齐规则
3. ROI padding 若过大，会降低目标在 `256x256` 中的像素占比；若过小，可能裁掉角点
4. 当前仅定义文档与代码设计稿，不立即修改 `prepare_dataset.py`
