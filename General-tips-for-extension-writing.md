In the following, some problems that arouse while writing these extensions utilizing the Protégé RDF editor are described. If you do not use Protégé, you may skip this section


### Correct naming and labelling of classes or instances
When naming classes or instances (naming is better understood as assigning URIs), avoid German Umlaute (ä, ö, ü) and special characters as well as spaces. For example "Acsádi & Nemeskéri 1970" contains special characters (á,é,&) and spaces and will therefore cause problems with Protege RDF editor. The CamelStyle is recommended. Thus, a correct naming would be "AcsadiNemeskeri1970".
These problems concern only the naming of classes. If you add labels to already existing and named instances or classes, "Acsádi & Nemeskéri 1970" is perfectly fine as label. If classes or instances are labelled, you can search and work with labels in Protege. Therefore, the name of an instance or class need not be meaningful as long as the label is.

### Relations between classes and instances
In Protégé 5.1.0, object property relations with a classes as domain and an instances as range can be created using has value restrictions.