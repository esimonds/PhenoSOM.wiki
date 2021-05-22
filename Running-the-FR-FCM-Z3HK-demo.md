## Goal of the demo:
By following this demo, you will recreate the plots in Figure 1A (center panel) and Figure 1B (volcano plot and heatmap) from [Simonds et al *JITC* (2021)](http://doi.org/10.1136/jitc-2020-002181)

<img src="https://github.com/esimonds/PhenoSOM/raw/main/FR-FCM-Z3HK_demo/images/Simonds_et_al_JITC_2021_Figure_1.png" alt="Simonds et al JITC 2021 Figure 1" width="250"/>

* Note: The input data for this demo is about 2.86GB (~11 million cells across 39 FCS files). It takes about 3 hours (mostly unattended) to run this demo all the way through, from raw data to volcano plots.

## Steps to run the demo:

1. Install the required PhenoSOM packages as described at [Installing PhenoSOM](https://github.com/esimonds/PhenoSOM/wiki/Installing-PhenoSOM)
2. Download and unzip **PhenoSOM demo FR-FCM-Z3HK.zip** from [here](https://github.com/esimonds/PhenoSOM/raw/main/FR-FCM-Z3HK_demo/PhenoSOM_demo_FR-FCM-Z3HK.zip)
3. There are two options to obtain the FCS files for this demo:
* Option 1:  Download the ZIP file [from FigShare](https://figshare.com/articles/dataset/FCS_files_for_FR-FCM-Z3HK_PhenoSOM_demo/14643528) (this is the simpler option)
* Option 2:  Log in to [FlowRepository accession ID FR-FCM-Z3HK](http://flowrepository.org/experiments/3636) and download all FCS files with "Tcellpanel" in the filename. 
4. After downloading, decompress the ZIP file. There should be 39 FCS files totaling about 2.86GB. Move the FCS files to the **FCSfiles** subfolder of the PhenoSOM demo folder.
5. Run the **PhenoSOM demo FR-FCM-Z3HK master script.R** script and follow the prompts
6. After running Step 1, check if your output matches the figure in the demo. Open the PNG file located at **Your_analysis_folder/Maps and plots of SOM nodes/FR-FCM-Z3HK Panel 1 PhenoSOM Step 1 tSNE map of SOM nodes by Rphenograph metacluster k_30 and size scaled to cell number.png** 

It should look like this:

<img src="https://github.com/esimonds/PhenoSOM/raw/main/FR-FCM-Z3HK_demo/images/FR-FCM-Z3HK_Demo_Step1_output_success.png" alt="tSNE plot of Step 1 SOM nodes colored by PhenoGraph cluster" width="250"/>

7. After running Step 2, check if your output matches the figure in the demo. Open the PNG file located at **Your_analysis_folder/Maps and plots of SOM nodes/FR-FCM-Z3HK Panel 1 PhenoSOM Step 2 tSNE map of SOM nodes by Rphenograph metacluster k_30 and size scaled to cell number.png** 

It should look like this:

<img src="https://github.com/esimonds/PhenoSOM/raw/main/FR-FCM-Z3HK_demo/images/FR-FCM-Z3HK_Demo_Step2_output_success.png" alt="tSNE plot of Step 2 SOM nodes colored by PhenoGraph cluster" width="250"/>

8. Continue with running Step 3.
9. After running Step 3, check if your output matches the figure in the demo. Open the PNG file located at **Your_analysis_folder/PhenoSOM_Step3_output/edgeR_Run1_Glioma_vs_Kidney/edgeR_Run1_Glioma_vs_Kidney metaclusters edgeR volcano plot.pdf**

It should look like this:

<img src="https://github.com/esimonds/PhenoSOM/raw/main/FR-FCM-Z3HK_demo/images/FR-FCM-Z3HK_Demo_Step3_output_success.png" alt="Volcano plot of Glioma vs Kidney" width="250"/>

# Frequently asked questions

## Q: How long does each step take?
A:  About 2.5 hours for Step 1, 25 minutes for Step 2, and 1 minute for Step 3 (timing is based on a 2016 Macbook Pro).

## Q:  If the clustering results are stochastic, why does my output look identical to the demo?
A:  The script uses the command "set.seed(42)" to force a random seed of 42. This was the same seed used when running the data in the Simonds et al. (2021) paper and in the demo.

## Q: It's not working, what's wrong? 
A:  The easiest thing to check is your package versions. It's possible that future package versions will break the demo. Since this project is not actively maintained, it may be necessary to roll back to older package versions. The demo master script has been tested on a Mac with Rstudio version 1.3.959, R version 4.0.3 and the following package versions:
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
