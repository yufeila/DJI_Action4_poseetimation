# D1 YOLOv11 v2 测试计划与结果评估 (Enhanced Retrain)

### 1. 测试目标
在经历了 Fast Fix (仅调整推理超参) 的失败后，我们对模型进行了阶段二的增强重训 (`yolov11_v2`)。本次测试的核心目标是：
1. **验证核心修复项**：检查引入 200 张背景负样本（远程服务器上存放在哪里？）后，是否成功消除了对“手腕绑带”的误检。
2. **验证特征召回**：检查训练分辨率提升至 `imgsz=1024` 并配合 Test-Time Augmentation (TTA) 后，是否解决了侧面/垂直翻转视角的“漏检”问题。
3. **验证框回归稳定性**：检查配合 NMS `iou=0.25` 后，是否彻底消除了“大框套小框”和冗余乱框现象。
4. **验证 ROI 裁剪条件**：确认最终输出框的紧凑度与准确度足以支撑 D2 阶段 `1.2x` 的外扩裁剪。

### 2. 测试权重与超参配置
- **部署权重路径**: `/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/runs_d1_v2/yolov11_v2/weights/best.pt`
- **推理分辨率 (`imgsz`)**: `1024` (与重训分辨率保持严格一致)
- **置信度阈值 (`conf`)**: `0.60` (v2 模型特征更确信，可使用 0.60 兼顾召回率与准确率)
- **NMS 阈值 (`iou`)**: `0.25` (严格过滤重叠冗余框)
- **推理增强 (`tta`)**: 开启 (`--tta`)

### 3. 测试执行指南 (Execution Commands)

请在远程 GPU 服务器的 `/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/` 目录下执行以下命令：

#### A. 测试集图片检测可视化 (Sample Images)
```bash
nohup /workspace/env/yyf/miniconda3/envs/hccepose/bin/python src/HCCEPose/s3_p3_test_yolo_d1.py \
  --weights src/output/datasets/demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/runs_d1_v2/yolov11_v2/weights/best.pt \
  --source src/output/datasets/demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/d1_out_of_frame_standard/autosplit_val_d1_short.txt \
  --save-dir output/tests/d1_yolov2/images/ \
  --imgsz 1024 --conf 0.60 --iou 0.25 --tta > output/tests/d1_yolov2/images_log.txt 2>&1 &
```

#### B. HCCEPose 示例视频 (Smoke Test)
```bash
nohup /workspace/env/yyf/miniconda3/envs/hccepose/bin/python src/HCCEPose/s3_p3_test_yolo_d1.py \
  --weights src/output/datasets/demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/runs_d1_v2/yolov11_v2/weights/best.pt \
  --source src/HCCEPose/test_videos/VID_20251009_141247.mp4 \
  --save-dir output/tests/d1_yolov2/video_smoke/ \
  --imgsz 1024 --conf 0.60 --iou 0.25 --tta > output/tests/d1_yolov2/smoke_log.txt 2>&1 &
```

#### C. 项目真实视频 (Real Video Main Test - 核心验证)
```bash
nohup /workspace/env/yyf/miniconda3/envs/hccepose/bin/python src/HCCEPose/s3_p3_test_yolo_d1.py \
  --weights src/output/datasets/demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/runs_d1_v2/yolov11_v2/weights/best.pt \
  --source data/head_left_rgb_raw.mp4 \
  --save-dir output/tests/d1_yolov2/video_real/ \
  --imgsz 1024 --conf 0.60 --iou 0.25 --tta > output/tests/d1_yolov2/real_video_log.txt 2>&1 &
```

### 4. 测试结果输出路径 (Remote Server)

所有测试的输出物（可视化图片、带框视频、抽帧 `frames/` 目录以及 `predictions.json` 数据）均存放在远程服务器的以下路径：
1. **验证集图片**: `output/tests/d1_yolov2/images/`
2. **示例视频**: `output/tests/d1_yolov2/video_smoke/`
3. **真实大视频**: `output/tests/d1_yolov2/video_real/`

---

### 5. 测试结果评估 (Results Review)

*(等待测试脚本运行完毕后，分析 `yolov11_v2` 输出的可视化结果并回填本节)*

#### 5.1 核心问题对比 (v1 Fast Fix vs. v2 Retrain)
| 典型帧ID | v1 (Fast Fix) 表现 | v2 (Retrain) 表现 | 解决状态 |
| :--- | :--- | :--- | :--- |
| **`frame_000030`** | **误检**：将手腕绑带识别为目标 | *[待填]* | [ ] 解决 / [ ] 未解决 |
| **`frame_000210`** | **误检**：绑带处出现持续误判 | *[待填]* | [ ] 解决 / [ ] 未解决 |
| **`frame_000180`** | **漏检 / 乱框**：翻转时丢失目标或产生低分狂 | *[待填]* | [ ] 解决 / [ ] 未解决 |
| **`frame_000630`** | **漏检**：垂直姿态下未检出 | *[待填]* | [ ] 解决 / [ ] 未解决 |
| **`frame_000900`** | **大框套小框**：合框异常 | *[待填]* | [ ] 解决 / [ ] 未解决 |
| **`frame_001020`** | **冗余乱框**：多尺度特征响应重叠 | *[待填]* | [ ] 解决 / [ ] 未解决 |

#### 5.2 整体视频检测稳定性
- **0-target 帧数比例改善**: 
- **多目标检测召回率**: 
- **抖动与闪烁情况**: 

#### 5.3 结论与 Milestone E / D2 规划
- [ ] v2 权重检测质量已完全满足要求，可直接将边界框传递给 D2 进行 ROI 裁剪及 8 角点回归。
- [ ] 仍存在特定缺陷，需要进入第三阶段的调整（如放宽 D1 的双目标截断过滤标准，渲染更多极端的残缺样本）。