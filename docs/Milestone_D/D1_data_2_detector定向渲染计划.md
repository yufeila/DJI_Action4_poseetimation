# D1 Detector 定向渲染计划

## 1. 文档目的

本文件用于将 `D1_test_6_Yolov11_v3_patch_plan.md` 中“重新启动定向渲染”的结论落成可执行的数据计划。

目标：

- 为 `YOLOv11 v3_fix` 提供一套更贴合真实双目标视频分布的合成数据
- 不再沿用“平均覆盖 1 / 2 / 3 / 4”的 detector 数据策略
- 让新渲染结果直接服务于：
  - 双目标同框检测稳定性
  - 边缘截断鲁棒性
  - D1 -> D2 的 ROI 裁剪可用性

本计划只聚焦 detector 数据，不讨论阶段 2 的角点网络。

## 2. 为什么必须重新渲染

当前 `merged` 数据与 short baseline 已经证明：

- 单目标检测可以学好
- 双目标主分布不足
- 真实视频中的极端姿态、边缘截断、双目标遮挡没有被足够覆盖

因此，继续从现有 `merged` 数据中重采样，只能：

- 提高某些样本出现频率

但不能：

- 生成新的有效双目标视角
- 补充新的遮挡关系
- 补充新的边缘出画模式

结论：

- **重新渲染是正式主线**
- 现有 merged 数据的重采样只能作为过渡验证策略

## 3. 新渲染的目标分布

新的 detector 数据集不再按旧版 `1 / 2 / 3 / 4` 平均思路设计，而固定为：

- `1` 目标：`20%`
- `2` 目标：`60%`
- `3` 目标：`20%`
- `4` 目标：本轮不纳入正式主训练集

原因：

- 当前真实测试视频主要是 `2` 个目标
- `1` 目标仍需保留，作为基本识别能力与单目标稳定性支撑
- `3` 目标只保留少量，作为遮挡与拥挤鲁棒性补充
- `4` 目标当前收益低于成本，不进入本轮正式主线

## 4. 新渲染的 acceptance 标准

本轮最关键的变化不是只改 `object_count_weights`，而是改 **scene/frame acceptance 标准**。

旧 acceptance 的问题是：

- 往往只要求“至少一个目标可见”

这会导致：

- scene 里虽然采样了 `2 / 3` 个目标
- 但最终有效训练帧里仍然只剩 `1` 个高质量目标

新的 acceptance 标准固定为：

### 4.1 对 `sampled_object_count = 1`

- 至少 `1` 个目标达到 detector 可用标准

### 4.2 对 `sampled_object_count = 2`

- 至少 `2` 个目标达到 detector 可用标准

### 4.3 对 `sampled_object_count = 3`

- 至少 `2` 个目标达到 detector 可用标准

本轮不要求 3 个都完整可见。  
因为当前 detector 主任务仍然是双目标稳定性，而不是三目标极限覆盖。

### 4.4 detector 可用标准

沿用 D1 当前既有质量定义，目标框需满足：

- `visib_fract > 0.2`
- `px_count_visib >= 3000`
- `bbox_visib` 不触边
- 触边 margin 默认 `5 px`

也就是说，scene 是否收进正式主训练，不再看“原始采样了几个物体”，而看：

- 最终有几个目标真正达到了 detector 可用标准

## 5. 建议渲染参数

基于 Milestone C 的现有可用链路，本轮建议参数如下：

### 5.1 保持不变的稳定参数

- `object_unit = m`
- `frames_per_scene = 200`
- `render_samples = 24`
- `camera_radius_min = 0.12`
- `camera_radius_max = 0.28`
- `object_roughness_min = 0.45`
- `object_roughness_max = 0.65`
- `object_specular_min = 0.02`
- `object_specular_max = 0.08`

这些参数来自 Milestone C 已验证的稳定区间，不建议本轮同时大改。

### 5.2 本轮应重点调整的参数

建议优先调以下三类：

1. 相机距离采样
  - 目标是提高双目标同时完整落在画面中的概率
2. 相机朝向采样
  - 目标是增加内翻、侧翻、垂直方向的视角覆盖
3. scene/frame acceptance
  - 这是本轮最重要的变化

### 5.3 本轮暂不优先调整

- 不大改真实相机内参
- 不优先扩大到 `4` 目标场景
- 不在 detector 数据阶段追求极复杂拥挤 scene

## 6. 建议渲染规模

本轮正式建议规模：

- `num_scenes = 42`
- `frames_per_scene = 200`

但这 42 个 scenes 不再追求旧分布，而改为：

- `1` 目标场景占 `20%`
- `2` 目标场景占 `60%`
- `3` 目标场景占 `20%`

若资源紧张，推荐先做一个更小的定向版本：

- `21 scenes x 200 frames`

用于先验证 acceptance 是否真的提升了：

- 高质量双目标样本占比
- 边缘截断鲁棒性

## 7. 输出与数据回流

新渲染输出仍采用与当前主线一致的结构：

- shard 独立目录
- scene 级 `render_done.json`
- scene 级 `finalize_done.json`
- `scene_order.json`

完成后，仍按当前成熟流程：

1. shard finalize
2. clean merge
3. merged 根目录执行 YOLO 转换
4. 再按 `D1_data_1_目标出画执行标准.md` 做审计

但新的审计重点要改成：

- 统计高质量双目标样本数
- 统计来自 `sampled_object_count = 2 / 3` 且最终 `effective_box_count = 2` 的样本数
- 不再只看总体样本量

## 8. 新数据的验收标准

本轮定向渲染是否成功，不以“总共出了多少张图”为主要标准，而以以下指标为准：

### 8.1 数据分布指标

必须统计：

- `sampled_object_count`
- `effective_box_count`
- `complete_two_target_frame`
- `partial_two_target_frame`

### 8.2 双目标主线指标

至少满足：

- 高质量双目标样本数显著高于当前 short baseline
- `partial_two_target_frame / 双目标样本 <= 20%`
- 来自 `sampled_object_count = 2 / 3` 的高质量双目标样本占主体

### 8.3 可视化抽检

至少抽查：

- `20` 张高质量双目标样本
- `10` 张边缘截断但仍保留的双目标样本
- `10` 张三目标场景中最终转化为高质量双目标的样本

### 8.4 进入训练门槛

只有当新数据满足以上条件时，才允许进入：

- `YOLOv11 v3_fix` 正式训练

否则应继续调整渲染 acceptance，而不是直接继续加负样本训练。

## 9. 执行顺序

1. 固定新的 detector 数据目标分布
2. 在现有渲染脚本上加入 detector-oriented acceptance
3. 先做小规模 smoke 渲染
4. 检查 `effective_box_count` 与双目标样本比例
5. 通过后再扩到正式规模
6. 完成 merge + YOLO 转换
7. 再进入 `yolov11_v3_fix` 训练

## 10. 本轮结论

本轮 detector 数据修补的正式主线应为：

- **重新启动面向双目标业务分布的定向渲染**

而不是：

- 单纯在现有 merged 数据中继续补采样

一句话总结：

- 当前 `v3` 真正需要的不是“再加一些背景图”，而是“重新生成更贴近真实双目标视频分布的高质量正样本”。

