# pLink2 Tools GUI for Windows

## 文件说明

- `plink2_report_v6_gui.py`: 三合一 Windows 图形界面入口。
- `plink2_report_v6.py`: pLink2 站点级汇总逻辑，也可命令行运行。
- `optimized_cal_distance.py`: 交联位点结构距离计算逻辑，也可命令行运行。
- `xiNETspliteTool_for_pLink2.py`: xiNET CSV 导出逻辑，也可命令行运行。
- `run_plink2_report_gui.bat`: Windows 双击启动脚本。
- `build_windows_exe.bat`: Windows 一键打包脚本。
- `plink2_tools_windows.spec`: PyInstaller 打包配置。

## 使用方法

1. 将这些文件放在同一个文件夹中。
2. Windows 电脑需要安装 Python 3。
3. 双击 `run_plink2_report_gui.bat`。
4. 在窗口顶部选择一次“目标目录”。
5. 切换到需要的标签页运行对应任务。

## 功能 1：pLink2 汇总

在窗口顶部选择包含 `*cross-linked_sites.csv` 的目标目录，设置阈值后点击“开始汇总”。

建议同一目录中也包含：

- `*cross-linked_peptides.csv`

如果没有 `cross-linked_peptides.csv`，程序仍会生成汇总表，但 Inter/Intra 判断可能显示为 `Unknown`。

如果不填写输出文件名，程序会尝试根据上级目录中的 `.plink` 参数文件自动命名；如果无法自动命名，默认输出 `pLink_summary_v6.csv`。

## 功能 2：结构距离计算

结构距离计算使用“pLink2 汇总”页生成的 report_v6 汇总 CSV。请先运行一次“开始汇总”，再切换到“结构距离”页点击“开始计算”。

程序会从窗口顶部的目标目录自动查找：

- 一个 `.pdb` 文件
- 一个 `.fasta`、`.fa` 或 `.faa` 文件

也可以在结构距离标签页中手动指定 PDB 和 FASTA 文件。输出默认为目标目录下的 `xlink_distance_optimized.tsv`。

如果没有找到 report_v6 汇总 CSV，界面会提示先运行“pLink2 汇总”。

## 功能 3：xiNET 导出

在窗口顶部选择包含 `*cross-linked_sites.csv` 的目标目录，选择 Score 类型后点击“开始导出”。

输出文件命名为：

```text
*_xiNET.csv
```

## 打包成 exe

需要在 Windows 电脑上打包 Windows `.exe`。macOS 或 Linux 上运行 PyInstaller 不能直接生成真正的 Windows exe。

在已安装 Python 3 的 Windows 电脑上，双击：

```bat
build_windows_exe.bat
```

脚本会自动安装 PyInstaller，并生成：

```text
dist\pLink2_Tools.exe
```

这个 exe 已包含 GUI 和三个后端脚本：

- `plink2_report_v6.py`
- `optimized_cal_distance.py`
- `xiNETspliteTool_for_pLink2.py`

如果自动安装 PyInstaller 失败，可以手动执行：

```bat
py -3 -m pip install pyinstaller
py -3 -m PyInstaller --noconfirm --clean plink2_tools_windows.spec
```
