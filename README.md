# Hippo 信号通路与 YAP/TAZ 器官大小调控：保守激酶级联、接触抑制与肿瘤抑制

- 日期：2026-12-10 12:10（Asia/Shanghai）
- 学科：生理学或医学（发育生物学 / 细胞信号转导 / 生长与肿瘤抑制）
- 状态：Open — formal statement, NOT proved（开放命题，仅形式化表述，未完成证明）

> 诚实边界：本仓库「有望获奖」是基于公开研究热度与学术影响力的选题判断，**不构成获奖预测**，也不代表原创科研成果。云端运行环境无 Lean 工具链与 Mathlib 缓存，**不保证 `lake build` 通过**；`Topic.lean` 中的 `sorry` 不代表已完成证明。

## 研究背景

Hippo 信号通路是一条在昆虫到哺乳动物间高度保守的生长调控通路：核心是一条激酶级联，上游整合细胞接触、细胞极性、能量/机械应力与 GPCR 信号，经由支架蛋白逐级磷酸化激活激酶，最终磷酸化并抑制转录共激活因子 YAP 与 TAZ，从而约束组织增殖、促进凋亡、维持器官大小与组织稳态；当该级联被抑制时，去磷酸化的 YAP/TAZ 进入细胞核，与 TEAD 家族转录因子结合，开启增殖与存活靶基因（如 CYR61、CTGF、ANKRD1）。通路名称源于果蝇突变体器官异常肥大、类似河马（hippopotamus）的表型。

**果蝇遗传筛选发现史。** 通路核心成员最初是在果蝇嵌合体遗传筛选中、以「组织过度增生」表型被逐个发现的：

- **1995 年，wts（Warts）**：两组独立筛选鉴定到 NDR 家族激酶基因 wts，功能缺失导致翅膀、眼、腿等多种组织过度增生，是该通路最早被发现的成员；多年间其上下游基因与效应分子不明，曾被视为孤立的果蝇抑癌基因。
- **2002 年，sav（Salvador）**：Kango-Singh 等与 Tapon 等分别鉴定到编码 WW 结构域支架蛋白的 sav，突变使周期蛋白 cycE 与凋亡抑制因子 diap1 转录上调、细胞过度增殖且凋亡受抑，表型与 wts 突变高度相似。
- **2003 年，hpo（Hippo）**：Harvey 等、Jia 等、Pantalacci 等、Udan 等、Wu 等多个独立团队相继发现 Ste20 家族激酶基因 hpo；生化实验表明 Hpo 与 Sav 结合并磷酸化激活 Wts，二者构成激酶链，共同下调 cycE 与 diap1 转录。
- **2005 年，mats（Mob as tumor suppressor）**：Lai 等鉴定到与 Wts 相互作用的支架/激活蛋白 Mats；同年 Huang、Wu、Barrera、Matthews、Pan 在 *Cell* 122(3), 421–434（2005）鉴定到通路关键效应器 Yorkie（Yki）——哺乳动物 YAP 的果蝇同源物，作为 Wts 与转录调控之间「缺失的一环」；Yki 被 Wts 磷酸化灭活，其过表达可模拟 hpo/wts 功能缺失的过度增生表型。

**哺乳动物保守机制。** 果蝇组分在哺乳动物中有明确同源物：MST1/2（Hippo 同源）结合支架 SAV1 磷酸化激活 LATS1/2，MOB1 辅助；LATS1/2 直接磷酸化 YAP 与 TAZ。Zhao 等，*Genes & Development* 21(21), 2747–2761（2007）证明 Lats 激酶磷酸化 YAP（含 S127），形成 14-3-3 结合位点，使 YAP 滞留在细胞质而灭活；Lei 等（2008）阐明旁系同源 TAZ 同样被 Hippo 通路抑制，并促进增殖与上皮—间质转化。磷酸化还可经磷酸降解决定子（phosphodegron）触发 SCFβ-TrCP 介导的蛋白酶体降解。上游输入包括 NF2/Merlin、Expanded、Fat 等黏附与极性相关抑癌因子，以及细胞密度、肌动蛋白细胞骨架与机械张力。

