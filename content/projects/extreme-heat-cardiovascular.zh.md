---
title: "极端高温与心血管结局：性别差异"
featured: true
theme: climate
short: "高温与心脏"
description: "极端高温对女性和男性心脏的影响是否不同？从两个角度回答：一项系统综述与 meta 分析，以及一项蒙特利尔住院数据的时空分析。"
start: "2023-01"
end: ""
skills:
  - climate-health
  - cardiovascular-health
  - distributed-lag-models
  - meta-analysis
  - intersectional-analysis
  - gis
  - geospatial-epidemiology
  - statistics
  - r
evidence:
  meta-analysis: "把已发表的极端高温与心血管结局研究按性别合并成一个总体估计。"
  distributed-lag-models: "让高温天的效应可以在几天后才显现，而不只在当天。"
  gis: "把住院病例定位到所在社区，在人们居住的地方测量暴露。"
  geospatial-epidemiology: "蒙特利尔住院数据的空间与时间分析。"
  intersectional-analysis: "从两个方向追问高温是否对某一性别影响更重。"
  statistics: "估计暴露-反应曲线及其不确定性。"
  climate-health: "把极端高温作为心血管暴露，在蒙特利尔和已发表文献中研究。"
  cardiovascular-health: "结局为心血管疾病住院。"
figures:
  - src: "img/projects/extreme-heat-cardiovascular/montreal-hvi-map.png"
    alt: "蒙特利尔各普查区的高温脆弱性指数分级地图，范围约 0.15 到 0.6，最高值在蒙特利尔市中心，以插图放大显示。"
    caption: "蒙特利尔各区的高温脆弱性指数，市中心最高。"
    credit: "Zhou Y, et al. Sex differences in the effects of high temperature on cardiovascular disease hospitalizations in Montreal. CJC Open. doi:10.1016/j.cjco.2026.02.004"
  - src: "img/projects/extreme-heat-cardiovascular/meta-analysis-forest.png"
    alt: "森林图：温度每升高 1 °C 的合并相对风险。死亡（30 项研究）：男性 1.018（1.011–1.025），女性 1.028（1.019–1.038），女性/男性比 1.008（1.002–1.014）。发病（47 项研究）：男性 1.023（1.009–1.036），女性 1.018（1.004–1.033），比值 0.996（0.987–1.004）。"
    caption: "Meta 分析：高温下女性心血管死亡风险的上升高于男性（每升高 1 °C 女性/男性比 1.008）；发病方面两者相近。"
    credit: "Zhou Y, et al. Sex differences in the impact of extreme heat on cardiovascular disease outcomes: a systematic review and meta-analysis. Environ Health. 2025;24:20. doi:10.1186/s12940-025-01175-6"
    license: "CC BY 4.0"
  - src: "img/projects/extreme-heat-cardiovascular/montreal-rr-forest.png"
    alt: "森林图：蒙特利尔高温时心血管住院的相对风险。总体 1.075（1.045–1.105），男性 1.062（1.021–1.104），女性 1.088（1.046–1.133），低高温脆弱性指数 1.076，中 1.033（0.983–1.085），高 1.106（1.060–1.154）。"
    caption: "蒙特利尔：高温时心血管住院风险，总体、按性别和按社区高温脆弱性分组。"
    credit: "Zhou Y, et al. Sex differences in the effects of high temperature on cardiovascular disease hospitalizations in Montreal. CJC Open. doi:10.1016/j.cjco.2026.02.004"
papers:
  - "10.1016/j.cjco.2026.02.004"
  - "10.1186/s12940-025-01175-6"
---

高温本身就是心血管事件的诱因。这个项目追问：它是否对某一性别影响更重？并从两个方向回答了这个问题。

先看证据：通过系统综述与 meta 分析，汇总已发表研究在极端高温与心血管结局上按性别得出的结论。再做测量：
用分布滞后非线性模型对蒙特利尔住院数据做时空分析，让高温天的效应可以在几天后才显现，而不只在当天；
并用 GIS 把人放回他们所在的社区。

## 我的工作

两篇论文的第一作者，共同作者包括 L. Larochelle、F. A. Khan、S. Ramkhelawan、B. Katende、
H. Behlouli 和 L. Pilote。

## 成果

两篇相互关联的论文，见下方列表。两者都发现，这种关联在女性和男性中并不相同。相关工作还包括：
一项关于蒙特利尔高温脆弱性性别差异的 CIHR 种子基金（2023–2025），美国心脏协会科学年会 2024 和
加拿大心血管大会 2024 的海报，以及 2025 年共同指导的两个关于高温与心血管结局的学生项目。
