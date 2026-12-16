{% include_relative Condition-Concept-nl.md %}

### Afwijking van EHDS in het implementatie-artefact 
De informatiebehoefte afkomstig uit het logische model van EHDSCondition zijn verwerkt in het afsprakenmodel van deze GBB. Echter, EHDSCondition is moeilijk volledig te implementeren in FHIR. Het dataelement header.author[x] is volgens het logische model een herhalend element, maar het meest relevante resourcetype van FHIR, Condition, hanteert strengere kardinaliteit (0..1), waardoor niet aan de EHDS-richtlijnen kan worden voldaan. Voor dit probleem is een Jira-ticket aangemaakt op het [HL7 Jira bord](https://jira.hl7.org/browse/FHIR-58077) en ook [Nictiz Productarchitectuur Jira board](https://nictiz.atlassian.net/jira/browse/PAT-422).

### Bekende problemen

* [GBB-6](https://bits.nictiz.nl/browse/GBB-6): GBB-Condition:FHIR-profiel niet conform eu-profiel: element assertedDate
* [GBB-97](https://bits.nictiz.nl/browse/GBB-97): GBB-Condition:Voldoen aan DAGIM-spelregels versie 1.0.0-alpha.4
* [GBB-106](https://bits.nictiz.nl/browse/GBB-106): GBB-Condition:Waardelijsten toevoegen volgens regels en handleiding
* [GBB-134](https://bits.nictiz.nl/browse/GBB-134): GBB-Condition:Formuleren van informatie-requirements volgens DAGIM-spelregels
* [GBB-84](https://bits.nictiz.nl/browse/GBB-84): GBB-Condition:Toevoegen van EU/NL traceability
* [GBB-148](https://bits.nictiz.nl/browse/GBB-148): GBB-Condition:Ontbrekende additional bindings van FHIR EU Core profile Condition

### Release notes versie 1.0.0-alpha.2

* [GBB-52](https://bits.nictiz.nl/browse/GBB-52):

  Extensie “impose-profile“ toegevoegd in GBB profielen nl-core-Address, -AllergyIntolerance, -Location, -Organization, -Patient, -Practitioner en -PractitionerRole 

  Extensie “complies-with“ aangepast naar “impose-profile“ in GBB profielen nl-core-Condition en -Procedure
