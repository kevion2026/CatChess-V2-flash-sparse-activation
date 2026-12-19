# CatChess V2-flash-sparse-activation

CatChess V2-flash-sparse-activation —— 面向中国象棋（Xiangqi）的超稀疏激活树价值网络 UCI 引擎，单线程搜索，总参数 **622,816**，每次评估只激活 **1/16 个专家（6.25%）**。

本仓库是 CatChess V2-flash-sparse-activation 的单独发布仓库，包含完整模型权重、训练/验证报告、以及提前编译好的 Windows x64 可执行文件。旧 C++/Go 源码与 Python 训练脚本保留在主项目 `catchess-go` 中。

## 文件与校验

| 文件 | 说明 | 字节 | SHA-256 |
| --- | --- | ---: | --- |
| `v64_weights.h` | 共享表示权重（Shared 60,480 + Palace 272,160 + Relation 24,192 + Bias 96 = 356,928 参数；继承自 V6.2 v64，旧稠密头数组在 V2-flash 中不使用） | 1,286,458 | `754e7f84f1eeded3ce8cc1d8e5558b65d30b1b23c76a4dc25bc7f157d613ded5` |
| `v2flash_weights.bin` | 16 个路由叶专家权重（每叶 main36+geo20，16 × 13,414 = 265,888 参数；含文件头 20 B + 16 × 33,576 B） | 537,236 | `5e8b717fec54ae495b4bedc2417c412f722a23643090f3076df161987737ed02` |
| `v2flash_weights.json` | V2 训练/验证详细报告（含路由分布、验证误差、训练历史） | 226,610 | `0b229e121f743454bb14a073d1860dc63363588686aea123a1509268412284c0` |
| `CatChess-V2-flash.exe` | 提前编译好的 Windows x64 UCI 可执行文件（AVX2/FMA，权重已内嵌，解压即用） | 4,049,408 | `1672f5757de8c3f7af0258d584f2af51c306d4f005e4ca950a2af4c7b06388f9` |
| `CatChess-V2-flash-windows-x64.zip` | Windows x64 打包文件（含 exe、README、许可证文件） | 1,234,614 | `a14f4444f0605c53c221d8271246bf11ef780965a11f9829fa6fd5e0d7dc0870` |
| `v2pro_8t_vs_v2flash_timed100_92g.json` | V2-flash vs V2-pro 默认 8 线程等时 100ms 不限深度 92 局完整记录 | 278638 | `b7e595206c744de060a03e8e2fa7e35409182e7a02360fbf2f19d1ca272e15f0` |

合计模型参数：`356,928 + 16 × 13,414 = 622,816`（相比 V6.2 v64 稠密头 371,410，总参数 +67.69%；每叶激活头参数 16,618，比稠密头 14,482 仅 +14.73%）。

## V2-flash 架构

- 共享嵌入：沿用 V6.2 compact 表示 —— Shared 词汇 1,260 × 48、Palace 词汇 11,340 × 24、Relation 词汇 1,008 × 24，两视角 96×2 + 16 维乘积 = 208 维，再拼接 160 维几何输入（96 维基础几何 + 64 维线几何），总计 368 维输入，内层平方激活（`h²/4`），open/end 相位混合头。
- 两级确定性稀疏激活树（不读权重、纯整数比较）：
  - 根节点：占用棋子数 3..32 分 8 桶，阈值 `[10, 15, 20, 24, 27, 29, 30]`；
  - 二级节点：桶 0..5 按强子数（马/车/炮）阈值 `[2, 4, 6, 8, 10, 11]` 二分；桶 6..7 按兵数阈值 `[9, 10]` 二分；
  - 叶子：`bucket × 2 + sub`，共 16 个专家，每个叶子专家 `main36 + geo20`（56 维隐藏），每次只激活 1 个（6.25%）。
- 每叶活跃权重 33,576 B，加 736 B 量化输入与 176 B 激活，工作集 34,536 B（33.73 KiB，略超 32 KiB L1，但远小于 L2）。
- 评估端使用 AVX2 打包的 int16 `_mm256_madd_epi16` 向量化，16 选 1 稀疏专家评估；100 ms 限时开局可到 depth 9（约 506k nps）。

## 验证与对弈成绩

### 验证集误差（Go 精确 int16 量化口径，v102 验证集 71,021 行，单位 cp）

| 评估器 | 全验证集 MAE | base 子集（27,789 行） | extended 子集（43,232 行） |
| --- | ---: | ---: | ---: |
| V6.2 v64 稠密头 | 72.5174 | 41.9697 | 92.1531 |
| **V2-flash（16 叶稀疏树）** | **70.8376** | **41.4620** | **89.7200** |
| 差值（V2-flash - v64） | **-1.6798 cp（-2.32%）** | -0.5077 | -2.4332 |

