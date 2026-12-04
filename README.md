# Alibaba Cluster Trace 2017 Resource Analysis

Operating Systems Final Project — Empirical analysis of cluster CPU and memory utilization, cross-resource relationships, and workload balance using the **Alibaba Cluster Trace 2017** dataset.

- **Live Project Website (GitHub Pages):** https://yayahong15-web.github.io/alibaba-cluster-trace-analysis/

---

## Research Questions

1. **CPU Temporal & Spatial Variation:** How does CPU utilization vary across machines and over time?
2. **CPU–Memory Correlation:** Is there a correlation between CPU and memory utilization?
3. **Cross-Machine Load Balance:** Is resource utilization evenly distributed across machines?

---

## Repository Structure

```text
alibaba-cluster-trace-analysis/
├── data/        # Dataset notes, field definitions, and preprocessing reference
├── scripts/     # Python scripts for cleaning, analysis, and visualization
├── figures/     # Exported high-resolution analysis figures
├── docs/        # GitHub Pages website (index.html and embedded figures)
└── README.md    # Project overview, research questions, and progress status
