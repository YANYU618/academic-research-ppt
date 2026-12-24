# Academic Research PPT (WorkBuddy Skill)

面向科研与学术汇报场景的 WorkBuddy 技能包：内置 **6 套学术配色风格**、**5 档页数结构模板（3–30 页）**、**原始实验数据自动统计 + MATLAB 绘图代码生成/本地驱动出图**、**300 DPI matplotlib 图表脚本**以及 **python-pptx 自动化渲染引擎**。

## 目录结构

```text
academic-research-ppt/
├── SKILL.md                           # WorkBuddy 技能核心定义与工作流
├── academic-research-ppt.zip          # 可直接导入 WorkBuddy 的完整压缩包
├── references/
│   ├── themes-and-palettes.md         # 6 套学术配色与排版规范
│   └── slide-structures.md            # 5 档页数与结构蓝图（3-30页）
├── scripts/
│   ├── build_academic_ppt.py          # 16:9 科研 PPTX 渲染引擎（10 种学术版式）
│   ├── plot_academic_chart.py         # 同主题 300 DPI matplotlib 折线图/柱状图脚本
│   └── matlab_exp_plotter.py          # 实验数据自动聚合 + MATLAB 代码生成与无头驱动
└── assets/
    ├── example_deck.json              # PPT 蓝图示例
    ├── example_charts.json            # matplotlib 图表配置示例
    └── example_raw_data.csv           # 多种子原始实验数据示例
```

## 快速导入 WorkBuddy

1. **本地上传导入**：下载仓库中的 `academic-research-ppt.zip`，在 WorkBuddy 桌面端「技能 / Skills」中点击「导入本地技能包」直接上传。
2. **通过 GitHub 仓库 URL 导入**：在 WorkBuddy 技能管理中选择「通过 URL 导入」，填入本仓库地址。
3. **手动安装**：将本仓库克隆或解压到 `~/.workbuddy/skills/academic-research-ppt`（Windows：`C:\Users\<用户名>\.workbuddy\skills\academic-research-ppt`）。

## 依赖安装

```bash
pip install python-pptx matplotlib numpy openpyxl
```
