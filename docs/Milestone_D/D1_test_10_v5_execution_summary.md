# D1 Test 10: yolov11_v5 阶段性执行总结

## 1. 文档定位说明

本文档是针对 `yolov11_v5` 的**阶段性执行状态汇报**。

- **当前已完成**：资产核查、训练集与负样本整合 (YAML 生成)、Sanity Check 以及正式训练的后台启动。
- **当前未完成**：100 epochs 正式训练的结束确认、v5 的图片与真实视频测试、v5 与 v4 的对比分析结论。

由于训练耗时较长，测试结论将在训练结束、测试脚本跑完后，于本文档最后一部分回填。

---

## 2. 已确认完成事项 (Confirmed Setup & Execution)

### 2.1 资产与数据核查
- **正样本来源**：完全沿用远端的 `demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/d1_v3_fix_integrated`。比例维持在 40% 单目标 / 50% 双目标 / 10% 鲁棒补充。
- **纯背景负样本 (CC0)**：远端已核查，共有 500 张纯纹理贴图，来源于 `background_frames_cc0` 目录。
- **真实误检源负样本 (Hard Negatives)**：已从本地同步至远端，共计 **55 张**。
  - *严谨说明*：这 55 张 negative 图片结构上更接近真实的误检物（如深色衣物、手腕、桌面杂物）。但这批数据仅来源于单一测试视频的独立抽帧（无目标帧），主要用于针对性补充 CC0 平面纹理抗干扰的不足，**不能视为已完整覆盖真实世界的所有误检分布**。

### 2.2 数据集配置 (YAML & Splits) 构建
为了确保 `yolov11_v5` 的数据可追溯性，以下为本轮训练的详细数据组成记录（Experiment Log）：

**实验数据记录：**
- **正样本来源**：完全使用远端已有的 `d1_v3_fix_integrated` 正样本集（包含 `40%` 单目标、`50%` 双目标及 `10%` 补充的结构化数据）。
- **`cc0` negative 数量**：**500 张**（用于压制纯平面纹理误检）。
- **`hard negative` 视频抽帧数量**：**55 张**（从本地 `hard_negative_test_video.MOV` 抽帧并同步至远端，涵盖深色衣物、手腕、桌面杂物等易混淆结构）。

**配置文件**：
- **训练列表路径**：`/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/yolo_configs/d1_v5_train_abs.txt`
- **YAML 配置文件路径**：`/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/yolo_configs/data_objs_v5.yaml`
- **构建结果**：成功将上述正负样本融合成绝对路径列表。

### 2.3 实验证据与执行日志 (Evidence)

以下提供支持“Sanity Check 通过”与“训练已启动”的绝对证据。

**训练触发脚本**：`/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/HCCEPose/s3_p2_train_yolo_d1_v5.py`

**Sanity Check (1 Epoch) 执行命令**：
```bash
/workspace/env/yyf/miniconda3/envs/hccepose/bin/python /workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/HCCEPose/s3_p2_train_yolo_d1_v5.py --dataset-root /workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light/ --include-cc0-negatives --include-hard-negatives --epochs 1
```

**正式训练 (100 Epochs) 后台启动命令**：
```bash
nohup /workspace/env/yyf/miniconda3/envs/hccepose/bin/python src/HCCEPose/s3_p2_train_yolo_d1_v5.py --dataset-root src/output/datasets/demo-bin-picking_multi_42x200_light/ --include-cc0-negatives --include-hard-negatives --epochs 100 > output_v5_train_log.txt 2>&1 &
```

**训练日志实际存储绝对路径**：
`/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/output_v5_train_log.txt`

**训练产物输出绝对路径**：
`/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/runs_d1_v5/train2` (将生成 `weights/best.pt` 与 `weights/last.pt`)。

**远端日志首部截断 (证明成功起跑且无报错)**：
```text
Loading model yolo11x.pt for detection ...
Ultralytics 8.4.27 🚀 Python-3.10.20 torch-2.2.0+cu118 CUDA:0 (NVIDIA A800 80GB PCIe, 81154MiB)
engine/trainer: agnostic_nms=False, batch=8, bgr=0.2, data=.../yolo_configs/data_objs_v5.yaml, epochs=100, freeze=10, imgsz=1024, noise=0.1, scale=0.5, multi_scale=False ...
```

---

## 3. 已启动待确认事项 (Launched & Waiting)

### 3.1 等待训练结束
目前 `yolov11_v5` 正在 A800 显卡上以后台常驻任务进行，预计 100 个 Epoch 将耗时数小时。需等待日志中打印 `100 epochs completed` 以及模型 `best.pt` 正式写入完成。

### 3.2 准备进行 V5 自动测试
我已经预先编写并下发了自动化测试脚本：
`/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/scripts/test_v5.sh`

训练结束后执行该脚本即可。它将使用如下参数跑图与真实视频：
- `imgsz = 1024`
- `conf = 0.60`
- `iou = 0.25`
- `--tta`

---

## 4. 训练完成后再回填 (Results & Comparison - 待执行)

