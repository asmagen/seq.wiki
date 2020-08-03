The general strategy to load scDissector for any clustering analysis is:
1. Identify the location (file path) of clustering_data_liver on your computer
1. Run the following code in R studio, replacing the placeholders with the items from 1-2:
```
library(scDissector)
run_scDissector()
```
Then enter the path to path to clustering_data_liver and select the model and samples you want to load. It'll go through each one to project it on the model.

Since this strategy doesn't scale well to many samples and is too time costly for me, I generate preloaded data files that circumvent this issue. I save the ones relevant to collaborators on _clustering_data_liver_metadata_and_results_ so that you can use it as well as follows:

1. Identify the preloaded data path in clustering_data_liver_metadata_and_results and run:
```
library(scDissector)
load("path to clustering_data_liver_metadata_and_results preloaded file")
run_scDissector(preloaded_data = ldm, clustering_data_path = 'path to clustering_data_liver')
```

For example, it'll look as follows for loading the main HCC clustering for all samples in my environment:
```
library(scDissector)
load("/Users/Assaf/gdrive/scRNAseq_analysis/results/shared/clustering_data_liver_metadata_and_results/ldm_TN190821_no.annotation_liver_HCC_pilot_and_regeneron_data_072024.Rd")
run_scDissector(preloaded_data = ldm, clustering_data_path = "/Users/Assaf/gdrive/scRNAseq_analysis/compiled/clustering_data_liver")
```
Or as follows for one of my subclustering analysis in my environment:
```
library(scDissector)
load("/Users/Assaf/gdrive/scRNAseq_analysis/results/shared/clustering_data_liver_metadata_and_results/subclustering/Exhausted_balance_patients_750_metacell_analysis/metacell_ldm.Rd")
run_scDissector(preloaded_data = ldm, clustering_data_path = "/Users/Assaf/gdrive/scRNAseq_analysis/compiled/clustering_data_liver")
```

