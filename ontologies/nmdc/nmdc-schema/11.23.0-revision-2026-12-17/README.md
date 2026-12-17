NMDC Schema, by National Microbiome Data Collaborative. National Microbiome Data Collaborative schema for microbiome samples, studies and analyses. Schema id: https://w3id.org/nmdc/nmdc

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-10-30.
The ontology file is from https://github.com/microbiomedata/nmdc-schema/blob/v11.23.0/nmdc_schema/nmdc_materialized_patterns.yaml.
The file is the one at the release tag `v11.23.0`.
The file is a remote source.

Notes:

- The schema states `version: 0.0.0`; the version is the release's, `11.23.0`.

# Copyright

Licensed under CC0 1.0: https://creativecommons.org/publicdomain/zero/1.0/ (as stated in the LICENSE of the repository, https://github.com/microbiomedata/nmdc-schema, not in the file).

# Changes

The changes below are in `nmdc_materialized_patterns.patch.yaml`, a JSON Patch applied to the file when the package is published.

- Renamed the permissible value `%` of `UnitEnum` to `PERCENT`, with `%` as an alias.
- Added the 3 abstract slots `JGI-Metagenomics`, `MIxS Inspired`, `Sample ID`. They name sections that `slot_group` points to, which must name a slot, and the file leaves them out, so those references point to nothing.
- Added the prefixes of CURIEs the schema uses but does not declare: from the version in the index, `CO_715` (`https://cropontology.org/rdf/CO_715:`, as `nmdc/nmdc-schema/11.25` declares it), `OM` (`http://www.ontology-of-units-of-measure.org/resource/om-2/`, as `nmdc/nmdc-schema/11.25` declares it), `orcid` (`https://orcid.org/`, as `nmdc/nmdc-schema/11.25` declares it).

Revision 2026-12-17 of 11.23.0: the changes from "Revision 2026-12-17" on are new in it. The rest is as 11.23.0 was published.

Revision 2026-12-17:

- Permissible values of `UnitEnum` renamed (their `text` too), each with the original as an alias: `RAD` to `radiation_absorbed_dose` (it became the same LinkML name as `rad`); `[g]` to `standard_gravity` (it became the same LinkML name as `g`). The descriptions say what each one is.
- Added the class `Any` (`class_uri: linkml:Any`), the range that holds any value, for the ranges below.
- Range of the slot `analyte_category` changed from `string` to `Any`, so that `MassSpectrometry` (`MassSpectrometryEnum`), `NucleotideSequencing` (`NucleotideSequencingEnum`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `string`.
- Range of `has_output` in `slot_usage` of `MaterialProcessing` changed from `ProcessedSample` to `Sample`, so that `Culturing` (`OrganismSample`), `Isolation` (`OrganismSample`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `ProcessedSample`.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the microbiomedata/nmdc-schema repository at the release tag `v11.23.0`, https://github.com/microbiomedata/nmdc-schema/blob/v11.23.0/LICENSE. A source of the package, not kept in the folder.