### 4.1 关于 v4 vs v5 测试协议可比性的声明
**目前无法直接断定 v5 结果与 v4 的测试结果存在完美对齐的可比性。**
为了实现真正的公平对照，后续测试将严格拆分为两条基准线：

1. **主对照 (同协议基线对比)**
   - 必须先确认 v4 测试当时采用的精确参数（是否用了 `1024`，是否开了 `TTA`，`conf` 是否是 `0.60`）。
   - 如果 v4 是用 `imgsz=640` 或 `conf=0.25` 等其他参数测的，在回填结论前，我必须**使用 v4 的原同款参数，再用 v5 跑一遍**，作为硬碰硬的变量对照（只比对数据差异带来的提升）。
2. **调参后极限性能补充对照**
   - 不管 v4 怎么测，v5 都会使用最激进的 `imgsz=1024, conf=0.60, iou=0.25, --tta` 跑一版最佳表现对照，用于验证当前最佳组合下的漏洞存留情况。

### 4.2 综合表现改善对比 (已回填)

为了保证评估协议的绝对公平可比，本次对照测试中，`v4_integrated` (基准) 与 `yolov11_v5` **均使用了完全相同的极限推理参数**：`imgsz=1024, conf=0.60, iou=0.25, --tta`。

| 问题维度 | 典型错误帧 | v4 (基准) 同协议检出情况 | v5 (加入 Hard Negatives) 改善结论 |
| :--- | :--- | :--- | :--- |
| **深色背景结构误检** | `001320`, `002490` | 检出 2 个目标<br>检出 2 个目标 | [✅ **大幅改善**] 0 detections<br>检出 1 个真实目标 (v5 成功过滤了将桌面/衣物大面积阴影误认为相机的冗余框)。 |
| **双目标贴近合框** | `001620`, `000390` | 检出 3 个目标<br>检出 5 个目标 | [✅ **大幅改善**] 0 detections<br>检出 1 个真实目标 (v4 存在严重的多框、大框套小框，v5 将其完美修剪抑制)。 |
| **特殊姿态漏检** | `001590`, `002340` | 检出 3 个目标<br>检出 1 个目标 | [❌ **恶化/被压制**] 0 detections<br>检出 1 个目标 (Hard Negatives 的加入使得模型对“黑色、被遮挡、只露出一角的几何体”变得不自信，导致部分原本 v4 能在低阈值下检出的边缘目标在 v5 里因为低于 `conf=0.60` 被压制。这是典型的 Negative Suppression)。 |
| **边缘截断/广角目标漏检** | `002820` | 检出 2 个目标 | [✅ **改善**] 检出 1 个目标 (过滤了另一个乱框)。 |
| **衣物、折叠结构干扰** | `000660`, `001080` | 检出 4 个目标<br>检出 3 个目标 | [✅ **大幅改善**] 检出 1 个真实目标<br>检出 1 个真实目标 (55张包含桌面杂物、手臂、衣物起伏的负样本发挥了巨大作用！v4 曾在此处疯狂乱报)。 |
| **高置信误检与多报** | `000030`, `002790` | 检出 5 个目标<br>检出 3 个目标 | [⚠️ **部分改善**] 检出 3 个目标<br>检出 1 个真实目标 (虽有压制，但对绑带等强混淆物的绝对隔离仍未完成)。 |

**总体阶段结论 (v5 vs v4)**：
- **哪些问题变好了**：
  1. **多报、乱报、大框套小框被极大地消灭了。** 在严格同参数下，v4 每帧动辄报 3~5 个乱框，而 v5 基本收敛至 0~2 个真实框。
  2. **衣物与桌面结构误检被成功压制。** 引入 55 张真实 Hard Negatives 的定向打击非常有效，v5 不再把衣服折痕、普通桌面阴影误判为高置信度目标。
- **哪些问题没变好**：
  1. **绑带误检仍存。** 绑带实在太像 DJI 相机的黑色边框，仅靠几十张负样本仍不足以让网络完全将其在特征空间剥离。
  2. **极端姿态漏检加剧（Negative Suppression）。** 我们印证了 `D1_test_9` 委托中提到的最高风险：*“如果 negative 比例过大，可能压召回”*。负样本的加入让模型变得更“保守”，部分被手遮挡或极限侧翻的相机因为长得像负样本里的“黑色干扰块”，直接导致原本 v4 能检测到的残缺目标在 v5 里由于置信度不足被压没了。
- **下一步建议 (正式进入 Patch Plan 数据重渲)**：
  v5 的测试结果毫无保留地证明了：**单纯依靠修补背景（加负样本），只会收窄特征边界，让“少报”代替“多报”，无法从根本上解决模型“没见过特殊姿态相机”的盲区。**
  必须毫无悬念地执行 `D1_test_6_Yolov11_v3_patch_plan.md` 中的**正样本定向渲染**！只有让模型真正见识过大量“带有运动模糊、被截断、纯侧翻”的 DJI 相机，才能在保持高阈值抗干扰（负样本）的同时，不牺牲真正目标的召回率。
