{% include_relative Device-Concept-nl.md %}

### Bekende problemen

* [GBB-117](https://bits.nictiz.nl/browse/GBB-117): Aan Device.type moeten aanvullende waardelijsten gekoppeld worden (ProductTypeCodelijst SNOMED, ProductTypeImplantatenCodelijst SNOMED) om te voldoen aan informatie-requirement 17
* [GBB-263](https://bits.nictiz.nl/browse/GBB-263): Onduidelijk hoe verder te gaan met Device.type SNOMED waardenlijsten. Issue ligt bij PAT.

### Release notes versie 1.0.0-alpha.3

* [GBB-88](https://bits.nictiz.nl/browse/GBB-88): RequirementIds in ART-DECOR zijn aangepast in lijn met de informatierequirements excel sheet en mappings in het FHIR profiel zijn aangepast in lijn met het afsprakenmodel
* [GBB-131](https://bits.nictiz.nl/browse/GBB-131): Obligations zijn toegevoegd aan het afsprakenmodel en het FHIR profiel volgens de DAGIM spelregels.
* [GBB-147](https://bits.nictiz.nl/browse/GBB-147): Informatie-requirements voldoen aan DAGIM spelregels versie 1.0.0-alpha.4
* [GBB-149](https://bits.nictiz.nl/browse/GBB-149): Device.type heeft als mainbinding DeviceType (4.0.1) van FHIR R4 inmiddels in ART-DECOR.
* [GBB-150](https://bits.nictiz.nl/browse/GBB-150): Toegevoegd toelichting in het comment veld van Device.type.
* [GBB-157](https://bits.nictiz.nl/browse/GBB-157): Obligation op UdiDrager.MedischHulpmiddelIdentificatienummer staat op SHALL.

### Release notes versie 1.0.0-alpha.2

* [GBB-5](https://bits.nictiz.nl/browse/GBB-5): Ongeldige targetProfile-verwijzingen verwijderd conform FHIR R4. Mapping naar DEVICEUSE-11.01 behouden voor traceerbaarheid; beperking rondom Procedure gedocumenteerd.
* [GBB-8](https://bits.nictiz.nl/browse/GBB-8): Naamgeving aangepast in art-decor om alles in lijn te brengen met het basis model.