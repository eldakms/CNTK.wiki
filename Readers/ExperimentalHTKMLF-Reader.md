
ExperimentalHTKMLFReader is a data reader that reads files typically associated with speech recognition tasks,
and specifically with the [Hidden Markov Model Toolkit (HTK)](http://htk.eng.cam.ac.uk/) suite of tools.
The reader can take as input two types of files, a list of feature files known in HTK parlance as an ```scp```
file (“script” file), a label file known as ```mlf``` file (“model label file”) and an archive file.

ExperimentalHTKMLFReader relies on HTK defined formats of datasets, so we recommend to get familiar with HTK basics by using, e.g. [HTK Book](http://htk.eng.cam.ac.uk/docs/docs.shtml). 

The ExperimentalHTKMLFReader has the following configuration parameters:

* contextWindow, type: int array of size 1 (for symmetric context window) or size 2 (for asymmetric one), default: 1
* type, feature type, must be "real"
* labelType, for labels only, must be "category"
* scpFile
* mlfFile, mlfFileList
* phoneFile
* denlatTocFile
* precision, element type, float or double, default: float
* dim, feature dimensions, no default, required parameter
* labelDim: similar to labelType
* mlfFile, mlfFileList; one is required
* randomize, type: "auto" | "none" | INT
* readMethod, type: "none", "blockRandomize"; default: "blockRandomize"; must be "blockRandomize" if
  "randomize" is not "none"
* scpFile
* prefixPathInSCP
* nbruttsineachrecurrentiter; type: integer >= 1; legacy
* frameMode, type: Boolean, 
* verbosity, type: unsigned integer
* input, for HTK
* truncated, type: Boolean
* truncationLength, type: unsigned integer
* checkData: type: Boolean
* `labelDim`: type: unsigned integer; the total cardinality of the label set; please prefer to use `dim`
* `labelMappingFile`: type: file path, the path to a file which lists all the labels seen in the ```mlf``` file, one per line.


TODOs

* SCP files: only archive file format is supported.
* Writing
* Unsupported features of the old reader
* HTKMLFReaders notes that only symmetric context windows are supported?
