During the execution of the study design, which has been further concretized as a plan before, the material for an investigation is selected, data about the selected material are collected and afterwards data are transformed. The study design provides the framework for all these actions by formulating objectives and specifications that each step has to satisfy. The three steps of a study design execution are described in the following.

* [Specimen collection](https://github.com/RDFBones/FrSexEst/wiki/Specimen-collection)
* [Data collection](https://github.com/RDFBones/FrSexEst/wiki/Data-collection)
* [Data transformation](https://github.com/RDFBones/FrSexEst/wiki/Data-transformation) 


[[/Graphs/FrSexEst_DataTransformation1.jpg]]

[[/Graphs/FrSexEst_DataTransformation2.jpg]]

In case of FrSexEst, the data that are collected by applying the assays on the specimens are not the final outcome the researcher is interested in. A researcher wants to estimate the sex of an individual (skull) and not just the _SexScore_ of the Glabella and so on. Therefore, the _SexScores_ of all assays that were performed on an individual skull or parts of an individual’s skull are transformed into one single index, the _DegreeOfSexualization_. The _DegreeOfSexualisation_ is another subclass of measurement datum and a decimal number, i.e. it is of type xsd:float. Operations that transform data items into other data items are referred to as data transformations in RDFBones. Therefore, the calculation of the _DegreeOfSexualization_ from weighted means of _SexScores_ is a subclass of _‘Data transformation’_. The way of calculation which was established by Acsádi & Nemeskéri 1970 is outlined in the description of the class _DataTransformation.FrSexEst_. Recommendations for calculating the _DegreeOfSexualization_ are contained in the _DataTransformationObjective.FrSexEst_ which is part of the study design. Unfortunately, RDFBones is not capable of calculating, so the researcher has to do the calculation by hand – or may use the .csv version of the data entry form – and then add the outcome as instance of _DegreeOfSexualization_.

Finally, the researcher concludes on the basis of the _DegreeOfSexualization_ if the individual is regarded as masculine, feminine and so on (cf. [drawing a conclusion](https://github.com/RDFBones/FrSexEst/wiki/Drawing-a-conclusion)).