在后续扩容的 v112 验证集（71,990 行）上同样保持优势：v64 73.1284 vs V2 71.4753（-1.6531 cp）。

### 对弈成绩

| 对弈 | 胜 / 和 / 负（V2-flash） | 得分率 | 配对 Bootstrap 95% CI |
| --- | ---: | ---: | ---: |
| vs v64，限时 100 ms 不限深度，92 局（46 开局 × 红黑互换） | **20 / 61 / 11** | **54.89%** | [49.46%, 60.33%] |
| vs v64，固定深度 8 不限时，184 局（两批 92 局） | **40 / 106 / 38** | **50.54%** | [46.20%, 54.89%] |

限时 100 ms 口径下 V2-flash 与 v64 均能搜索到 depth 9；V2-flash 约 506k nps，v64 约 547k nps。优化前标量稀疏头只有约 260k nps（depth 8），限时 92 局仅 31.52%；AVX2 向量化后提升到 54.89%。

### 与 V2-pro 默认 8 线程的等时对弈

| 对弈 | 胜 / 和 / 负（V2-flash） | 得分率 | 配对 Bootstrap 95% CI |
| --- | ---: | ---: | ---: |
| 限时 100ms 不限深度，92 局（46 开局 × 红黑互换；V2-flash 单线程 vs V2-pro 默认 8 线程） | **7 / 53 / 32** | **36.41%** | [30.98%, 41.85%] |

V2-pro 视角为 32 胜 53 和 7 负（63.59%，95% CI [58.15%, 69.02%]），总用时 627.8 秒；完整 92 局记录见 `v2pro_8t_vs_v2flash_timed100_92g.json`。
## 训练数据来源与皮卡鱼声明

本模型的训练数据中包含**来自皮卡鱼的蒸馏评估标签**，具体使用的教师为：

- 皮卡鱼引擎：`Pikafish-Windows-x86-64-universal.exe`，SHA-256 `0d57d64c212e78f96cba9e5e4f140d8872f8faa42ea631a27ab6c5db08509da3`；官方仓库 <https://github.com/official-pikafish/Pikafish>
- 皮卡鱼权重：`pikafish.nnue`，SHA-256 `7d13d73569a9b571ba0eb20cf1596247bc2a42738967e61afef6482b231e900e`
- 每标签搜索节点数：**30,000 nodes**

V2-flash 使用 `data/v102_training_teacher.bin`（771,237 行）训练：

- 新增皮卡鱼 30,000 节点标签 **19,358 条**：其中 v9 阶段 `data/v9-teacher.jsonl`（2,186 条）+ `data/v9b-teacher.jsonl`（9,172 条）合并为 11,358 条；v10 阶段 `data/v10-teacher.jsonl` 新增 8,000 条；
- 其余基础数据 751,879 行来自此前 CatChess 数据管线（其中同样包含更早阶段由皮卡鱼蒸馏的标签）；
- 合并时已按局面规范键去重，新增行 `duplicate / invalid / collision` 均为 0。

> A portion of the training labels was distilled from Pikafish evaluations (30,000 nodes per position). Pikafish served as the teacher engine; 19,358 explicit new labels plus earlier Pikafish-distilled base labels were used to train the V2-flash evaluation network. See [PIKAFISH-NNUE-LICENSE.md](PIKAFISH-NNUE-LICENSE.md) and <https://github.com/official-pikafish/Pikafish>.

## 许可协议

- **模型权重（`v64_weights.h`、`v2flash_weights.bin` 及其衍生版本）与内嵌权重的可执行文件 `CatChess-V2-flash.exe` / ZIP 包**：沿用 **Pikafish 权重条款（NNUE-License）** —— **仅限合法用途，未经许可不得用于商业用途**（Pikafish 官方列明的个人与机构除外，见 <https://pikafish.org/list.html>）。完整条款见 [LICENSE.md](LICENSE.md) 与上游原文 [PIKAFISH-NNUE-LICENSE.md](PIKAFISH-NNUE-LICENSE.md)。
- **引擎搜索代码**：`CatChess-V2-flash.exe` 的搜索/规则核心衍生自 CatChess V6.2 C++ 代码（其上游包含 Pikafish/Stockfish 系 GPL-3.0 代码），引擎二进制按 **GNU GPL v3** 分发，完整许可证文本见 [GPL-3.0.txt](GPL-3.0.txt)。再分发二进制时请保留本声明与许可证文件。

使用本仓库权重或二进制即表示同意上述条款。再次分发时必须保留本说明、来源声明与上游许可证全文。

## 使用方式

Windows x64（需 AVX2/FMA）：

```powershell
.\CatChess-V2-flash.exe
```

UCI 握手：

```text
uci
isready
position startpos moves h2e2 h9g7
go movetime 100
quit
```

返回 `id name CatChess-V2-flash`。`go depth N` / `go movetime N` / `go nodes N` 均可用。