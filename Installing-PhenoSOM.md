PhenoSOM is a series of R scripts -- it is not an R package. However, some existing R packages are required for PhenoSOM to work.

### Required packages:
Rtsne, ggplot2, RColorBrewer, gplots, tidyr, data.table, flowCore, FlowSOM, cytofkit2

### How to install the required packages:

1. Install Rstudio (this is required)
2. Install the required packages from BioConductor and CRAN  
```R
install.packages(c("Rtsne", "ggplot2", "RColorBrewer", "gplots", "tidyr", "data.table"))
```
3. Install the required packages from BioConductor and CRAN  
```R
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("flowCore")
BiocManager::install("FlowSOM")

```
4. Install the cytofkit2 package from GitHub **-- not BioConductor! --** as described on the [CytofKit2 GitHub page](https://github.com/JinmiaoChenLab/cytofkit2)
