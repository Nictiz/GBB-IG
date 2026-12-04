Naam concept
: Lichaamsstructuur


Conceptbeschrijving
: Dit concept beschrijft een lichaamsstructuur en indien relevant de morfologie daarvan. Deze lichaamssstructuur wordt beschreven op basis van een (verzameling van) anatomische locatie(s) inclusief lateraliteit indien relevant. Het kan gebruikt worden om een anatomische locatie of de lichaamsstructuur te beschrijven buiten de context van een ander zorgconcept.


Doel
: Dit concept beschrijft een lichaamsstructuur, waarnaar verwezen kan worden vanuit andere zorgconcepten


Gebruiksscenario(’s)
: Dit wordt gebruikt in een persoonlijke gezondheidsomgeving, bij de uitwisseling tussen en binnen systemen van zorginstellingen en als onderdeel van het patiëntendossier. Het subbouwblok kan enkel uitgewisseld worden in de context van een gezondheidstoestand, medisch hulpmiddel gebruik, observatie en verrichting. In de toekomst waarschijnlijk ook in de context van dosage, imaging report, imaging study, service request en specimen.


Representatie
: Een instantie representeert een lichaamsstructuur. Deze lichaamsstructuur kan een verzameling van lichaamsstructuren zijn. In het geval van meerdere morfologische verschijnselen zullen er meerdere instanties aangemaakt worden. Een instantie kan gecorrigieerd worden in het geval van fouten, maar additionele gegevens kunnen niet worden toegevoegd.


Alias(sen)
: Lichaamsstructuur, morfologie, locatie, lichaamsdeel, lateraliteit, (lichaams)kant, (lichaams)zijde, plaats op/in lichaam


Juist gebruik
: Dit subbouwblok wordt gebruikt om eenduidig de lichaamsstructuur op of in het lichaam van een patiënt te beschrijven. Dit subbouwblok kan ook worden gebruikt voor het benoemen van een geamputeerd/geëxtirpeerd/geëxtraheerd lichaamsdeel of als referentiepunt voor ervaren symptomen.


Onjuist gebruik
: Niet te gebruiken om eenzelfde structuur te beschrijven wanneer de klinische bevindingen voor elke kant essentieel verschillen. In die gevallen moet elke kant worden vastgelegd met een aparte instantie van dit archetype met details die specifiek zijn voor die kant.


Bronnen
:
* [Body Structure 1.0.0](https://www.xt-ehr.eu/fhir/models/en/StructureDefinition-EHDSBodyStructure.html)
* [Anatomische Locatie 1.0.4](https://www.zibs.nl/wiki/AnatomischeLocatie-v1.0.4(2024NL))
* [BodyStructure 4.0.1](https://hl7.org/fhir/R4/bodystructure.html)
* [Anatomical Location 1.5.1](https://ckm.openehr.org/ckm/archetypes/1013.1.587)
* [BodyStructure 5.0.0](https://hl7.org/FHIR/R5/bodystructure.html)
#### Gebruikt basismodel
Mogelijke basismodellen
: FHIR R4 BodyStructure/openEHR CLUSTER.anatomical_location.v1/ FHIR R5 BodyStructure/FHIR R4 BodyStructure (EU core)


Gekozen basismodel
: FHIR R5 BodyStructure

Als basismodel is FHIR R5 BodyStructure (5.0.0) gekozen. Daarmee wijken we bewust af van DAGIM-13, dat een FHIR R4-resource voorschrijft. Doorslaggevend is dat het implementatieartefact moet conformeren aan EU core (HL7 Europe Base and Core 2.0.1). Dat profiel zet de R4-elementen location en locationQualifier op 0..0 en vervangt ze door de R5-structuur includedStructure, met eigen elementen voor structuur, lateraliteit en kwalificatie. Met R5 als basismodel gebruiken afsprakenmodel en implementatieartefact dezelfde structuur en is de mapping één-op-één; met R4 zouden de elementen waarop het bouwblok mapt in de implementatie verboden zijn. R5 dekt alle informatie-requirements, geeft lateraliteit een eigen element, zoals EHDS en de zib dat ook hebben, en is toekomstvast: de R6-ontwikkelversie houdt includedStructure aan. Het EU-core-profiel zelf valt af als basismodel, omdat het een profiel uit een regionale IG is en geen resource, en omdat het tussen releases al van structuur is gewisseld. CLUSTER.anatomical_location.v1 (openEHR) valt af omdat het alleen de locatie beschrijft en geen morfologie (DAGIM-72). De keuze heeft ook nadelen. In een R4-implementatie bestaan de R5-elementen alleen als cross-version-extensies (FMM 0, buiten DAGIM-143). De geneste structuur wijkt af van het EHDS-logisch model, dat location, locationQualifier en laterality als losse elementen heeft, en includedStructure is 1..* waar EHDS de locatie 0..1 laat; alleen morfologie of alleen lateraliteit vastleggen kan dan met data-absent-reason. BodyStructure is ook in R5 FMM 1. De afwijking van DAGIM-13 leggen we voor als bespreekpunt voor de spelregels.