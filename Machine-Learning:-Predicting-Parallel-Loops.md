Machine learning (ML) related project part is implemented inside _scripts/ml/_ project subfolder as a set of Python _scikit-learn_ library based scripts. The scripts accept the training and testing data as an input argument, conduct the actual training (according to the ML pipeline configuration file provided as an input argument as well) and report the results into the specified folder.   

# Scripting framework
The main scripts in a set are

_**ppar.py**_

A script to be imported. Contains a knowledge base about all ML features. The base is organized into Python lists and dictionaries. If new features are implemented in the C/C++ LLVM-based PParTool, then in order to use them the information in the ppar.py script must be updated.

**ml_pipeline_config.py**

A script describing the format of ML pipeline configuration file. If new pipeline stages or alternations to the methodology are required, the script must be modified in a proper way.

**ml_pipeline.py**

The file contains an implementation of the main ML pipeline functionality wrapped up into an MLPipeline class.

A script describing the format of ML pipeline configuration file. If new pipeline stages or alternations to the methodology are required, the script must be modified in a proper way.

# Input data format
The scripts are written in a way, so they expect the training and testing data to be provided in a certain format. Data must be arranged into a CSV table and provided to the script as an input argument.  

take training and testing data as an input CSV table, perform the task of ML model training     

# Usage

There are two main scripts located in  


# Implementaion



ML pipeline can be configured by editing INI configuration files located in _scripts/ml/config_ folder.