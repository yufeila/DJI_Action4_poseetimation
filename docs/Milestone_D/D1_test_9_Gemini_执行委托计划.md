# D1 Test 9 Gemini 执行委托计划

## 1. 任务名称

基于 `D1_test_6_Yolov11_v3_patch_plan.md` 的既定方向，执行 `yolov11_v5` 的数据构建、训练、测试和结果汇报。

## 2. 目标

请你作为执行端，不重新发明策略，严格按当前主线往下推进，完成一版新的 detector 迭代实验。  
这轮实验的核心目标不是继续讨论方向，而是把下面这件事真正做出来：

- 在当前 `yolov11_v4` 的基础上，引入：
  - 已经补好的 detector-oriented 正样本
  - 已有的 `cc0` 负样本
  - 新采集的 hard negative 视频负样本
- 训练一版新的 `yolov11_v5`
- 在既有测试集和真实视频上完成测试
- 产出可复查的结果、日志、可视化和结论

## 3. 为什么重要

`yolov11_v4` 已经比更早版本更好，但真实视频上仍然存在：

- 深色背景 / 深色结构误检
- 双目标靠近时合框
- 特殊姿态漏检
- 边缘截断 / 广角畸变目标漏检
- 衣物、折叠结构、桌面杂物干扰
- 高置信误检和分数校准差

当前主线已经很明确：

1. 正样本按 `D1_test_6` 的 `3.2` 做结构化修补
2. 负样本不能只靠 `cc0`
3. 现在已经有一条新的 hard negative 视频数据
4. 需要把这些内容真正落成一版新实验，而不是停留在分析文档

## 4. 你必须遵守的边界

### 4.1 你不是来重新定方向的

本轮方向已经定了，主要依据：

- [D1_test_6_Yolov11_v3_patch_plan.md](/Users/yufei/claude_code/Coding_test/docs/Milestone_D/D1_test_6_Yolov11_v3_patch_plan.md)
- [D1_test_8_Yolov11_v4_test_problem_analysis.md](/Users/yufei/claude_code/Coding_test/docs/Milestone_D/D1_test_8_Yolov11_v4_test_problem_analysis.md)

请你执行，不要把主线又改回：

- 只堆 `cc0` negatives
- 只调推理阈值
- 只讲“以后再说”

### 4.2 当前不允许做的事

- 不允许直接把当前正式测试视频抽帧混入训练
- 不允许把可能含有 DJI 但未标注的帧当负样本
- 不允许大改训练框架或另起新模型结构
- 不允许跳过 sanity check 直接大训练

### 4.3 报告规范

- 代码注释必须是英文
- 给我的汇报、实验总结、问题说明必须是中文
- 每个实验都必须有至少一份可视化结果

## 5. 当前你可以直接复用的资产

### 5.1 文档依据

- [D1_test_6_Yolov11_v3_patch_plan.md](/Users/yufei/claude_code/Coding_test/docs/Milestone_D/D1_test_6_Yolov11_v3_patch_plan.md)
  - 重点看：
    - `3.1 修补原则`
    - `3.2 正样本分布修补`
    - `3.3 负样本修补`
    - `3.5 训练策略修补`
- [D1_test_8_Yolov11_v4_test_problem_analysis.md](/Users/yufei/claude_code/Coding_test/docs/Milestone_D/D1_test_8_Yolov11_v4_test_problem_analysis.md)

### 5.2 当前已存在的正样本

远端已经有以下 detector-oriented 新渲染数据，并且已完成 YOLO 转换和整合：

- `demo-bin-picking_gpu3_d1det_pilot_7x200`
- `demo-bin-picking_gpu0_d1det_14x200`
- `demo-bin-picking_gpu1_d1det_14x200`

整合后的正样本集已经存在，满足 `D1_test_6` 中 `3.2` 规定的结构化桶和比例要求：

- `single-target positives = 40%`
- `dual-target positives = 50%`
- `robustness-positive supplements = 10%`

当前整合结果目录：

- 远端：
  - `.../demo-bin-picking_multi_42x200_light/yolo11/train_obj_s/d1_v3_fix_integrated`

