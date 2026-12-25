# CatChess V6.2 Flash

CatChess V6.2 Flash 是一个面向中国象棋（Xiangqi）的轻量级稠密价值网络 UCI 引擎。单线程搜索，权重内嵌，Windows x64 解压即用。

- 总参数：**371,410**
- 默认线程：**1**
- UCI 名称：`CatChess-V6-flash`
- 平台：Windows x64（AVX2/FMA）

> 本项目仅用于合法的人机/引擎研究与离线分析；请勿用于在线对弈作弊或任何违反平台规则的行为。

## 特性

- **紧凑表示网络**：`shared 48 + palace 24 + relation 24 + main 32 + geometry 16`，160 维几何输入。
- **平方激活 + 相位混合头**：单文件小型网络，CPU 推理快速。
- **权重内嵌**：无需额外下载 NNUE 文件。
- **调试追踪**：支持 `TraceMode`（Off / Search / Neural）与 `TracePlies`（1–8）。

## 快速开始

### 直接运行（Windows）

1. 解压 `CatChess-V6.2-flash-windows-x64.zip`
2. 运行 `CatChess-V6.2-flash.exe`

### UCI 调用示例

```text
uci
isready
position startpos moves h2e2 h9g7
go movetime 300
quit
```

返回示例：

```text
id name CatChess-V6-flash
uciok
readyok
bestmove b2e2
```

### 支持的 UCI 命令

| 命令 | 说明 |
|---|---|
| `uci` / `isready` | 握手与就绪确认 |
| `position startpos [moves ...]` | 设置初始局面 |
| `position fen <fen> [moves ...]` | 设置 FEN 局面 |
| `ucinewgame` | 开始新对局 |
| `go movetime <ms>` / `go depth <n>` / `go nodes <n>` | 搜索 |
| `setoption name TraceMode value Off\|Search\|Neural` | 调试追踪 |
| `setoption name TracePlies value 1..8` | 追踪层数 |
| `quit` | 退出引擎 |

## 模型规格

| 项目 | 数值 |
|---|---:|
| 网络结构 | shared48-palace24-relation24-main32-geometry16 |
| 总参数 | 371,410 |
| 默认线程 | 1 |
| 训练验证 MAE | 77.39 cp |
| 权重文件 | `v62_weights.h`（1,279,334 B） |
| 可执行文件 | `CatChess-V6.2-flash.exe`（ZIP 内，2,720,768 B） |

## 仓库文件

| 文件 | 说明 |
|---|---|
| `CatChess-V6.2-flash-windows-x64.zip` | Windows 发布包（含 exe 与许可证） |
| `v62_weights.h` | 权重参数源文件 |
| `BENCHMARKS.md` | 历史对局记录与数据来源 |
| `LICENSE.md` / `PIKAFISH-NNUE-LICENSE.md` | 权重许可条款 |

## 评测摘要

- 100ms、每对手 32 局、配对换色、单线程：
  - 对 CatChess-V5.1-flash：**59.38%**（12 胜 14 和 6 负）
  - 对 CatChess-V5.2-flash：**56.25%**（12 胜 12 和 8 负）
  - 两项均值 57.81%

完整记录见 [BENCHMARKS.md](BENCHMARKS.md)。

## 许可协议

本仓库的权重文件 `v62_weights.h` 以及内嵌该权重的 Windows 可执行文件，沿用 **Pikafish 权重条款（NNUE-License）**：

1. **仅限合法用途**；任何超出合法范围的使用（如网络对弈作弊）后果由使用者自行承担。
2. **未经许可，不得用于商业用途**（Pikafish 官方列明的个人与机构除外）。

完整条款见 [LICENSE.md](LICENSE.md) 与上游原文 [PIKAFISH-NNUE-LICENSE.md](PIKAFISH-NNUE-LICENSE.md)。再分发时须保留本说明、来源声明与上游条款。

## 数据来源与致谢

- [Pikafish（皮卡鱼）](https://github.com/official-pikafish/Pikafish)：教师引擎与蒸馏标签来源
- CatChess / GeoLite 引擎与数据管线的前序工作

完整数据来源声明见 [LICENSE.md](LICENSE.md)。