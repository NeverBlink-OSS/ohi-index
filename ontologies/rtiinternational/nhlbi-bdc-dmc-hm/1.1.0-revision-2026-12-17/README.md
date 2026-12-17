BioData Catalyst Harmonized Model (bdchm), by RTIInternational. BioData Catalyst Harmonized Model. Schema id: https://w3id.org/nhlbidatastage/bdchm

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-11-04.
The schema file is from https://github.com/RTIInternational/NHLBI-BDC-DMC-HM/blob/v1.1.0/src/bdchm/schema/bdchm.yaml.
The file at the release tag `v1.1.0`.
The file is a remote source.

Notes:

- 49 classes, 7 slots, 41 enums; schema id https://w3id.org/nhlbidatastage/bdchm.
- The version is the release tag.

# Copyright

Licensed under the MIT License: https://opensource.org/licenses/MIT (as stated in the schema itself).

# Changes

The changes below are in `nhlbi-bdc-dmc-hm.patch.yaml`, a JSON Patch applied to the file when the package is published.

- `attributes` of 5 classes written as a map by name instead of a list of one-key maps.
- `include` of the enum `HistoricalStatusEnum` written as a list holding its one anonymous enum (`permissible_values: HISTORICAL`). `include` takes a list of enum expressions.

Revision 2026-12-17 of 1.1.0: the changes from "Revision 2026-12-17" on are new in it. The rest is as 1.1.0 was published.

Revision 2026-12-17:

- Added the class `Any` (`class_uri: linkml:Any`), the range that holds any value, for the ranges below.
- Range of the slot `value` changed from `string` to `Any`, so that `QuestionnaireResponseValueBoolean` (`boolean`), `QuestionnaireResponseValueDecimal` (`decimal`), `QuestionnaireResponseValueInteger` (`integer`), `QuestionnaireResponseValueTimePoint` (`TimePoint`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `string`.
- Range of `observation_type` in `attributes` of `Observation` changed from `BaseObservationTypeEnum` to `Any`, so that `MeasurementObservation` (`MeasurementObservationTypeEnum`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `BaseObservationTypeEnum`.
- Range of `category` in `attributes` of `ObservationSet` changed from `string` to `Any`, so that `SdohObservationSet` (`GravityDomainEnum`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `string`.
- Range of `category` in `attributes` of `Observation` changed from `string` to `Any`, so that `SdohObservation` (`GravityDomainEnum`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `string`.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the RTIInternational/NHLBI-BDC-DMC-HM repository, at the same tag as the schema, https://github.com/RTIInternational/NHLBI-BDC-DMC-HM/blob/v1.1.0/LICENSE. A source of the package, not kept in the folder.
