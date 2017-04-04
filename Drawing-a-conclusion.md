For an individual (skull), the _DegreeOfSexualization_ is obtained by carrying out the [study design execution](https://github.com/RDFBones/FrSexEst/wiki/Study-design-execution). The _DegreeOfSexualization_ is a decimal number ranging from -2 to +2 with negative numbers indicating femininity and positives values indicating masculinity (cf. Acsádi & Nemeskéri 1970). Based on the _DegreeOfSexualization_, there are – at least – two different ways to estimate the sex of an individual (skull).

Since the _DegreeOfSexualization_ (abbr. DoS) is a decimal number ranging from -2 to +2, one could follow these rules:

If     +2 >= DoS >= 1.5     then sex is regarded as hypermasculine

If     1.5 > DoS >= 0.5     then sex is regarded as masculine

If     0.5 > DoS > -0.5     then sex is regarded as indifferent

If     -1.5 < DoS =< -0.5     then sex is regarded as feminine

If     -2 =< DoS =< -1.5     then sex is regarded as hyperfeminine

In this way, the estimation of the sex of an individual (skull) could be easily computed and carried out automatically by a software, once the _DegreeOfSexualization_ is given. This way does not require any kind of expert knowledge. Therefore, this way of sex estimation is rather a data transformation then a conclusion, but it is objective and comprehensible.

On the other hand, one could regard the _DegreeOfSexualization_ as a useful indication. Together with the expertise of an experienced anthropologist and maybe further information on the sexual dimorphism of a given population and the state of preservation, the researcher may draw a conclusion. This conclusion – as an amalgamation of different kinds of information and experience – is therefore less objective and comprehensible but may be more reliable.

The first way was used in the sex estimation of skulls from the Alexander-Ecker-Collection, but I prefer to leave the decision between “rigorously calculating” and “expert judgment” open to the user. It is best to specify which way to use before the investigation is carried out on the material, i.e. specify it in the plan (cf. [investigation planning](https://github.com/RDFBones/FrSexEst/wiki/Planning)). For the second way, leaving a comment that explains why and on which basis the researcher made his decision is recommended.

[[/Graphs/FrSexEst_Conclusion.JPG]]

The classes and instances that are relevant for drawing a conclusion in FrSexEst are compatible with both ways. Only the reference to a _DegreeOfSexualization_ is compulsory and it is impossible to conclude that an individual (skull) has two different sexes (both due to cardinality restrictions).
