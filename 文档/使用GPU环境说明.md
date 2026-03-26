# 使用本项目的 GPU 环境

本项目已配置 **支持 GPU 的 PyTorch**（CUDA 12.4），在虚拟环境 `.venv` 中。

## 验证结果

- **PyTorch**：2.6.0+cu124  
- **CUDA 是否可用**：True  
- **GPU**：NVIDIA GeForce RTX 3060 Laptop GPU  

## 如何用 GPU 跑代码

**方式一：命令行**

先激活环境，再用 `python` 运行你的脚本：

```powershell
cd c:\Users\Agao\Desktop\PA-Former
.\.venv\Scripts\Activate.ps1
python 文档\test.py
# 或运行其他脚本
python 你的脚本.py
```

**方式二：不激活，直接指定解释器**

```powershell
c:\Users\Agao\Desktop\PA-Former\.venv\Scripts\python.exe 文档\test.py
```

**在 Cursor / VS Code 里**

- 选择解释器：`Ctrl+Shift+P` → “Python: Select Interpreter” → 选 `.venv` 下的 `python.exe`  
- 之后在终端里用 `python` 运行的脚本都会使用该环境，即 GPU 版 PyTorch。

## 安装其他依赖

需要新包时，先激活 `.venv`，再 `pip install`：

```powershell
.\.venv\Scripts\Activate.ps1
pip install 包名
```

## 数据集与训练/预测

- **数据集**：已改为使用 `CLCD` 文件夹（`CLCD/CLCD/train`、`val`、`test`，子目录为 `A`、`B`、`label`）。
- **训练/预测**：请在 **PA-Former 代码目录** 下运行（路径是相对该目录的）：
  ```powershell
  cd c:\Users\Agao\Desktop\PA-Former\PA-Former
  python train.py    # 训练（先激活 .venv）
  python predict.py  # 预测（需先有模型在 epochs/CLCD/paformer/）
  ```
- 模型保存到 `epochs/CLCD/paformer/`，预测结果保存到 `results/CLCD/paformer/`。
