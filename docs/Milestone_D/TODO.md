# Milestone D TODO List

## 目标

- 实现一个最小可运行的两阶段 baseline：`detector -> ROI corner heatmaps -> corners -> PnP`
- 支持整图多实例输入，输出每个实例的 `8` 个 `2D` 角点
- 多实例检测方案优先参考 `HCCEPose`；`BoxDreamer` 仅用于阶段 2 的角点表示与几何闭环启发
- 所有借鉴都要标注来源类型：
  - 直接复用
  - 改写适配
  - 仅作启发
- baseline 优先求稳，先完成简化两阶段方案，不提前做端到端统一模型

## D1 ： 多实例 2D 检测器训练(detect Network)

### 思路

参考 `HCCEPose: https://github.com/WangYuLin-SEU/HCCEPose` 中的 `YOLOv11` 检测器。

### 仓库参考训练步骤

- 支持整图多实例预测采用 `HCCEPose` 下的 `YOLOv11` 检测器，采用该仓库的方法训练 `YOLOv11` 检测器
- 具体实施
  - 训练数据准备
    - 采用 `s3_p1_prepare_yolo_label.py` 将 `BOP` 格式 `PBR` 数据转换为 `YOLO` 数据
    - 备注：当前正式 detector 数据根目录为 `demo-bin-picking_multi_42x200_light`。在该目录下运行脚本后，会生成 `yolo11/train_obj_s`。目录结构如下：

```text
demo-bin-picking_multi_42x200_light
|--- models
|--- train_pbr
|--- yolo11
     |--- train_obj_s
           |--- images
           |--- labels
           |--- yolo_configs
                |--- data_objs.yaml
           |--- autosplit_train.txt
           |--- autosplit_val.txt
```

- 其中：
  - `images` -> 存放 `2D` 训练图像
  - `labels` -> 存放 `2D BBox` 标签文件
  - `data_objs.yaml` -> merged 全量 `YOLO` 训练配置文件
    - merge: 三个分片数据集合并后的总 BOP 数据集
    - 全量: 不再做“目标出画”短期筛选
    - 告诉 YOLO 去哪里找这两份名单，以及类别信息
  - `autosplit_train.txt` -> 训练集样本列表
    - 训练图片名单
  - `autosplit_val.txt` -> 验证集样本列表
    - 验证图片名单
- 训练 `YOLOv11` 检测器
  - 备注：当前 D1.2 通过 `s3_p2_train_yolo_d1.py` 统一生成短期 baseline / 全量 merged 两套 yaml，并在独立实验目录中保存权重与日志。典型训练产物结构如下：
    - 短期 `baseline` 配置: 只用筛选后的短期主训练集
    - `merged` 全量配置: 用 merged 数据集下的全部 YOLO 样本

```text
demo-bin-picking_multi_42x200_light
|--- models
|--- train_pbr
|--- yolo11
     |--- train_obj_s
           |--- runs_d1_short
                |--- detect
                     |--- obj_s_d1_short
                          |--- weights
                               |--- best.pt
                               |--- last.pt
           |--- images
           |--- labels
           |--- yolo_configs
                |--- data_objs.yaml
                |--- data_objs_d1_short.yaml
                |--- data_objs_full_merged.yaml
           |--- autosplit_train.txt
           |--- autosplit_val.txt
```

- 当前 D1.2 训练通过 `s3_p2_train_yolo_d1.py` 统一生成实验 yaml，并分别保存到独立训练目录；断点恢复依赖对应实验目录下的 `last.pt`。

### 实施计划

#### D1.1 YOLO训练数据集准备

1. 要求：
   1. `GPU0` 数据作为 `YOLO 2D` 检测器主训练集
   2. `GPU3` 数据仅作为补充数据或快速验证数据，不单独承担主训练
