{% include_relative Condition-Concept-en.md %}

### Deviation from EHDS in the implementation artifact
The information requirements from the EHDSCondition logical model have been incorporated into the specification model of this GBB. However, EHDSCondition is difficult to implement fully in FHIR. According to the logical model, the header.author[x] data element is repeatable, but the most relevant FHIR resource type, Condition, applies a stricter cardinality (0..1). Consequently, the EHDS guidelines cannot be met. A Jira ticket has been created for this issue on the [HL7 Jira board](https://jira.hl7.org/browse/FHIR-58077) as well as [Nictiz Productarchitectuur Jira board](https://bits.nictiz.nl/browse/PAT-422).

### Known issues

* [GBB-106](https://bits.nictiz.nl/browse/GBB-106): Add value sets according to the rules and guidelines. Still in development.
* [GBB-214](https://bits.nictiz.nl/browse/GBB-214): Currently unable to add Organization or Device as an author. Waiting on changes in the European spec (https://jira.hl7.org/browse/FHIR-59876).

### Release notes version 1.0.0-alpha.3

* [GBB-6](https://bits.nictiz.nl/browse/GBB-6): Element assertedDate is added to the logical model and the FHIR profile
* [GBB-84](https://bits.nictiz.nl/browse/GBB-84): Every information requirement contains an origin in its identification key
* [GBB-97](https://bits.nictiz.nl/browse/GBB-97): This GBB complies with all DAGIM guidelines version 1.0.0-alpha.4
* [GBB-134](https://bits.nictiz.nl/browse/GBB-134): Information requirements are formulated according to the current version of the guidelines
* [GBB-148](https://bits.nictiz.nl/browse/GBB-148): Information requirement added to specify the maximal value set for use of language; consequently additional binding added in the logical model on the element Language and elementdefinition-maxvalueset extension added on Condition.language binding in the FHIR profiel (according to the EU Core profiel)
* [GBB-203](https://bits.nictiz.nl/browse/GBB-203): compliesWithProfile extension is added to replace imposeProfile extension
* [GBB-204](https://bits.nictiz.nl/browse/GBB-204): ClinicalStatus is now optional in the logical model, hence it agrees with the FHIR profile
* [GBB-215](https://bits.nictiz.nl/browse/GBB-215): Mappings modified as a consequence of changes in requirements excel sheet
* [GBB-231](https://bits.nictiz.nl/browse/GBB-231): StructureDefinition.description added in the FHIR profile

### Release notes version 1.0.0-alpha.2

* [GBB-52](https://bits.nictiz.nl/browse/GBB-52):
  * Added extension “impose-profile“ in GBB profiles nl-core-Address, -AllergyIntolerance, -Location, -Organization, -Patient, -Practitioner, and -PractitionerRole 
  * Changed extension “complies-with“ to “impose-profile“ in GBB profiles nl-core-Condition, and -Procedure