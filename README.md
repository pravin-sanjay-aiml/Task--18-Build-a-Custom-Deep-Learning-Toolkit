# Task--18-Build-a-Custom-Deep-Learning-Toolkit
# Task 18 — My Deep-Learning Toolbox

A tested toolbox of custom Keras / TensorFlow components (losses, metrics, layers, models, a gradient checker, a learning-rate schedule, and a hand-written training loop), plus experiments and benchmarks.

## Labs & Organization
| Lab | Description |
|---|---|
| **Lab 0** | Setup, settings, helpers, and test ledger |
| **Lab 1** | Spec table and baselines |
| **Lab 2** | `RobustHuber` loss & `RunningPrecision / Recall / F1` metrics |
| **Lab 3** | Softplus (3 versions), initializer, L1 penalty, non-negative constraint |
| **Lab 4** | `RowNorm`, `PlainDense`, `TrainOnlyNoise`, `SkipBlock` layers |
| **Lab 5** | `SkipNet`, `AuxRebuildNet` custom models & save/load matrix |
| **Lab 6** | Gradient checker (`grad_audit`) and its tests |
| **Lab 7** | `CycleLR` (one-cycle schedule) and `LoopTrainer` |
| **Lab 8** | Speed benchmark, tracing audit, and scoreboard |

## How to Run
1. Open `Task18_Toolkit_Lab_Notebook.ipynb` in Jupyter or VS Code.
2. Select **Restart Kernel and Run All**.
3. Datasets will automatically download into `tk_data/` and outputs/plots will be saved to `tk_out/`.