2. 步骤：
   - [x] 启动新的多实例 detector 专用渲染：（根目录为：`src/output/datasets/`）
     - [x] `GPU0`：`scene 000000 -> 000013`，输出到 `demo-bin-picking_gpu0_multi_14x200_light`
     - [x] `GPU1`：`scene 000014 -> 000027`，输出到 `demo-bin-picking_gpu1_multi_14x200_light`
     - [x] `GPU3`：`scene 000028 -> 000041`，输出到 `demo-bin-picking_gpu3_multi_14x200_light`
   - [x] 固定渲染参数：`frames_per_scene=200`，`object_count_choices=1,2,3,4`，`object_count_weights=0.40,0.35,0.15,0.10`
   - [x] 三张卡完成后，合并到正式 detector 数据根目录 `demo-bin-picking_multi_42x200_light`
   - [x] 从 merged 根目录执行主 YOLO 数据转换
   - [x] 确认导出的 YOLO 标签中存在多框样本，并覆盖 `1/2/3/4` 个实例场景
   - [x] 按 `D1_目标出画执行标准.md` 生成短期 D1 主训练集清单
     - [x] `autosplit_train_d1_short.txt`
     - [x] `autosplit_val_d1_short.txt`
     - [x] `summary_selected_d1_short.json`
     - [x] `20` 张 `complete_two_target_frame` + `10` 张 `partial_two_target_frame` 回绘可视化


#### D1.2 YOLO 2D 检测器训练

目标：

- 先完成一版面向真实双目标分布的 `YOLOv11 baseline`
- 先验证 `D1 -> D2` 的 ROI 裁剪可用性，再决定是否做中期补渲染

要求：

1. 训练过程采用当前封装入口 `s3_p2_train_yolo_d1.py`，其底层仍复用 `HCCEPose` 的 `yolo_train/train.py`
2. 短期 baseline 优先使用 `demo-bin-picking_multi_42x200_light` 下按 `D1_目标出画执行标准.md` 筛出的短期主训练集
3. 短期主训练集以 `effective_box_count = 1 / 2` 为主
4. `partial_two_target_frame` 占双目标样本比例不得超过 `20%`
5. `effective_box_count >= 3` 的样本短期不进入正式主训练

步骤：

- [x] 以 `demo-bin-picking_multi_42x200_light/yolo11/train_obj_s` 作为正式 detector 数据根目录
- [x] 短期 baseline 优先使用：
  - [x] `d1_out_of_frame_standard/autosplit_train_d1_short.txt`
  - [x] `d1_out_of_frame_standard/autosplit_val_d1_short.txt`
- [ ] 记录本轮短期训练集统计：
  - [x] `selected_total = 6015`
  - [x] `train = 5733`
  - [x] `val = 282`
  - [x] `complete_two_target_frame_count = 636`
  - [x] `partial_two_target_frame_selected = 127`
  - [x] `partial_two_ratio = 0.1664`
- [x] 基于上述短期主训练集启动 `s3_p2_train_yolo_d1.py`
  - [ ] 短期训练目标已启动: 开始在baseline数据集上训练
- [ ] 检查 `detection/obj_s/yolo11-detection-obj_s.pt` 是否正常生成，并确认断点恢复机制有效
- [ ] 若需从头重训，先删除已有 `yolo11-detection-obj_s.pt`，再重新启动训练
- [ ] 保存本轮短期 baseline 训练日志，并抽查验证样本检测结果，重点检查：
  - [ ] 单目标检测稳定性
  - [ ] 双目标同框检测稳定性
  - [ ] 输出框是否满足阶段 2 的 ROI 裁剪需求
- [ ] 若短期 baseline 通过，再补做一轮对照实验：
  - [ ] 直接使用 `train_obj_s/autosplit_train.txt`
  - [ ] 直接使用 `train_obj_s/autosplit_val.txt`
  - [ ] 对比“短期主训练集”与“全量 merged YOLO 集合”的检测效果差异
- [ ] 若双目标完整样本仍明显不足，或验证中 `partial` 样本干扰明显，再进入中期补渲染流程

