# 唐若怀（RhavenT）

数学与应用数学本科在读，专注数据分析、商业分析与统计建模。
个人空间与在线作品集：[rhtang.com](https://rhtang.com/) · 邮箱：`warren@rhtang.com`

## 核心项目（与个人网站及简历一一对应）

| # | 项目 | 角色 / 工具 | 核心结论 | 入口 |
|---|---|---|---|---|
| 01 | **小红书搜推双场景与商业化分析** | 个人项目 · SQL / Python / Delta Method / Power BI | 4 表 SQLite 整合 249.6 万曝光；定位 7 位周期商插、42 类目隐藏率分化（低商业化类目高 49.1%）及 AI 直答 32.74% 零笔记点击 | [代码仓](https://github.com/RhavenT/xiaohongshu-search-rec-analysis) · [在线看板](https://rhtang.com/portfolio/xhs/) |
| 02 | **AI 编程工具下载趋势与异常监测** | 个人项目 · SQLite / Pandas / 抗污染 MAD / Power BI | 拆解 Codex 6 月 −79.90% 与日中位数 +10.61% 背离；等周期与抗污染 MAD 完整捕获 4/30–5/6 与 5/11 脉冲并消除回声误报 | [代码仓](https://github.com/RhavenT/cli-download-monitor) · [在线看板](https://rhtang.com/portfolio/analysis/) |
| 03 | **长三角 26 市碳配额分配与生态补偿** | 统计建模大赛 · AHP / NSGA-II / 线性规划 | 负责核心建模（CR = 0.0088），总量压降 5% 下方案效率 +2.52%，另附 93 组人口加权固定总量公平–效率前沿 | [建模报告](https://rhtang.com/portfolio/carbon/) |
| 04 | **食堂多 SKU 排产优化与边际收益分析** | 运筹优化实践 · 整数规划 / SciPy HiGHS / Excel | 遍历 121 档销量上限与 21 组情景，定位加班 50 元下的盈亏临界销量（216 份），附动态 Excel 试算表 | [代码仓](https://github.com/RhavenT/canteen-planner) · [在线试算](https://rhtang.com/portfolio/kitchen/) |

> 前 2 项业务分析与第 4 项运筹优化项目均附完整源码、单元测试与 GitHub Actions CI；第 3 项竞赛建模及更多数学可视化实验（傅里叶级数、中国人口 Leslie 矩阵情景预测）可于 [rhtang.com](https://rhtang.com/) 在线交互浏览。

## 技术栈

- **数据与建模**：SQL（MySQL / SQLite，多表关联、CTE、窗口函数、防膨胀校验）、Python（Pandas / NumPy / SciPy / scikit-learn）、Excel（动态函数建模与透视表）、Power BI
- **分析方法**：指标体系搭建、漏斗与分群分析、业务异动归因、抗污染滚动异常检测、假设检验与分层 A/B 实验设计、统计建模与线性/整数规划
