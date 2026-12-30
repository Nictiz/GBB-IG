{% include_relative Condition-Concept-nl.md %}

### Afwijking van EHDS in het implementatie-artefact 
De informatiebehoefte afkomstig uit het logische model van EHDSCondition zijn verwerkt in het afsprakenmodel van deze GBB. Echter, EHDSCondition is moeilijk volledig te implementeren in FHIR. Het dataelement header.author[x] is volgens het logische model een herhalend element, maar het meest relevante resourcetype van FHIR, Condition, hanteert strengere kardinaliteit (0..1), waardoor niet aan de EHDS-richtlijnen kan worden voldaan. Voor dit probleem is een Jira-ticket aangemaakt op het [HL7 Jira bord](https://jira.hl7.org/browse/FHIR-58077) en ook [Nictiz Productarchitectuur Jira bord](https://bits.nictiz.nl/browse/PAT-422).

### Bekende problemen

* [GBB-106](https://bits.nictiz.nl/browse/GBB-106): Waardelijsten toevoegen volgens regels en handleiding. Nog in ontwikkeling.
* [GBB-214](https://bits.nictiz.nl/browse/GBB-214): Momenteel Organisatie en MedischHulpmiddel kunnen niet auteur zijn. Wachten op wijzigingen in de Europese specs (https://jira.hl7.org/browse/FHIR-59876).

### Release notes versie 1.0.0-alpha.3

* [GBB-6](https://bits.nictiz.nl/browse/GBB-6): Het element assertedDate is toegevoegd aan het afsprakenmodel en het FHIR profiel
* [GBB-84](https://bits.nictiz.nl/browse/GBB-84): Elke informatierequirement bevat een herkomst (EU of NL) in identificatiesleutel
* [GBB-97](https://bits.nictiz.nl/browse/GBB-97): Deze GBB voldoet aan alle DAGIM-spelregels versie 1.0.0-alpha.4
* [GBB-134](https://bits.nictiz.nl/browse/GBB-134): Informatie-requirements zijn geformuleerd volgens de huidige versie van de spelregels
* [GBB-148](https://bits.nictiz.nl/browse/GBB-148): Informatie-requirement toegevoegd om te specificeren te maximaal waardelijst voor het gebruik van talen; vervolgens additional binding toegevoegd in het afsprakenmodel aan het element Taal en elementdefinition-maxvalueset extensie toegevoegd aan Condition.language binding in het FHIR profiel (volgens EU Core profiel).
* [GBB-203](https://bits.nictiz.nl/browse/GBB-203): compliesWithProfile extensie is toegevoegd ipv imposeProfile extensie
* [GBB-204](https://bits.nictiz.nl/browse/GBB-204): ClinicalStatus is optioneel gemaakt in het logische model, dus komt overeen met het FHIR-profiel
* [GBB-215](https://bits.nictiz.nl/browse/GBB-215): Mappings aangepast ivm wijzigingen in informatiebehoefte excel sheet
* [GBB-231](https://bits.nictiz.nl/browse/GBB-231): StructureDefinition.description toegevoegd in het FHIR-profiel

### Release notes versie 1.0.0-alpha.2

* [GBB-52](https://bits.nictiz.nl/browse/GBB-52):

  Extensie “impose-profile“ toegevoegd in GBB profielen nl-core-Address, -AllergyIntolerance, -Location, -Organization, -Patient, -Practitioner en -PractitionerRole 

  Extensie “complies-with“ aangepast naar “impose-profile“ in GBB profielen nl-core-Condition en -Procedure
