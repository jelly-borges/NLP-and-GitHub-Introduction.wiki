### Goals -
Tune the model and collect results.

### Objectives -
After playing around with it some I think I know how to output words, predicted tag, and actual tag. Once I implement this it will be a matter of changing features and regularization parameters to tune the model.

### Achievements -
I have a function that takes as input a list of PMCIDs, a filepath, and a list of ontology names. It iterates through the ontologies and then through the PMCIDs to read in files, get sentences, and fit a CRF. It outputs the recall, precision, and F1 scores to pickle files.

### Issues -
Virtual environment in PyCharm not installing sklearn. Deactivating virtual environment for now.