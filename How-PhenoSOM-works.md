### Details on how PhenoSOM works were published in the supplemental methods of [Simonds et al *JITC* (2021)](http://doi.org/10.1136/jitc-2020-002181) and are reproduced below:

### PhenoSOM links together published R packages to perform three major steps:

1. For each FCS file (e.g. patient sample), high-resolution clusters were identified by clustering all cells into 900 SOM nodes (30 x 30 grid) using the FlowSOM package for R (van Gassen et al Cytometry A 2015). This reduced the input to the PhenoGraph algorithm from millions of cells to hundreds of clusters, dramatically speeding it up. Channels used for clustering are indicated in Suppl Tables S3, S4 and S5.

2. Metaclusters were identified by aggregating the SOM nodes (900 per file) from all files in the dataset, and using this as input to the PhenoGraph algorithm (Levine et al Cell 2015). A user-defined k parameter (number of nearest neighbors) between 10 and 30 was chosen by manual inspection of cluster size and stability. The R implementation of the PhenoGraph algorithm, part of the Cytofkit R package (Chen et al PloS Computational Biology 2016), was used.

3. To identify lymphocyte subpopulations (e.g. tumor-immune microenvironment; TIME) while excluding non-immune cell types, the PhenoGraph metaclusters with above-background median CD45 expression were selected for input into a second round of clustering. The threshold for CD45 expression was between 0.4 and 1.0 (asinh-transformed values), depending on the dataset. For each original FCS file (e.g. patient sample), the CD45-positive cells were used as input to a second round of FlowSOM clustering (10 x 10 grid). 

4. TIME (tumor immune microenvironment) metaclusters were identified by aggregating the SOM nodes from the second round of clustering (100 per file) from all files in the dataset, and using this as input to the PhenoGraph algorithm, as described above.

5. Comparisons between different experimental conditions were made using the edgeR algorithm for differential expression (Robinson et al Bioinformatics 2010) to assess changes in TIME metacluster abundance between groups of samples. The output of the edgeR algorithm was expressed as a volcano plot (fold-change vs. P-value).

The PhenoSOM pipeline (FlowSOM nodes -> PhenoGraph metaclusters -> diffcyt differential abundance analysis) is, to our knowledge, novel. However, it bears similarities to the pipeline proposed by [Nowicka et al. *F1000Research* (2017)](https://f1000research.com/articles/6-748/v4). The main difference is that Nowicka et al used the ConsensusClusterPlus algorithm to identify metaclusters, instead of PhenoGraph. See Supplemental Figure S7A of [Simonds et al *JITC* (2021)](http://doi.org/10.1136/jitc-2020-002181) for more details.