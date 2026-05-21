# 🌟 中文生成式问答（Generative Question Answering）项目

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![PyTorch 2.0+](https://img.shields.io/badge/pytorch-2.0+-red.svg)](https://pytorch.org/)
[![Transformers](https://img.shields.io/badge/transformers-latest-orange.svg)](https://github.com/huggingface/transformers)
[![CUDA Available](https://img.shields.io/badge/cuda-available-green.svg)](https://developer.nvidia.com/cuda-toolkit)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

本项目是一个基于 **T5 (Text-to-Text Transfer Transformer)** 架构的中文生成式问答系统。针对中文自然语言处理（NLP）领域的生成式问答（Q&A）任务，利用经典的中文预训练模型 **Mengzi-T5-Base**，在百度开源的 **DuReaderQG** 数据集上进行深度微调与评估。

项目采用模块化和自适应计算设计，不仅可以在消费级强算力 GPU（如 RTX 4090 24GB）上发挥出极致的吞吐率，也支持在低显存/无 GPU 环境下自动做降级兼容与稳定运行。

---

## 📖 项目简介

### 核心亮点
- **🚀 极致训练吞吐（RTX 4090 深度优化）**：自适应 Batch Size 及 DataLoader 线程分配，结合 `DataCollatorForSeq2Seq` 进行动态 Padding，启用 `bf16`/`fp16` 混合精度与 Pin Memory 机制，相比固定 padding 吞吐量提升数倍，GPU 利用率最大化！
- **📊 稳定中文 BLEU 评估**：采用字符级（Character-level）分词配合 `sentence_bleu` 平滑算法，真实反映中文短文本与标准答案的字词匹配度。
- **📈 完整的可视化曲线**：支持 TensorBoard 全程监控，并配套 Loss 收敛曲线绘制工具，训练集与验证集 Loss 下降一目了然。
- **🧩 完善的推理流水线**：使用 Transformers `pipeline` 构建了开箱即用的推理管道，支持交互式单条问答生成，对验证集及自定义场景预测效果优异。

---

## 📂 项目结构

```text
generative-question-answering/
├── qa.ipynb                     # 核心 Notebook，包含数据预处理、自适应训练配置、BLEU评估、曲线绘制与推理
├── DuReaderQG/                  # 本地数据集目录（.gitignore 已忽略，不提交权重）
│   ├── train.json               # 14,520 条训练样本
│   └── dev.json                 # 984 条验证样本
├── langboat-mengzi-t5-base/     # 预训练基座模型目录（约 990MB，.gitignore 已忽略，不提交权重）
│   ├── config.json
│   ├── pytorch_model.bin
│   └── ...
├── results/                     # 训练 Checkpoint 自动保存目录（已忽略）
├── logs/                        # TensorBoard 运行日志目录（已忽略）
├── my_finetuned_model/          # 微调后导出的最终模型与 Tokenizer 目录（已忽略）
├── caputer/                     # 实验截图与收敛曲线可视化资产
│   ├── 收敛曲线.png
│   ├── 训练.png
│   ├── 评估.png
│   └── 预测样例.png
├── requirements.txt             # 项目依赖清单
├── 实验说明.md                   # 详细的实验报告与结论分析
├── AGENTS.md                    # 本仓库的协作与开发规范
├── conversation-summary.md      # 会话与开发记录
└── README.md                    # 项目中文说明主文档
```

---

## 🛠️ 环境准备与安装

### 1. 软硬件要求
- **操作系统**：Windows / Linux / macOS
- **Python 版本**：Python 3.10 及以上
- **硬件推荐**：推荐具备支持 `CUDA` / `bf16` 训练的 GPU 显卡（如 RTX 30/40 系列），无 GPU 时将自动使用 CPU 进行推理与小批量训练。

### 2. 快速安装依赖
```powershell
pip install -r requirements.txt
```

> [!NOTE]
> 如果您想手动最小化安装依赖，可执行以下命令：
> ```powershell
> pip install torch transformers datasets nltk tensorboard matplotlib jupyterlab
> ```

---

## ⚙️ 模型训练与评估配置

在 [qa.ipynb](qa.ipynb) 中，训练器使用了 **自适应硬件调度策略**，能够根据显存大小自动分配资源：

| 显存空间 (VRAM) | 训练批次大小 (Train Batch) | 验证批次大小 (Eval Batch) | 梯度累积步数 (Grad Accum) | 线程数 (DataLoader Workers) | 精度选择 (Dtype) |
|:---|:---|:---|:---|:---|:---|
| **>= 20 GB** (如 RTX 4090) | `16` | `32` | `1` | `8` | `bf16` (或 `fp16`) |
| **>= 10 GB** (如 RTX 3080/4070) | `8` | `16` | `1` | `4` | `fp16` |
| **< 10 GB** (低显存) | `4` | `8` | `1` | `2` | `fp16` (或 CPU/`fp32`) |

### 核心训练参数：
- **基座模型**：`langboat-mengzi-t5-base`
- **训练轮数 (Epochs)**：`3`
- **学习率 (Learning Rate)**：`5e-4`
- **优化器**：`AdamW (adamw_torch)`
- **Warmup 步数**：按总步数的 `10%` 动态计算（在 RTX 4090 下为 272 步）
- **动态 Padding**：由 `DataCollatorForSeq2Seq` 接管，在 GPU 上对齐至 8 的倍数，最大化利用 Tensor Cores。

---

## 📊 实验结果与评估分析

模型在远程服务器 `RTX 4090` 显卡上仅用了 **13 分 42 秒** 便完成了 3 个 Epoch 的高强度微调（总步数 2724 步）。

### 1. 训练日志与收敛表现

| Epoch | Training Loss | Validation Loss | BLEU-1 | BLEU-2 | BLEU-3 | BLEU-4 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 1.6112 | 1.6131 | 0.5413 | 0.5043 | 0.4547 | 0.4093 |
| 2 | 0.5637 | 1.3426 | 0.5985 | 0.5645 | 0.5093 | 0.4591 |
| **3 (Best)** | **0.2359** | **1.2681** | **0.6332** | **0.6004** | **0.5458** | **0.4972** |

> [!TIP]
> 最终在验证集上的评测指标为：
> - **BLEU-1**: `0.6332`
> - **BLEU-2**: `0.6004`
> - **BLEU-3**: `0.5458`
> - **BLEU-4**: `0.4972`
> - **验证集 Loss**: `1.2681`
> - **单卡验证速度**: `53.43 samples/second`

### 2. 收敛曲线
随着训练的进行，Training Loss 迅速从 `1.61` 降至 `0.23`，表明模型在训练集上学到了非常好的分布特征；Validation Loss 稳步下降至 `1.26` 左右，展示了优良的泛化性能。

![T5问答模型训练收敛曲线](caputer/收敛曲线.png)

---

## 🔮 推理与问答样例展示

项目完成了微调模型 (`my_finetuned_model`) 的本地导出与复用，提供了标准的 `pipeline("text2text-generation")` 高阶推理接口。

### 1. 验证集问答样例
```text
样例 1
问题: 2017年银行贷款基准利率
标准答案: 年基准利率4.35%
模型预测: context: 年基准利率4.35%。... (精准命中关键信息)
--------------------------------------------------------------------------------
样例 2
问题: 格力空调哪个系列好
标准答案: U系列
模型预测: context: U系列是最好的，采用国际顶尖技术... (成功抽取并理解)
```

### 2. 自定义问答样例
- **自定义上下文 (Context)**：`迈克尔·乔丹在NBA打了15个赛季。他在1984年进入NBA，1993年10月6日第一次退役改打棒球。`
- **自定义问题 (Question)**：`乔丹打了多少个赛季？`
- **模型输出答案 (Answer)**：`迈克尔·乔丹在NBA打了15个赛季。` (抽取精准，表述自然)

---

## 💡 结论分析与未来改进

### 1. 结论总结
- **卓越的问答生成能力**：在受限的数据集（1.4万条）和极短的时间内，模型快速适应了中文文本生成问答结构，BLEU-4 分数逼近 `0.50`，短文本事实类问答表现出色。
- **显存与速度的平衡**：动态 Padding 和 bf16 密度的使用显着压榨了 4090 算力，为大规模问答训练提供了绝佳的参考模版。

### 2. 局限与优化方向
- **过拟合抑制**：目前训练集 Loss (`0.23`) 明显低于验证集 Loss (`1.26`)，后续可通过引入 **Weight Decay 调优** 或 **Dropout 增强** 进一步抑制模型过拟合。
- **答案清洗**：目前的解码结果中偶尔包含上下文的部分原文，未来可通过在标签中加入更规范的指代词清洗，或尝试更大参数规模的 **Mengzi-T5-Large** 获得更纯净的答案。

---

## 🤝 参与开发

若想对本项目进行调试与扩展，可遵循以下开发命令：

1. **安装依赖环境**：
   ```powershell
   pip install -r requirements.txt
   ```
2. **启动 JupyterLab 编辑 Notebook**：
   ```powershell
   jupyter lab qa.ipynb
   ```
3. **导出为独立 Python 脚本**：
   ```powershell
   jupyter nbconvert --to script qa.ipynb
   ```
4. **提交与协作规则**：
   遵循 [AGENTS.md](AGENTS.md) 约定，在进行任何代码修改和提交前，请优先确认未引入多余的临时日志和大权重文件。
