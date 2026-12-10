<p align="center">
  <a href="https://theeckerlab.github.io/">
    <img src="https://theeckerlab.github.io/images/og-ecker-lab.jpg" alt="Ecker Lab" width="720">
  </a>
</p>

<h1 align="center">The Ecker Lab</h1>

<p align="center">
  Genomic Analysis Laboratory · Salk Institute for Biological Studies · Howard Hughes Medical Institute<br>
  <a href="https://theeckerlab.github.io/">🌐 Website</a> ·
  <a href="https://theeckerlab.github.io/pages/people.html">👥 People</a> ·
  <a href="https://theeckerlab.github.io/pages/publications.html">📄 Publications</a> ·
  <a href="https://theeckerlab.github.io/pages/databases.html">🗄️ Databases</a> ·
  <a href="https://theeckerlab.github.io/pages/news.html">📰 News</a> ·
  <a href="https://theeckerlab.github.io/pages/contact.html">✉️ Contact</a>
</p>

---

We study how the epigenome — DNA methylation, chromatin accessibility and 3D genome structure — shapes cell identity in the **mammalian brain** and in **plants**. We develop single-cell multi-omic technologies (snmC-seq, snm3C-seq, snmCAT-seq) together with the computational tools needed to analyze them at atlas scale.

This organization hosts the lab website and software developed by lab members. Many of our tools also live in individual members' accounts — see the list below.

## 🧰 Software

| Tool | What it does | Repository |
|------|--------------|------------|
| **ALLCools** | ALL-C file toolkit: DNA methylation analysis for single-cell data (clustering, DMR, integration) | [DingWB/ALLCools](https://github.com/DingWB/ALLCools) (maintained fork) · [docs](https://lhqing.github.io/ALLCools/) · original: [lhqing/ALLCools](https://github.com/lhqing/ALLCools) |
| **YAP / cemba_data** | Mapping pipeline for snmC-seq, snmCT-seq, snm3C-seq (demultiplex → mapping → ALLC) | [DingWB/cemba_data](https://github.com/DingWB/cemba_data) (maintained fork) · original: [lhqing/cemba_data](https://github.com/lhqing/cemba_data) |
| **methylpy** | Bisulfite / WGBS pipeline: mapping, methylation calling, DMR identification | [yupenghe/methylpy](https://github.com/yupenghe/methylpy) |
| **scHiCluster** | Single-cell Hi-C / snm3C-seq imputation, embedding, loop & domain calling | [zhoujt1994/scHiCluster](https://github.com/zhoujt1994/scHiCluster) |
| **cytozip (czip)** | Index-free, chunk-compressed `.cz` format for single-cell DNA methylation: compression & storage of ALLC/BAM-derived methylomes, fast region/cell queries, pseudobulk merging, feature matrices (AnnData), DMR calling and ML-ready data loaders | [DingWB/cytozip](https://github.com/DingWB/cytozip) · [bioconda](https://anaconda.org/bioconda/cytozip) |

> Missing a tool? Open a PR against [`TheEckerLab/.github`](https://github.com/TheEckerLab/.github) to add it here.

## 📚 Tutorials & documentation

- [ALLCools documentation](https://lhqing.github.io/ALLCools/) — step-by-step single-cell methylome analysis
- [YAP (cemba_data) documentation](https://hq-1.gitbook.io/mc/) — running the snmC-seq mapping pipeline
- [scHiCluster tutorials](https://zhoujt1994.github.io/scHiCluster/) — single-cell 3D genome analysis

## 🗄️ Data resources

Interactive browsers and downloads for our published datasets.

**Mammalian brain & cell epigenomes**
- [Mouse Brain Methylome Atlas](https://mousebrain.salk.edu/) · [OMB: Brain Cell Methylation Viewer](https://neomorph.salk.edu/omb/)
- [Human Cortical Cell Multi-omics](https://neomorph.salk.edu/human_frontal_cortex_ensemble.php) · [snm3C-seq Human Cortex](http://neomorph.salk.edu/snm3Cseq_human_FC.php)
- [Human Cell Body Epigenome Atlas](https://humancellepigenomeatlas.arcinstitute.org/) · [Human Tissue Methylomes](http://neomorph.salk.edu/human_tissue_methylomes.html)
- [Mouse Fetal Development Methylomes (ENCODE)](http://neomorph.salk.edu/ENCODE_mouse_fetal_development.html)

**Plants**
- [1001 Arabidopsis Genomes, Methylomes & Transcriptomes](http://neomorph.salk.edu/1001.php) · [Arabidopsis Population Epigenomic Diversity](http://neomorph.salk.edu/1001_epigenomes.html)
- [Arabidopsis Developmental Atlas (ADA)](https://neomorph.salk.edu/ada/) · [Leaf Development Under Drought](https://neomorph.salk.edu/SCMDAP/LeafDevUnderDrought)
- [Plant Cistrome / Epicistrome (DAP-seq)](http://neomorph.salk.edu/dap_web/pages/index.php)
- [SIGnAL T-DNA Express](http://signal.salk.edu/cgi-bin/tdnaexpress) · [Salk Homozygote T-DNA Collection](http://signal.salk.edu/cgi-bin/homozygotes.cgi)

→ Full list: [theeckerlab.github.io/pages/databases.html](https://theeckerlab.github.io/pages/databases.html)

## 🤝 Join us

We are always looking for motivated postdocs, students and research staff. See [open positions & contact info](https://theeckerlab.github.io/pages/contact.html).

<p align="center"><sub>Salk Institute for Biological Studies · 10010 N Torrey Pines Rd, La Jolla, CA 92037</sub></p>
