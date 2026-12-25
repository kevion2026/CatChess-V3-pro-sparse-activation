# CatChess V3-pro

CatChess V3-pro 是一个面向中国象棋（Xiangqi）的 **128 叶超稀疏激活树价值网络** UCI 引擎。默认启用 **8 线程**、共享置换表与根节点对手回应预判树，权重内嵌，Windows x64 解压即用。

- 总参数：**2,578,496**
- 单次激活头参数：**17,356**（每次评估只激活 128 个叶专家中的 1 个）
- 默认线程：**8**
- UCI 名称：`CatChess-V3-pro`
- 平台：Windows x64

> 本项目仅用于中国象棋引擎研究、离线分析与合法的人机/引擎测试用途；请勿用于任何违反平台规则的在线对弈作弊行为。

## 特性

- **128 叶超稀疏价值树**：32 个材料叶 × 红/黑行棋方 × 均势/倾斜子力状态；单次只激活 1 个叶专家，总参数高但活跃参数极低。
- **位置门控长跳残差（LJSA）**：每个叶专家带 gate + skip 直连路径，增强长距离规划与局面转换的价值判断。
- **根节点对手回应预判树**：在根节点检查候选着法是否会被对手一步将杀/困毙，仅在存在安全替代时过滤明显送杀着法；不删除战术舍子候选。
- **默认 8 线程 Lazy SMP**：8 个 worker 共享 64 MB 置换表，按 worker 使用不同搜索缩减与根排序策略。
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
info depth 14 score 59 nodes 1492624 time 801 nps 1863450
bestmove b2e2
```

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
| 叶专家 | 128（32 材料叶 × 红/黑行棋方 × 均势/倾斜） |
| 单叶隐藏层 | main 36 + geo 20（56） |
| 长跳残差 LJSA | 每叶 +738 参数 |
| 共享表示参数 | 356,928 |
| 总参数 | 2,578,496 |
| 单次激活头参数 | 17,356 |
| 总参数 / 活跃头参数 | 148.57× |
| 共享置换表 | 64 MB |
| 默认线程 | 8 |
| 权重文件 | `v3pro_weights.bin`（4,675,604 B） |
| 可执行文件 | `CatChess-V3-pro.exe`（14,308,352 B） |

## 评测摘要

- 基础验证集（71,990 行，混合目标 MAE）：**93.36 cp**（CatChess V3-flash 同口径 94.02 cp）
- 对 CatChess V2-pro 8 线程，100ms/步、8T 对 8T，合并 48 局：**21 胜 21 和 6 负，得分率 65.62%**（配对 Bootstrap 95% CI 56.25%–75.00%）
- 同一批 48 局中，典型“双车都在、最后由车将杀”仅占 2/20 个将杀局；非车将杀占 8/20

完整数据与历史记录见 [BENCHMARKS.md](BENCHMARKS.md)、`v3pro_style_eval.json` 和 `v3pro_vs_v2pro8t_combined48g.json`。

## 仓库文件

| 文件 | 说明 |
|---|---|
| `CatChess-V3-pro.exe` | Windows x64 引擎（默认 8 线程，权重内嵌） |
| `CatChess-V3-pro-windows-x64.zip` | Windows 发布包（含 exe、权重、README、许可证） |
| `v3pro_weights.bin` | 128 叶专家权重二进制 |
| `v3pro_weights.json` | 架构、训练与验证报告 |
| `BENCHMARKS.md` | 详细训练/评测记录与构建命令 |
| `v3pro_style_eval.json` | 验证集与风格 motif 对比 |
| `v3pro_vs_v2pro8t_*.json` | 对 V2-pro 8T 的验证对局记录 |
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

完整署名与训练数据说明见 [LICENSE.md](LICENSE.md) 与 [CCPD-ATTRIBUTION.txt](CCPD-ATTRIBUTION.txt)。