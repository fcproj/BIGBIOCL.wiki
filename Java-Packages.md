##### support
* LoadModel: Load a MLlib decision tree or a random forest model and write its debug string to a file. (Spark Required!)
* TranslateRFModel: Given the MLlib Random Forest debug string and a mapping file Spark_Features -> Experiment_Features, extracts the list of Experiment Features (i.e. CpG dinuclotides) from the random forest debug string. In fact, MLlib renames features as "feature N", where N is an integer from 0 to the number of features minus one. This application returns a file with the list of features named after MLlib naming convention, and using the original feature labels.
* TranslateListFeatures2genes: Produce a CSV file mapping: MLlib feature name -> original feature name (e.g. CpG dinuclotides) -> gene name

##### data_preparation
* ExtractNFeatures: Extract first N features from CSV (comma separated). It adds the first and the last column. The header is maintained.
* CSVExtractHeader: It allows two things: (1) Produce a CSV file mapping Spark MLlib feature labels to original feature labels, and (2) Extract in a TEXT file the first column of features (the second column of the input CSV file) (Spark is required)
* MappingGenesCPG: Produce a CSV (comma separated) mapping CpGs to Genes.


##### experiments
* 