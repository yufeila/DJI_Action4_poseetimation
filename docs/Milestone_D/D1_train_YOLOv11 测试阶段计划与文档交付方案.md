## D1 YOLOv11 测试阶段计划与文档交付方案

### Summary

已确认的远端真实状态：

- **训练已完成（短期 baseline 权重已存在）**：

```text
/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/runs_d1_short/train/weights/best.pt
/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/runs_d1_short/train/weights/last.pt
/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/
demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/runs_d1_short/detection/obj_s_d1_short/yolo11-detection-obj_s_d1_short.pt
```

- **训练日志已给出最终结果**：
  - `100 epochs completed in 5.759 hours`
  - 验证集：`282 images / 317 instances`
  - 最终 best 权重验证：
    - `P = 0.997`
    - `R = 0.994`
    - `mAP50 = 0.995`
    - `mAP50-95 = 0.994`

- **训练输入配置已明确**：
  - 单类检测，类别固定为 `DJI Action 4`
  - 训练 `imgsz = 640`
  - 测试阶段不要求先把原图强制改成 `640x640`
  - D1 纯检测测试应直接走 **Ultralytics YOLO 推理**；不要复用 `HccePose/tester.py`（后者会额外加载阶段 2 网络和 6D 流程）

本轮交付目标固定为 3 份文档：

1. `docs/Milestone_D/D1_train_2_Yolo_train_result_review.md`
2. `docs/Milestone_D/D1_test_1_Yolo_test_plan_and_guide.md`
3. `docs/Milestone_D/D1_test_2_Yolo_test_result_review.md`

同时，为了让测试指南可执行，后续实现阶段应补一条 D1 纯 YOLO 推理脚本，专门用于：

- 测试集图片画框
- 测试视频逐帧检测
- 输出可视化结果与统计摘要

### Key Changes（文档固定结构与内容）

#### 1) `D1_train_2_Yolo_train_result_review.md`（训练结果点评：固定内容清单）

- **训练任务与数据来源**
  - 数据根目录：`demo-bin-picking_multi_42x200_light/yolo11/train_obj_s`
  - 短期 split：
    - `d1_out_of_frame_standard/autosplit_train_d1_short.txt`
    - `d1_out_of_frame_standard/autosplit_val_d1_short.txt`
  - 单类目标：`DJI Action 4`

- **模型输入说明**
  - 训练输入：整图，`imgsz=640`
  - 推理输入：整张图片/视频帧（保持原分辨率输入，Ultralytics 内部做 letterbox/resize）
  - 本阶段不做 ROI 裁剪，不做阶段 2 联合推理

- **训练日志与产物路径**
  - 训练日志：`/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/train_yolo_d1_short.log`
  - 训练产物目录（示例）：
    - `.../runs_d1_short/train`
    - `.../runs_d1_short/detection/obj_s_d1_short`

- **定量结果点评（记录 + 限制说明）**
  - 直接记录最终 `P / R / mAP50 / mAP50-95`
  - 明确说明：这些指标来自短期 baseline 验证集，不代表真实视频泛化已验证

- **训练效果的初步判断**
  - 说明当前结果足以进入 D1 测试阶段
  - 说明后续重点不是继续训练，而是验证：
    - 单目标稳定性
    - 双目标同框检测稳定性
    - 边缘残缺目标鲁棒性
    - D2 ROI 可用性

- **风险说明**
  - 当前验证集仍来自合成数据分布
  - 需要真实图片 / 真实视频补充验证
  - 高 mAP 不等于真实视频双目标检测一定稳定

#### 2) `D1_test_1_Yolo_test_plan_and_guide.md`（测试计划与指南：两条主线）

##### A. 测试集图片检测可视化

- **固定目标**
  - 从测试集 / 验证集抽取代表性图片
  - 画出 YOLOv11 预测框
  - 类别文本统一显示为 `DJI Action 4`

- **固定样本来源**
  - 优先从短期 baseline 验证集 `autosplit_val_d1_short.txt` 抽样
  - 若要补充更典型的残缺样本，可从 `audit_all_frames.json` 中补选

- **固定抽样策略（第一轮 6 张）**
  - 2 张：单目标、完整可见
  - 2 张：双目标、完整同框
  - 2 张：双目标、至少一个目标部分出画

- **固定输出内容**
  - 原图
  - 预测框可视化图
  - 每张图的简单结果记录：
    - 图片名
    - 预测框数
    - 每个框的 `conf`
    - 是否漏检 / 合框 / 误检

- **固定输出目录建议**
  - `src/output/tests/d1_yolo_short/images/`

##### B. 测试视频逐帧检测

用户已锁定默认策略为“两者都做”，因此视频测试分成：

1. **HCCEPose 示例视频 smoke test**
   - 输入视频：`src/HCCEPose/test_videos/VID_20251009_141247.mp4`
   - 用途：
     - 快速验证 D1 纯 YOLO 推理脚本能稳定跑完整段视频
     - 快速得到第一版逐帧检测 overlay

