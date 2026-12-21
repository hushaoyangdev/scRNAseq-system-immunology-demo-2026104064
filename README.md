# scRNAseq-system-immunology-demo-2026104064

## 项目概述

本仓库包含一套基于 Seurat 的基础 scRNA-seq 分析流程的 R 脚本。

该项目面向医学生命组学与系统免疫学研究，尤其适用于免疫细胞异质性分析、质量控制、聚类以及 marker 基因可视化。

## 研究领域

医学生命组学与系统免疫学。

## 分析流程

本示例包含两个 R 脚本：

1. `01_create_seurat_object.R`  
   读取 10X Genomics scRNA-seq 数据并创建 Seurat 对象。

2. `02_qc_cluster_marker.R`  
   进行质量控制、标准化、降维、聚类、UMAP 可视化、marker 基因分析以及免疫 marker 可视化。

## 目录结构

```text
scRNAseq-system-immunology-demo-2026104064/
│
├── README.md
├── .gitignore
│
├── scripts/
│   ├── 01_create_seurat_object.R
│   └── 02_qc_cluster_marker.R
│
├── data/
│   ├── raw/
│   └── metadata/
│
├── results/
│   ├── objects/
│   └── tables/
│
├── figures/
│   └── figure1/
│
└── docs/
    └── analysis_notes.md
```

## 输入数据

期望的输入数据为保存在本地的 10X Genomics 格式文件：

```text
data/raw/filtered_feature_bc_matrix/
```

该文件夹通常包含：

```text
barcodes.tsv.gz
features.tsv.gz
matrix.mtx.gz
```

## 运行顺序

```bash
Rscript scripts/01_create_seurat_object.R
Rscript scripts/02_qc_cluster_marker.R
```

## 输出文件

主要输出文件包括：

```text
results/objects/01_raw_seurat_object.rds
results/objects/02_processed_seurat_object.rds
results/tables/cluster_markers.csv
figures/figure1/QC_violin_before_filtering.pdf
figures/figure1/UMAP_clusters.pdf
figures/figure1/marker_dotplot.pdf
figures/figure1/featureplot_marker_genes.pdf
```

## 说明

大型测序数据和大型 Seurat 对象不上传至 GitHub。

本仓库仅用于保存代码、文档和小型结果文件。