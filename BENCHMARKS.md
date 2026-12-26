# CatChess V3-pro 评测与构建记录

## 当前版本（2026-12-26 修复版）

### 架构

| 项目 | 数值 |
|---|---:|
| 路由 | 8 个棋子数桶 × 4 个材料子叶 = 32 叶，不再按红黑行棋方/均势倾斜二分 |
| 单叶隐藏层 | `main 280 + geo 180 = 460` |
| 单叶长跳残差 LJSA | 738 参数 |
| 共享表示参数 | 356,928（冻结） |
| 总参数 | 4,643,648 |
| 单次激活头参数 | 133,960（top-1，每次只激活 32 个叶专家之一） |
| 默认线程 / 置换表 | 8 线程 / 256 MB 共享 TT（`FLASH2_TT_BITS=24`） |

修复点：

1. 旧 128 叶版本由“64 叶 × 均势/倾斜二分”组成，训练集中有 10 个专家样本为 0、22 个专家不足 1 万条，导致中残局/倾斜子力状态路由到未训练专家。修复版改为 32 叶，32/32 专家均有训练和验证样本（最小训练叶 2,024 条，最大 196,768 条；训练样本合计 2,836,988 条）。
2. 单次激活容量从 17,356 提升到 133,960（`main 280 + geo 180`），保持 top-1 超稀疏激活（激活率 1/32 = 3.125%）。
3. 共享置换表由 64 MB 恢复到 256 MB；`.bss` 约 272 MB，运行时总内存约 300–400 MB。
4. 测试脚本 `match_clock_mixed.py` 补上长将/长捉判负裁决，与 `match_timed.py` 使用同一套 `_classify_cycle` 规则。

### 训练

- 基础数据：`data/vpro_training_teacher.bin`，3,124,948 行（781,237 局面 × 4 对称），训练 2,836,988 行，v112 验证 71,990 行。
- 标签混合：与 V2-pro 相同口径（base 0.35 / strong 0.55 的皮卡鱼外部分数 + 教师分数混合）。
- 额外数据：`data/v3pro_extra_teacher_compact.bin` 256,000 行（64,000 个去重风格局面 × 4 对称，Pikafish 12,000 节点标注），混合权重 0.55；`data/v3flash_game_all.bin` 66,164 行皮卡鱼对弈 teacher（纯 cp 目标）。
- 风格平衡：extra/game 数据中双车错式 ×0.65，其他进攻 ×1.10。
- 热启动：`weights/sparse_tree_pro.bin`（V2-pro 16 叶 main280+geo180），按 32 叶路由映射到 16→32 父叶；AdamW lr 3e-4，batch 1024，7 epochs。
- 命令：

```powershell
$env:V3_MATERIAL_SPLIT='0'; $env:V3_SIDE_SPLIT='0'
$env:V3_MAIN_W='280'; $env:V3_GEO_W='180'
python scripts\train_v3pro.py --epochs 7 --batch 1024 --lr 3e-4 --threads 6 `
  --tag sparse_tree_v3pro32x460 `
  --data data/vpro_training_teacher.bin --prev weights/sparse_tree_pro.bin `
  --extra-teacher data/v3pro_extra_teacher_compact.bin --extra-weight 0.55 `
  --game-teacher data/v3flash_game_all.bin --game-weight 0.6 --game-pure-cp `
  --planning-weight 0.25 --legacy-weight 0.35 --strong-weight 0.55 --out-dir weights
```

### 验证结果（v112 验证集 71,990 行，同标签口径）

| 模型 | MAE (cp) |
|---|---:|
| V6.2 v64 稠密教师 | 73.1295 |
| V2-pro（16 叶 main280+geo180） | 70.5171 |
| **V3-pro 修复版（32 叶 main280+geo180）** | **69.7711** |

- 相对 V2-pro：−0.746 cp；相对稠密教师：−3.358 cp。
- 32 个叶专家全部有验证样本，无零样本专家；较稀有叶专家 27/30 的训练样本为 2,024 / 2,420 条。

### 快速对局验证（非 100 局完整天梯）

- 对手：ElephantEye 3.31（UCCI，对应天梯“象棋巫师 5.44”引擎核心）。
- 条件：4 线程绑定 4 个物理核（affinity 0x55，无超线程）、60 秒 + 0.6 秒/步、50 高优开局集的前 2 个开局分先、已启用长将/长捉判负规则。
- 结果：**2 对 / 4 局，4 胜 0 和 0 负，得分率 100%**。
- 记录：`v3pro_fix32_vs_eleeye_60s_2pairs.json`。
- 说明：样本仅 4 局，不能替代正式 100 局；正式 100 局尚未执行。

### 单引擎自检

- `perft 3 = 79666`（startpos）。
- 4 线程 1 秒（`h2e2 h9g7`）：`depth 14 score 16 nodes 725813 nps 725813 bestmove h0g2`。
- 默认 8 线程 + JJ 助手 `-enginetest`：`depth 17 score 37 nodes 4708822 time 5001 nps 941576 bestmove g3g4`。
- 可执行文件 SHA256：`70F46F214BB60379B27FB47024E27F08C20CF7575AE468EF66AD33AC1AB169B5`
- 权重 SHA256：`2FC08B3322300AEFF253BA355F805487127F78C66383A880C02BFDF7776FABE0`

## 构建命令（本地 w64devkit）

```powershell
$root = "C:\Users\kevion\Desktop\象棋博弈"
$env:V3_EXPERTS='32'; $env:V3_MAIN_W='280'; $env:V3_GEO_W='180'; $env:V3_MLP_H='0'
python "$root\catchess-go\scripts\export_v3plus_header.py" `
  --src "weights/sparse_tree_v3pro32x460.bin" `
  --dst "cpp/sparse_tree_v3pro32x460_weights.h"

