During the data collection phase, non-metric traits are recorded on the material that the researcher had selected before and the results are stored as categorical measurement data of the type _PresenceDatum_. Although FrNonMetricTraits comprises 14 different cranial and mandibular non-metric traits, not all of them must be performed during an investigation - the completeness or taphonomic state of a skull may impede some of them.

[[/Graphs_FrNonMetricTraits/StudDesExe.jpg]]

The data collection process basically starts with a specimen which was selected by the researcher during the [specimen collection process](https://github.com/RDFBones/FrNonMetricTraits/wiki/Specimen-collection). Due to restrictions on the 'has specified input' property, only a _Specimen.IncaBone_ can be input of _Assay.IncaBone_. This ensures that the measurements are always performed on suitable material.

According to the OBI ontology, an assay is:
> A planned process with the objective to produce information about the material entity that is the evaluant, by physically examining it or its proxies.

In case of FrNonMetricTraits, the documentation of non-metric traits regarded as assay and the evaluant is always an instance of the respective specimen class. Thus, FrNonMetricTraits has in total 14 assays. Each assay has always exactly one specimen as input and exactly one presence datum as output.
The assay specifications contain definitions of the relevant non-metric traits. See [study design](https://github.com/RDFBones/FrNonMetricTraits/wiki/Study-design) for further information.

Both the assays and specimens of FrNonMetricTraits are linked to _NonMetricTrait_, an instance of the class _'Evaluant role'_. Basically, the evaluant role defines the aim or purpose of an investigation. This purpose could be realized by another investigation as well. For example, another extension which uses a different set of non-metric traits would also realize _NonMetricTrait_. Thus, the evaluant roles can be used to classify investigations by querying the ontology.

The collected data are stored as instances of subclasses of _PresenceDatum_, which are all subclasses of _'Categorical measurement datum'_.

