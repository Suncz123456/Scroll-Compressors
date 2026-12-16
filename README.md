# 涡旋压缩机

**Scroll Compressors: Profile Design, Working Mechanism, Numerical Simulation and Research Frontiers**
型线设计 · 工作机理 · 数值模拟 · 研究前沿

**孙崇洲 编著** ｜ 2026 年 12 月 ｜ 622 页

---

## 这是一本什么书

涡旋压缩机是少数"几何决定性能"的容积式压缩机：两片共轭的螺旋形涡盘作相对公转，月牙形腔室沿圆周连续迁移、缩小，吸气、压缩与排气在同一时刻的不同腔室中并行发生。它没有吸排气阀，理论上没有往复余隙，流量平稳、振动小、零部件少，适合变频与油润滑循环——这使它在住宅与商用空调、热泵、冷链、新能源汽车热管理、工业气体与涡旋膨胀机等场景中占据独特位置。

然而"结构简单"常常掩盖了"机理并不简单"：圆渐开线的基圆半径改变 0.1 mm，排量、内容积比、涡圈外径、密封线长度、根部应力与加工路径会同时变化；一道 15 μm 的轴向间隙，既可能带来 1 个百分点以上的容积效率损失，也可能因热变形、背压和倾覆力矩而沿圆周变得极不均匀；一个为名义工况选定的内容积比，在变工况下会让机器进入过压缩或欠压缩。

本书尝试建立一条从几何到系统、从模型到证据的完整叙事链，目标是让读者读完后能独立完成三件事：

1. 由几何参数生成一条可检查的涡旋型线，并计算其容积规律；
2. 选择适当层级的模型计算一台涡旋压缩机在给定工况下的性能，并解释误差；
3. 把工程问题转化为可证伪、可验证、可发表的博士研究问题。

## 内容规模

| 页数 | 全书汉字（含附录） | 编号行间公式 | 插图 | 表格 | 参考文献主库 | 章内引用 |
|---:|---:|---:|---:|---:|---:|---:|
| 622 | 26.07 万 | 486 | 100 | 104 | 611 | 656 条次 |

- 开本 185 mm × 260 mm（16 开），彩色封面、淡彩涡旋底纹、页脚署名与版权水印、32 条两级 PDF 书签
- 100 幅插图全部由独立可运行的 Python 脚本参数化生成，解析式、数值积分与简化分腔模型的中间量可追溯
- 全书采用统一基准算例 S0：等壁厚圆渐开线，r_b=3.20 mm、t=4.00 mm、H=30.0 mm、N=3.25、R_or=6.053 mm、V_th≈22.93 cm³/r；R32、蒸发 5 ℃ / 冷凝 45 ℃、吸气过热 5 K、3600 r/min、内容积比 2.60。S0 是教学算例，不是任何产品铭牌
- 每章末思考题分概念题、计算题与研究设计题三类，可作为研究生课程作业或研讨课材料

## 全书结构

<details>
<summary>展开完整目录</summary>

**第一篇　产业基础、热力学与型线几何**
1. 第 1 章　涡旋压缩机导论：市场、产品与技术演进
2. 第 2 章　热力学基础与涡旋工作循环
3. 第 3 章　圆渐开线几何与共轭型线生成
4. 第 4 章　型线修正、变壁厚与新型涡旋构型

**第二篇　工作过程、力学与结构设计**
5. 第 5 章　工作过程的容积、泄漏与传热
6. 第 6 章　涡旋盘受力、力矩与平衡
7. 第 7 章　总体结构、运动机构与防自转设计
8. 第 8 章　轴承、轴系、电机、密封与回油系统
9. 第 9 章　材料、摩擦磨损、热变形与可靠性

**第三篇　数值模拟与设计方法**
10. 第 10 章　分腔热力学模型与全工况性能预测
11. 第 11 章　三维计算流体力学：动边界、间隙流与传热
12. 第 12 章　热—流—固耦合与多物理场协同
13. 第 13 章　振动、噪声与压力脉动的建模
14. 第 14 章　优化、代理模型、数据驱动与数字孪生

**第四篇　应用系统、测试评价与研究前沿**
15. 第 15 章　应用系统设计：热泵空调、新能源汽车与低温场景
16. 第 16 章　特殊工质与前沿应用：CO₂、氨、氢、储能与膨胀机
17. 第 17 章　测试、标准、可靠性与产品研发流程
18. 第 18 章　关键研究问题、学术路线与博士选题

