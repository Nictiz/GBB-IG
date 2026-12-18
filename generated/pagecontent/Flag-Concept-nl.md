Naam concept
: Vlag


Conceptbeschrijving
: Een alert beschrijft een klinisch of administratief feit dat onder de aandacht van de gebruikers van de klinische systemen wordt gebracht, om er bij het vormen van diagnostisch en therapeutisch beleid of bij de omgang met de patiënt rekening mee te houden, meestal wegens een veiligheidsrisico.


Doel
: Een markering om een zorgverlener te wijzen op mogelijke aandachtspunten in het zorgproces. Zo'n markering raakt de kern van veilige zorg. In de uitvoering van onderzoek en behandeling moet rekening worden gehouden met deze, als waarschuwing gemarkeerde, patiëntkenmerken.


Gebruiksscenario(’s)
: Gebruik van alert is informatiestandaard overkoepelend, Huisartsenzorg, Uitwisseling Laboratoriumgegevens?, Acute zorg, eOverdracht, Beeldbeschikbaarheid, GGZ,


Representatie
: Registreer één of meer instantiaties per patient in het dossier; updates kunnen worden vastgelegd als wijzigingen van de instantiatie.


Alias(sen)
: alert, vlag, patientkenmerk, waarschuwing, ruiter (huisartsenzorg), alarm, aandachtspunt


Juist gebruik
: Uit Flag R4: Vlaggen (flags) zijn bedoeld om gedurende enige tijd aan een patiëntendossier gekoppeld te blijven. Ze zijn hoogstens gericht op bepaalde typen zorgverleners of op zorgverleners binnen een specifiek systeem.
   Uit Flag R4: Voorbeelden van patiëntgerelateerde aandachtspunten die in vlaggen kunnen worden opgenomen:
   Risico’s voor de patiënt: functioneel valrisico, een contactverbod tussen echtgenoten, latexallergie.
   Behoefte aan bijzondere voorzieningen of aanpassingen: slechthorendheid, behoefte aan gemakkelijk te openen doppen.
   Risico’s voor zorgverleners: een hond in huis, de patiënt kan bijten, voorzorgsmaatregelen voor infectiepreventie.
   Administratieve aandachtspunten: onvolledige informatie, vooruitbetaling vereist vanwege een verhoogd kredietrisico.?
   
   Voorbeeld 1: intolerantie voor aspirine vanwege een maag-darmbloeding.
   Voorbeeld 2: intolerantie voor captopril vanwege hoest (de patiënt is niet allergisch, maar verdraagt het middel niet vanwege aanhoudende hoest).
   Voorbeeld 3: de patiënt heeft een zeldzame aandoening waarvoor een bijzondere behandeling nodig is.
   Voorbeeld 4: luchtwegwaarschuwing / moeilijke intubatie.
   Voorbeeld 5: diagnoses zoals maligne hyperthermie, porfyrie en stollingsstoornissen; bijzondere behandelingen zoals antistollingsmiddelen of immunosuppressiva; geïmplanteerde hulpmiddelen.
   Voorbeeld 6: getransplanteerde organen zijn voorbeelden van andere informatie waarmee tijdens een zorgcontact rekening moet worden gehouden.
   Voorbeeld 7: deelname aan een klinische studie waarmee tijdens een zorgcontact rekening moet worden gehouden.

Onjuist gebruik
: Uit Flag R4: Vlaggen (flags) worden niet gebruikt om informatie over te brengen aan een specifieke persoon of organisatie, zoals een afwijkende laboratoriumuitslag die aan de aanvragende behandelaar wordt gemeld, of het melden van een bijwerking aan een toezichthoudende instantie. Hiervoor worden de resources CommunicationRequest en Communication gebruikt.
   Vlaggen worden ook niet aangemaakt naar aanleiding van een gemelde of voorgenomen handeling, zoals geneesmiddelinteracties of waarschuwingen voor dubbele medicamenteuze behandeling. Hiervoor wordt DetectedIssue gebruikt.
   
   Voor het specificeren van een allergie / intollerantie wordt GBB AllergieIntolerantie gebruikt

