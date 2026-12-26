# CatChess V3-pro

CatChess V3-pro 是一个面向中国象棋（Xiangqi）的 **32 叶超稀疏激活树价值网络** UCI 引擎。默认启用 **8 线程**、256 MB 共享置换表与根节点对手回应预判树，权重内嵌，Windows x64 解压即用。

- 总参数：**4,643,648**
- 单次激活头参数：**133,960**（每次评估只激活 32 个叶专家中的 1 个，激活率 3.125%）
- 默认线程：**8**
- UCI 名称：`CatChess-V3-pro`
- 平台：Windows x64

> 本项目仅用于中国象棋引擎研究、离线分析与合法的人机/引擎测试用途；请勿用于任何违反平台规则的在线对弈作弊行为。

## 特性

- **32 叶超稀疏价值树**：8 个棋子数桶 × 4 个材料子叶；每次只激活 1 个叶专家，单叶 `main 280 + geo 180` 隐藏层，兼顾活跃容量与稀疏性。
- **位置门控长跳残差（LJSA）**：每个叶专家带 gate + skip 直连路径，增强长距离规划与局面转换的价值判断。
- **根节点对手回应预判树**：在根节点检查候选着法是否会被对手一步将杀/困毙，同时评估对手回应中的强制将军与静着叉子/双重威胁；仅在存在安全替代时过滤已证实的一步送杀着法，不删除战术舍子候选；存在被将军、被叉子或子力损失风险的候选着法在排序中靠后，并强制以完整深度核验，避免被搜索缩减跳过。
- **默认 8 线程 Lazy SMP**：8 个 worker 共享 256 MB 置换表，按 worker 使用不同搜索缩减与根排序策略。
- **权重内嵌**：无需额外下载 NNUE 文件。
- **风格平衡训练**：加入双车错式、残局、其他进攻、均衡局面四类平衡数据，降低对单一“双车错”攻王套路的过度强化。

## 快速开始

### 直接运行（Windows）

```powershell
# 默认就是 8 线程
.\CatChess-V3-pro.exe

# 也可以显式指定线程数
.\CatChess-V3-pro.exe --threads 8
```

### UCI 调用示例

```text
uci
isready
position startpos moves h2e2 h9g7
go movetime 1000
quit
```

返回示例：

```text
id name CatChess-V3-pro
id author GeoLite / CatChess
info string shared geometric search, 8 threads
uciok
readyok
info depth 14 score 16 nodes 725813 time 1000 nps 725813
bestmove h0g2
```

（4 线程、1000ms/步实测；默认 8 线程在 5 秒开局搜索中达到 depth 17，约 94 万 nps。）

### 支持的 UCI 命令

| 命令 | 说明 |
|---|---|
| `uci` | 引擎握手，返回 `uciok` |
| `isready` | 返回 `readyok` |
| `position startpos [moves ...]` | 设置初始局面并应用着法 |
| `position fen <fen> [moves ...]` | 设置 FEN 局面 |
| `ucinewgame` | 清空共享置换表并开始新对局 |
| `go movetime <ms>` | 限时搜索 |
| `go depth <n>` | 固定深度搜索 |
| `go nodes <n>` | 固定节点数搜索 |
| `perft <n>` | 走法生成正确性测试 |
| `quit` | 退出引擎 |

### 命令行参数

| 参数 | 默认 | 说明 |
|---|---:|---|
| `--threads <1..8>` | `8` | 搜索线程数；线程数通过命令行设置，`setoption` 不改变线程/置换表 |

## 集成到象棋界面 / 辅助工具

CatChess V3-pro 使用标准 UCI 协议。支持 UCI 的象棋界面可按如下方式配置：

- 引擎路径：`CatChess-V3-pro.exe`
- 启动参数：`--threads 8`
- 协议：UCI
- 权重：已内嵌，无需配置 EvalFile

桌面版 JJ 助手（`JJ-ChessMaster-main`）已默认使用本引擎：

```powershell
.\chessmaster.exe -engineexe catchess\CatChess-V3-pro.exe -threads 8
```

## 模型规格

