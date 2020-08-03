## HCC project organization
The HCC project is divided into two main directories stored on Google Drive:
1. **_clustering_data_liver_** (located at scRNAseq_analysis/compiled) containing data and basic metadata required to run the main HCC scDissector browser
1. **_clustering_data_liver_metadata_and_results_** (located at scRNAseq_analysis/results/shared/clustering_data_liver_metadata_and_results) containing additional metadata and various analysis results, including subclustering and module analysis, that aren't required to load scDissector

This separation is required to decouple scDissector operations from the ongoing analysis and other results. You'll need to get access to both of the directories (most of the times separately due to permission issues).

The **_metadata_** folder in _clustering_data_liver_metadata_and_results_ contains more comprehensive information about patients and clusters, including:
1. metadata_clinical for patient clinical-demographic features
1. cluster_hierarchy for mapping of clusters to cluster groups

We also store these metadata in a secure system called Airtable, which provides a much better interface to explore and edit the metadata than Excel.