Referenties
: EHDSAlert, FHIR Flag R4, openEHR Precaution, Zib Alert


Bronnen
:
* [EHDS Alert EHDS Logical Information Models
1.0.0 - release](https://www.xt-ehr.eu/fhir/models/en/StructureDefinition-EHDSAlert.html)
* [Patient summary model EHDS Logical Information Models
1.0.0 - release](https://www.xt-ehr.eu/fhir/models/en/StructureDefinition-EHDSPatientSummary.html)
* [FHIR R4 Flag v4.0.1](https://hl7.org/fhir/R4/flag.html)
* [openEHR-EHR-EVALUATION.precaution v1](https://ckm.openehr.org/ckm/archetypes/1013.1.2593)
* [Resource Profile: Flag: Patient (EU core) HL7 Europe Base and Core FHIR IG
2.0.1 - trial-use 150](https://hl7.eu/fhir/base/StructureDefinition-flag-patient-eu-core.html)
* [Informatiestandaard BgZ-MSZ 2017 v2.0.2 2017 v2.0.2](https://decor.nictiz.nl/ad/#/bgz2017-/datasets/dataset/2.16.840.1.113883.2.4.3.11.60.42.1.2/2024-03-19T12:04:40/concept/2.16.840.1.113883.2.4.3.11.60.42.2.341/2024-04-09T15:55:56

Transactie is Sturen: https://decor.nictiz.nl/ad/#/bgz2017-/scenarios/scenarios/2.16.840.1.113883.2.4.3.11.60.42.4.42/2024-03-27T16:57:34/concepts/2.16.840.1.113883.2.4.3.11.60.42.2.297/2024-03-27T18:08:46)
* [Informatiestandaard Acute zorg v2.2.0 - Usecase MKA, AMB of SEH vraagt Spoedsamenvatting op bij HA v2.2.0]("Dataset: https://decor.nictiz.nl/ad/#/acutezorg-/datasets/dataset/2.16.840.1.113883.2.4.3.11.60.55.1.1/2012-09-26T00:00:00/concept/2.16.840.1.113883.2.4.3.11.60.55.2.1261/2016-08-12T13:21:03


Scenario: https://decor.nictiz.nl/ad/#/acutezorg-/scenarios/scenarios/2.16.840.1.113883.2.4.3.11.60.55.3.12/2019-10-23T10:20:23"

Transactie Beschikbaarstellen Alerts: https://decor.nictiz.nl/ad/#/acutezorg-/scenarios/scenarios/2.16.840.1.113883.2.4.3.11.60.55.4.80/2018-04-13T00:00:00)
* [Informatiestandaard eOverdracht versie 4.2 4.2](Transactie  4.2: https://decor.nictiz.nl/pub/eoverdracht/e-overdracht-html-20260810T104909/tr-2.16.840.1.113883.2.4.3.11.60.30.4.80-2024-04-02T000000.html

Dataset is ook die voor de 4.0: https://decor.nictiz.nl/ad/#/e-overdracht-/datasets/dataset/2.16.840.1.113883.2.4.3.11.60.30.1.4/2021-01-26T00:00:00/concept/2.16.840.1.113883.2.4.3.11.60.30.22.4.393/2021-01-26T00:00:00)
* [Zib Alert 2017 2017 V3.2](https://www.zibs.nl/wiki/Alert-v3.2(2017NL))
* [Zib Alert 2020 2020 V4.1](https://www.zibs.nl/wiki/Alert-v4.1(2020NL))
* [Zib Alert 2024 2024 V5.0](https://www.zibs.nl/wiki/Alert-v5.0(2024NL))
* [Zib Alert 2026 2026 V5.0](https://www.zibs.nl/wiki/Alert-v5.0(2026-1NL))
* [Zib MedicatieContraIndicatie 2020 2020 V1.0](https://www.zibs.nl/wiki/MedicatieContraIndicatie-v1.0(2020NL))
* [Informatiestandaard CiO v2.0.0-beta.3](https://decor.nictiz.nl/pub/cio/cio-html-20240930T195718/tr-2.16.840.1.113883.2.4.3.11.60.26.4.18-2020-06-22T101830.html)
* [Informatiebehoefte GBB allergieintolerantie ](https://nictiznl.sharepoint.com/:x:/r/sites/Zib-transitiecommunity/_layouts/15/Doc.aspx?sourcedoc=%7B28B85850-5115-4ACE-8293-770B27E07F84%7D&file=Informatiebehoefte%20en%20toelichting%20basismodel%20-%20AllergieIntolerantie.xlsx&action=default&mobileredirect=true)
* [Zib Bewakingsbesluit 2024 v1.1](https://www.zibs.nl/wiki/BewakingBesluit-v1.1(2024NL))
#### Gebruikt basismodel
Mogelijke basismodellen
: openEHR-EHR-EVALUATION.precaution.v1
   Original namespace: org.openehr
   Original publisher: openEHR Foundation
   Revision: 1.1.0 (published)
   
   
   FHIR R4 Flag
   Maturity level 1.0

Gekozen basismodel
: 

Volwassenheid: FLAG is FMM 1. Dit is best laag.

Precaution is gepubliceerd.
De volwassenheid is geen criteria waarop de keus volledig gebaseerd kan worden.

We kozen voor FHIR Flag omdat EU Core daarop gebaseerd is. We kozen bij openEHR voor precaution omdat die concept het beste dekt van openEHR.
Representatie informatiebehoefte: Beide modellen zijn best beknopt. Niet heel veel dataelementen.
Precaution heeft 1 cluster toegevoegd en dit telt als een onderdeel: alles wat in cluster ClinicalEvidence zit (onder element Additionaldetails) is onderdeel van Precaution.

Precaution kan references doen naar andere clusters middels die ClinicalEvidence. Hierdoor kan de informatiebehoefte om relaties te leggen naar andere bouwstenen gedekt worden. In FHIR wordt dit gedekt door het gebruik van common extensie . Echt dit is FMM 1.
De overige informatiebehoeftes lijkt ook door beide modellen gedekt te worden. Al doet FHIR dit middels FMM1 extensions.

De mapping EHDSAlert->FlagpatientEUCore laat zien dat alle elementen gedekt zijn, hetzij door extensions. 
De headers date en source is echter geen element. De extensions zijn Fmm1.
Specificiteit: beide modellen lijken gelijk aan elkaar te zijn, en  passend aan het concept van onze bouwblok.

Besluit:
FHIR lijkt beter aan te sluiten op het moment dat de maturity level 1 exntensies gebruikt kunnen worden. Als dit niet mag, dan zijn de modellen gelijk aan elkaar, en dan dient volgens de spelregels openEHR gekozen te worden.

Besproken met PAT op 16 nov:
Conclusie voor nu: PAT heeft  niet in detail kunnen kijken naar beide basismodellen, maar op basis van eerste conclusie is er niet per se de keuze voor openEHR. Doorslaggevend is dat Priority een belangrijk element is vanuit EU en die wel in een extensie in FHIR zit en niet in openEHR. In FHIR zit note niet, welke wel weer in openEHR zit. Priority vs note, dan weegt priority zwaarder. 
De spelregel om voor openEHR te kiezen indien de modellen gelijk aan elkaar zijn is besproken maar niet van toepassing. DIe regel is opgezet omdat openEHR vaak specifieker is en daarmee het model toekomstgerichter is. Echter gaat dit niet op voor precaution: die is niet specifieker. De spelregel gaat hier dus ook niet op.
Extensie priority is maturity level FMM 1. Officieel zou deze niet gebruikt mogen worden als onderdeel van het basismodel. We gaan een verzoek indienen bij PAT om hiervoor af te mogen wijken van de architectuurprincipe. Dit verzoek is goedgekeurd maar moet nog wel schriftelijk ingediend worden.