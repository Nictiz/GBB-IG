Naam concept
: Gezondheidstoestand


Conceptbeschrijving
: Een klinische aandoening, probleem, diagnose of andere gebeurtenis, situatie, kwestie of klinisch concept dat aanleiding geeft tot zorg.


Doel
: Het doel van het concept is het eenduidig vastleggen en uitwisselen van een klinisch relevante diagnose, aandoening, gezondheidstoestand of ander zorgpunt van een patiënt. Dit ondersteunt nader onderzoek, behandeling, monitoring en overdracht van zorg, ook wanneer het gaat om een niet-negatieve gezondheidstoestand, zoals zwangerschap, of om een toestand die het gevolg is van een eerdere ingreep.


Gebruiksscenario(’s)
: Het kan worden gebruikt om informatie vast te leggen over een ziekte of aandoening die is vastgesteld op basis van klinische redenering over pathologische en pathofysiologische bevindingen (diagnose); over gezondheidsproblemen of -situaties die een zorgverlener als schadelijk of potentieel schadelijk beschouwt en die nader onderzoek en behandeling vereisen (probleem); of over andere gezondheidsproblemen of -situaties die mogelijk voortdurende monitoring en/of behandeling behoeven (gezondheidsprobleem/-zorgpunt).
   De 'Condition'-resource kan worden gebruikt om een ​​bepaalde gezondheidstoestand van een patiënt vast te leggen die doorgaans niet als een negatieve uitkomst wordt beschouwd, zoals zwangerschap. De 'Condition'-resource kan ook worden gebruikt om een ​​aandoening of toestand vast te leggen die volgt op een ingreep, zoals de status van 'onderbeenamputatiepatiënt' na een amputatieprocedure.
   
   Spoedsamenvatting 2.2.0, bij het opstellen van de episodes en problemen 
   BgZ-MSZ: bij klachten en diagnoses
   eOverdracht: problemen
   Eerstelijnszorg: problemen/episode
   Medicatieproces: om te duiden waarom bepaalde medicatie wordt voorschreven / toegediend

Representatie
: Een instantiatie beschrijft één klinisch relevante conditie bij een patiënt. Veranderingen in status of zekerheid worden in dezelfde registratie bijgewerkt; voor een andere conditie of afzonderlijke episode wordt een nieuwe instantiatie gemaakt. Beëindigde of weerlegde condities blijven als historie beschikbaar.


Alias(sen)
: episode, diagnose, aandoening, probleem, klacht(als het geen onderdeel is van de aandoening), functionele beperking, complicatie, symptoom(als het geen onderdeel is van de aandoening, dus alleen als zelfstandig klinisch relevant probleem en niet voor losse of kortdurende symptomen. )


Juist gebruik
: Het concept is bedoeld voor het vastleggen van een klinisch relevante aandoening, diagnose, probleem, gezondheidstoestand, risico of zorgpunt dat beoordeling, behandeling of monitoring vereist.


Onjuist gebruik
: Het concept is niet bedoeld voor losse metingen, bevindingen of kortdurende symptomen of als de symptomen bijdragen  tot het komen van een diagnose/gezondheidstoestand; gebruik hiervoor Observation. Het is ook niet bedoeld om de uitgevoerde ingreep zelf vast te leggen; gebruik daarvoor Procedure. Voor allergieën en intoleranties die klinische beslisondersteuning moeten activeren, is AllergyIntolerance het aangewezen concept. Een blijvende toestand na een ingreep kan wel als conditie worden vastgelegd.


Waarde
: Invulling


Afgeleid van
: -


