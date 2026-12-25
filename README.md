# CatChess V2-flash

CatChess V2-flash 是一个面向中国象棋（Xiangqi）的轻量级 **16 叶超稀疏激活树价值网络** UCI 引擎。单线程搜索，每次评估只激活 16 个叶专家中的 1 个，权重内嵌，Windows x64 解压即用。

- 总参数：**622,816**
- 单次激活头参数：**16,618**
- 默认线程：**1**
- UCI 名称：`CatChess-V2-flash`
- 平台：Windows x64（AVX2/FMA）

> 本项目仅用于合法的人机/引擎研究与离线分析；请勿用于在线对弈作弊或任何违反平台规则的行为。

## 特性

- **16 叶两级稀疏树**：按棋子数与强子/兵数路由，每次只激活 1 个叶专家。
- **轻量快速**：每叶仅 `main 36 + geo 20 = 56` 维隐藏层，AVX2 打包 int16 推理，50 万 nps 级单线程速度。
- **共享表示**：Shared / Palace / Relation 双视角嵌入 + 160 维几何输入。
- **权重内嵌**：无需额外下载 NNUE 文件。

## 快速开始

### 直接运行（Windows）

```powershell
.\CatChess-V2-flash.exe
```

### UCI 调用示例

```text
uci
isready
position startpos moves h2e2 h9g7
go movetime 100
quit
```

返回示例：

```text
id name CatChess-V2-flash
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
| `quit` | 退出引擎 |

## 模型规格

| 项目 | 数值 |
|---|---:|
| 叶专家 | 16（8 个棋子桶 × 2 个二级叶） |
| 单叶隐藏层 | main 36 + geo 20（56） |
| 共享表示参数 | 356,928 |
| 总参数 | 622,816 |
| 单次激活头参数 | 16,618 |
| 默认线程 | 1 |
| 权重文件 | `v2flash_weights.bin`（537,236 B） |
| 可执行文件 | `CatChess-V2-flash.exe` |

## 仓库文件

| 文件 | 说明 |
|---|---|
| `CatChess-V2-flash.exe` | Windows x64 单线程引擎（权重内嵌） |
| `CatChess-V2-flash-windows-x64.zip` | Windows 发布包（含 exe、README、许可证） |
| `v2flash_weights.bin` | 16 叶专家权重二进制 |
| `v2flash_weights.json` | 架构、训练与验证报告 |
| `v64_weights.h` | 共享表示权重头文件 |
| `BENCHMARKS.md` | 历史验证与对局记录 |
| `LICENSE.md` / `PIKAFISH-NNUE-LICENSE.md` / `GPL-3.0.txt` | 许可条款 |

## 评测摘要

- 限时 100ms、不限深度、92 局对 v64：**54.89%**（20 胜 61 和 11 负）
- 等时 100ms、92 局对 V2-pro 默认 8 线程：36.41%（7 胜 53 和 32 负）
- 固定深度 8、184 局对 v64：50.54%

完整记录见 [BENCHMARKS.md](BENCHMARKS.md) 与 `v2flash_weights.json`。

## 许可协议

- **模型权重（`v2flash_weights.bin`、`v64_weights.h` 及衍生版本）与内嵌权重的可执行文件 / ZIP 包**：沿用 **Pikafish 权重条款（NNUE-License）** —— **仅限合法用途，未经许可不得用于商业用途**。详见 [LICENSE.md](LICENSE.md) 与 [PIKAFISH-NNUE-LICENSE.md](PIKAFISH-NNUE-LICENSE.md)。
- **引擎搜索代码**：按 **GNU GPL v3** 分发，详见 [GPL-3.0.txt](GPL-3.0.txt)。该授权不改变权重的 Pikafish NNUE-License。
- 再分发时必须保留来源声明与许可证全文。

## 数据来源与致谢

- [Pikafish（皮卡鱼）](https://github.com/official-pikafish/Pikafish)：教师引擎与蒸馏标签来源
- CatChess / GeoLite 引擎与数据管线的前序工作

完整训练数据来源声明见 [LICENSE.md](LICENSE.md)。