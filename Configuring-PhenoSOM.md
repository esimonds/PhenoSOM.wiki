Note: It is strongly recommended to follow the tutorial in [the demo](https://github.com/esimonds/PhenoSOM/wiki/Running-the-FR-FCM-Z3HK-demo) before attempting to customize PhenoSOM for your own dataset. 

Here is how to configure and run PhenoSOM for a generic dataset:

1. Download the R scripts, TXT files, and CSV files from this GitHub project to your analysis folder.
2. Create a subfolder under your analysis folder called **FCSfiles** and put your input files there. It's a good idea to gate the files first to enrich for viable singlets, but the script has been used successfully on ungated files in the past. All input files must have the same staining panel (e.g. set of channels and markers)
3. Modify **clustering markers.txt** to include the channel and marker names of the markers you want to use for clustering. Omit any very noisy markers or markers that don't really distinguish your cell types (e.g. DNA). Try to include only markers that you think will help identify consistent cell phenotypes across your input files. Be careful including dynamic markers that are not tied to cell fate (e.g. Ki67) because the algorithm is likely to bisect a cell type (e.g. CD8 T cells) based on Ki67-high and Ki67-low (however, in some cases, that's what you want).
4. Modify **plotting markers.txt** to include the channel and marker names of the markers you want to use for plotting. Anything on this list will be included in the generated heatmaps. If you excluded Ki-67 in the step above, you can include it here and it will not affect clustering, but you can see it on the heatmaps.
5. Modify **edgeR_setup.csv** to define a "Condition" associated with each of your input files. The goal here is to do an A vs. B comparison, so you only want two conditions. If you have files that are not part of condition A or B, assign the condition "NA". Note that the Condition value that comes earliest in the alphabet will be used as the denominator or baseline. For example, if you assign the Conditions "DrugA" and "DrugB", the script will express the data as fold-change in the abundance of populations in your "DrugB" samples relative to your "DrugA" samples.
6. Open the **PhenoSOM Step 1.R** script in Rstudio and update the variables under "User-defined parameters" section. Then, run it.
7. Open the **PhenoSOM Step 2.R** script in Rstudio and update the variables under "User-defined parameters" section. Then, run it.
8. Open the **PhenoSOM Step 3.R** script in Rstudio and update the variables under "User-defined parameters" section. Then, run it.