**附录**
- 附录 A　主符号、术语与单位换算
- 附录 B　圆渐开线几何与基准算例计算程序
- 附录 C　分腔模型参数、数值方法与校核清单
- 附录 D　思考与计算题选解
- 附录 E　涡旋压缩机中英文术语与标准索引

</details>

## 适合谁读

涡旋压缩机、制冷空调、热泵、流体机械与动力工程方向的研究生和研发工程师，也可作为研究生课程教材或课题开题参考。

建议阅读路线：
- 第一次接触涡旋压缩机：按第 1 → 4 → 5 → 7 → 10 章建立主线
- 以型线设计为课题：精读第 3、4、6、14 章
- 以数值模拟为课题：把第 10～13 章作为一套递进的方法链条
- 做系统与应用研究：重点看第 2、15、16 章
- 准备开题的博士生：先读第 18 章，再回对应基础章补课

## 文件与下载

| 文件 | 说明 |
| --- | --- |
| [涡旋压缩机_完整书稿.pdf](涡旋压缩机_完整书稿.pdf) | 成品书稿，622 页，16 开，32 条书签；AES-256 权限保护：允许打印与无障碍阅读，禁止复制、修改、注释与组装；打开无需口令 |

## 关于 AI 的参与

本书由孙崇洲与 AI 协同完成：AI 参与了文献元数据检索、公式推导核对、算例脚本编写、图表生成与部分初稿撰写；孙崇洲负责全书选题、结构、技术判断、逐章审校与最终定稿。凡属模型自算或量级估算的数字，均在相应图表或正文中注明条件和来源；凡引用具体论文的观点，均给出可追溯的参考文献编号。

## 质量与适用边界

- 自动检查全部通过：章节自检（18 章，0 错误 0 警告）、公式 OMML 转换 0 失败、图表式交叉引用 0 缺失、目录页码两遍回填一致、PDF 版式检查通过。
- 本书为**可供出版社审读的完整书稿，不是已取得 ISBN 的正式出版物**；出版社、责任编辑、ISBN、定价等字段保留"待填"，三审三校与外审是出版前的必要环节。
- 正文中的算例（0D 模型、CFD 框架、热流固耦合、代理模型与优化）均为作者自编模型或解析模型的"可复算算例"，不是企业样机的实测数据；相关假设在各章中逐一标明。
- 市场与产品数字引自公开研究报告摘要与公开样本，统计口径不同，仅取量级判断；插图为参数化计算/示意图，不代替制造图纸；产品选型须以制造厂商现行样本与合同技术协议为准。
- 参考文献元数据来自 Crossref、标准机构页面及书目信息，正式出版前仍需逐条核对原文与页码。

## 版权

© 2026 孙崇洲。保留所有权利。未经作者书面许可，不得复制、修改、再分发或用于商业用途。

---

## English overview

**Scroll Compressors: Profile Design, Working Mechanism, Numerical Simulation and Research Frontiers**
by Chongzhou Sun — December 2026, 622 pages.

The scroll compressor is one of the few positive-displacement machines in which geometry determines performance: two conjugate spiral wraps orbit relative to each other while crescent-shaped chambers migrate, shrink and discharge continuously. This book builds a complete narrative chain from geometry to system and from model to evidence, so that a reader can generate a checkable scroll profile and its volume law from geometric parameters, predict performance at a given operating condition with an appropriate model level and explain the error, and turn an engineering problem into a falsifiable, verifiable and publishable research question.

- 18 chapters in 4 parts: industry foundations, thermodynamics and profile geometry; working process, mechanics and structural design; numerical simulation and design methods; application systems, testing and research frontiers
- 5 appendices: symbols and units, circular-involute geometry and benchmark calculation program, chamber-model parameters and validation checklist, worked solutions, bilingual glossary and standards index
- 486 numbered equations, 100 script-generated figures, 104 tables, 611-entry reference library (656 chapter-level citations), unified benchmark case S0
- Audience: graduate students and R&D engineers in scroll compressors, refrigeration and air conditioning, heat pumps, fluid machinery and power engineering
- Status: a complete manuscript prepared for publisher review — not yet a formally published book with an ISBN; the PDF is AES-256 permission-protected (printing and accessible reading allowed, copying and modification restricted)

This repository hosts the PDF version. © 2026 Chongzhou Sun. All rights reserved.
