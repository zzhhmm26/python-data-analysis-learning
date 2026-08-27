<div align="center">

<img src="docs/assets/project_banner.svg" alt="Python 数据分析学习记录" width="100%">

# Python 数据分析学习记录

![Python](https://img.shields.io/badge/Python-学习中-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-数组计算-013243?logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-数据处理-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-可视化-11557C)

</div>

这是我跟随 B 站“尚硅谷”相关课程学习 Python 数据分析时留下的练习记录，主要用于保存学习过程、回顾基础语法，并逐步建立从数据读取到分析可视化的完整习惯。

本仓库不是一个生产项目，也不是我的核心作品集项目。相比追求复杂模型，这里更关注：我是否真正理解数组、表格数据、缺失值处理、分组聚合和基础图表的实现过程。

## 学习内容

| 模块 | 已练习内容 |
| --- | --- |
| NumPy | `ndarray` 创建、属性、索引、切片、运算、统计量和广播基础 |
| Pandas Series | 创建、索引、排序、统计、时间序列和重采样 |
| Pandas DataFrame | 行列访问、筛选、排序、描述性统计和数据整理 |
| 数据处理 | CSV/JSON 读取、缺失值查看、删除、填充和日期解析 |
| Matplotlib / Seaborn | 折线图、基础图表和数据分组后的可视化练习 |

<p align="center">
  <img src="docs/assets/learning_path.svg" alt="学习路线：NumPy 到 Pandas 再到可视化" width="90%">
</p>

## 一点学习成果

目前已经能够独立完成一些基础的数据处理和分析任务：

- 使用 NumPy 对销售数据计算总和、均值、方差，并定位最高和最低月份；例如对练习中的 6 个月销售额进行计算，总销售额为 **760 万元**，最高销售额出现在第 **6 个月**。
- 使用 Pandas 读取 CSV、JSON 数据，检查缺失值，并根据列均值进行填充或删除不完整记录。
- 使用 `Series` 完成排序、排名、时间索引和按天重采样等练习。
- 使用 `DataFrame` 完成列选择、行筛选、排序、描述性统计和分组聚合。
- 在企鹅数据和睡眠数据案例中，尝试按性别、岛屿或分组区间汇总数据，理解“先整理数据、再回答问题”的分析流程。
- 使用 Matplotlib 绘制销售变化折线图，开始练习把计算结果转化为可读的图表。

这些成果属于基础能力练习，后续会继续在金融风险、交易数据和机器学习项目中使用这些工具。

## 仓库内容

```text
python-data-analysis-learning/
├── notebooks/
│   ├── NumPy 学习与练习
│   ├── Series 学习与练习
│   ├── DataFrame 学习与练习
│   ├── 数据处理
│   ├── Pandas 综合案例
│   └── Matplotlib 学习
├── data/                 # Notebook 使用到的配套数据
├── README.md
├── requirements.txt
└── .gitignore
```

建议按照以下顺序阅读：

```text
NumPy → Series → DataFrame → 数据处理 → Pandas 综合案例 → Matplotlib
```

部分 Notebook 保留了运行结果，便于回顾当时的学习过程。

## 本地运行

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook
```

部分 Notebook 中的数据读取路径来自当时的本地学习环境，若在其他电脑运行，可能需要将路径改为相对路径，例如 `data/xxx.csv`。

## 说明

- 本仓库只整理本人编写或运行的 Notebook 以及配套数据。
- 尚硅谷课程 PPT、Word 笔记和课程示例材料未放入仓库。
- 数据仅用于学习和练习，请以数据文件的原始来源及其使用条件为准。
- 代码保留了学习阶段的写法和痕迹，后续会随着理解加深继续改进。
