# Repository Guidelines

## 项目结构与模块组织
本仓库以 [q_a.ipynb](E:\CodeProject\VSCode\question-answering\q_a.ipynb) 为核心，当前已经整理为作业提交版 Notebook，包含环境准备、数据加载、数据预处理、模型训练、训练收敛曲线、BLEU 评估、模型保存与预测样例展示。`DuReaderQG/` 存放本地数据集文件，当前使用 `train.json` 作为训练集、`dev.json` 作为验证集。`langboat-mengzi-t5-base/` 存放本地 pretrained model 与 tokenizer。训练产生的 checkpoint 放在 `results/`，日志放在 `logs/`，微调模型导出到 `my_finetuned_model/`。项目还包含中文实验说明 [实验说明.md](E:\CodeProject\VSCode\question-answering\实验说明.md) 和会话摘要 [conversation-summary.md](E:\CodeProject\VSCode\question-answering\conversation-summary.md)。

## 构建、测试与开发命令
当前仓库没有独立的 build pipeline，主要通过 notebook 运行：

```powershell
jupyter notebook q_a.ipynb
```

根据当前 notebook 中实际使用的库，先安装依赖：

```powershell
pip install -r requirements.txt
```

如果需要导出为脚本以便调试或审阅，可执行：

```powershell
jupyter nbconvert --to script q_a.ipynb
```

如果训练环境缺少 TensorBoard，可手动安装：

```powershell
python -m pip install tensorboard
```

## 编码风格与命名规范
Python 代码使用 4 个空格缩进，函数和变量使用 `snake_case`。命名应与当前 notebook 保持一致，例如 `preprocess_function`、`compute_metrics`、`plot_training_curves`、`answer_question`。路径使用相对路径，例如 `./DuReaderQG/train.json`、`./DuReaderQG/dev.json`、`./langboat-mengzi-t5-base/`。新增代码应保持单元职责清晰，避免一个 cell 同时承担过多逻辑。若需要修改 Notebook 中的中文内容，避免通过 PowerShell 直接写入大段中文到 `.ipynb`，优先使用更稳定的编辑方式，防止乱码。

## 测试规范
当前项目没有独立的 automated tests，主要依赖 notebook 内验证。提交前应按顺序重新运行数据加载、预处理、训练配置、模型训练、收敛曲线绘制、验证集 BLEU 评估和预测样例相关单元，确认流程可复现。最后的验证集样例输出和自定义问答输出可作为基础 regression check。若后续新增独立 Python 模块，建议创建 `tests/` 目录，并使用 `test_*.py` 命名。

## Commit 与 Pull Request 规范
当前工作区不可见 Git history，因此无法确认既有 commit convention。建议使用简短的祈使句式 commit message，例如 `Fix BLEU metric decoding` 或 `Refactor dataset preprocessing`。提交 Pull Request 时，应说明修改目的、涉及的数据或模型路径、调整过的 hyperparameters，以及关键 evaluation results 或示例预测结果。

## 安全与配置建议
不要随意提交大型 fine-tuned model、临时日志或中间产物。开始训练前先确认输出路径，避免覆盖 `results/` 中已有的有效实验结果。当前训练配置依赖 `processing_class=tokenizer`，并通过 `TENSORBOARD_LOGGING_DIR` 设置 TensorBoard 日志目录；若环境中未安装 TensorBoard，可临时将 `report_to` 调整为 `"none"` 以避免阻塞训练。
