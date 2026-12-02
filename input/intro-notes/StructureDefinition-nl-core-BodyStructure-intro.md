### Leeswijzer

Dit profiel is het implementatie-artefact van de GBB [Lichaamsstructuur](BodyStructure.html). Andere resources verwijzen ernaar wanneer een losse code voor de anatomische locatie niet volstaat.

FHIR R4 kent `BodyStructure.includedStructure` uit R5 niet. In lijn met BodyStructure (EU core) wordt dit vastgelegd met de cross-version-extensie `extension:includedStructure`. Gebruik `BodyStructure.location` en `BodyStructure.locationQualifier` niet.

#### Vullen

* Neem per anatomische locatie één `extension:includedStructure` op, met daarin altijd `extension:structure`.
* Leg lateraliteit (`extension:laterality`) en locatieduiding (`extension:qualifier`) vast binnen dezelfde `extension:includedStructure` als de structuur waar ze bij horen.
* Morfologie (`morphology`), omschrijving (`description`) en patiënt (`patient`) gelden voor de lichaamsstructuur als geheel.
* Is de locatie onbekend, vul `extension:structure` dan met de [data-absent-reason-extensie](http://hl7.org/fhir/R4/extension-data-absent-reason.html).

Zie het [voorbeeld nl-core-BodyStructure-01](BodyStructure-nl-core-BodyStructure-01.html): een blaar op twee locaties, elk met lateraliteit en locatieduiding.

#### Verwijzen

`bodySite` is in FHIR R4 een CodeableConcept. Verwijs daarom, net als EU core, met de extensie [`http://hl7.org/fhir/StructureDefinition/bodySite`](http://hl7.org/fhir/R4/extension-bodysite.html):

```xml
<bodySite>
  <extension url="http://hl7.org/fhir/StructureDefinition/bodySite">
    <valueReference>
      <reference value="BodyStructure/nl-core-BodyStructure-01"/>
    </valueReference>
  </extension>
</bodySite>
```