备注：
   1. head_left_rgb_raw.mp4 的分辨率是 3248 × 2464（宽 × 高）;
   2. 3200 x 2400 的 BOP RGB 转成 YOLO 数据时，磁盘上的 RGB 仍然是 3200 x 2400，不是先被改成 640 x 640;
   3. /Users/yufei/claude_code/Coding_test/data/test_video/head_left_rgb_raw.mp4 的 3248 x 2464 分辨率是可以用的，不需要为了“满足 YOLOv11 输入要求”而预先做强制裁剪或改分辨率;
   4. label.py 的作用是把 HCCEPose / BOP 格式的渲染训练数据，转换成 YOLOv11 可直接训练的检测数据集。
      1. 把原始 RGB 图复制到输出目录 images/
      2. 把对应标签写到 labels/
      3. 格式是：class_id center_x center_y width height
      4. 被上层入口脚本 s3_p1_prepare_yolo_label.py
   5. YOLOv11输出：
      1. 边界框 (Bounding Box) - 4个值
      2. 类别概率 (Class Probabilities) - 80个值
   6. D1 的 YOLOv11 检测器不会直接输出固定长宽的框。长和宽由图像内容决定，不是一个预先固定的常数。
      1. 可视化手段：可以画一下经过 `s3_p1_prepare_yolo_label.py` 转换后得到的 labels 数据在原图中框出的边界，以当前 merged 数据集下的 YOLO 数据为例
         1. 记录：YOLO 标签回绘可视化
            1. 数据源：/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light/yolo11/train_obj_s
            2. 可视化脚本：放在src/HCCEPose/yolo_train/下
               1. visualize.py
               2. s3_p1_visualize_yolo_label.py
            3. 输出目录：
               1. .../train_obj_s/visualizations/train
               2. .../train_obj_s/visualizations/val
   7. 查看当前渲染进度（具体到帧）的代码：
    ```
    python3 - <<'PY'
    from pathlib import Path
    log = Path('/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/render_gpu0_multi_14x200_light.log')
    for line in log.read_text(errors='ignore').splitlines():
        if 'Using temporary directory:' in line:
            print(line.split('Using temporary directory:', 1)[1].strip())
            break
    PY
    ```
    `ls /dev/shm/blender_proc_4d1db5859b53494fb2c0cdfa49ab3712/rgb_*.png 2>/dev/null | wc -l`

    8. 在当前的训练脚本中，先做render 阶段（生成rgb/, depth/ , scene_gt.json, render_done.json）, 再做finalize （生成mask/ , mask_visib/, scene_gt_info.json, finalize_done.json）





## D2 阶段 2：单实例物体位姿估计网络（Estimate Network）

### 思路

- 参考 `BoxDreamer` 的角点中间表示，但不复用其 reference-based 设定
- 本项目阶段 2 输入输出固定为：
  - 输入：`roi_images [M, 3, 256, 256]`
  - 输出：`corner_heatmaps [M, 8, 64, 64]`
  - 解码后：`corners_roi [M, 8, 2]`
- 第一版直接复用 `src/scenario1_single_instance/model.py` 作为单实例角点网络骨架
- `D2.2` 当前正式数据源已经切换为：`/workspace/code/yyf/Proj/DJI_Action4_PoseEstimation/src/output/datasets/demo-bin-picking_multi_42x200_light`

### 备注

- D2 当前要求输入分辨率是 [3, 256, 256]。可以修改，如果改输入分辨率，通常要一起检查：
  - heatmap 分辨率是否还保持 64
  - backbone / decoder 的输出步长是否还匹配
  - 显存和 batch size 是否还能承受
- D1 -> D2数据预处理：
  - D1 保持正常预测物体紧框
  - 在送入 D2 前，对检测框做 外扩裁剪
  - 推荐第一版外扩比例：每边扩 15% 到 25%
  - 更具体地说，建议先用：1.2x ROI 放大系数
    - `w' = 1.2 * w`
    - `h' = 1.2 * h`
- D2的训练集和D1的训练集是独立的

### D2.1 明确阶段 2 任务定义

目标：

- 先把监督目标、角点顺序、loss 和验证方法说清楚，再进入实现

计划：

- [ ] 固定 `8` 个角点的语义顺序，并与 Milestone C 标签定义逐项对齐
- [ ] 明确 ROI 裁剪策略、padding 规则、原图与 ROI 坐标回映射方式
- [ ] 明确训练目标为 `8-channel heatmap regression`，第一版损失使用 `MSELoss`
- [ ] 标注借鉴来源：
  - `HCCEPose`：两阶段结构，属于“改写适配”
  - `BoxDreamer`：角点中间表示，属于“仅作启发”
  - `scenario1_single_instance/model.py`：阶段 2 网络骨架，属于“直接复用”
- [ ] 明确本阶段验证方式：标签可视化、极小样本过拟合、整图回投影检查


验收：

- [ ] 输入/输出 shape、loss、验证方法有书面说明
- [ ] 角点顺序与标签定义不存在歧义

### D2.2 阶段 2 数据集搭建

目标：

- 从整图多实例标注中抽取逐实例 ROI 训练样本

计划：

