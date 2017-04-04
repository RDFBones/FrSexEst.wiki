# Extension “Freiburg Sex Estimation” for RDFBones-O

## Anthropological background
This is an extension for the sex estimation of adults utilising cranial and mandibular traits. The Freiburg method of sex estimation (abbr. FrSexEst) is a morphological method based on the scoring system developed by Acsádi & Nemeskéri 1970 and adjusted by Ferembach et al. 1979. The morphological traits evaluated in a sex estimation investigation are regarded as "assays" according to the definition of the OBI-ontology [class (obo:OBI_0000070)]:
> A planned process with the objective to produce information about the material entity that is the evaluant, by physically examining it or its proxies.

In this case, the evaluant is a specimen under investigation.
The assays of the FrSexEst-extension with their respective weights in the calculation of the degree of sexualization are as follows:


### Cranium:

•	Glabella (3)

•	Mastoid process (3)

•	Nuchal planum (3)

•	Zygomatic process (3)

•	Superciliary arch (2)

•	Frontal and parietal eminences (2)

•	Zygomatics (2)

•	Supramastoid crest (2)

•	External occipital protuberance (2)

•	Orbital aperture (1)


### Mandible:

•	Mandible as a whole (3)

•	Mental protuberance (2)

•	Gonial angle (2)

•	Mylohyoid line (1)


These traits (regarded as “assays” in the framework of RDF-Bones) and their respective weights are in general according to Ferembach et al. 1979 except for the frontal inclination of the skull and the supraorbital margin which are not part of FrSexEst.

These ten cranial and four mandibular traits of FrSexEst were used in the sex estimation of skulls from the Alexander-Ecker-Collection in Freiburg (for further information on the Alexander-Ecker-Collection cf. Kästner et al. 2011). Thus, the collected data from the Alexander-Ecker-Collection can be digitized and made accessible for future research within the flexible RDFBones-Ontology by means of this extension. 

The Freiburg method of sex estimation can be applied to estimate the sex of any human skull, of course. By adding the frontal inclination and the supraorbital margin, another extension can easily be created which is then congruent with Ferembach et al. 1979.


## References:
Acsádi, György, and Janos Nemeskéri. "History of human life span and mortality." Budapest: Acad. Kaido (1970).

Ferembach, Denise, Ilse Schwidetzky, and Milan Stloukal. "Empfehlungen für die Alters- und Geschlechtsdiagnose am Skelett.(Recommandations pour le diagnostic de l'âge et du sexe sur les squelettes)." Homo Göttingen 30.2 (1979): 1-32.

Kästner, M., Ortolf, S., Rüdell, A., Möller, D., & Wittwer-Backofen, U. (2011). The Alexander Ecker Collection in Freiburg. Documenta Archaeobiologiae, 8, 275-284.

## Wiki index
This wiki should satisfy two objectives at once. On the one hand, the wiki contains further information about the extension itself (mostly network graphs) and some general tips for writing extensions to make FrSexEst understandable and a valuable resource for programmers interested in writing their own extensions.  On the other hand, it explicates the workflow of an FrSexEst investigation for anthropologists interested in carrying out sex estimations accordingly and archiving research data. The information is spread over the following wiki pages:

* [General structure of FrSexEst](https://github.com/RDFBones/FrSexEst/wiki/General-structure-of-investigation)
* [Investigation planning](https://github.com/RDFBones/FrSexEst/wiki/Planning)
     - [Study design](https://github.com/RDFBones/FrSexEst/wiki/Study-design)
* [Study design execution](https://github.com/RDFBones/FrSexEst/wiki/Study-design-execution)
     - [Specimen collection](https://github.com/RDFBones/FrSexEst/wiki/Specimen-collection-process)
     - [Data collection]()
     - [Data transformation]()
* [Drawing a conclusion](https://github.com/RDFBones/FrSexEst/wiki/Drawing-a-conclusion)
* [General tips for extension writing](https://github.com/RDFBones/FrSexEst/wiki/General-tips-for-extension-writing)

For a first impression, it is recommended to read them in the order ahead. Some of these pages relate to other pages which further explicate some points. The last page addresses programmers exclusively and can be skipped.
The network graphs in this wiki follow the [key to symbols in network graphs](https://github.com/RDFBones/RDFBones-O/wiki/Network-graph-legend) defined in the RDFBOnes-O wiki.

