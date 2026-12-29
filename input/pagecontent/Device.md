{% include_relative Device-Concept-nl.md %}

### Bekende problemen

* [GBB-149](https://bits.nictiz.nl/browse/GBB-149): Terminologie voor Device.type nog niet vastgesteld. Afstemming van SNOMED CT, EMDN en de Europese MVC-waardelijst is nog nodig.
* [GBB-150](https://bits.nictiz.nl/browse/GBB-150): Kardinaliteit van Type wijkt af tussen EHDSDevice (0..*) en FHIR R4 Device.type (0..1). Meerdere typen zijn momenteel niet ondersteund.
* [GBB-157](https://bits.nictiz.nl/browse/GBB-157): UDI-obligation uit EHDS is binnen FHIR R4 alleen toegepast op Device.udiCarrier.deviceIdentifier. Overige UDI-elementen hebben geen SHALL:populate-verplichting.

### Release notes versie 1.0.0-alpha.2

* [GBB-5](https://bits.nictiz.nl/browse/GBB-5): Ongeldige targetProfile-verwijzingen verwijderd conform FHIR R4. Mapping naar DEVICEUSE-11.01 behouden voor traceerbaarheid; beperking rondom Procedure gedocumenteerd.
* [GBB-8](https://bits.nictiz.nl/browse/GBB-8):
  Naamgeving aangepast in art-decor om alles in lijn te brengen met het basis model.