- [x] 固定 D2.2 v2 数据源：`demo-bin-picking_multi_42x200_light` 已完成渲染、corrected finalize、clean merge 与主 YOLO 转换
- [ ] 固定 D2.2 v2 目录：继续使用现有 `src/baseline_stage_2/`
  - 不再执行“把 `two_stage_baseline` 改名成 `baseline_stage_2`”
  - `data/train/` 下固定包含：`train_bop`、`train_yolo`、`train_corner`、`train_roi`
- [ ] 新增 `D2.2-precheck`
  - [x] 检查三份 shard 是否都已完成
  - [x] 检查 merged 数据集是否具备有效 `scene_gt_info.json`
  - [x] 抽查 `bbox_visib` 非全 `[-1,-1,-1,-1]`
  - [x] precheck 已通过，可进入 `prepare_dataset.py`
- [ ] 按第一版链路准备数据：
  - `train_bop`：链接到 merged 多实例 BOP 数据集
  - `train_yolo`：复用 `s3_p1_prepare_yolo_label.py` / `yolo_train.label`
  - `train_corner`：由 `generate_corner_heatmaps.py` 从 `train_bop/train_pbr` 生成
  - `train_roi`：严格遍历 `train_yolo/images` 与同名 `train_yolo/labels`
- [ ] 固定 ROI 生成规则：
  - 每个 YOLO bbox 生成一个 ROI 样本
  - 由 `yolo_bbox_xyxy` 扩成方形裁剪框
  - `padding_scale=1.20`
  - ROI resize 到 `256x256`
  - ROI heatmap resize 到 `64x64`
- [ ] 固定 `train_roi` 输出：
  - `images/<sample_id>.jpg`
  - `labels/<sample_id>.npz`
  - `roi_index.json`
  - `split_train.json`
  - `split_val.json`
- [ ] 在 `train_roi/visualization/` 下输出抽样可视化
  - 至少包含 `roi.jpg`、`corners_overlay.jpg`、`heatmap_overlay.jpg`、`sample_record.json`
- [ ] 本地维护 D2.2 文档
  - `D2_2_dataset_plan_v2.md`
  - `D2_2_execution_guide.md`
  - `D2_2_status_snapshot.md`

相关文档：

1. D2_2_dataset_plan_v2.md
2. D2_2_execution_guide.md
3. D2_2_status_snapshot.md

备注：
1. 数据集组成
   1. train_bop：原始 BOP 数据源
   2. train_yolo：由 BOP -> YOLO 转换得到的整图 bbox 数据
      1. 由 s3_p1_prepare_yolo_label.py 风格的数据转换脚本生成
      2. 输出内容固定为：
       - images/
       - labels/
       - autosplit_train.txt
       - autosplit_val.txt
       - yolo_configs/data_objs.yaml
   3. train_corner：由 BOP 几何生成的整图 8 角点 heatmap 中间标签
      1. 由 `generate_corner_heatmaps.py` 从 `train_bop/train_pbr` 生成
      2. 输出内容固定为：
       - `<scene>/corner_heatmaps/*.npz`
       - `<scene>/corner_targets.json`
       - `summary.json`
   4. train_roi：按 YOLO 真值框裁剪后的 ROI 图像与 ROI 级 heatmap 标签
      1. 由 `train_yolo` 真值 bbox + `train_corner` 角点监督共同生成
      2. 输出内容固定为：
       - `images/<sample_id>.jpg`
       - `labels/<sample_id>.npz`
       - `roi_index.json`
       - `split_train.json`
       - `split_val.json`
       - `yolo_configs/data_objs.yaml`