你需要先核对它是否仍完整可用，再基于它继续推进。

### 5.3 当前已存在的负样本

已有两类负样本资产：

1. `cc0` 负样本
- 远端训练链里已经支持
- 当前数量大约 `500`

2. 本地新采集 hard negative 视频数据
- 原始视频：
  - [hard_negative_test_video.MOV](/Users/yufei/claude_code/Coding_test/data/test_video/hard_negative_test_video.MOV)
- 已转码：
  - [hard_negative_test_video.mp4](/Users/yufei/claude_code/Coding_test/data/test_video/hard_negative_test_video.mp4)
- 已处理成 YOLO negative 数据：
  - [hard_negative_test_video_yolo](/Users/yufei/claude_code/Coding_test/data/hard_negative/hard_negative_test_video_yolo)

这批 negative 的特点：

- 没有 DJI Action 4
- 有深色折叠衣物、手部、腕部配件、桌面杂物
- 比纯 `cc0` 纹理更接近当前误检来源
- 但它只是补充 negative，不是唯一 negative 来源

### 5.4 当前已有代码

重点优先复用现有脚本，不要重复造轮子：

- `src/HCCEPose/s3_p2_train_yolo_d1_v3.py`
  - 当前已经被我用于 `v4` / integrated 路线
- `src/HCCEPose/yolo_train/train.py`
- `src/HCCEPose/s3_p3_test_yolo_d1.py`
- `src/HCCEPose/yolo_train/s3_p2_prepare_hard_negative_video.py`

如果你要补脚本，尽量补小脚本，不要大改主训练框架。

## 6. 你本轮要做的事

### 6.1 先做资产核查

先核查，不要直接训练。

你需要确认：

1. 远端 integrated 正样本集还在不在，统计是否正确
2. 远端 `cc0` negative 目录是否还在
3. 本地 `hard_negative_test_video_yolo` 是否需要同步到远端
4. 当前 `yolov11_v4` 的训练和测试产物是否完整，便于后面对照

核查完后，给出一个简短状态总结。

### 6.2 构建 `yolov11_v5` 训练集

本轮 `v5` 不重新发明数据结构，基于现有主线做一版可复查的增强版：

- 正样本主集：
  - 继续使用 `d1_v3_fix_integrated`
- 负样本：
  - 保留 `cc0` negatives
  - 加入 `hard_negative_test_video_yolo`

你需要做的不是把这些数据随便混起来，而是：

1. 明确 `v5` 使用了哪些正样本
2. 明确 `v5` 使用了哪些负样本
3. 生成一版新的训练 split / yaml
4. 在实验记录里写清：
   - 正样本来源
   - `cc0` negative 数量
   - hard negative 视频抽帧数量

建议命名统一成：

- 模型名：`yolov11_v5`
- 数据配置名：`data_objs_v5_*.yaml`
- 训练目录：`runs_d1_v5_*`

### 6.3 训练前必须先做 sanity check

在正式训练前必须先做一轮小 sanity check，不允许跳过。

至少要确认：

1. 正样本图像和标签能正确加载
2. negative 图像能正确加载，且空标签不会触发解析错误
3. batch 可视化正常
4. `labels.cache` 不报错
5. 小批量训练能真正起跑

### 6.4 正式训练 `yolov11_v5`

训练阶段尽量保持和 `v4` 可比，不要同时改太多变量。

本轮默认建议：

- Backbone / 模型规模：沿用 `v4`
- `imgsz = 1024`
- 优先保持和 `v4` 同量级训练设置

如果你想改 `freeze`，必须明确说明：

- 你改了什么
- 为什么改
- 和 `v4` 的对照关系是什么

如果本轮时间有限，我更倾向于你先做一版：

- `v5 = v4 + structured positives + cc0 + hard_negative_test_video`

不要一次引入过多变量。

### 6.5 测试与对照

训练完成后，按和 `v4` 同一套方式测试，保证结果可比。

至少要做：

1. 代表性图片测试
2. 真实视频测试

测试重点不是只看 `mAP`，而是看以下问题有没有改善：

