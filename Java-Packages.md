### it.cnr.camur.support
* **LoadModel**: Load a MLlib decision tree or a random forest model and write its debug string to a file. It requires Spark already installed on the machine: it uses Spark in local mode, 1 core. Input parameters are:
    * the directory containing the Spark model (decision tree or random forest)
    * the mode: _tree_ or _forest_
    * the fullpath of the output file

* **TranslateRFModel**: Given the MLlib Random Forest model debug string and a CSV mapping file "Spark_Feature_Number, Experiment_Feature_Name", extracts the list of features (e.g. CpG dinuclotides in case of DNA-methylation dataset) from the random forest model debug string. In fact, MLlib renames features as "feature N", where N is an integer from 0 to the number of features minus one.  
The application requires 3 command line arguments:
    * a CSV file mapping Spark feature numbering to the real labels of input features (e.g. "feature 0,cg13869341")
    * a text file with the MLlib Random Forest model debug string
    * the output path  

  The output is composed of two text files:
    * a list of features named after MLlib naming convention
    * a list of features using the original feature labels (e.g. CpG dinuclotides)

* **TranslateListFeatures2genes**: Produce a CSV file mapping "MLlib feature number, original feature name, gene name".  The input is:
    * CSV file (comma separated) mapping original feature names (e.g. CpG dinuclotide) to gene names
    * CSV file (comma separated) mapping MLlib feature numbers to original feature names
    * TXT file containing the list of MLlib features names, one per line (e.g. obtained using the **LoadModel** application)
    * separator for the output CSV file (e.g. _;_ or _,_)

### data_preparation
* ExtractNFeatures: Extract first N features from CSV (comma separated). It adds the first and the last column. The header is maintained.
* CSVExtractHeader: It allows two things: (1) Produce a CSV file mapping Spark MLlib feature labels to original feature labels, and (2) Extract in a TEXT file the first column of features (the second column of the input CSV file) (Spark is required)
* MappingGenesCPG: Produce a CSV (comma separated) mapping CpGs to Genes.


### experiments
* 