**关键研究者（职务与荣誉均来自机构官方页面，见 References）。**

- Duojia Pan（潘多佳）：现任 UT Southwestern 医学中心生理讲席教授兼生理系主任、HHMI 研究员；2004–2016 年在 Johns Hopkins 医学院，2008 年起为 HHMI 研究员；2013 年获 Paul Marks 癌症研究奖，2022 年获 Passano Award，2012 年当选 AAAS Fellow，2023 年当选美国国家科学院院士（NAS）。其实验室在果蝇中逐步解码 Hippo 通路的关键分子事件，并确立其在哺乳动物组织生长、再生与肿瘤发生中的保守作用。
- Georg Halder：英属哥伦比亚大学（后任职 IMBA/MPFI），sav 早期发现的代表研究者之一。
- Nicolas Tapon：英国癌症研究所（CRL，伦敦），sav 2002 年论文作者之一。
- Richard Harvey：WEHI 与新南威尔士大学王子临床学院，hpo 2003 年发现团队代表研究者。
- Kun-Liang Guan（管坤良）：曾任 UC San Diego 杰出教授，2023 年起全职加入西湖大学任分子与细胞生物学讲席教授；在哺乳动物 YAP/TAZ 信号与肿瘤机制研究领域具有代表性贡献，为 Clarivate 高被引学者。

**应用与转化方向。** 通路一端关联器官大小控制与组织再生（肝、心、皮肤、神经祖细胞等），另一端 YAP/TAZ 在多种常见肿瘤中高活化或过表达，是肿瘤靶向干预的候选节点；YAP/TAZ–TEAD 复合体的共价/非共价抑制剂、PROTAC 与分子胶降解剂处于早期研发阶段，纤维化、血管再生等方向亦在探索。

**避让说明。** Hippo 通路整体尚未获得诺贝尔生理学或医学奖。本方向与已收录的 Wnt/β-catenin 通路、mTOR 细胞生长代谢、VEGF 肿瘤血管新生、Th17/IL-17 自身免疫炎症、BRCA1/2 遗传易感等课题相区分。Pan 实验室关于 Tsc1/2–Rheb–mTOR 的工作归入已收录的 mTOR 课题，本仓库不展开。避让：2001 年细胞周期调控（Hartwell/Hunt/Nurse）、2002 年细胞编程性死亡（Brenner/Horvitz/Sulston）、2016 年自噬、2018 年免疫检查点、2017 年冷冻电镜。

## 待解命题

把 Hippo 激酶级联刻画为可计算的状态模型：MST1/2–SAV1–LATS1/2–MOB1 激活状态、YAP/TAZ 磷酸化位点与亚细胞定位（胞质滞留/降解 vs 入核共激活）之间的对应关系，以及由此决定的接触抑制与器官大小关系；连接已记录的果蝇嵌合体筛选与哺乳动物 YAP/TAZ 磷酸化实验，并面向再生调控、肿瘤靶向与纤维化等开放目标。本仓库以开放命题 stub 记录该选题方向，不完成任何证明。

## 预期贡献

- 梳理 Hippo–YAP/TAZ 器官大小调控的概念脉络、果蝇发现史、哺乳动物保守机制与里程碑论文，给出可追溯的论文、机构与荣誉来源。
- 为后续形式化表述预留选题占位：激酶级联激活状态、磷酸化—定位映射、接触抑制与生长控制的定量关系。
- 服务于发育生物学、肿瘤生物学、再生医学与靶向药物开发方向的跨学科讨论。

## 局限与风险

