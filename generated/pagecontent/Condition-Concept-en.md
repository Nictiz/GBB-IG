Concept name
: Condition


Concept description
: The purpose of this concept is to unambiguously record and exchange a patient’s clinically relevant diagnosis, disorder, health condition, or other concern requiring care. This supports further investigation, treatment, monitoring, and transfer of care, including in cases involving a health condition that is not considered adverse, such as pregnancy, or a condition resulting from a previous procedure.


Purpose
: It can be used to record information about a disease or disorder identified through clinical reasoning based on pathological and pathophysiological findings (diagnosis); health problems or situations that a healthcare professional considers harmful or potentially harmful and that require further investigation and treatment (problem); or other health problems or situations that may require ongoing monitoring and/or treatment (health problem/concern).


Use case(s)
: The ‘Condition’ resource can be used to record a particular health condition of a patient that is not generally considered a negative outcome, such as pregnancy. The ‘Condition’ resource can also be used to record a disorder or state following a procedure, such as ‘below-knee amputee’ status following an amputation procedure.
   
   Emergency Care Summary 2.2.0: when documenting episodes and problems
   BgZ-MSZ: for complaints and diagnoses
   eOverdracht: problems
   Primary care: problems/episodes
   Medication Process: to indicate why a particular medication is prescribed or administered

Representation
: An instance describes one clinically relevant condition in a patient. Changes in status or diagnostic certainty are updated within the same record; a new instance is created for a different condition or a separate episode. Resolved or refuted conditions remain available as part of the patient’s history.


Alias(es)
: Episode, diagnosis, disorder, problem, complaint (if it is not part of the disorder), functional impairment, complication, symptom (if it is not part of the disorder, i.e. only if it constitutes an independently clinically relevant problem, rather than an isolated or short-lived symptom).


Correct use
: The concept is intended to record a clinically relevant disorder, diagnosis, problem, health condition, risk, or concern requiring assessment, treatment, or monitoring.


Incorrect use
: The concept is not intended for individual measurements, findings, or short-lived symptoms, or for symptoms that contribute to establishing a diagnosis or identifying a health condition; use Observation for these. Nor is it intended to record the procedure itself; use Procedure for that purpose. For allergies and intolerances that should trigger clinical decision support, AllergyIntolerance is the appropriate concept. A lasting state following a procedure may, however, be recorded as a condition.


Derived from
: -


Sources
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
#### Base model used
Possible base models
: FHIR Condition Maturity Level: 3 & openEHR Problem/Diagnosis;latest revision / latest published  53 [1.7.4]


Selected base model
: FHIR

