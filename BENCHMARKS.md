# CatChess-V3-pro（8 线程默认，超稀疏 128 叶）

V3-pro 是在 **V3 的 64 叶超稀疏价值树**基础上扩展出的新版本，不修改 V3-flash：

- **默认 8 线程**：UCI `id name CatChess-V3-pro`；无参数启动即为 8 线程，也接受 `--threads 1..8`。
- **128 叶超稀疏树**：32 个材料叶 × 红/黑行棋方 × `均势/倾斜` 子力状态（|行棋方相对子力差| ≥ 3 兵）拆成 2 个叶专家；每次评估仍然只激活 **1 个叶专家**。
  - 总参数：2,578,496
  - 单次活跃头参数：17,356（与 V3-flash 相同，活跃总参数 374,652）
  - 总头参数/活跃头参数杠杆：约 148.6×
  - 结构：共享表示（v64 权重冻结）+ 36 主隐藏 + 20 几何隐藏 + 位置门控长跳残差（LJSA）
- **共享置换表 + Lazy SMP**：8 个 worker 共享 64 MB 置换表，按 worker 采用不同 LMR 除数、根排序/预判树路径。

## V3-pro 的训练与“杀气平衡”

训练数据由三部分组成：

1. 基础集 `data/vpro_training_teacher.bin`：3,124,948 行（781,237 个局面 × 4 对称）。
2. 新增 **风格平衡皮卡鱼数据** `data/v3pro_extra_teacher_compact.bin`：64,000 个去重局面，每个用 Pikafish 固定 12,000 节点标注，4 对称扩充为 256,000 行。四类各 16,000 个局面：
   - `double_rook`：双车均在、至少一车过河、对方士象 ≤3 的“双车错”式攻王局面
   - `endgame`：≤14 子的冷门/残局
   - `other_attack`：单车站马炮、炮马或双炮等非双车错进攻局面
   - `balanced`：18–30 子、行棋方相对子力差 ≤3 的均衡中局/开局
3. 现有皮卡鱼对弈 teacher `data/v3flash_game_all.bin`：66,164 行，权重压低到 **0.35**，减少“胜势结果 TD 过度奖励某一种攻王套路”的影响。

风格平衡系数：在 extra/game 数据上，双车错式局面损失权重 × **0.65**，其他进攻局面 × **1.10**；基础集和验证集不改。生成/训练脚本：

- `catchess-go/scripts/make_v3pro_extra_dataset.py`
- `catchess-go/scripts/train_v3pro.py`
- `catchess-go/scripts/export_v3plus_header.py`（`V3_EXPERTS=128`）
- `catchess-go/scripts/eval_v3pro_style.py`

### 验证结果

- 基础验证集（与 V3-flash 相同 71,990 行验证集，混合目标 MAE）：
  - V3-flash（64 叶）：**94.0255 cp**
  - V3-pro（128 叶）：**93.3553 cp**（−0.670 cp）
- 新风格数据拟合误差（训练集内，仅作风格校准参考）：
  - V3-flash：156.37 cp；V3-pro：**152.37 cp**
  - 双车错类：235.43 → **229.90 cp**
  - 残局类：115.87 → **111.10 cp**
  - 其他进攻：155.51 → **152.46 cp**
  - 均衡局面：118.67 → **116.03 cp**
- 基础验证集上双车错 motif 的平均偏差：−59.81 → **−57.25 cp**（略向皮卡鱼目标校准，未再单向强化双车错）。

## 对 V2-pro 8 线程的验证（100ms/步，限时，8T vs 8T）

| 测试组 | 局数 | 胜/和/负 | V3-pro 得分率 | paired Bootstrap 95% CI |
|---|---:|---:|---:|---:|
| openings12 | 24 | 10 / 11 / 3 | **64.58%** | [52.08%, 79.17%] |
| openings12b | 24 | 11 / 10 / 3 | **66.67%** | [52.08%, 77.08%] |
| **合并** | **48** | **21 / 21 / 6** | **65.62%** | **[56.25%, 75.00%]** |

合并 48 局胜局中的杀法分布（`v3pro_vs_v2pro8t_combined48g.json`）：

- 将杀着法子力：车 12、马 3、炮 2、兵 2、将 1（另有 1 局靠长将判负获胜）
- 典型的“双车都在且最后由车将杀”仅 **2 / 20 个将杀局（10%）**
- 非车将杀 8 / 20（40%）；胜局中保留双车的仅 2 局

对照（仅作记录，非同一批开局）：V3-flash 8T 在 openings12 的 24 局为 77.08%。V3-pro 与 V3-flash 24 局直接交手为 50.00%（4 胜 16 和 4 负），因此 **V3-pro 对 V2-pro 8T 有显著正收益，但尚未证明比 V3-flash 更强**；V3-pro 的主要变化是 128 叶容量与风格/样本平衡，而不是宣称全面超过 V3-flash。

## 文件

- `CatChess-V3-pro.exe`：默认 8 线程引擎（SHA256 `486BB25D22138AE47620018989251B3BC82B41CB8085EAF8C1714B2258564994`）
- `v3pro_weights.bin` / `v3pro_weights.json`：V3-pro 权重及训练报告
- `v3pro_style_eval.json`：与 V3-flash 的基础验证/ motif 对比
- `v3pro_vs_v2pro8t_12g.json`、`v3pro_vs_v2pro8t_12b.json`、`v3pro_vs_v2pro8t_combined48g.json`：验证对局与合并统计
- `v3pro_extra_dataset.log`：新皮卡鱼风格数据集标注日志

## 使用

```powershell
# 默认 8 线程
.\CatChess-V3-pro.exe

# 或显式指定线程数
.\CatChess-V3-pro.exe --threads 8
```

UCI 协议与 V3-flash/V2-pro 相同：`position fen ...`、`go movetime ...`，`bestmove` 在 stdout，`info` 在 stderr。

## 构建命令（本地 w64devkit，无新装工具链）

```powershell
$root = "C:\Users\kevion\Desktop\象棋博弈"
& "$root\catchess-go\cpp\build_v3flash_cpp.ps1" `
  -Output "$root\CatChess-V3-pro-release\CatChess-V3-pro.exe" `
  -Source "v5_shared.cpp" `
  -WeightsHeader "sparse_tree_v3pro_weights.h" `
  -ExtraDefine "CATCHESS_V6,CATCHESS_V6_COMPACT,CATCHESS_V3_PLUS,V62_PRO_WORKERS,PRO_MAX_WORKERS=8,V3PRO_ENGINE"
```

`v3pro_weights.bin` 对应的 C++ 头文件为 `catchess-go/cpp/sparse_tree_v3pro_weights.h`（11.6 MB，编译期嵌入）。已通过 `perft 3 = 79666` 校验（startpos，与官方规则节点数一致）。