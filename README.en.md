# Hippo signaling pathway and YAP/TAZ organ-size control: a conserved kinase cascade, contact inhibition and tumor suppression

- Date: 2026-12-10 12:10 (Asia/Shanghai)
- Field: Physiology or Medicine (developmental biology / cell signaling / growth and tumor suppression)
- Status: Open — formal statement, NOT proved.

> Honesty boundary: this repository's "likely to be recognized" framing is a topic-selection judgment based on public research visibility and scholarly impact; it is **not a prize prediction** and does not represent original research results. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is **not guaranteed to pass**; the `sorry` in `Topic.lean` does not mean a proof is complete.

## Background

The Hippo pathway is a growth-control cascade highly conserved from insects to mammals. Its core kinase cascade integrates cell contact, cell polarity, energy/mechanical cues and GPCR signals; via scaffold proteins it progressively phosphorylates and activates kinases that in turn phosphorylate and inhibit the transcriptional co-activators YAP and TAZ, restricting proliferation, promoting apoptosis and maintaining organ size and tissue homeostasis. When the cascade is suppressed, dephosphorylated YAP/TAZ enter the nucleus, bind TEAD-family transcription factors and turn on proliferation and survival target genes such as CYR61, CTGF and ANKRD1. The pathway is named after the overgrown Drosophila mutant phenotype resembling a hippopotamus.

**Discovery in Drosophila genetic screens.** The core members were identified one by one in Drosophila mosaic genetic screens for a tissue-overgrowth phenotype:

- **1995, wts (Warts):** two independent screens identified the NDR-family kinase gene wts; loss of function caused overgrowth of wings, eyes, legs and other tissues, making it the earliest discovered pathway member. For years its upstream and downstream genes and effectors were unknown, and it was regarded as an isolated Drosophila tumor suppressor.
- **2002, sav (Salvador):** Kango-Singh et al. and Tapon et al. independently identified the WW-domain scaffold protein gene sav; mutation upregulated the cyclin cycE and the apoptosis inhibitor diap1, drove excessive proliferation and suppressed apoptosis, closely phenocopying wts mutants.
- **2003, hpo (Hippo):** Harvey et al., Jia et al., Pantalacci et al., Udan et al. and Wu et al. independently found the Ste20-family kinase gene hpo. Biochemical experiments showed Hpo binds Sav and phosphorylates/activates Wts, forming a kinase chain that downregulates cycE and diap1 transcription.
- **2005, mats (Mob as tumor suppressor):** Lai et al. identified Mats, an interacting activator/scaffold of Wts. In the same year Huang, Wu, Barrera, Matthews and Pan reported in *Cell* 122(3), 421–434 (2005) the key effector Yorkie (Yki), the Drosophila homolog of mammalian YAP, as the missing link between Wts and transcriptional regulation; Yki is phosphorylated and inactivated by Wts, and its overexpression phenocopies hpo/wts loss-of-function overgrowth.

**Conserved mammalian mechanism.** Drosophila components have clear mammalian homologs: MST1/2 (Hippo homolog) bound to the SAV1 scaffold phosphorylates and activates LATS1/2, assisted by MOB1; LATS1/2 directly phosphorylate YAP and TAZ. Zhao et al., *Genes & Development* 21(21), 2747–2761 (2007) showed that Lats phosphorylates YAP (including S127), creating a 14-3-3 binding site that retains YAP in the cytoplasm and inactivates it. Lei et al. (2008) showed the paralogous TAZ is likewise inhibited by the Hippo pathway and promotes proliferation and epithelial–mesenchymal transition. Phosphorylation can also trigger an SCFβ-TrCP-mediated proteasomal degradation through a phosphodegron. Upstream inputs include the adhesion/polarity-related tumor suppressors NF2/Merlin, Expanded and Fat, as well as cell density, the actin cytoskeleton and mechanical tension.

**Key researchers (affiliations and honors are from official institutional pages; see References).**

- Duojia Pan: Bashour Distinguished Chair of Physiology and Chair of the Department of Physiology at UT Southwestern Medical Center, and an HHMI Investigator; he was on the Johns Hopkins medical faculty from 2004 to 2016 and became an HHMI Investigator in 2008. He received the Paul Marks Prize for Cancer Research (2013), the Passano Award (2022), was elected AAAS Fellow (2012) and a member of the National Academy of Sciences (2023). His lab decoded the key molecular events of the Hippo pathway in Drosophila and established its conserved role in mammalian tissue growth, regeneration and tumorigenesis.
- Georg Halder: University of British Columbia (later IMBA/MPFI), among the early researchers of sav.
- Nicolas Tapon: Francis Crick Institute (CRL), London, co-author of the 2002 sav paper.
- Richard Harvey: WEHI and the Prince of Wales Clinical School, UNSW, representative of the 2003 hpo discovery teams.
- Kun-Liang Guan: formerly Distinguished Professor at UC San Diego; in 2023 he joined Westlake University as Chair Professor of Molecular and Cell Biology. A leading contributor to mammalian YAP/TAZ signaling and tumor mechanisms, he is a Clarivate Highly Cited Researcher.

**Translation and applications.** At one end the pathway connects to organ-size control and tissue regeneration (liver, heart, skin, neural progenitors and others); at the other end YAP/TAZ are hyperactivated or overexpressed in many common cancers and are candidate nodes for targeted intervention. Covalent/non-covalent inhibitors and PROTAC/molecular-glue degraders of the YAP/TAZ–TEAD complex are in early development, with fibrosis and vascular regeneration also under exploration.

