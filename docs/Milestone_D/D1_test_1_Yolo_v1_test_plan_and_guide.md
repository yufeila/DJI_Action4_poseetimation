# D1 YOLOv11 测试计划与执行指南

### 1. 测试目标
- 验证 YOLOv11 detector 对单/多目标的检测稳定性。
- 重点评估**边缘残缺目标**与**真实视频场景**下的检测能力。
- 确认预测框是否足以支持 D2 阶段的 1.2x ROI 裁剪需求。

### 2. 测试权重 (Short Baseline)
- **部署权重路径**: `/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/runs_d1_short/detection/obj_s_d1_short/yolo11-detection-obj_s_d1_short.pt`（位于远程服务器上）

### 3. 第一阶段：测试集图片检测可视化 (Sample Image Test)
- **抽样策略 (共 6 张)**:
  - 2 张：单目标、完整可见。
  - 2 张：双目标、完整同框。
  - 2 张：双目标、其中一个目标部分出画（边缘残缺）。
- **图片来源**: `d1_out_of_frame_standard/autosplit_val_d1_short.txt`
- **执行命令 (示例)**:
```bash
python src/HCCEPose/s3_p3_test_yolo_d1.py \
  --weights /path/to/weights/yolo11-detection-obj_s_d1_short.pt \
  --source docs/Milestone_D/samples_list.txt \
  --imgsz 640 \
  --conf 0.25 \
  --save-dir src/output/tests/d1_yolo_short/images/
```

### 4. 第二阶段：测试视频逐帧检测 (Video Tracking Test)

#### A. HCCEPose 示例视频 (Smoke Test)
- **输入视频**: `src/HCCEPose/test_videos/VID_20251009_141247.mp4`
- **目的**: 快速验证推理脚本对完整视频流的稳定性。

#### B. 项目真实视频 (Real Video Main Test)
- **输入视频**: `/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/data/head_left_rgb_raw.mp4` (3248 x 2464)
- **目的**: 核心验证真实双目标检测的稳定性，检查是否有频繁的漏检或跳变。

#### 执行命令 (示例):
```bash
python src/HCCEPose/s3_p3_test_yolo_d1.py \
  --weights /path/to/weights/yolo11-detection-obj_s_d1_short.pt \
  --source /path/to/head_left_rgb_raw.mp4 \
  --save-dir src/output/tests/d1_yolo_short/video_real/
```

### 5. 输出产物定义
1. **可视化图/视频**: `src/output/tests/d1_yolo_short/` 目录下带检测框的图片/视频。
2. **抽帧展示**: 视频测试中每隔 30 帧抽取 1 张存入指定子目录。
3. **统计文件**: 包含逐帧 `frame_id`, `det_count`, `conf` 的 `predictions.json` 或 `.csv`。

### 6. 验收标准
- 检测脚本能无报错地跑通全段视频。
- 所有抽样图片的检测框可视化结果正确。
- 对每个视频产出对应的统计汇总。
- 能够清晰记录至少一个典型失败案例（若存在）。
