In case of FrSexEst, the data that are collected by applying the assays on the specimens are not the final outcome the researcher is interested in. A researcher wants to estimate the sex of an individual (skull) and not just the _SexScore_ of the Glabella and so on. Therefore, the _SexScores_ of all assays that were performed on an individual skull or parts of an individual’s skull are transformed into one single index, the _DegreeOfSexualization_. 
To obtain the _DegreeOfSexualization_, two data transformation steps are required.

### 1. Transform categorical data into scalar data
[[/Graphs/FrSexEst_DataTransformation1.jpg]]
First of all, the categorical data which were collected during the [data collection phase](https://github.com/RDFBones/FrSexEst/wiki/Data-collection), i. e. the _SexScores_, are transformed into scalar data according to the following scheme:

First step: Assigning a number X for the respective categorical label ('LabelForSexScore')
+ hyperfeminine -> -2.0
+ feminine -> -1.0
+ indifferent -> 0.0
+ masculine -> 1.0
+ hypermasculine -> 2.0


Second step: Multiply the assigned number X with the weight W defined for the Glabella
+ WeightedSexScore = X * W = X * 3

The output is a scalar data item of the type WeightedSexScore. Each WeightedSexScore has a single measurement value of the type xsd:float. Thus, categorical data have been transformed into scalar data.

Since there exists a _SexScore_ for each performed assay, FrSexEst requires a data transformation for each assay. Therefore, the _StudyDesignExecution.FrSexEst_ comprises in total 14 _CalculateWeightedSexScore_ data transformations.

### 2. Calculate the _DegreeOfSexualization_
[[/Graphs/FrSexEst_DataTransformation2.jpg]]
The _DegreeOfSexualization_ is calculated from all the _WeightedSexScores_ which have been calculated before. The data transformation does not require that every trait is in fact evaluated. Instead, for each trait, a maximum of one _WeightedSexScore_ per trait may be added to the data transformation. Thus, a _DegreeOfSexualization_ can be calculated based on 14 or just 1 evaluated trait. The minimum number of traits ought to be evaluated should be defined by the researcher. The _DegreeOfSexualization_ is calculated as follows:

First step: calculate the sum of weighted SexScores (WSS) and the sum of all weights (W)
+ sum(WSS):   sum up WSSi for i assays
+ sum(W):   sum up the values of all Wi for i assays

Second step: calculate the DegreeOfSexualization
+ DegreeOfSexualization = sum(WSS) / sum(W)

Unfortunately, RDFBones is not capable of calculating, so the researcher has to do the calculation by hand. However, the outcome is a rational number ranging from -2.0 to +2.0. Remember that the outcome must be stored as float, so "-2" or "1" is not allowed. Instead, please enter "-2.0" or "1.0".

Finally, the researcher concludes on the basis of the _DegreeOfSexualization_ if the individual is regarded as masculine, feminine and so on (cf. [drawing a conclusion](https://github.com/RDFBones/FrSexEst/wiki/Drawing-a-conclusion)).
