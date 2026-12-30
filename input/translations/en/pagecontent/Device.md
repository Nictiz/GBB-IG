{% include_relative Device-Concept-en.md %}

### Known issues

* [GBB-117](https://bits.nictiz.nl/browse/GBB-117): Additional bindings must be assigned to Device.type (ProductTypeCodelijst SNOMED, ProductTypeImplantatenCodelijst SNOMED) to comply with information requirement 17
* [GBB-263](https://bits.nictiz.nl/browse/GBB-263): Unclear how to proceed with Device.type SNOMED valuesets. Issue waits on reaction from PAT.

### Release notes versie 1.0.0-alpha.3

* [GBB-88](https://bits.nictiz.nl/browse/GBB-88): RequirementIds in ART-DECOR are updated in line with the information requirements excel sheet and mappings in the FHIR profile are updated in line with the logical model
* [GBB-131](https://bits.nictiz.nl/browse/GBB-131): Obligations are added to the logical model and the FHIR profile according to the DAGIM guidelines.
* [GBB-147](https://bits.nictiz.nl/browse/GBB-147): Information requirements satisfy DAGIM guidelines version 1.0.0-alpha.4
* [GBB-149](https://bits.nictiz.nl/browse/GBB-149): Device.type now has DeviceType (4.0.1) from FHIR R4 as its main binding in ART-DECOR.
* [GBB-150](https://bits.nictiz.nl/browse/GBB-150): Added explanation in the comment field of Device.type.
* [GBB-157](https://bits.nictiz.nl/browse/GBB-157): Obligation on UdiCarrier.DeviceIdentifier is set to SHALL.

### Release notes version 1.0.0-alpha.2

* [GBB-5](https://bits.nictiz.nl/browse/GBB-5): Invalid targetProfile references have been removed in accordance with FHIR R4. The mapping to DEVICEUSE-11.01 has been retained for traceability; the restriction regarding Procedure has been documented.
* [GBB-8](https://bits.nictiz.nl/browse/GBB-8): The naming convention has been updated in ART-DECOR to bring everything in line with the base model.