- 通路上游输入庞杂（接触、极性、能量、机械应力、GPCR、细胞骨架），不同组织与细胞背景下 YAP/TAZ 的调控机制与效应并不完全一致；本仓库不覆盖全部旁路上游与非经典调控。
- YAP/TAZ 作为靶点的转化仍处早期：抑制剂/降解剂的疗效、特异性与临床获益尚在验证，不能据本仓库推断成药前景。
- 本仓库为选题调研与形式化占位，不构成原创实验或理论突破；文中事实以 References 所列来源为准，未列入的奖项、日期与结论不做推断。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。

## 关键资料 References

1. Huang、Wu、Barrera、Matthews、Pan，《The Hippo Signaling Pathway Coordinately Regulates Cell Proliferation and Apoptosis by Inactivating Yorkie, the Drosophila Homolog of YAP》，*Cell* 122(3), 421–434（2005）：https://www.cell.com/cell/fulltext/S0092-8674(05)00552-0
2. FlyBase 条目 Huang et al., 2005, Cell 122(3):421–434（Yki 效应器与 Wts 磷酸化）：https://flybase.org/reports/FBrf0187228.html
3. Zhao、Wei、Li 等，Halder、Lai、Guan 等，《Inactivation of YAP oncoprotein by the Hippo pathway is involved in cell contact inhibition and tissue growth control》，*Genes & Development* 21(21), 2747–2761（2007）：https://genesdev.cshlp.org/content/21/21/2747.full.pdf
4. Pan 等综述，《Hippo Pathway in Organ Size Control, Tissue Homeostasis, and Cancer》，*Cell* 163, 891–905（2015），PDF：https://www.cell.com/cell/pdf/S0092-8674(15)01400-2.pdf
5. 综述《The Hippo–YAP pathway in organ size control and tumorigenesis: an updated version》，*Genes & Development* 24, 862–874（2010）：https://genesdev.cshlp.org/content/24/9/862.full.pdf
6. Duojia Pan 官方简历（National Academy of Sciences；Paul Marks 奖 2013、Passano 奖 2022、AAAS Fellow 2012、NAS 2023）：https://www.nasonline.org/directory-entry/duojia-pan-mfkdzz/
7. Duojia Pan 官方页面（UT Southwestern 生理系主任、HHMI 研究员；Hippo 与 Tsc/mTOR 研究概述）：https://profiles.utsouthwestern.edu/profile/37929/duojia-pan.html?skip=0
8. 新加坡国立大学机械生物学研究所（MBI）《What is the Hippo-YAP/TAZ tumor-suppressor pathway?》：https://www.mbi.nus.edu.sg/mbinfo/what-is-the-hippo-yap-taz-tumor-suppressor-pathway/page/6/
9. 综述《The two faces of Hippo: targeting the Hippo pathway for regenerative medicine and cancer treatment》，*Nature Reviews Drug Discovery*（2013）：https://www.nature.com/articles/nrd4161
10. 综述《哺乳动物 Hippo 信号通路分子机制研究进展》（wts 1995、sav 2002、hpo 2003、mats 2005 果蝇发现史），浙江大学生命科学研究院 PDF：http://lsi.zju.edu.cn/_upload/article/files/09/5e/33778cbf4e36a974bb8cf726e75b/e3e64ee4-8499-4631-acd8-cac2ab535484.pdf

## 仓库结构

```
doubao-nobel-hippo-yap-taz-organ-size-control-skill/
├── README.md          # 中文摘要：背景、命题、贡献、局限、References、结构、许可
├── README.en.md       # 英文摘要，与中文章节逐条对齐
├── Topic.lean         # Lean 4 开放命题 stub（namespace NobelDaily，sorry 标记开放目标）
├── lakefile.toml      # Lake 工程文件，defaultTargets 与 lean_lib 名为 NobelDaily
├── lean-toolchain     # 工具链：leanprover/lean4:v4.37.0-rc1
├── .gitignore         # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json 等
└── CHANGELOG.md       # 0.1.0 初始条目，中英双语
```

## 许可 / License

本仓库源码与文档依据 **Apache License 2.0** 提供。课题选题与事实梳理仅用于研究与形式化练习，不构成任何获奖预测或原创科研主张。

License: Apache-2.0