2. baseline_stage_2文件架构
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
3. 数据集生成脚本：prepare_dataset.py
   1. 建立 train_bop 软链接
   2. 生成 train_yolo：
      1. 脚本逻辑复用 s3_p1_prepare_yolo_label.py
      2. 必须显式传 models_info_path
   3. 生成 train_corner
      1. 模型信息来自 src/models/output/models_info.json
      2. 输出写到 data/train/train_corner
   4. 生成 train_roi
      1. 遍历 train_yolo/images 与同名 train_yolo/labels
      2. 每张图按 label 文件中的每个 bbox 生成一个 ROI 样本
      3. 每个 bbox 对应一个 instance_index
      4. 用 bbox 生成方形裁剪框，再裁出 ROI 图像
      5. 对应实例的整图角点热力图从 train_corner/<scene>/corner_heatmaps/*.npz 读取
      6. 将整图 heatmap 按同一 ROI 框裁剪并重采样到 [8,64,64]
      7. 同时将整图 corners_2d 映射到 ROI 坐标系，保存为 corners_roi
   5. 生成 split 文件
      1. 固定采用 scene-level split
      2. 不允许同一 scene 同时出现在 train 和 val
      3. 默认按 scene 做 90/10 划分
      4. data/test/ 本轮只创建目录和说明文件，不放正式测试数据
  

验收：

- [ ] merged 数据集通过 `D2.2-precheck`
- [ ] `train_yolo/images` 与 `train_yolo/labels` 数量一致，且存在多框样本
- [ ] `train_corner` 覆盖 `42/42` scenes
- [ ] `train_roi/images` 与 `train_roi/labels` 数量一致
- [ ] `roi_index.json` 可读取，记录数与样本文件数一致
- [ ] `image` shape 为 `[3, 256, 256]`
- [ ] `heatmaps` shape 为 `[8, 64, 64]`
- [ ] `train_roi/visualization/` 至少输出 `20 train + 10 val`




验收：

- [ ] `Stage2CornerDataset` 可稳定读取样本
- [ ] `image` shape 为 `[3, 256, 256]`
- [ ] `heatmaps` shape 为 `[8, 64, 64]`

### D2.3 训练配置与最小闭环

目标：

- 先完成可复现的最小训练配置，再扩大到正式 baseline

计划：

- [ ] 固定第一版配置：backbone、输入分辨率、heatmap 分辨率、optimizer、lr、batch size
- [ ] 先跑极小子集 overfit，确认 loss 可明显下降
- [ ] 检查预测 heatmap 峰值是否落在正确角点附近
- [ ] 保存最小配置文件或命令行模板，避免后续实验漂移

验收：

- [ ] 极小子集可过拟合
- [ ] 训练日志中 loss 下降趋势清晰
- [ ] 至少产出一组预测 heatmap 可视化

### D2.4 训练脚本补齐

目标：

- 让阶段 2 训练入口能稳定支持训练、验证、保存与恢复

计划：

- [ ] 补齐 `stage2_train.py` 的参数约定与默认值
- [ ] 确认 checkpoint 中保存模型结构关键信息，避免推理阶段恢复失败
- [ ] 输出训练日志、最佳权重、最后权重、配置快照
- [ ] 预留最基本的 resume 能力，但第一版不扩展复杂调参逻辑

验收：

- [ ] `stage2_train.py --help` 信息完整
- [ ] 单次训练可正常保存并再次加载

### D2.5 测试与推理脚本补齐

目标：

- 跑通阶段 1 到阶段 2 再到 `PnP` 的整链路推理

计划：

- [ ] 用 `infer.py` 接通 `detector -> crop -> heatmap -> corner decode -> remap -> PnP`
- [ ] 输出每实例的 `corners_full [K, 8, 2]` 与可视化结果
- [ ] 在若干渲染图和真实图上检查线框回绘是否与物体姿态一致
- [ ] 记录失败样例，区分 detector 失败、ROI 失败、角点失败、PnP 失败

验收：

- [ ] 推理脚本可加载阶段 1/2 权重并完成前向
- [ ] 至少完成一组整图多实例预测可视化
- [ ] `PnP` 输出在可视化上基本合理

## D3 联调与阶段验收

### D3.1 系统级 smoke test

- [ ] 用极小渲染子集完整跑通：数据导出、detector 训练、stage 2 训练、整链路推理
- [ ] 检查中间产物是否齐全：索引、权重、日志、可视化

### D3.2 Milestone D 验收清单

- [ ] 能表示单图多实例
- [ ] 预测目标与 `8` 角点定义一致
- [ ] 关键输出 shape 正确
- [ ] detector 与 stage 2 都完成最小闭环
- [ ] stage 2 在小样本上可过拟合
- [ ] 至少有一组预测可视化结果

### D3.3 交付物整理

- [ ] baseline 模型代码
- [ ] 可运行训练命令或配置
- [ ] sanity check 日志
- [ ] detector 与角点预测可视化结果
- [ ] 一份 Milestone D 阶段报告


# Milestone D TODO List

## 目标

- 实现一个最小可运行 baseline
- 支持整图多实例预测
- 多实例设计优先参考 HCCEPose
- BoxDreamer 仅作为次级结构参考
- 所有借鉴必须标明：
  - 直接复用
  - 改写适配
  - 仅作启发
- baseline 必须尽量简单
- 本Milestone采用两阶段方案:detect-then-estimate，要明确写出这是简化策略
