BIGBIOCL supports a study to adopt big data solutions and machine learning techniques to the analysis of large DNA-methylation datasets of various diseases, like Breast Cancer. Starting from a large DNA-methylation dataset, whose rows are labeled as 'normal' or 'tumor', our goal is to extract a set of candidate genes that may play a role in the disease. Candidate genes are extracted considering the CpG locations that appear in the computed classification models. This package can be applied to similar research, or to other datasets compatible with application requirements.
  
### What is the research about? ###
We wanted to extend the iterative classification algorithm implemented by [Camur](http://dmb.iasi.cnr.it/camur.php), in order to be able to cope with large datasets. To achieve this goal, we used Apache Spark (in Local mode and on top of a Hadoop cluster) and MLlib (Spark's machine learning library). We carried out experiments with both Decision Trees and Random Forests, but Random Forests showed better results in terms of F-measure and performance. Then, we adopted a modified version of the Camur iterative algorithm with features deletion; we were able to extract many models and many candidate genes; results can be provided to biologists to check if extracted genes can be drivers for the related cancer.  

### What is this repository for? ###

This repository contains JAVA code that can be executed on Apache Spark (Local mode or running on Yarn) for the analysis of DNA-methylation data (or similar datasets). This repository contains several applications that allow to compute Decision Trees or Random Forests, as well as to apply feature selection.

### How do I get set up? ###

Once you produce the JAR file (e.g. "camur-0.0.1-SNAPSHOT.jar"), you can execute some JAVA applications using the "java" command, or you can submit the JAR to a Spark environment ("spark-submit" command). In order to run machine learning jobs, Spark must be already installed on your machine; then, you can execute Spark in Local mode or on top of a Yarn cluster. JAVA 8 is required.

### Output of our experiments ###

[See the wiki page](https://github.com/fcproj/BIGBIOCL/wiki/Experiments)

### Description of Java Packages ###
[See the wiki page](https://github.com/fcproj/BIGBIOCL/wiki/Java-(Spark)-Applications)

### Run Your Own Experiments ###

_To Be Added_

##### JAVA applications and BASH scripts #####
* Translate Spark model to tree string  
*java -Xmx4096m -cp "/home/fabrizio/Experiments/JAR/camur-0.0.1-SNAPSHOT.jar:/usr/local/spark-2.1.0-bin-hadoop2.7/jars/\*" it.cnr.camur.support.TranslateRFModel /home/fabrizio/Experiments/DNAMeth/features2cpg.csv /home/fabrizio/Experiments/DNAMeth/EXPERIMENTS/10/forest.txt /home/fabrizio/Experiments/DNAMeth/EXPERIMENTS/10/features*

* Extract first N columns, plus first and last  
*java -Xmx4096m -cp "/home/fabrizio/Experiments/JAR/camur-0.0.1-SNAPSHOT.jar" it.cnr.camur.data_preparation.ExtractNFeatures 10 /home/fabrizio/Experiments/DNAMeth/DNAMeth_MERGED_NOCONTROL_brca.csv /home/fabrizio/Experiments/DNAMeth/DNAMeth_first10.csv*

* Merge list of extracted features  
*cat /home/fabrizio/Experiments/DNAMeth/EXPERIMENTS/9/features/mergedFeatures.txt /home/fabrizio/Experiments/DNAMeth/EXPERIMENTS/10/features/features.txt > /home/fabrizio/Experiments/DNAMeth/EXPERIMENTS/10/features/mergedFeatures.txt*

##### Spark Jobs in Local Mode #####
* Submit Random Forest job  
*spark-submit --class "it.cnr.camur.experiments.Classifier_RandomForest" --conf "spark.driver.memory=12g" --master local[7] /home/fabrizio/Experiments/JAR/camur-0.0.1-SNAPSHOT.jar 5 16 5 /home/fabrizio/Experiments/DNAMeth/DNAMeth_MERGED_NOCONTROL_brca.csv /home/fabrizio/Experiments/DNAMeth/EXPERIMENTS/11 /home/fabrizio/Experiments/DNAMeth/EXPERIMENTS/10/features/mergedFeatures.txt 2>&1 > ./log &*

* Submit Iterative Random Forest job  
*spark-submit --class "it.cnr.camur.experiments.Classifier_Iterat_RandomForest" --conf "spark.driver.memory=18g" --master local[7] /home/fabrizio/Experiments/JAR/camur-0.0.1-SNAPSHOT.jar 1000 0.98 5 16 5 /home/fabrizio/Experiments/DNAMeth/DNAMeth_MERGED_NOCONTROL_brca.csv /home/fabrizio/Experiments/DNAMeth/EXPERIMENTS/17 /home/fabrizio/Experiments/DNAMeth/features2cpg.csv /home/fabrizio/Experiments/DNAMeth/cpg2genes.csv 2>&1 > ./log &*

* Submit Decision Tree job  
*spark-submit --class "it.cnr.camur.experiments.Classifier_DecisionTree" --conf "spark.driver.memory=18g" --master local[7] /home/fabrizio/Experiments/JAR/camur-0.0.1-SNAPSHOT.jar 5 16 512 /home/fabrizio/Experiments/DNAMeth/DNAMeth_MERGED_NOCONTROL_brca.csv /home/fabrizio/Experiments/DNAMeth/EXPERIMENTS/11 2>&1 > ./log &*

* Chi Feature Selection: [0,1] features, as CpG islands  
*spark-submit --class "it.cnr.camur.experiments.FeatureSelection_ChiSquared_Zero_One" --conf "spark.driver.memory=12g" --master local[7] /home/fabrizio/Experiments/JAR/camur-0.0.1-SNAPSHOT.jar 5 16 false /home/fabrizio/Experiments/DNAMeth/DNAMeth_MERGED_NOCONTROL_brca.csv /home/fabrizio/Experiments/DNAMeth/EXPERIMENTS/20 /home/fabrizio/Experiments/DNAMeth/features2cpg.csv /home/fabrizio/Experiments/DNAMeth/cpg2genes.csv 2>&1 > ./log &*