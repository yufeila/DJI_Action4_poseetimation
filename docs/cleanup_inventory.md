# cleanup_inventory.md

## core code
- train.py
- eval.py
- src/models/...
- src/datasets/...

## important scripts
- scripts/render_hccepose.sh
- scripts/vis_heatmap.py

## configs
- configs/base.yaml
- configs/resnet18_256.yaml

## results
- outputs/exp_01
- outputs/exp_02

## references
- notes/boxdreamer_notes.md
- docs/task_description.md

## archive/delete candidates
- tmp/
- old_debug/
- backup_old/

project/
├─ AGENTS.md
├─ PLANS.md
├─ README.md
├─ .codex/
│  └─ config.toml
├─ .agents/
│  └─ skills/
│     ├─ run-experiment/
│     │  └─ SKILL.md
│     ├─ weekly-report/
│     │  └─ SKILL.md
│     └─ debug-training/
│        └─ SKILL.md
├─ configs/
│  ├─ base.yaml
│  ├─ model/
│  └─ experiment/
├─ scripts/
│  ├─ train.sh
│  ├─ eval.sh
│  ├─ render_data.sh
│  └─ visualize.sh
├─ src/
│  ├─ datasets/
│  ├─ models/
│  ├─ losses/
│  ├─ engine/
│  ├─ utils/
│  └─ postprocess/
├─ data/
│  ├─ raw/
│  ├─ rendered/
│  ├─ processed/
│  └─ samples/
├─ outputs/
│  ├─ logs/
│  ├─ checkpoints/
│  ├─ figures/
│  └─ predictions/
├─ reports/
│  ├─ weekly/
│  └─ experiment_notes/
├─ docs/
│  ├─ task_description.md
│  ├─ dataset_format.md
│  └─ references.md
└─ archive/
   ├─ old_scripts/
   ├─ deprecated_code/
   └─ legacy_notes/


src/ 放真正要维护的代码

scripts/ 放运行入口

configs/ 放实验配置

data/ 放数据

outputs/ 放结果

docs/ 放说明

reports/ 放中文汇报

archive/ 放历史垃圾，但先不删