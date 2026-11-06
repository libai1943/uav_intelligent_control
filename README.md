# 低空飞行器智能控制技术：教材配套代码

[下载 ZIP](https://github.com/libai1943/uav_intelligent_control/archive/refs/heads/main.zip) · [从这里开始](#先跑一个能手算的实验) · [阅读指南](#按章节选择实验) · [引用](#引用教材实验)

飞机保持向北 10 m/s 的空速，遇到向东 3 m/s 的侧风，10 秒后会在哪里？第一章让你用几行速度关系预测答案，再用轨迹图和逐时刻 CSV 核对。沿着这条线索，后续各章逐步加入动力学、输入限制、扰动和多机决策。全书十一章均提供 Python 与 MATLAB 实验入口。

## 先跑一个能手算的实验

下载仓库后，从根目录运行下面三行。第一章使用 Python 3.10 或更新版本。

```bash
cd Chapter1
python -m pip install -r requirements.txt
python RunMe.py
```

打开 `results/wind_3.csv`，按 `time_s`、`east_m`、`north_m` 三列读数。这个工况下，每过一秒，飞机向东移动 3 m、向北移动 10 m，地速约为 10.44 m/s。10 秒后的位置是向东 30 m、向北 100 m。同一次运行还会生成 `wind_0.csv` 和 `wind_5.csv`，对照三组坐标即可看出风速怎样改变航迹偏角。[第一章实验说明](Chapter1/README.md)

使用 MATLAB 的读者可在 `Chapter1` 目录执行 `RunMe`，结果写入 `results_matlab`。两种语言都运行后，在同一目录执行 `python CheckResults.py`，即可逐项比较四份 CSV。

## 按章节选择实验

| 目录 | 内容 | 主要输出 |
| --- | --- | --- |
| [Chapter1](Chapter1) | 侧风、空速与地速；路径的时间安排 | 四组 CSV、速度向量与参考航迹图 |
| [Chapter2](Chapter2) | PID 控制器与低空飞行器高度控制 | P/PI/PID、前馈反馈、积分抗饱和、级联控制及 19 组主线数据 |
| [Chapter3](Chapter3) | 最优控制方法与固定翼航迹规划 | 三维 A* 搜索、完整初始解、十一组优化、走廊、状态与输入、独立结果核验 |
| [Chapter4](Chapter4) | 模型预测控制与固定翼航迹跟踪 | 名义输入与闭环对照、5/20/40 步预测、反馈更新图及 CSV |
| [Chapter5](Chapter5) | 模糊控制 | 同一49条规则下量化/连续计算、上升、小偏差、恒力对照 |
| [Chapter6](Chapter6) | 神经网络训练与学习控制 | 三种批量的二维BP轨迹；常规反馈与网络前馈学习的高度对照 |
| [Chapter7](Chapter7) | 鲁棒高度控制 | 质量与外力范围、测量误差、边界层、推力受限 |
| [Chapter8](Chapter8) | 主动容错控制 | 固定反馈、效能补偿、诊断延迟、外力歧义与能力不足 |
| [Chapter9](Chapter9) | 强化学习与双机竞速 | PPO训练、不同对手评价、三维航迹及固定样本核验 |
| [Chapter10](Chapter10) | 专家系统与任务理解 | 完整提示词、任务样本及输入输出约定检查 |
| [Chapter11](Chapter11) | 运筹优化与指派调度 | 装载、运输、调度、枚举核对及不可行分析 |

## 使用方法

各章的 `README.md` 说明入口、依赖、参数和输出位置。Python入口为 `RunMe.py`，MATLAB入口为 `RunMe.m`；第2、4—11章按语言放在 `Python`、`MATLAB` 子目录中。两种实现独立计算，不相互调用。

Python通常先安装所在目录的 `requirements.txt`，再运行入口文件。MATLAB切换到对应目录后执行 `RunMe`。第三章使用CasADi/IPOPT，第四章使用CasADi/OSQP；第十一章在没有Optimization Toolbox时使用随附求解器。具体安装要求见各章说明。

第九章默认从随机初始化训练，耗时较长，也提供小预算流程检查。其 `reference_results` 保存教材实验数据和相应模型；历史对手权重是自我对弈算法所需的数据。

第十章生成完整提示词并检查任务输入输出约定；实际语言模型回复由读者送入所选模型后检查。

## 结果核对

运行后按章节说明查看结果；具有双语言比较入口的章节可执行 `CheckResults.py`。验证范围与结果文件见 [运行验证](VALIDATION.md)。第九章的完整训练统计、短训练和固定样本检验在验证表中分别列出，可据此选择课堂演示的计算预算。

## 引用教材实验

在课程报告或复现实验中，请注明《低空飞行器智能控制技术》、所用章节、实现语言和 Git 提交号。例如：**《低空飞行器智能控制技术》，第一章“侧风与参考航迹”，Python 实现，libai1943/uav_intelligent_control，提交号填写本次下载的版本。**