| 项目 | 数值 |
|---|---:|
| 叶专家 | 32（8 棋子数桶 × 4 材料子叶） |
| 单叶隐藏层 | main 280 + geo 180（460） |
| 长跳残差 LJSA | 每叶 +738 参数 |
| 共享表示参数 | 356,928 |
| 总参数 | 4,643,648 |
| 单次激活头参数 | 133,960 |
| 总参数 / 活跃头参数 | 34.66× |
| 共享置换表 | 256 MB |
| 默认线程 | 8 |
| 权重文件 | `v3pro_weights.bin`（8,709,140 B） |
| 可执行文件 | `CatChess-V3-pro.exe`（21,351,424 B） |

## 评测摘要

- v112 验证集（71,990 行，与 V2-pro 相同的标签混合口径）：**69.77 cp**（V2-pro 70.52 cp，旧 V6.2 稠密头 73.13 cp）。
- 旋风基准口径快速验证（ElephantEye 3.31 / 象棋巫师 5.44，4 线程绑定 4 个物理核、60 秒 + 0.6 秒/步、高优开局分先）：前 2 对 4 局 **4 胜 0 和 0 负，得分率 100%**（小样本，正式 100 局未跑）。
- `perft 3 = 79666`；默认 8 线程 5 秒开局搜索 depth 17，score 37，nps 约 94 万。

完整记录与构建说明见 [BENCHMARKS.md](BENCHMARKS.md)、`v3pro_weights.json` 与 `v3pro_fix32_vs_eleeye_60s_2pairs.json`。

## 仓库文件

| 文件 | 说明 |
|---|---|
| `CatChess-V3-pro.exe` | Windows x64 引擎（默认 8 线程，权重内嵌，256 MB TT） |
| `CatChess-V3-pro-windows-x64.zip` | Windows 发布包（含 exe、权重、README、许可证） |
| `v3pro_weights.bin` | 32 叶专家权重二进制 |
| `v3pro_weights.json` | 架构、训练与验证报告 |
| `BENCHMARKS.md` | 训练/验证记录与构建命令 |
| `v3pro_fix32_vs_eleeye_60s_2pairs.json` | 修复版 2 对 4 局快速验证记录 |
| `v3pro_intent_vs_prev_15s_2pairs.json` | 对手意图预判增强版对上一版的 2 对 4 局快速验证记录 |
| `v3pro_style_eval.json`、`v3pro_vs_v2pro8t_*.json` | 历史 128 叶版本的评测存档（已淘汰） |
| `LICENSE.md` | 权重与二进制许可说明 |
| `PIKAFISH-NNUE-LICENSE.md` | Pikafish 权重条款原文 |
| `GPL-3.0.txt` | 引擎代码 GPL-3.0 许可证全文 |
| `CCPD-ATTRIBUTION.txt` | 公开棋谱 CCPD 署名 |

## 运行环境

- Windows 10/11 x64
- 支持 AVX2/FMA 的 x86-64 CPU
- 本发布版可执行文件使用构建机的 `-march=native` 选项编译；如果目标 CPU 不支持对应指令集，请在本地使用源码重新编译。

## 许可协议

- **模型权重与内嵌权重的二进制**：沿用 **Pikafish 权重条款（NNUE-License）** —— **仅限合法用途，未经许可不得用于商业用途**。详见 [LICENSE.md](LICENSE.md) 与 [PIKAFISH-NNUE-LICENSE.md](PIKAFISH-NNUE-LICENSE.md)。
- **引擎搜索代码**：按 **GNU GPL v3** 分发，详见 [GPL-3.0.txt](GPL-3.0.txt)。该授权不改变权重的 Pikafish NNUE-License。
- 使用本仓库权重或二进制即表示同意上述条款；再分发时必须保留来源声明与许可证全文。

## 数据来源与致谢

- [Pikafish（皮卡鱼）](https://github.com/official-pikafish/Pikafish)：教师引擎与蒸馏标签来源
- [Chinese Chess Practical Dataset (CCPD)](https://github.com/Yvonne761/Chinese-Chess-Practical-Dataset)：公开棋谱数据（CC BY 4.0）
- CatChess / GeoLite 引擎与数据管线的前序工作

完整署名与训练数据说明见 [LICENSE.md](LICENSE.md) 与 `CCPD-ATTRIBUTION.txt`。