2. **项目真实视频主测试**
   - 输入视频（远端）：`/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/data/head_left_rgb_raw.mp4`
   - 用途：
     - 作为正式 D1 测试主结果来源
     - 重点检查真实视频中 2 个目标的检测稳定性

固定视频输出：

- 一份整段 overlay 视频
- 一份抽帧目录
- 一份逐帧统计摘要（建议字段）：
  - `frame_id`
  - `det_count`
  - `bbox` 列表
  - `conf` 列表

固定抽帧与汇报策略：

- 推理对每一帧都执行
- 文档中展示的关键帧，默认每 30 帧抽 1 张
- 允许手工补充失败帧（需在文档标注原因）：
  - 漏掉第二个目标
  - 相邻目标被合成一个框
  - 边缘残缺目标漏检

固定输出目录建议：

- `src/output/tests/d1_yolo_short/video_smoke/`
- `src/output/tests/d1_yolo_short/video_real/`

#### 3) 需要新增的测试脚本接口（实现阶段）

后续实现阶段新增一个 D1 纯 YOLO 推理脚本，不要走 `HccePose/tester.py`。推荐脚本名固定为：

- `src/HCCEPose/s3_p3_test_yolo_d1.py`

固定输入接口（建议）：

```text
--weights     默认：.../runs_d1_short/detection/obj_s_d1_short/yolo11-detection-obj_s_d1_short.pt
--source      支持：单张图片、图片列表文本文件、视频文件
--imgsz       默认：640
--conf        默认：0.25
--iou         默认：0.50
--device      默认：单卡
--save-dir
--class-name  默认：DJI Action 4
```

固定行为（必须做到）：

- 使用 `ultralytics.YOLO` 直接做检测推理
- 输出框格式使用 `xyxy`
- 画框时文本固定显示：`DJI Action 4: <conf>`
- 对视频按逐帧写出 overlay
- 同时导出一个 `predictions.json` 或 `predictions.csv`

#### 4) `D1_test_2_Yolo_test_result_review.md`（测试结果文档框架：本轮先搭空）

本轮先搭空框架，不填正式结果结论。

固定章节（按顺序）：

- 测试目标
- 测试输入
- 权重路径
- 图片样本路径
- 视频路径
- 图片测试结果
  - 单目标
  - 双目标完整同框
  - 双目标部分出画
- 视频测试结果
  - 示例视频
  - 真实视频
- 主要问题记录
  - 漏检
  - 合框
  - 边缘残缺目标误差
- 对 D2 ROI 的影响判断
- 下一步计划

框架里先只放占位标题、表格模板和待填说明，不填伪结果。

### Test Plan（核查清单 + 验收标准）

#### 1) 训练结果核查（写入 `D1_train_2`）

- **路径存在性核查**
  - `best.pt` / `last.pt` / `yolo11-detection-obj_s_d1_short.pt` 三者路径存在

- **训练产物核查**
  - `results.csv`
  - `results.png`
  - `BoxPR_curve.png`
  - `confusion_matrix.png`

- **训练日志核查**
  - 有 `100 epochs completed`
  - 有最终 best 权重验证结果
  - 训练输入参数固定为：
    - `imgsz=640`
    - 单类检测
    - `multi_scale=False`

#### 2) 图像测试验收标准（第一轮）

- 6 张代表性图片全部能正常完成推理
- 可视化图成功生成
- 预测框类别文本统一为 `DJI Action 4`
- 覆盖至少包含：
  - 单目标完整
  - 双目标完整
  - 双目标部分出画
- 文档中明确记录：
  - 哪些图检测稳定
  - 哪些图存在漏检 / 合框 / 边缘问题

#### 3) 视频测试验收标准（第一轮）

- 示例视频 `VID_20251009_141247.mp4` 能全程跑完逐帧检测
- 真实视频 `head_left_rgb_raw.mp4` 至少能跑通一段完整测试
- 每个视频都产出：
  - overlay 视频
  - 抽帧目录
  - 逐帧统计文件

#### 4) 对 D2 的衔接验收（必须在结果文档里单独判断）

- 检测框是否足以支撑 `1.2x` ROI 外扩裁剪
- 双目标场景里第二个目标是否经常漏检
- 若漏检/合框较多，是否需要回到中期补渲染或 detector 对照实验

### Assumptions（本阶段默认假设）

- 当前正式评估对象是短期 baseline 权重，不是后续 `full_merged` 对照实验权重
- D1 测试阶段默认只评估 2D detector，不把 6D pose 结果混进这轮测试结论
- 图像测试默认从短期 baseline 验证集抽样
- 视频测试默认“两者都做”：
  - 先示例视频 smoke
  - 再真实视频主测试
- 测试脚本默认使用原始整图/整帧输入，不预先做强制裁剪到 `640x640`
- `D1_test_2` 本轮只建文档框架，正式结果待测试实施后回填