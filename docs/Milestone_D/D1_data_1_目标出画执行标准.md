# D1 目标出画执行标准

## 1. 用途

本文件作为 `D1 / YOLOv11 detector` 数据筛选、补救与验收的统一执行标准。

目标：

- 固定“目标出画”问题的判断口径
- 固定短期 / 中期 / 长期处理策略
- 固定进入 `merged`、`YOLO` 转换和后续 `D2.2` 的门槛

备注：

- 本文档主线是 `D1 detector`
- `D2` 只记录依赖影响，不展开实现

## 2. 主结论

### 2.1 当前主要风险

当前主要风险不是“标签把完全不可见物体也标出来”。

原因：

- 当前 [label.py](/Users/yufei/claude_code/Coding_test/src/HCCEPose/yolo_train/label.py) 基于 `scene_gt_info.json` 中的 `bbox_visib`
- 且只保留满足以下条件的目标：
  - `visib_fract > 0.1`
  - `px_count_visib > 100`

因此：

- 完全不可见的物体通常不会进入 `YOLO labels`

### 2.2 当前真正风险

当前真正风险是：

- `obj_num = 2 / 3 / 4` 的 scene
- 最终进入 `YOLO labels` 的有效可见实例数，常常低于原始采样实例数

结果：

- detector 训练分布向“低质量单目标 / 双目标”偏移
- 原本想通过 `3 / 4` 目标 scene 学到的拥挤场景能力，没有真正进入训练主集

### 2.3 当前业务导向

真实测试图当前主要是 `2` 个目标。

因此：

- 短期和中期的 detector 数据策略，必须优先围绕“高质量双目标同框”优化
- 不再继续平均追求 `1 / 2 / 3 / 4` 的覆盖

## 3. 术语与判定标准

### 3.1 基础术语

- `sampled_object_count`
  - 渲染 scene 原始采样的目标个数
- `effective_box_count`
  - 该帧转换为 `YOLO` 后，`labels/*.txt` 中实际保留下来的框数量

### 3.2 框质量定义

- `complete_box`
  - 满足以下条件的可用目标框：
    - `visib_fract > 0.2`
    - `px_count_visib >= 3000`
    - `bbox_visib` 不触边
    - 触边判定默认 `margin = 5 px`
- `partial_box`
  - 进入 `YOLO labels`，但不满足 `complete_box` 的目标框

### 3.3 帧质量定义

- `complete_two_target_frame`
  - `effective_box_count == 2`
  - 且两个框都为 `complete_box`
- `partial_two_target_frame`
  - `effective_box_count == 2`
  - 但其中至少一个框为 `partial_box`

### 3.4 统一判定原则

后续所有数据筛选、补渲染、验收，都按：

- `effective_box_count`
- `complete_box / partial_box`

进行判断。

不再按原始 `sampled_object_count` 直接判断样本质量。

## 4. 短期策略

### 4.1 目标

先完成一版面向真实双目标测试分布的 `YOLOv11 baseline`。

### 4.2 主训练集规则

短期 `D1 baseline` 主训练集只以 `effective_box_count = 1 / 2` 为主。

固定规则：

- `complete_two_target_frame` 是双目标主力样本
- `partial_two_target_frame` 仅作为补充样本保留
- `partial_two_target_frame` 比例上限为双目标样本的 `20%`
- `effective_box_count >= 3` 的帧，短期默认不进入正式主训练

### 4.3 对 `sampled_object_count = 3 / 4` scene 的处理

短期内：

- `sampled_object_count = 3 / 4` 的 scene 不作为主训练来源
- 若这类 scene 最终产生：
  - `effective_box_count = 2`
  - 且两个框都为 `complete_box`
  - 则可作为鲁棒性补充样本
- 此类补充样本占总训练集比例上限为 `10%`

### 4.4 短期结论

短期不追求：

- “平均覆盖 1 / 2 / 3 / 4”
- “所有 3 / 4 目标 scene 都必须保住”

短期只追求：

- 单目标稳定
- 双目标稳定
- ROI 裁剪可用

## 5. 中期策略

### 5.1 总体原则

在保持短期主训练集不变的前提下，做一次定向补渲染。

中期不做：

- 全量重渲
- 大改相机内参

### 5.2 中期重点补救对象

只补以下场景：

- 双目标场景不足
- 三目标场景中，最终只有 `1` 个高质量目标的坏样本

### 5.3 中期优先调整项

中期优先调整：

- 相机距离采样
- 相机朝向采样
- render acceptance 条件

中期不优先调整：

- 相机真实内参 / FOV 大改

### 5.4 中期 acceptance 目标

acceptance 目标从：

- “至少一个目标足够可见”

改为：

- “至少两个目标达到 detector 可用标准”

### 5.5 中期目标分布

中期正式目标分布固定为：

- `1` 目标：`20%`
- `2` 目标：`60%`
- `3` 目标：`20%`
- `4` 目标：默认不纳入正式主集，只保留极少量实验样本

## 6. 长期策略

### 6.1 数据集设计重心

长期数据集设计不再以 `sampled_object_count` 为主，而以 `effective_box_count` 为主。

### 6.2 长期 detector 数据拆分

长期拆成两套 detector 数据：

- `主数据集`
  - 面向真实测试分布
  - 主要是高质量 `2` 目标
- `鲁棒性补充集`
  - 少量 `3` 目标
  - 边缘截断样本
  - 强遮挡样本

### 6.3 长期真实数据策略

若 detector 进入正式优化阶段，长期引入少量真实视频人工框标注做微调。

长期不再接受：

- “平均覆盖 1 / 2 / 3 / 4 就算合理”

## 7. 执行顺序

1. 先在 `merged` 前或 `YOLO` 转换后统计每帧 `effective_box_count`
2. 再按 `complete_box / partial_box` 分类
3. 先构建短期 detector 主训练集
4. 先完成一版面向真实双目标分布的 `YOLOv11 baseline`
5. baseline 验收后，才决定是否进入中期定向补渲染

## 8. 验收门槛

### 8.1 数据审计检查

必须能统计：

- `sampled_object_count`
- `effective_box_count`
- `complete_box / partial_box`

### 8.2 短期训练集检查

主集必须满足：

- 以 `effective_box_count = 1 / 2` 为主
- `complete_two_target_frame` 占双目标主集主体
- `partial_two_target_frame` 比例不超过 `20%`

### 8.3 可视化检查

至少抽样可视化：

- `20` 张 `complete_two_target_frame`
- `10` 张 `partial_two_target_frame`

必须明确：

- 哪些样本保留
- 哪些样本剔除

### 8.4 训练前门槛检查

若双目标完整样本不足：

- 不允许直接扩大 `partial` 样本占比
- 必须先进入中期补渲染流程

## 9. 对 D2 的影响

- `D2` 不直接受 `obj_num = 3 / 4` 场景影响
- `D2` 当前真正依赖的是：
  - `D1` 能否稳定给出真实测试视频中的 `2` 个目标框

因此：

- 短期允许 detector 数据策略向 `1 / 2` 目标偏置
- 中短期内不允许为了追求 `3 / 4` 目标完整覆盖而阻塞 `D2` 主线

## 10. 当前默认值

- 文档主线：`D1 detector`
- `D2`：仅作为依赖说明
- `complete_box` 默认阈值：
  - `visib_fract > 0.2`
  - `px_count_visib >= 3000`
  - `bbox_visib` 不触边，`margin = 5 px`
- 短期默认真实测试分布以 `2` 目标为核心
- 当前默认不再追求 `1 / 2 / 3 / 4` 平均覆盖
