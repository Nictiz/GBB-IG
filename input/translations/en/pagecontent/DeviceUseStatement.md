{% include_relative DeviceUseStatement-Concept-en.md %}

### Known issues

* [GBB-153](https://bits.nictiz.nl/browse/GBB-153): The author cannot be mapped onto the base model. It must be investigated whether generic metadata or Provenance resource can be used for this purpose.
* [GBB-154](https://bits.nictiz.nl/browse/GBB-154): The healthcare professional involved in the assessment cannot be mapped onto the base model. This needs to be discussed in the pilot program.
* [GBB-155](https://bits.nictiz.nl/browse/GBB-155): The location where the use of the medical device was initiated or where the medical device was implanted cannot be mapped onto the base model. This needs to be discussed in the pilot program.
* [GBB-256](https://nictiz.atlassian.net/jira/browse/GBB-256): Currently, there is no valueset in the information requirements that can be added to the ReasonCode element. Awaiting developments at the EU level.
* [GBB-260](https://nictiz.atlassian.net/jira/browse/GBB-260): It is currently not possible to make a reference to GBB Observation as the reason for use due to the absence of a GBB.
* [GBB-261](https://nictiz.atlassian.net/jira/browse/GBB-261): In the base model, it is not possible to make a reference to Procedure as the reason for use

### Release notes version 1.0.0-alpha.3

* [GBB-10](https://bits.nictiz.nl/browse/GBB-10): Added an option to specify anatomical location using a reference to GBB BodyStructure in the logical model and to nl core BodyStructure in the FHIR profile.
* [GBB-11](https://bits.nictiz.nl/browse/GBB-11): A reference to GBB Condition has been added to the ReasonReference[x] element in the logical model and to the ReasonReference[x] element in the corresponding FHIR profile as a possible targetProfile.
* [GBB-87](https://nictiz.atlassian.net/jira/browse/GBB-87): Information requirements are now labeled with a source key (NL or EU).
* [GBB-101](https://nictiz.atlassian.net/jira/browse/GBB-101): GBB DeviceUseStatement complies with the DAGIM guidelines, version 1.0.0-alpha.4.
* [GBB-115](https://nictiz.atlassian.net/jira/browse/GBB-115): Information requirement 33 (all languages) has been added, along with an additional binding for the all-languages valueset to the logical model and the FHIR profile.
* [GBB-151](https://bits.nictiz.nl/browse/GBB-151): Language has been added to the logical model and mapped onto the DeviceUseStatement.language element in the FHIR profile.
* [GBB-156](https://bits.nictiz.nl/browse/GBB-156): RelatedPerson has been added as a reference to the Source[x] element in the logical model.

### Release notes version 1.0.0-alpha.2

* [GBB-9](https://bits.nictiz.nl/browse/GBB-9): DeviceUseStatement.timing[x] is restricted to the Period data type, so that the start and end dates can be recorded correctly. Existing mappings and obligations are retained.
* [GBB-12](https://bits.nictiz.nl/browse/GBB-12): TBB inserted in the transaction.
* [GBB-22](https://bits.nictiz.nl/browse/GBB-22): The transactions for ‘Device’ and ‘DeviceUse’ are now ‘LogicalModelDevice’ and ‘LogicalModelDeviceUse’. These have now also been translated into English.