**Scope and exclusions.** The Hippo pathway has not yet received the Nobel Prize in Physiology or Medicine. This topic is distinguished from already archived Wnt/β-catenin signaling, mTOR cell growth metabolism, VEGF tumor angiogenesis, Th17/IL-17 autoimmune inflammation and BRCA1/2 genetic susceptibility. Pan's work on Tsc1/2–Rheb–mTOR belongs to the archived mTOR topic and is not expanded here. Excluded already-recognized work: 2001 cell-cycle control (Hartwell/Hunt/Nurse), 2002 programmed cell death (Brenner/Horvitz/Sulston), 2016 autophagy, 2018 immune checkpoints, 2017 cryo-electron microscopy.

## Proposition

Model the Hippo kinase cascade as a computable state system: the activation states of MST1/2–SAV1–LATS1/2–MOB1, the correspondence between YAP/TAZ phosphorylation sites and subcellular localization (cytoplasmic retention/degradation versus nuclear co-activation), and the resulting contact-inhibition and organ-size relation; connect the documented Drosophila mosaic screens and mammalian YAP/TAZ phosphorylation experiments, and address open goals in regeneration control, tumor targeting and fibrosis. This repository records the topic as an open-problem stub; no proof is completed here.

## Expected contribution

- Lay out the conceptual lineage of Hippo–YAP/TAZ organ-size control, the Drosophila discovery history, the conserved mammalian mechanism and landmark papers, with traceable sources for papers, institutions and honors.
- Reserve a placeholder for later formalization: kinase-cascade activation states, the phosphorylation–localization map, and the quantitative relation between contact inhibition and growth control.
- Support cross-disciplinary discussion in developmental biology, tumor biology, regenerative medicine and targeted drug development.

## Limitations and risks

- Upstream inputs are diverse (contact, polarity, energy, mechanical stress, GPCR, cytoskeleton), and YAP/TAZ regulation and effectors differ across tissues and cell contexts; this repository does not cover every bypassing upstream route or noncanonical regulation.
- Translation of YAP/TAZ as a target is still early: inhibitor/degrader efficacy, specificity and clinical benefit remain under verification; therapeutic prospects cannot be inferred from this repository.
- This repository is a topic survey and formalization placeholder, not an original experimental or theoretical breakthrough; facts rely on the References sources listed, and unlisted honors, dates or conclusions are not asserted.
- The cloud has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not mean a proof is complete.

## References

1. Huang, Wu, Barrera, Matthews, Pan, "The Hippo Signaling Pathway Coordinately Regulates Cell Proliferation and Apoptosis by Inactivating Yorkie, the Drosophila Homolog of YAP," *Cell* 122(3), 421–434 (2005): https://www.cell.com/cell/fulltext/S0092-8674(05)00552-0
2. FlyBase entry Huang et al., 2005, Cell 122(3):421–434 (Yki effector and Wts phosphorylation): https://flybase.org/reports/FBrf0187228.html
3. Zhao, Wei, Li et al., Halder, Lai, Guan et al., "Inactivation of YAP oncoprotein by the Hippo pathway is involved in cell contact inhibition and tissue growth control," *Genes & Development* 21(21), 2747–2761 (2007): https://genesdev.cshlp.org/content/21/21/2747.full.pdf
4. Pan et al., review "Hippo Pathway in Organ Size Control, Tissue Homeostasis, and Cancer," *Cell* 163, 891–905 (2015), PDF: https://www.cell.com/cell/pdf/S0092-8674(15)01400-2.pdf
5. Review "The Hippo–YAP pathway in organ size control and tumorigenesis: an updated version," *Genes & Development* 24, 862–874 (2010): https://genesdev.cshlp.org/content/24/9/862.full.pdf
6. Duojia Pan official bio (National Academy of Sciences; Paul Marks Prize 2013, Passano Award 2022, AAAS Fellow 2012, NAS 2023): https://www.nasonline.org/directory-entry/duojia-pan-mfkdzz/
7. Duojia Pan official profile (UT Southwestern Chair of Physiology, HHMI Investigator; overview of Hippo and Tsc/mTOR research): https://profiles.utsouthwestern.edu/profile/37929/duojia-pan.html?skip=0
8. National University of Singapore Mechanobiology Institute (MBI), "What is the Hippo-YAP/TAZ tumor-suppressor pathway?": https://www.mbi.nus.edu.sg/mbinfo/what-is-the-hippo-yap-taz-tumor-suppressor-pathway/page/6/
9. Review "The two faces of Hippo: targeting the Hippo pathway for regenerative medicine and cancer treatment," *Nature Reviews Drug Discovery* (2013): https://www.nature.com/articles/nrd4161
10. Review "Molecular mechanisms of the mammalian Hippo signaling pathway" (Drosophila discovery history of wts 1995, sav 2002, hpo 2003, mats 2005), Zhejiang University LSI PDF: http://lsi.zju.edu.cn/_upload/article/files/09/5e/33778cbf4e36a974bb8cf726e75b/e3e64ee4-8499-4631-acd8-cac2ab535484.pdf

## Repository structure

```
doubao-nobel-hippo-yap-taz-organ-size-control-skill/
├── README.md          # Chinese abstract: background, proposition, contribution, limitations, References, structure, license
├── README.en.md       # English abstract, aligned section by section with the Chinese
├── Topic.lean         # Lean 4 open-problem stub (namespace NobelDaily; sorry marks the open goal)
├── lakefile.toml      # Lake project file; defaultTargets and lean_lib named NobelDaily
├── lean-toolchain     # Toolchain: leanprover/lean4:v4.37.0-rc1
├── .gitignore         # Ignores /.lake, *.olean, *.ilean, lake-manifest.json, etc.
└── CHANGELOG.md       # 0.1.0 initial entry, bilingual Chinese/English
```

## License

Source code and documentation in this repository are provided under the **Apache License 2.0**. Topic selection and fact compilation are for research and formalization practice only and do not constitute any prize prediction or original research claim.

License: Apache-2.0
