{% include_relative BodyStructure-Concept-nl.md %}

### Afwijking van EHDS in het implementatie-artefact
Het afsprakenmodel van deze GBB is gebaseerd op FHIR R5 BodyStructure, zodat het aansluit op BodyStructure (EU core). Dat profiel zet de FHIR R4-elementen `BodyStructure.location` en `BodyStructure.locationQualifier` op 0..0 en vervangt ze door de R5-structuur `includedStructure`. In het FHIR R4-profiel [nl-core-BodyStructure](StructureDefinition-nl-core-BodyStructure.html) wordt deze structuur daarom uitgedrukt met de cross-version-extensie `http://hl7.org/fhir/5.0/StructureDefinition/extension-BodyStructure.includedStructure` uit het package hl7.fhir.uv.xver-r5.r4.

Dit heeft de volgende gevolgen:

* De geneste structuur wijkt af van het logische model van EHDS, waarin locatie, locatieduiding en lateraliteit losse elementen zijn.
* GeïncludeerdeStructuur is 1..\*, terwijl EHDS de locatie als 0..1 definieert. Wanneer alleen een morfologie of alleen een lateraliteit bekend is, moet de structuur worden gevuld met de data-absent-reason-extensie.
* De cross-version-extensies hebben FMM 0.
* Het basismodel FHIR R5 BodyStructure wijkt bewust af van DAGIM-13, dat een FHIR R4-resource voorschrijft. Deze afwijking is voorgelegd als bespreekpunt voor de spelregels.

### Bekende problemen

* [GBB-56](https://bits.nictiz.nl/browse/GBB-56): GBB Verrichting verwijst voor de anatomische locatie nog niet naar GBB Lichaamsstructuur.
* [GBB-10](https://bits.nictiz.nl/browse/GBB-10): GBB MedischHulpmiddel legt de anatomische locatie vast via bodySite; de verwijzing naar GBB Lichaamsstructuur is nog niet ingericht.
* [GBB-258](https://bits.nictiz.nl/browse/GBB-258): De waardelijst LocationICD-O-4Codelist uit de zib AnatomischeLocatie is nog niet gekoppeld aan Structuur, omdat er voor ICD-O-4 nog geen OID beschikbaar is. Voor ICD-O is momenteel alleen ICD-O-3 gekoppeld.
* [GBB-259](https://bits.nictiz.nl/browse/GBB-259): De waardelijst voor Lateraliteit bevat nog geen waarden voor ipsilateraal en contralateraal (ten opzichte van de primaire tumor) en voor mediaanlijn en nabij de mediaanlijn. Deze zijn nodig voor de TNM-classificatie.
