In the context of RDFBones, the sex estimation of human skulls is regarded as an investigation, i.e. a research process carried out to obtain a clearly defined output. Therefore, _Investigation.FrSexEst_ is a subclass of _‘Investigation’_. For each investigation carried out, a new instance of _Investigation.FrSexEst_ is generated.

[[/Graphs/GeneralStructure2.JPG]]

## Parts of an investigation
In general, each FrSexEst investigation has four sub-processes:
* [Planning.FrSexEst](https://github.com/RDFBones/FrSexEst/wiki/Planning)
* [StudyDesignExecution.FrSexEst](https://github.com/RDFBones/FrSexEst/wiki/Study-design-execution)
* [EstimatingSexBasedOnDegreeOfSexualization (i.e. drawing a conclusion)](https://github.com/RDFBones/FrSexEst/wiki/Drawing-a-conclusion)
* Documenting

These sub-processes are considered as parts of an FrSexEst investigation – expressed by the object property restrictions _‘has part’ some_.

The planning phase includes the study design which is specific to each investigation of the type FrSexEst. During the planning phase, the specific study design of FrSexEst is concretized as a plan. For each FrSexEst investigation there exists a specific plan that formulates how the study design is applied to the material. This plan may affect the execution of the study design. For further information see [planning](https://github.com/RDFBones/FrSexEst/wiki/Planning).

During the study design execution, the material which is to be included in an investigation is selected. This is referred to as specimen collection process. On the selected material (=specimen), the assays are carried out, i.e. the relevant traits of FrSexEst are evaluated. The data collected in this way are transformed afterwards to obtain the degree of sexualization. For further information see [study design execution](https://github.com/RDFBones/FrSexEst/wiki/Study-design-execution).

Based on the degree of sexualization, the researcher then estimates the sex of the skull. Drawing a conclusion may be realized by rigorously assigning labels for sex (for example _'Masculine'_ or _'Feminine'_) to all values of the degree of sexualization that fall within one of the disjunctively and exhaustively defined intervals. Alternatively, conclusions may be understood as expert judgements that consider all kinds of relevant context information. For example, the state of preservation, the number of evaluated traits or further information on specific characteristics of a given population that may affect the reliability of the sex estimation. For further information and discussion see [drawing a conclusion](https://github.com/RDFBones/FrSexEst/wiki/Drawing-a-conclusion).

The documentation is a complicated and still open issue. It may refer to publications or other documents emanating from an investigation. Thus, for an FrSexEst investigation, an instance of _documenting_ may be created which can be related to different kinds of _Documents_ via the _isMentioned_ or _'is depicted'_ property. On the other hand, documentation may refer to the way in which RDFBones keeps track of all ontology changes, i.e. which instances were created by whom and when. At the moment, there is no definite conception of how and what kind of documentation is realised in RDFBones and therefore the documentation phase remains an open issue in FrSexEst as well.

## Clarifying the notion of “investigation”, “study design” and “study design execution”
In the context of FrSexEst, the [study design execution](https://github.com/RDFBones/FrSexEst/wiki/Study-design-execution) consists of the selection of one human skull or parts of one human skull (=specimen collection) and the evaluation of all traits observable on this skull or these parts of the skull.

A single FrSexEst investigation represents the anthropological examination of a single human skull. Thus, a FrSexEst investigation usually consits of one instance of _Investigation.FrSexEst_ and of one instance of _StudyDesignExecution.FrSexEst_. There could be two instances of StudyDesignExecution.FrSexEst if for example two different researchers examined the same skull to control for objectivity. Therefore, a research project which comprises data collected from _n_ skulls will consist of _n_ FrSexEst investigations.

The study design which is executed (_StudyDesign.FrSexEst_) remains the same across all execution steps and is therefore defined as an instance and not a subclass of _‘Study design’_. But the study desgin is concretized as a plan which specifies how the study design is applied to the material in an individual investigation. 
