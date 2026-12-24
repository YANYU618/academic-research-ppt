---
name: academic-research-ppt
description: 科研与学术汇报 PPT 生成专家。支持组会汇报、论文精读、顶会口头报告（Oral/Spotlight）、开题/中期/毕业答辩与基金申报等场景，内置 6 套学术配色与视觉风格、5 档页数结构模板（3至30页）、原始实验数据自动统计处理、MATLAB 绘图代码生成与本地 MATLAB 批处理驱动、matplotlib 高分辨率图表脚本及 python-pptx 自动化生成脚本。当用户要求制作科研PPT、学术汇报、组会PPT、论文展示、答辩PPT、开题报告、处理实验数据画图、生成MATLAB绘图代码或驱动MATLAB出图时触发。
agent_created: true
---

# Academic Research PPT

将论文、原始实验数据（CSV/TSV/Excel）、大纲或研究思路转化为结构严谨、视觉克制、符合学术汇报规范的 16:9 PowerPoint（`.pptx`）演示文稿。支持灵活选择 **6 套学术配色风格** 与 **5 档页数结构**，并内置**实验数据自动统计 + MATLAB 代码生成/本地驱动画图**以及 **matplotlib 300 DPI 同配色出图**双引擎。

## 何时使用

- 组会进度汇报、阶段性实验结果分析与展示
- 顶会论文精读、文献综述、Journal Club 分享
- 国际/国内学术会议口头报告（Oral / Spotlight / Lightning Talk）
- 本科/硕士/博士开题报告、中期考核、毕业答辩
- 科研基金申请（国自然/省自然/横向项目）与结题验收
- 需要将原始实验日志（CSV/Excel）自动聚合均值/标准差/95% CI，并生成对应 MATLAB `.m` 绘图脚本或直接调用本机 MATLAB 出图再嵌入 PPT

## 核心工作流

### 第 1 步：确认需求与配置参数

在动笔前，提取或确认以下 5 项核心参数。如果用户已在输入中明确部分信息，仅补充询问缺失的关键项；若用户希望直接生成，则采用**推荐默认值**并说明所选配置：

1. **汇报场景与素材**：基于论文 PDF/Markdown、原始实验数据（CSV/Excel），还是主题大纲？受众是同领域专家还是跨学科评委？
2. **语言**：中文、英文，或中英双语（标题中文 + 专业术语英文）。
3. **风格与配色**（详阅 `references/themes-and-palettes.md`）：
   - `nature-editorial`：顶刊极简白（Nature/Science editorial 风，默认推荐）
   - `ieee-navy`：经典学术蓝（高校答辩、工科、基金申报稳重风）
   - `dark-conference`：暗黑顶会风（NeurIPS/CVPR/ICML 暗场高对比风）
   - `swiss-minimal`：瑞士网格极简（高审美交叉学科、HCI、现代极简）
   - `bio-forest`：生态科研绿（生医、农林、环资、可持续发展）
   - `warm-humanities`：人文典雅暖（经管、社科、人文、历史法学）
4. **页数档位**（详阅 `references/slide-structures.md`）：
   - `lightning`（3–5 页）：3 分钟快闪 / 组会简报
   - `short`（6–9 页）：5–8 分钟文献速读 / 顶会 Spotlight
   - `standard`（10–14 页）：10–15 分钟标准组会 / 顶会 Oral（默认推荐）
   - `defense`（15–20 页）：15–25 分钟开题/中期/毕业答辩
   - `comprehensive`（20–30 页）：30–45 分钟专题讲座 / 基金结题
5. **出图引擎偏好**：当有实验数据时，确认偏好 **MATLAB**（生成可编辑 `.m` 代码，或直接驱动本机 MATLAB 批处理出图）还是 **Python (`matplotlib`)**。

### 第 2 步：加载参考规范并规划逐页大纲

1. 读取 `references/slide-structures.md`，按选定的页数档位确定每一页的角色与逻辑流（问题痛点 -> 核心方法 -> 实验验证 -> 局限与展望）。
2. 读取 `references/themes-and-palettes.md`，确定所选主题的视觉原则与字体搭配。
3. 遵循**断言-证据（Assertion-Evidence）**原则撰写每页标题：
   - 避免空洞标题（如“实验结果”），改为结论式标题（如“本文方法在 4 个基准上平均提升 3.8% F1，推理延迟降低 42%”）。
   - 单页正文控制在 3–5 条精炼要点，每条不超过 22 个汉字或 18 个英文词，杜绝大段论文原文复制粘贴。

### 第 3 步：处理实验数据并绘制 300 DPI 同主题科研图表

#### 方式 A：原始实验数据自动统计 + MATLAB 代码生成 / 驱动本机 MATLAB 出图（推荐工科与 MATLAB 用户）

