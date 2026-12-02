### Reading guide

This profile is the implementation artifact of the GBB [BodyStructure](BodyStructure.html). Other resources reference it when a single code for the anatomical location is not sufficient.

FHIR R4 does not have the R5 element `BodyStructure.includedStructure`. In line with BodyStructure (EU core), it is represented using the cross-version extension `extension:includedStructure`. Do not use `BodyStructure.location` and `BodyStructure.locationQualifier`.

#### Populating

* Add one `extension:includedStructure` per anatomical location, always containing `extension:structure`.
* Record laterality (`extension:laterality`) and location qualifiers (`extension:qualifier`) within the same `extension:includedStructure` as the structure they belong to.
* Morphology (`morphology`), description (`description`) and patient (`patient`) apply to the body structure as a whole.
* If the location is unknown, populate `extension:structure` with the [data-absent-reason extension](http://hl7.org/fhir/R4/extension-data-absent-reason.html).

See the [example nl-core-BodyStructure-01](BodyStructure-nl-core-BodyStructure-01.html): a blister at two locations, each with laterality and a location qualifier.

#### Referencing

In FHIR R4, `bodySite` is a CodeableConcept. As in EU core, reference a BodyStructure using the extension [`http://hl7.org/fhir/StructureDefinition/bodySite`](http://hl7.org/fhir/R4/extension-bodysite.html):

```xml
<bodySite>
  <extension url="http://hl7.org/fhir/StructureDefinition/bodySite">
    <valueReference>
      <reference value="BodyStructure/nl-core-BodyStructure-01"/>
    </valueReference>
  </extension>
</bodySite>
```