& "$root\catchess-go\cpp\build_v3flash_cpp.ps1" `
  -Output "$root\CatChess-V3-pro-release\CatChess-V3-pro.exe" `
  -Source "v5_shared.cpp" `
  -WeightsHeader "sparse_tree_v3pro32x460_weights.h" `
  -ExtraDefine "CATCHESS_V6,CATCHESS_V6_COMPACT,CATCHESS_V3_PLUS,V62_PRO_WORKERS,PRO_MAX_WORKERS=8,V3PRO_ENGINE,FLASH2_TT_BITS=24"
```

## 2026-12-26 对手意图预判增强（当前发布版）

权重不变（仍是 32 叶 `sparse_tree_v3pro32x460`，SHA256 `2FC08B33…F7776FABE0`），仅升级根节点对手回应预判树（`v9_predict.h`）：

1. 对手回应分析新增“强制将军 / 我方应手数”和“静着叉子（同时攻击两个及以上大子）”识别，对应风险计入根着法 penalty；普通吃子与已证实可回收的战术舍子仍保留在前列。
2. 根着法按 penalty 稳定排序：安全着在前；被将军（应手 ≤2）、被叉子、子力损失或战术舍子候选强制完整深度搜索，避免被 LMR/缩减跳过。
3. 只删除“存在安全替代且已证实会被对手一步将杀/困毙”的着法，不删除普通着法与合法弃子。

验证（对局均为缩短时限的小样本，非正式 100 局）：

| 项目 | 旧发布版（50e0f77） | 本版 |
|---|---:|---:|
| `perft 3` | 79666 | 79666 |
| 一步杀命中（25 题，400ms） | 25/25 | 25/25 |
| 皮卡鱼失误局面回避（61 题，1.2s） | 54/61 | 52/61（同噪声区间） |
| 8 线程 1s 节点速度 | 约 79–92 万 nps | 约 77–92 万 nps |
| 运行峰值内存 | 约 311 MB | 约 311 MB |
| JJ 助手 `-enginetest` 5s 搜索 | depth 17 | depth 17，score 97，4,833,038 nodes，966k nps，bestmove b2e2 |

- 同条件短对局（15s + 0.3s，2 开局分先共 4 局，`v3pro_intent_vs_prev_15s_2pairs.json`）：本版 1 胜 3 和 0 负（得分率 62.5%）。
- 本版可执行文件 SHA256：`B8A397D0D85C265FC51E65138E24798156D48C86CECBE5AE54E35EAB6195578B`。

### 同期已实现但未上架的实验（留档）

- `train_v3pro.py` 新增：稀有叶从同 parent16 池借样（`--min-train-rows 20000 --borrow-weight 0.35`）、开局/残局专项损失加权（`--opening-weight 1.25 --endgame-weight 1.35`）、导出前训练门禁（空叶/样本不足/验证缺失直接拒绝导出）与开局/残局验证 MAE 报告。微调权重 `weights/v3pro32x460_safe.bin`（验证 MAE 69.71、开局 29.70、残局 24.00；叶 27/30 有效训练行 2,024→20,352、2,420→20,392）已通过门禁，但 4 局短对局 2 和 2 负（得分率 25%），不足以证明棋力提升，因此未作为默认发布。
- `V7_DYNAMIC_EVAL` 安全优先动态校正：1.2s 战术回避 48–52/61，与旧版无显著差异，保持默认关闭。

## 历史版本（已淘汰）

旧 128 叶版本（main36+geo20，64 叶 × 均势/倾斜二分，64 MB TT）存在严重叶专家数据空洞，长时限对比 ElephantEye 前 5 对仅 50%（V2-pro 同前 5 对 85%），因此已由当前 32 叶 main280+geo180 修复版替换。旧版验证与 48 局 100ms 记录保留在 `v3pro_style_eval.json`、`v3pro_vs_v2pro8t_*.json` 中仅作历史存档。