Bronnen
:
* [EHDS Logical Model EHDSCondition version 1.0.0 1.0.0](https://www.xt-ehr.eu/fhir/models/en/StructureDefinition-EHDSCondition.html)
* [FHIR R4 resource Condition v4.0.1](https://www.hl7.org/fhir/R4/condition.html)
* [openEHR archetype Problem/Diagnosis latest published  53 [1.7.4]](https://ckm.openehr.org/ckm/archetypes/1013.1.169)
* [Zib Diagnose v2.0 2024 v2.0 2024](https://www.zibs.nl/wiki/Diagnose-v2.0(2024NL))
* [Zib Probleem v4.4 2020 v4.4](https://www.zibs.nl/wiki/Probleem-v4.4(2020NL))
* [Zib Probleem V4.1 2017 V4.1 2017](https://www.zibs.nl/wiki/Probleem-v4.1(2017NL))
* [Informatiestandaard BgZ-MSZ 2.0.2 2.0.2](https://decor.nictiz.nl/pub/bgz2017/bgz2017-html-20260422T141230/tr-2.16.840.1.113883.2.4.3.11.60.42.4.42-2024-03-27T165734.html)
* [Informatiestandaard Acute Zorg 2.2.0 (Spoedsamenvatting usecase) 2.2.0](https://referentiemodel.nhg.org/
https://www.nhg.org/wp-content/uploads/2023/02/Richtlijn-Gegevensuitwisseling-acute-zorg-versie-4-2022.pdf
KEZO Overdracht Concern, 2.16.840.1.113883.2.4.3.11.60.66.10.212)
* [Informatiestandaard Jeugdgezondheidszorg ]()
* [Informatiestandaard Vaccinatie-Immunisatie ]()
* [Informatiestandaard MedMij (Zelfmetingen, eAfspraak, PDF/A, Dossierwijzigingsverzoek) ]()
* [Informatiestandaard Uitkomstgerichte Zorg ]()
* [Informatiestandaard Huisartsenzorg (eerstelijnszorg) ]()
* [Informatiestandaard Geboortezorg ]()
* [Informatiestandaard eOverdracht 4.2 beta 5](Voorblad: e-overdracht- DECOR-samenvatting (Data Elements, Codes, OID's en Rules))
* [Informatiestandaard BGLZ, BGGGZ ]()
* [Informatiestandaard Beeldbeschikbaarheid ]()
* [Informatiestandaard Labuitwisseling ]()
* [Informatiestandaard MedicatieProces ]()
* [Resource Profile: Condition (EU core) 2.1.0-ci](https://build.fhir.org/ig/hl7-eu/base/branches/__default/en/StructureDefinition-condition-eu-core.html)
* [AandoeningOfGesteldheid-v1.0(2024NL) v1.0](https://www.zibs.nl/wiki/AandoeningOfGesteldheid-v1.0(2024NL))
* [HIS-referentiemodel ](https://referentiemodel.nhg.org/inhoud/themas/publieksversie/published)
* [RegistratieGegevens-v1.1.2(2024NL) v1.1.2](https://www.zibs.nl/wiki/RegistratieGegevens-v1.1.2(2024NL)?utm_source=chatgpt.com)
#### Gebruikt basismodel
Mogelijke basismodellen
: FHIR Condition Maturity Level: 3 & openEHR Problem/Diagnosis;latest revision / latest published  53 [1.7.4]


Gekozen basismodel
: FHIR

Na analyse blijkt FHIR beste keus, want: 
- categorie: bij openEHR zijn de keuzes voor categorie niet overeenkomend met de categorieen van de LIM -> maar hoeft niet persé een deal-breaker te zijn
- diagnosisAssertionStatus waardelijst komt niet precies overeen bij openEHR(mist differential en entered-in-error), wel volledige mapping met FHIR
- stage komt niet precies overeen in openEHR, namelijk via extensie / uitbreiding van archetype Specific Details (cluster?), wel in FHIR
- nadereSpecificatieProbleemNaam heeft in ZIBFHIR-145 een mapping gekregen op FHIR, maar is duidelijker in openEHR gemodelleerd als "variant" (echter variant is specifieker, dan LIMS/ZIB wil duiden )
- specialistcontact: in openEHR is het onduidelijk, mogelijk other participants mits je aan kan geven dat het een voorkeurscontactpersoon is. in FHIR ook niet ideaal, namelijk note.text of via careteam.reason