- 深色背景 / 深色结构误检
- 双目标合框
- 特殊姿态漏检
- 边缘截断 / 广角畸变目标漏检
- 衣物 / 折叠结构干扰
- 高置信误检

测试结论必须和 `v4` 做对照。

## 7. 我希望你采用的执行规范

### 7.1 执行方式

请优先按以下顺序做：

1. 先读文档
2. 再核查现有资产
3. 再生成新 split / yaml
4. 先 sanity check
5. 再正式训练
6. 再测试
7. 最后汇总

不要上来先启动长训练。

### 7.2 代码规范

- 优先小改动
- 优先复用现有脚本
- 新增脚本必须用途单一
- 英文注释
- 不要静默改旧逻辑

### 7.3 远端运行规范

- 远端 conda 环境固定为：`hccepose`
- 长任务用 `tmux`
- 每个实验单独保存日志
- 日志文件名、tmux 名称、输出目录必须可一眼区分版本号

### 7.4 结果汇报规范

请你每完成一个阶段都给出中文小结：

- 做了什么
- 用了什么输入
- 产出了什么
- 有没有异常
- 当前结论是什么
- 下一步是什么

## 8. 最小实现

如果时间有限，本轮最小实现是：

1. 把 `hard_negative_test_video_yolo` 同步到远端
2. 基于现有 `d1_v3_fix_integrated` 正样本 + `cc0` + 这批新 hard negative，构建 `yolov11_v5`
3. 跑一版完整训练
4. 跑真实视频测试
5. 和 `v4` 做定性比较

只要这 5 步做完，本轮就算完成最小闭环。

## 9. 验证清单

你交付前必须明确回答下面这些问题：

1. `v5` 的正样本是否仍符合 `40/50/10`
2. `v5` 实际加入了多少 `cc0` negatives
3. `v5` 实际加入了多少 `hard_negative_test_video` negatives
4. 训练是否稳定完成
5. 测试是否全部跑完
6. 相比 `v4`，下面问题是否改善：
   - 深色结构误检
   - 双目标合框
   - 特殊姿态漏检
   - 边缘残缺目标漏检
   - 衣物干扰
   - 高置信误检

如果没有改善，也要明确写清楚。

## 10. 风险与不确定项

你执行时要特别注意这些风险：

1. 当前 hard negative 视频只有单场景，可能多样性不足
2. 如果 negative 比例过大，可能压召回
3. 如果把 negative 混入方式写错，可能导致路径或空标签解析错误
4. `v5` 如果同时改太多变量，就会失去和 `v4` 的可比性

## 11. 执行步骤

1. 阅读 `D1_test_6` 和 `D1_test_8`
2. 核查当前远端正样本、已有 negative、`v4` 产物
3. 将本地 `hard_negative_test_video_yolo` 同步到远端
4. 生成 `v5` 的训练 split / yaml
5. 做一轮 sanity check
6. 启动 `yolov11_v5` 正式训练
7. 训练完成后做图片测试和真实视频测试
8. 与 `v4` 做对照分析
9. 输出结果总结文档

## 12. 我希望你最终交回来的产出

### 12.1 数据与配置

- `v5` 的训练 split 文件
- `v5` 的 yaml 配置文件
- 一份说明 `v5` 数据组成的 summary

### 12.2 训练产物

- 训练日志
- `best.pt`
- `last.pt`
- `results.csv`
- 训练过程可视化图

### 12.3 测试产物

- 代表性图片测试结果
- 真实视频测试结果
- 可视化输出目录
- 失败帧汇总

### 12.4 文档

至少补 1 份中文结果文档，内容包括：

- 这轮到底做了什么
- 用了什么数据
- 和 `v4` 比有什么变化
- 哪些问题变好了
- 哪些问题没变好
- 你建议下一步做什么

## 13. 最后一句

请你把这轮任务理解成：

- **不是继续争论方向**
- **而是把 `D1_test_6` 里的主线真正执行成一版新的 detector 实验**

如果过程中发现实现细节有歧义，可以做小范围判断；  
但如果涉及主线方向变化，请先把现状、分歧点和你的建议写清楚，再继续。
