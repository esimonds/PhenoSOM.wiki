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



## A note about package versions:
It's possible that future versions of these packages will break the functionality in PhenoSOM. Since this project is not actively maintained, it may be necessary to roll back to older package versions to get it to work. The demo master script has been tested on a Mac with Rstudio version 1.3.959, R version 4.0.3 and the following package versions:
```R
> packageVersion("Rtsne")
[1] ‘0.15’
> packageVersion("ggplot2")
[1] ‘3.3.3’
> packageVersion("RColorBrewer")
[1] ‘1.1.2’
> packageVersion("gplots")
[1] ‘3.1.1’
> packageVersion("tidyr")
[1] ‘1.1.3’
> packageVersion("data.table")
[1] ‘1.14.0’
> packageVersion("flowCore")
[1] ‘2.0.1’
> packageVersion("FlowSOM")
[1] ‘1.20.0’
> packageVersion("cytofkit2")
[1] ‘2.0.1’
```

