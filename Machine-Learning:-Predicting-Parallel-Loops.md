Machine learning (ML) related project part is implemented inside _scripts/ml/_ project subfolder as a set of Python _scikit-learn_ library based scripts. The scripts accept the training and testing data as an input, conduct the actual training (according to the ML pipeline configuration file provided as an input argument as well) and report the results into the specified folder.   

# Scripting framework
The main scripts in a set are

_**ppar.py**_

A script to be imported. Contains a knowledge base about all ML features. The base is organized into Python lists and dictionaries. If new features are implemented in the C/C++ LLVM-based PParTool, then in order to use them the information in the ppar.py script must be updated.

**ml_pipeline_config.py**

A script describing the format of ML pipeline INI configuration file. If new pipeline stages or alterations to the methodology are required, the script must be modified in a proper way.

**ml_pipeline.py**

The file contains an implementation of the main ML pipeline functionality wrapped up into an MLPipeline class. Methods _run()_ and _predict()_ serve as an interface to the class. Before methods are called the class must be constructed with a set of arguments: _config_, _report_folder_, _train_features_, _test_features_, _train_labels_. The _run()_ method conducts preparatory data preprocessing, automatic feature selection, model (defined by the INI config file) hyper-parameter selection, model training. Separate _predict()_ method makes predictions for the test features and returns a dictionary with prediction results.

There is a separate _report_results()_ procedure, which produces textual and graphic reports inside the specified report directory. Reports characterize different assistant schemes and provide predictive performance numbers for the model.        

**kfold_ml_pipeline.py**

This script conducts a K-fold Cross-Validation on a provided train/test data set. The data set must be passed to the script as a single CSV table. The script repeatedly splits provided data set, instantiates objects of _MLPipeline_ class and uses the latter to run train/test pipeline and obtain results for a single data set split. Obtained results are stored in lists and averaged at the end to produce a final combined overall performance report.

**tt_ml_pipeline.py**

Train/test (TT) ML framework. This file conducts a Leave-One-Out Cross-Validation (LOOCV) and reports on the results.