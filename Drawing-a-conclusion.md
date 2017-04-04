For an individual (skull), the _DegreeOfSexualization_ is obtained by carrying out the [study design execution](https://github.com/RDFBones/FrSexEst/wiki/Study-design-execution). The _DegreeOfSexualization_ is a decimal number ranging from -2 to +2 with negative numbers indicating femininity and positives values indicating masculinity (cf. Acsádi & Nemeskéri 1970). Based on the _DegreeOfSexualization_, there are – at least – two different ways to estimate the sex of an individual (skull).

### Rigorously calculating
Since the _DegreeOfSexualization_ (abbr. DoS) is a decimal number ranging from -2 to +2, one could follow these rules:

If     +2 >= DoS >= 1.5     then sex is regarded as hypermasculine

If     1.5 > DoS >= 0.5     then sex is regarded as masculine

If     0.5 > DoS > -0.5     then sex is regarded as indifferent

If     -1.5 < DoS =< -0.5     then sex is regarded as feminine

If     -2 =< DoS =< -1.5     then sex is regarded as hyperfeminine

In this way, the estimation of the sex of an individual (skull) could be easily computed and carried out automatically by a software, once the _DegreeOfSexualization_ is given. This way does not require any kind of expert knowledge. Therefore, this way of sex estimation is rather a data transformation then a conclusion, but it is objective and comprehensible.

### Expert judgement
On the other hand, one could regard the _DegreeOfSexualization_ just as a useful indication. Together with the expertise of an experienced anthropologist and maybe further information on the sexual dimorphism of a given population and the state of preservation, the researcher may draw a conclusion. This conclusion – as an amalgamation of different kinds of information and experience – is therefore more complex but may be more reliable.

The first way was used in the sex estimation of skulls from the Alexander-Ecker-Collection, but I prefer to leave the decision between “rigorously calculating” and “expert judgment” open to the user. The classes and instances that are relevant for drawing a conclusion in FrSexEst are compatible with both ways. Only the reference to a _DegreeOfSexualization_ is compulsory.


[[/Graphs/FrSexEst_Conclusion.jpg]]

The output of the drawing a conclusion phase is a textual entity. The researcher should relate a text to this instance where he describes his way of drawing a conclusion, relevant context information and, of course, his estimation of the individual's sex.