当用户提供原始实验表（`.csv` / `.tsv` / `.xlsx`，支持长表多种子重复实验或宽表多列对比）或要求输出 MATLAB 绘图脚本时，调用 `scripts/matlab_exp_plotter.py`：

- 自动清洗缺失值、可选 IQR/Z-score 异常值过滤（`--outliers`），计算每组 `mean / std / sem / ci95 / min / max`，输出 `*_summary.csv` 与 `*_summary.json` 供后续三线表与 KPI 页直接引用。
- 生成与所选 PPT 主题完全同配色的出版级 `plot_*.m` 脚本（支持折线图阴影误差带、分组柱状图误差棒、300 DPI PNG、可选矢量 PDF 与 `.fig`）。
- 加上 `--run-matlab` 自动探测本机 MATLAB 并以无头模式 `matlab -batch` 渲染图片；配合 `--fallback-python` 可在未安装 MATLAB 的机器上自动降级用 `matplotlib` 出图，保证 PPT 流程不中断。

```bash
# 从原始多种子 CSV 自动统计并生成 MATLAB 绘图代码 + 尝试驱动本机 MATLAB 渲染
python3 scripts/matlab_exp_plotter.py \
  --input raw_exp.csv \
  --x-col step --y-col rel_l2_error --group-col method \
  --chart-type line --error-type std --theme nature-editorial \
  --output-dir ./matlab_out --name fig_rollout \
  --save-pdf --save-fig --run-matlab --fallback-python

# 使用内置示例 CSV 快速验证完整链路
python3 scripts/matlab_exp_plotter.py --demo --theme ieee-navy --output-dir ./demo_matlab
```

#### 方式 B：直接通过 Python (`matplotlib`) 绘制同主题 300 DPI 图表

当数据已是整理好的 JSON 汇总或无需 MATLAB 代码时，调用 `scripts/plot_academic_chart.py`（格式参考 `assets/example_charts.json`）：

```bash
python3 scripts/plot_academic_chart.py \
  --input charts_spec.json \
  --output-dir ./figures \
  --theme nature-editorial \
  --dpi 300
```

### 第 4 步：生成结构化 JSON 蓝图并渲染 PPTX

参照 `assets/example_deck.json` 的数据结构编写演示文稿 JSON 蓝图（将第 3 步生成的图表 PNG 路径填入 `figure_text` 幻灯片，将统计摘要填入 `table` / `kpi_metrics`），确认安装 `python-pptx` 后执行：

```bash
python3 scripts/build_academic_ppt.py \
  --input deck_blueprint.json \
  --output academic_presentation.pptx \
  --theme nature-editorial
```

常用调试参数：

- 查看全部内置主题：`python3 scripts/build_academic_ppt.py --list-themes`
- 快速生成示例 PPT：`python3 scripts/build_academic_ppt.py --demo --theme ieee-navy --output demo.pptx`

### 第 5 步：质量自检与交付

交付 `.pptx`（及生成的 `.m` 脚本与统计摘要）前，核查以下清单：

- [ ] **结构与页数匹配**：总页数落在用户所选档位区间，逻辑闭环完整。
- [ ] **数据一致性**：PPT 三线表、KPI 卡片与 `*_summary.csv` / 图表中的均值与误差完全一致，无杜撰数据。
- [ ] **视觉克制**：同一份 PPT 与 MATLAB/Python 图表严格使用同 1 套主题配色；每页留白充足，无文字重叠或溢出边界。
- [ ] **可选视觉抽检**：若本地装有 LibreOffice 与 `pdftoppm`，可将 `.pptx` 转为 PDF 与 PNG 快速抽检排版。

## 常见避坑指南（Gotchas）

- **切忌文字墙**：科研 PPT 是演讲辅助工具，不是论文全文。长段方法描述拆解为 `method_flow` 步骤卡片或 `two_column` 对比。
- **不要编造实验数据**：如果用户只提供了研究思路而没有实验数值，在表格或 KPI 中明确标注“待补充实验数据”或改为“预期验证指标/实验设计”，严禁捏造具体数字。
- **MATLAB 环境兼容**：若用户本机未将 `matlab` 加入环境变量，可通过 `--matlab-bin` 指定完整路径；若本机未安装 MATLAB，使用 `--run-matlab --fallback-python` 既能保留可直接发给导师/合作者的 `.m` 代码，又能即时生成同风格 PNG 嵌入 PPT。
- **暗黑主题配图注意**：使用 `dark-conference` 主题时，用本技能脚本绘制的 MATLAB/Python 图表会自动采用深色画布无缝融合；若插入白底论文截图，则保持 `figure_text` 浅色图框衬底以防坐标轴看不清。
