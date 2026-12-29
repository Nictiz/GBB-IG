{% include_relative DeviceUseStatement-Concept-nl.md %}

### Bekende problemen

* [GBB-153](https://bits.nictiz.nl/browse/GBB-153): Auteur kan niet gemapt worden op het basismodel. Onderzocht moet worden of generieke metadata of Provenance hiervoor gebruikt kan worden.
* [GBB-154](https://bits.nictiz.nl/browse/GBB-154): De zorgverlener die betrokken is bij de indicatiestelling kan niet gemapt worden op een basismodel. Moet worden besproken in het proeftuin.
* [GBB-155](https://bits.nictiz.nl/browse/GBB-155): De zorgaanbieder waar het gebruik van het hulpmiddel geïniteerd werd of waar het hulpmiddel geimplanteerd werd kan niet gemapt worden op het basismodel. Moet worden besproken in het proeftuin.
* [GBB-256](https://nictiz.atlassian.net/jira/browse/GBB-256): Momenteel is er geen waardelijst in de informatierequirements die toegevoegd kan worden aan het element RedenCode. Wachten op EU ontwikkelingen.
* [GBB-260](https://nictiz.atlassian.net/jira/browse/GBB-260): Verwijzing naar GBB Observation als reden voor gebruik is momenteel niet mogelijk vanwege ontbrekende GBB.
* [GBB-261](https://nictiz.atlassian.net/jira/browse/GBB-261): Verwijzing naar GBB Verrichting als reden voor gebruik is niet mogelijk in het basismodel

### Release notes versie 1.0.0-alpha.3

* [GBB-10](https://bits.nictiz.nl/browse/GBB-10): Toegevoegd een optie om anatomische locatie vast te stellen met gebruik van een verwijzing naar GBB BodyStructure in het logische model en naar nl core BodyStructure in het FHIR profiel.
* [GBB-11](https://bits.nictiz.nl/browse/GBB-11): Verwijzing naar GBB Condition toegevoegd aan het element RedenReferentie[x] in het logisch model en het bijbehorende FHIR profiel aan het element ReasonReference[x] als mogelijk targetProfile.
* [GBB-87](https://nictiz.atlassian.net/jira/browse/GBB-87): Informatie-requirements zijn nu gelabeled met een herkomst sleutel (NL of EU).
* [GBB-101](https://nictiz.atlassian.net/jira/browse/GBB-101): GBB MedischHulpmiddelGebruik voldoet aan de DAGIM-spelregel versie 1.0.0-alpha.4.
* [GBB-115](https://nictiz.atlassian.net/jira/browse/GBB-115): Informatie-requirement 33 (alle talen) is toegevoegd en additional binding voor all-languages waardelijst aan het afsprakenmodel en het FHIR profiel.
* [GBB-151](https://bits.nictiz.nl/browse/GBB-151): Taal is toegevoegd aan het logische model en gemapt op element DeviceUseStatement.language in het FHIR profiel.
* [GBB-156](https://bits.nictiz.nl/browse/GBB-156): RelatedPerson toegevoegd als verwijzing aan het element Bron[x] in het logisch model.

### Release notes versie 1.0.0-alpha.2

* [GBB-9](https://bits.nictiz.nl/browse/GBB-9): DeviceUseStatement.timing[x] beperkt tot datatype Period, zodat begin- en einddatum correct kunnen worden vastgelegd. Bestaande mapping en obligations behouden.
* [GBB-12](https://bits.nictiz.nl/browse/GBB-12): Transactiebouwblokken toegevoegd in de transactie.
* [GBB-22](https://bits.nictiz.nl/browse/GBB-22): De transacties voor Device en DeviceUse zijn nu “LogischModelDevice” en “LogischModelDeviceUse”. Deze zijn nu ook vertaald in het engels.
