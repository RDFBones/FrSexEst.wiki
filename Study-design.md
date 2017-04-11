The study design is a bundle of information that is relevant for an investigation of a specific type. It provides answers to the following questions.  What material is suitable for this type of investigation?  Which assays are carried out? What kinds of data are collected?  How are the collected data transformed? Therefore, a detailed study design lies at the heart of every extension. Each study design has several parts. The relevant parts of FrSexEst’s study design are thoroughly explained below.

[[/Graphs/StudyDesign.JPG]]

During investigation planning, the study design may be further concretized as a plan which is then realized in the study design execution (see [planning](https://github.com/RDFBones/FrSexEst/wiki/Planning)). 

## ‘Protocol’
According to the OBI ontology, a protocol is defined as follows:
>“A plan specification which has sufficient level of detail and quantitative information to communicate it between investigation agents, so that different investigation agents will reliably be able to independently reproduce the process.”

An osteological data entry form typically lacks the sufficient level of detail necessary for a protocol in this narrower sense: there are no detailed descriptions of the utilized traits and no information on how they are evaluated correctly etc. This information is sometimes orally given from researcher to researcher or may be found in an institute’s private guide (for this problem see also the sections below). However, in the context of this extension, protocols are understood in a broader sense to also include data entry forms that just simplify the data collection process and basically organize the workflow.

## ‘Investigation assay specification’
In the OBI ontology, assays are understood as the smallest units of scientific analysis. Thus, cranial and mandibular traits which are evaluated during a sex estimations are good examples of assays. In fact, assays are part of the study design execution and not part of the study design. The study design just contains several instances of the class _'Investigation assay specification’_. These assay specifications provide detailed descriptions of how the assays are to be carried out to collect data. For each assay (Glabella, Gonial angle etc.), there exists an instance of _‘Investigation assay specification’_ that contains this information in its description, for example _AssaySpecification.Glabella_.
 
Each assay specification instance is related to the corresponding subclass of _'Assay'_ via the object property _‘is about’_. For example: _Assay.Specification.Glabella ‘is about’ only Assay.Glabella_. Relating instances to classes is tricky, see [general tips for extension writing](https://github.com/RDFBones/FrSexEst/wiki/General-tips-for-extension-writing).


## ‘Specimen collection objective’
A specimen collection objective specifies which material entities need to be collected as potential input for an investigation. Material entities are subsequently selected as material for an investigation during the specimen collection process – selected material is referred to as specimen. Thus, in general, the specimen collection objective of an investigation of the type FrSexEst is to collect human skulls or parts of human skulls since they are potential input for this type of sex estimation. So, the specimen collection objective just states that, for instance, long bones or parts of the pelvis can never be input of an FrSexEst investigation. 

The specimen collection objectives do not specify how to achieve these objectives! For each investigation, there exists a specimen collection process which fulfils the specimen collection objectives. The specimen collection objectives are useful if one adds lots of extensions to RDFBones-O or stores a great amount of research data. Then, querying the specimen collection objectives allows one to identify investigations that require similar material. Consider the following example:

Assume you want to carry out craniometrics to examine the sexual dimorphism of a specific population. If some other researchers have already performed sex estimations on the skulls of this population, you could basically reuse their sample, i.e. specimens. Since both craniometrics and sex estimations require human skulls, you can query the specimen collection objectives to find suitable data sets!

In particular, each assay has its corresponding specimen collection process that needs to fulfil the corresponding specimen collection objective. For example, the _Assay.Glabella_ requires _Specimen.Glabella_ as material, i.e. input (see [study design execution](https://github.com/RDFBones/FrSexEst/wiki/Study-design-execution)). Thus, the _SpecimenCollectionObjective.Glabella_ states that each complete frontal bone is a potential input because the Glabella is defined on a frontal bone. It is in the specimen collection process that the criteria for specimen collection are refined (see [specimen collection process](https://github.com/RDFBones/FrSexEst/wiki/Specimen-collection-process)).

During the _SpecimenCollectionProcess.Glabella_, the software pre-sorts available material according to the _SpecimenCollectionObjective.Glabella_. The list suggested by the software consists only of potential input for the _Assay.Glabella_. Thus, the specimen collection process fulfils the specimen collection objective!


## ‘Specification of data to be generated in an investigation’
This instance is just a reference to all data types that are generated during an investigation of the type FrSexEst. They are listed and outlined below. For further information see [study design execution](https://github.com/RDFBones/FrSexEst/wiki/Study-design-execution), [drawing a conclusion](https://github.com/RDFBones/FrSexEst/wiki/Drawing-a-conclusion) or read the descriptions of the relevant classes.

### SexScore
For each individual cranial or mandibular trait (=assay), an instance of _SexScore_ is generated to which exactly one of the following _LabelForSex_ is assigned: hyperfeminine, feminine, indifferent, masculine or hypermasculine. On the ontology level, “evaluating traits”, “data collection” and “carrying out assays” refer all to this process of assignment.                                                                                                                                             

### WeightedSexScore
During the data transformation, categorical data (labels for sex) from several assays are transformed into a single scalar value, the degree of sexualization. In a first step, weighted sex scores are calculated. See [data transformation](https://github.com/RDFBones/FrSexEst/wiki/Data-transformation) for further information.

### DegreeOfSexualization
A rational number obtained through the data transformation which is used to [draw a conclusion](https://github.com/RDFBones/FrSexEst/wiki/Drawing-a-conclusion) on the sex of an individual. It ranges from -2 to +2 with positive values indicating masculinity and negative values indicating femininity. 

## ‘Data transformation objective’
The data transformation objectives specify how the different kinds of data transformations (calculation of weighted sex scores and the degree of sexualization) are performed correctly. See [data transformation](https://github.com/RDFBones/FrSexEst/wiki/Data-transformation) for further information. 
