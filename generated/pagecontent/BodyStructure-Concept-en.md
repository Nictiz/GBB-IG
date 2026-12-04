Concept name
: BodyStructure


Concept description
: This concept describes the morphology of a body structure and its anatomical location (including laterality, where relevant) to which a healthcare concept relates. It can be used to describe an anatomical location or to describe the body structure as the target/subject of an action. The model may be the same in both situations within the EHDS Logical Information Models (LIMs), but the context used may differ.


Purpose
: A body structure is used to specify the morphology and location of an observation, procedure, or measurement.


Use case(s)
: This is used in a personal health environment, in exchange between systems of healthcare organizations and as part of the national and international patient summary. This sub building block can only be exchanged in the context of condition, device use, observation and procedure. In the future possibly also in the context of dosage, imaging report, imaging study, service request and specimen.


Representation
: One instantiation represents a single body structure. Multiple morphological differences in a single body structure need to be modelled as multiple instantiations of body structure. An instance can be corrected in case of mistakes, but additional data cannot be added.


Alias(es)
: Body structure, morphology, body site, body part, laterality, (body) side, side of the body, location on/in the body


Correct use
: This sub building block is used to unambiguously describe an anatomical location, or a reference to an anatomical location, on or within a patient's body. This sub building block can also be used to identify an amputated, extirpated, or extracted body part, or as a reference point for experienced symptoms.


Incorrect use
: Not to be used to describe the same structure when the clinical findings are fundamentally different for each side. In those cases, each side should be recorded using a separate instance of this archetype with details specific to that side.


Sources
:
* [Body Structure 1.0.0](https://www.xt-ehr.eu/fhir/models/en/StructureDefinition-EHDSBodyStructure.html)
* [Anatomische Locatie 1.0.4](https://www.zibs.nl/wiki/AnatomischeLocatie-v1.0.4(2024NL))
* [BodyStructure 4.0.1](https://hl7.org/fhir/R4/bodystructure.html)
* [Anatomical Location 1.5.1](https://ckm.openehr.org/ckm/archetypes/1013.1.587)
* [BodyStructure 5.0.0](https://hl7.org/FHIR/R5/bodystructure.html)
#### Base model used
Possible base models
: FHIR R4 BodyStructure/openEHR CLUSTER.anatomical_location.v1/ FHIR R5 BodyStructure/FHIR R4 BodyStructure (EU core)


Selected base model
: FHIR R5 BodyStructure

FHIR R5 BodyStructure (5.0.0) was selected as the base model, . This is a deliberate deviation from DAGIM-13, which prescribes a FHIR R4 resource. The decisive factor is that the implementation artifact must conform to EU Core (HL7 Europe Base and Core 2.0.1). That profile constrains the R4 elements location and locationQualifier to 0..0 and replaces them with the R5 structure includedStructure, which contains dedicated elements for structure, laterality, and qualification. By using R5 as the base model, the information model and the implementation artifact share the same structure, resulting in a one-to-one mapping. With R4, the elements to which the building block maps would be prohibited in the implementation. R5 covers all information requirements, provides a dedicated element for laterality (as both the EHDS and the HCIM do), and is future-proof: the R6 development version retains includedStructure. The EU Core profile itself was not considered a suitable base model because it is a profile from a regional implementation guide rather than a resource, and because its structure has already changed between releases. CLUSTER.anatomical_location.v1 (openEHR) was also rejected because it describes only the location and not the morphology (DAGIM-72). This choice does have drawbacks. In an R4 implementation, the R5 elements are available only as cross-version extensions (FMM 0, outside the scope of DAGIM-143). The nested structure also differs from the EHDS logical model, which represents location, locationQualifier, and laterality as separate elements. Furthermore, includedStructure has a cardinality of 1..*, whereas EHDS allows location to be 0..1. As a result, recording only morphology or only laterality may require the use of data-absent-reason. In addition, BodyStructure remains at FMM 1 in R5. The deviation from DAGIM-13 is therefore proposed as a discussion point for the governance rules.