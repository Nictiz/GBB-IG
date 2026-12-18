Concept name
: Flag


Concept description
: An alert describes a clinical or administrative fact that is brought to the attention of users of clinical systems so that they may take it into account when formulating diagnostic and therapeutic plans or when dealing with patients, usually because of a safety risk.


Purpose
: A flag to draw a healthcare professional’s attention to potential areas of concern in the care process. Such a flag goes to the heart of safe care. When carrying out examinations and treatment, these patient characteristics, which are flagged as warnings, must be taken into account.


Use case(s)
: Use of ‘alert’ is an overarching information standard: General Practice, Exchange of Laboratory Data?, Acute Care, eReferral, Access to Imaging, Mental Health Care,


Representation
: see the ‘Bronnen’ tab


Alias(es)
: alert, flag, patient characteristic, warning, rider (GP care), alarm, point for attention


Correct use
: From Flag R4: Flags are intended to remain linked to a patient record for a certain period of time. At most, they are targeted at certain types of healthcare providers or at healthcare providers within a specific system.
   From Flag R4: Examples of patient-related points for attention that may be included in flags:
   Risks to the patient: functional risk of falling, a restraining order between spouses, latex allergy.
   Need for special provisions or adaptations: hearing impairment, need for easy-to-open caps.
   Risks to healthcare providers: a dog in the home, the patient may bite, precautions for infection prevention.
   Administrative considerations: incomplete information, advance payment required due to an increased credit risk.
   
   Example 1: intolerance to aspirin due to gastrointestinal bleeding.
   Example 2: intolerance to captopril due to a cough (the patient is not allergic, but cannot tolerate the medicine due to a persistent cough).
   Example 3: the patient has a rare condition requiring specialised treatment.
   Example 4: airway warning / difficult intubation.
   Example 5: diagnoses such as malignant hyperthermia, porphyria and coagulation disorders; specialised treatments such as anticoagulants or immunosuppressants; implanted devices.
   Example 6: transplanted organs are examples of other information that must be taken into account during a healthcare encounter.
   Example 7: participation

Incorrect use
: From Flag R4: Flags are not used to convey information to a specific person or organisation, such as an abnormal laboratory result reported to the requesting clinician, or the reporting of an adverse reaction to a regulatory authority. The CommunicationRequest and Communication resources are used for this purpose.
   Flags are also not created in response to a reported or intended action, such as drug interactions or warnings about duplicate medication. The DetectedIssue resource is used for this purpose.
   
   The GBB AllergieIntolerantie resource is used to specify an allergy or intolerance.

References
: EHDSAlert, FHIR Flag R4, openEHR Precaution, Zib Alert


Sources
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
#### Base model used
Possible base models
: openEHR-EHR-EVALUATION.precaution.v1
   Original namespace: org.openehr
   Original publisher: openEHR Foundation
   Revision: 1.1.0 (published)
   
   
   FHIR R4 Flag
   Maturity level 1.0

Selected base model
: [Automatic]



: Maturity: FLAG has an FMM level of 1, which is relatively low. The Precaution archetype has been published. 
   However, maturity is not a criterion on which the choice can be based entirely. We chose the FHIR Flag resource because EU Core is based on FHIR. For openEHR, we chose Precaution because this concept provides the best coverage of the information requirement within openEHR. 
   
   Representation of the information requirement: Both models are relatively concise and contain only a limited number of data elements. Precaution adds one cluster, which is considered part of the concept. Everything contained in the ClinicalEvidence cluster, under the AdditionalDetails element, is part of Precaution. Through ClinicalEvidence, Precaution can reference other clusters. This means that the information requirement to establish relationships with other building blocks can be covered. 
   
   In FHIR, this is covered through the use of common extensions. However, these extensions have an FMM level of 1. The remaining information requirements also appear to be covered by both models, although FHIR addresses them through FMM 1 extensions. The mapping EHDSAlert → FlagPatientEUCore shows that all elements are covered, either directly or through extensions. However, date and source are not represented as elements. The extensions have an FMM level of 1. 
   
   Specificity: Both models appear to be equivalent in terms of specificity and suitable for the concept represented by our building block.
   
   Conclusion for now: PAT has not been able to examine both base models in detail. However, based on its initial assessment, there is no compelling reason to choose openEHR. The decisive factor is that Priority is an important element from an EU perspective and is available as an extension in FHIR, but not in openEHR. FHIR does not include note, whereas openEHR does. When weighing Priority against note, Priority carries greater weight.
   
   The rule that openEHR should be chosen when the models are equivalent was discussed, but it does not apply in this case. This rule was established because openEHR is often more specific, making it more future-proof. However, this does not apply to precaution, as openEHR is not more specific in this respect. The rule therefore does not apply here either.
   
   The Priority extension has a maturity level of FMM 1 in R4. Officially, it should not be used as part of the base model. However, it has maturity level FMM3 in R5 without any changes to its content and is already in use in the relevant EU Core profile in R4. We will submit a request to PAT for an exception to the architectural principle. This request has been approved, but it still needs to be submitted in writing.
