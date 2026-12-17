BioData Catalyst Harmonized Model (bdchm), by RTIInternational. BioData Catalyst Harmonized Model. Schema id: https://w3id.org/bdchm

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-11-02.
The schema file is from https://github.com/RTIInternational/NHLBI-BDC-DMC-HM/blob/v1.4.0/src/bdchm/schema/bdchm.yaml, the file at the release tag `v1.4.0`.
The file is a remote source.

Notes:

- 54 classes, 7 slots, 52 enums; schema id https://w3id.org/bdchm.
- Listed in the LinkML Schema Registry as `NHLBI-BDC-DMC-HM`, https://github.com/RTIInternational/NHLBI-BDC-DMC-HM.

# Copyright

Licensed under the MIT License: https://opensource.org/licenses/MIT (as stated in the schema itself).

# Changes

The changes below are in `nhlbi-bdc-dmc-hm.patch.yaml`, a JSON Patch applied to the file when the package is published.

Revision 2026-12-17 of 1.4.0: the changes from "Revision 2026-12-17" on are new in it. The rest is as 1.4.0 was published.

Revision 2026-12-17:

- Added the class `Any` (`class_uri: linkml:Any`), the range that holds any value, for the ranges below.
- Range of the slot `value` changed from `string` to `Any`, so that `QuestionnaireResponseValueBoolean` (`boolean`), `QuestionnaireResponseValueDecimal` (`decimal`), `QuestionnaireResponseValueInteger` (`integer`), `QuestionnaireResponseValueTimePoint` (`TimePoint`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `string`.
- Range of `observation_type` in `attributes` of `Observation` changed from `BaseEnum` to `Any`, so that `MeasurementObservation` (`MeasurementObservationTypeEnum`), `SdohObservation` (`SdohEnum`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `BaseEnum`.
- Range of `category` in `attributes` of `ObservationSet` changed from `string` to `Any`, so that `SdohObservationSet` (`GravityDomainEnum`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `string`.
- Range of `category` in `attributes` of `Observation` changed from `string` to `Any`, so that `SdohObservation` (`GravityDomainEnum`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `string`.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the RTIInternational/NHLBI-BDC-DMC-HM repository, at the same tag as the schema, https://github.com/RTIInternational/NHLBI-BDC-DMC-HM/blob/v1.4.0/LICENSE. A source of the package, not kept in the folder.
