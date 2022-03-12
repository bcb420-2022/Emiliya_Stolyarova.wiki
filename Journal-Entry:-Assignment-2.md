Started: March 5 2022.

## Progress
I have loaded the normalized data that I have obtained during Assignment 1.

### Differential Expression

#### Creating a model.
The samples from the dataset are clearly divided in the MDS plot by their control group and protein expressing group and therefore I may use the exactTest model available in edgeR. However, sample number may still have an effect on the gene expression though it is not apparent and therefore the Quasi liklihood model in edgeR should be more preferable. 

One of the sample groups is missing from the dataset which causes some difficulty when constructing the model.

#### Correction and multiple hypothesis testing 
The method used with the edgeR package appears to use FDR for multiple hypothesis testing. The [R Documentation for p.adjust {stats}](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/p.adjust.html) suggests that FDR is another name for the Benjamni - hochberg method.

#### Heatmap