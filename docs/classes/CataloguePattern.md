![Draft for review only](https://isotc204.org/assets/img/draft_for_review.svg)

# METR Catalogue Pattern

This pattern describes concepts related to managing a catalogue of electronic traffic regulations (METR).

This pattern imports the following files:

- [https://w3id.org/itsdata/communications/v1/](https://w3id.org/itsdata/communications/v1/)
- [https://w3id.org/itsdata/location/v1/](https://w3id.org/itsdata/location/v1/)
- [https://w3id.org/itsdata/metr/v1/CorePattern](https://w3id.org/itsdata/metr/v1/CorePattern)
- [https://w3id.org/itsdata/regulation/v1/](https://w3id.org/itsdata/regulation/v1/)
- [https://w3id.org/itsdata/vehicle/v1/](https://w3id.org/itsdata/vehicle/v1/)

This pattern consists of the following classes:

- [Catalogue](Catalogue.md)
- [Metr Covered Area](MetrCoveredArea.md)
- [Metr Supported Regulation Category](MetrSupportedRegulationCategory.md)

This module defines the following properties:

- [availableRegulationCategory](../properties/availableRegulationCategory.md)
- [cyberLocation](../properties/cyberLocation.md)
- [subjectArea](../properties/subjectArea.md)
- [supportedEmergentRegulationCategory](../properties/supportedEmergentRegulationCategory.md)
- [supportedPreAnnouncedRegulationCategory](../properties/supportedPreAnnouncedRegulationCategory.md)
- [supportedVehicleCategory](../properties/supportedVehicleCategory.md)
- [usesRegulationCategoryCodeList](../properties/usesRegulationCategoryCodeList.md)


The formal definition of this pattern is available in TURTLE Syntax in two files, the [core semantics](../CataloguePattern.ttl) and the SHACL [restrictions](../CatalogueSHACL.ttl).
