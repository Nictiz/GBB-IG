{% include_relative BodyStructure-Concept-en.md %}

### Deviation from EHDS in the implementation artifact
The agreement model of this GBB is based on FHIR R5 BodyStructure, in order to align with BodyStructure (EU core). That profile constrains the FHIR R4 elements `BodyStructure.location` and `BodyStructure.locationQualifier` to 0..0 and replaces them with the R5 structure `includedStructure`. In the FHIR R4 profile [nl-core-BodyStructure](StructureDefinition-nl-core-BodyStructure.html), this structure is therefore expressed using the cross-version extension `http://hl7.org/fhir/5.0/StructureDefinition/extension-BodyStructure.includedStructure` from the package hl7.fhir.uv.xver-r5.r4.

This has the following consequences:

* The nested structure differs from the EHDS logical model, in which location, location qualifier and laterality are separate elements.
* IncludedStructure is 1..\*, whereas EHDS defines the location as 0..1. When only a morphology or only a laterality is known, the structure has to be populated using the data-absent-reason extension.
* The cross-version extensions have FMM 0.
* The base model FHIR R5 BodyStructure is a deliberate deviation from DAGIM-13, which prescribes a FHIR R4 resource. This deviation has been proposed as a discussion point for the governance rules.

### Known issues

* [GBB-56](https://bits.nictiz.nl/browse/GBB-56): GBB Procedure does not yet reference GBB BodyStructure for the anatomical location.
* [GBB-10](https://bits.nictiz.nl/browse/GBB-10): GBB DeviceUse records the anatomical location using bodySite; the reference to GBB BodyStructure has not yet been set up.
* [GBB-258](https://bits.nictiz.nl/browse/GBB-258): The value set LocationICD-O-4Codelist from the zib AnatomicalLocation has not yet been bound to Structure, because no OID is available for ICD-O-4 yet. For ICD-O, only ICD-O-3 is currently bound.
* [GBB-259](https://bits.nictiz.nl/browse/GBB-259): The value set for Laterality does not yet contain values for ipsilateral and contralateral (relative to the primary tumour) or for midline and near the midline. These are needed for the TNM classification.
