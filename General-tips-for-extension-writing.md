# Tips for Vitro usage

### All instances need labels
At the moment, the graphical user interface of the RDFBones software (not the ontology RDFBones-O) is based on Vitro. New instances can be created on a Vitro web page directly. If you create a new instance in this way, Vitro will add the name that you gave the new instance as a label to that instance. Therefore, all instances that you create via Vitro are labelled. Unfortunately, if you load an RDF ontology into Vitro, Vitro displays just labelled instances. Thus, you have to label each instance you create if you want it to be displayed in Vitro!

### Class group assignment
Each new extension, i.e. investigation, needs a correct class group assignment to be selectable in RDFBones.
A correct class group assignment is similar to the one suggested by kdaveed in issue #97, RDFBones-O repository.


# Tips for Protégé 5.1.0 usage

### Correct naming and labelling of classes or instances
When naming classes or instances (naming is better understood as assigning URIs), avoid German Umlaute (ä, ö, ü) and special characters as well as spaces. For example, "Acsádi & Nemeskéri 1970" contains special characters (á,é,&) and spaces and will therefore cause problems with Protege RDF editor. The CamelStyle is recommended. Thus, a correct naming would be "AcsadiNemeskeri1970".
These problems concern only the naming of classes. If you add labels to already existing and named instances or classes, "Acsádi & Nemeskéri 1970" is perfectly fine as label. If classes or instances are labelled, you can search and work with labels in Protege. Therefore, the name of an instance or class need not be meaningful as long as the label is.

### Relations between classes and instances
In Protégé 5.1.0, object property relations with a class as domain and an instance as range can be created using _has value_ restrictions. For example, _Planning.FrSexEst 'has part' value StudyDesign.FrSexEst_. Thus, each instance of Planning.FrSexEst has a relation to (the instance) StudyDesign.FrSexEst via the _'has part'_ property.
Unfortunately, object property relations with an instance as domain and a class as range cannot be created with Protégé 5.1.0 although it is not prohibited by the owl syntax. For example, _AssaySpecification.Glabella 'is about' Assay.Glabella_. These triples must be created directly in the owl code (using a suitable text editor, for instance). Fortunately, once they are saved to the owl file, Protégé 5.1.0 displays them correctly.