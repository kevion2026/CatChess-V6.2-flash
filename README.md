# CatChess V6.2 Flash

Compact-line best Xiangqi (中国象棋) UCI engine. **371,410 parameters**, single search thread.

本仓库是 CatChess V6.2-flash 的单独发布仓库，只包含模型权重文件与打包好的 Windows 可执行文件。

## 文件

| 文件 | 说明 | SHA-256 |
| --- | --- | --- |
| `v62_weights.h` | 权重（C++ 参数数组源文件，1,279,334 字节） | `039c8ea44b2d2437ee6b6b449fd7251c6c327dbf226a01960cae319b8c59c79a` |
| `CatChess-V6.2-flash-windows-x64.zip` | Windows x64 可执行文件（权重已内嵌，解压即用） | `5adf0675c64479843bfa2033cabc830497f76c7aaed531524b0252e1099252f8` |

ZIP 内 `CatChess-V6.2-flash.exe`（2,720,768 字节）SHA-256：

```text
b69b7cbcfbe2185864863c0b5418ad00550f783335783c437b8a02250c87e2a0
```

运行环境：64 位 Windows、支持 AVX2/FMA 的 x86-64 CPU。UCI 握手标识为 `CatChess-V6-flash`。`go movetime 300` 后返回 `bestmove`；支持 `TraceMode`（Off / Search / Neural）与 `TracePlies`（1–8）。

架构：`shared48-palace24-relation24-main32-geometry16`，160 维几何输入，单线程搜索。训练验证 MAE 77.39 cp；运行端审计 128 个局面，最大误差 2.26 cp、平均 0.52 cp。

## 对局成绩（100 ms，每对手 32 局，配对换色，单线程）

| 对手 | 胜 | 和 | 负 | 得分率 | 95% CI |
| --- | ---: | ---: | ---: | ---: | --- |
| CatChess-V5.1-flash | 12 | 14 | 6 | **59.38%** | 51.6%–67.2% |
| CatChess-V5.2-flash | 12 | 12 | 8 | **56.25%** | 45.3%–67.2% |

两项均值 57.81%。300 ms 探针：对 V5.1-flash 46.88%，对 V5.2-flash 60.94%。

## 训练数据来源（声明）

部分优质训练数据来自对 **Pikafish（皮卡鱼）** 的蒸馏。Pikafish 作为教师引擎对中国象棋局面生成评估标签，用于训练 CatChess 评估网络：

- 51,140 个局面：皮卡鱼 30,000 节点标注（`data/v52_onpolicy_extra.bin`）
- 57,471 个新局面：皮卡鱼 2026-09-06 引擎（SHA-256 `0d57d64c212e78f96cba9e5e4f140d8872f8faa42ea631a27ab6c5db08509da3`）与 `pikafish.nnue`（SHA-256 `7d13d73569a9b571ba0eb20cf1596247bc2a42738967e61afef6482b231e900e`）30,000 节点标注

合并去重后训练集 425,003 行（`data/v61_training.bin`）。

A portion of the high-quality training data was obtained by distilling evaluations from [Pikafish](https://github.com/official-pikafish/Pikafish). Pikafish served as the teacher engine and generated position evaluation labels used to train the CatChess evaluation network.

## 许可协议（沿用皮卡鱼权重条款，禁止商业用途）

本仓库的权重文件 `v62_weights.h` 以及内嵌该权重的 Windows 可执行文件，均沿用 Pikafish 权重条款（NNUE-License），**仅限合法用途，未经许可不得用于商业用途**：

1. 仅限合法用途；任何超出合法范围的使用（如网络对弈作弊）后果由使用者自行承担。
2. 未经许可，不得用于商业用途（Pikafish 官方列明的个人与机构除外）。

完整条款见 [LICENSE.md](LICENSE.md) 与上游原文 [PIKAFISH-NNUE-LICENSE.md](PIKAFISH-NNUE-LICENSE.md)（来自 Pikafish 仓库 `NNUE-License.md`）。再分发时须保留本说明、来源声明与上游条款。

The weights and the Windows package with embedded weights are licensed under the Pikafish weight terms (NNUE-License): lawful use only, and **no commercial use without permission**. See [LICENSE.md](LICENSE.md) and the upstream [PIKAFISH-NNUE-LICENSE.md](PIKAFISH-NNUE-LICENSE.md).