### it.cnr.camur.support
* **LoadModel**: Load a MLlib decision tree or a random forest model and write its debug string to a file. It requires Spark already installed on the machine: it uses Spark in local mode, 1 core. Input parameters are:
    * the directory containing the Spark model (decision tree or random forest)
    * the mode: _tree_ or _forest_
    * the fullpath of the output file

* **TranslateRFModel**: Given the MLlib Random Forest model debug string and a CSV mapping file "Spark_Feature_Number, Experiment_Feature_Name", extracts the list of features (e.g. CpG dinuclotides in case of DNA-methylation dataset) from the random forest model debug string. In fact, MLlib renames features as "feature N", where N is an integer from 0 to the number of features minus one.  
The application requires 3 command line arguments:
    * a CSV file mapping Spark feature numbering to the real labels of input features (e.g. "feature 0,cg13869341"). An example is the file <a href="https://github.com/fcproj/BIGBIOCL/tree/master/Support%20Files" target="_blank">BRCA_mapping.csv</a>. 
    * a text file with the MLlib Random Forest model debug string
    * the output path  

  The output is composed of two text files:
    * a list of features named after MLlib naming convention
    * a list of features using the original feature labels (e.g. CpG dinuclotides)

* **TranslateListFeatures2genes**: Produce a CSV file mapping "MLlib feature number, original feature name, gene name".  The input is:
    * CSV file (comma separated) mapping original feature names (e.g. CpG dinuclotide) to gene names. An example is the file <a href="https://github.com/fcproj/BIGBIOCL/tree/master/Support%20Files" target="_blank">cpg2genes.csv</a>.
    * CSV file (comma separated) mapping MLlib feature numbers to original feature names. An example is the file <a href="https://github.com/fcproj/BIGBIOCL/tree/master/Support%20Files" target="_blank">BRCA_mapping.csv</a>.
    * TXT file containing the list of MLlib features names, one per line (e.g. obtained using the **LoadModel** application)
    * separator for the output CSV file (e.g. _;_ or _,_)

### data_preparation
* ExtractNFeatures: Extract first N features from CSV (comma separated). It adds the first and the last column. The header is maintained.
* CSVExtractHeader: It allows two things: (1) Produce a CSV file mapping Spark MLlib feature labels to original feature labels, and (2) Extract in a TEXT file the first column of features (the second column of the input CSV file) (Spark is required)
* MappingGenesCPG: Produce a CSV (comma separated) mapping CpGs to Genes.


### it.cnr.camur.experiments
* **Classifier_Iterat_RandomForest**: one of the pricipal components of BIGBIOCL. It implements a Random Forest classifier adopting the [Camur](http://dmb.iasi.cnr.it/camur.php) approach: an iterative algorithm with feature deletion. It removes all features of previous iterations, storing sub-iterations in a specific folder named after the iteration number. In each sub-iteration folder, the list of extracted features (using the Spark naming convention) in the current iteration and F-measure are provided. The algorithm stops when a minimum F-measure or a maximum number of iterations is reached. The main output is a CSV of features extracted from all iterations: we have features named after Spark convention, original features' names (CpG dinucleotides), and genes. Global statistics are provided.  

  The application requires:
    * maxNumberOfIterations: stopping condition in case minFMeasure is not reached
    * minFMeasure: main stopping condition
    * maxDepth: random forest parameter
    * maxBins: random forest parameter
    * number of trees: random forest parameter
    * dataPath: the input CSV file
    * output directory path
    * mapping file features2cpg: CSV comma separated that maps features named after Spark naming convention to column labels in the original CSV (this file can be created using CSVExtractHeader application). An example is the file <a href="https://github.com/fcproj/BIGBIOCL/tree/master/Support%20Files" target="_blank">BRCA_mapping.csv</a>.
    * mapping file cpg2genes: CSV comma separated that maps CpG to genes (this file can be created using MappingGenesCPG application, which requires a BED file). An example is the file <a href="https://github.com/fcproj/BIGBIOCL/tree/master/Support%20Files" target="_blank">cpg2genes.csv</a>.  
 
  The input dataset is a CSV file (comma separated): 
    * the header is skipped: the algorithm starts from the second row 
    * the first column is skipped (in our data, it contains the code of the tissue)
    * the last column is the category
    * features are Double values in any range

* **Classifier_RandomForest**

* **Classifier_DecisionTree**

* **FeatureSelection_ChiSquared_Zero_One**