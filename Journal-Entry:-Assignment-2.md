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
The heatmap without row normalization results in the of majority of values indicated in blue indicating a large amount of low values. Row normalization creates a significantly more even distribution of colours in the heatmap.

#### Annotation source
I would like to use annotation data from the [Human Phenotype Ontology](https://hpo.jax.org/app/). I wanted to use the HPOSim R package for the enrichment analysis but it has been archived on CRAN (Deng et al., 2015). I believe that it is better to use a package which has not been archived for my analysis.

I was able access HPO data through the gprofiler2 package. This data was not ideal to interpret.

### References
Deng, Y., Gao, L., Wang, B., & Guo, X. (2015). HPOSim: an R package for phenotypic similarity measure and enrichment analysis based on the human phenotype ontology. _PloS one, 10_(2), e0115692. https://doi.org/10.1371/journal.pone.0115692

