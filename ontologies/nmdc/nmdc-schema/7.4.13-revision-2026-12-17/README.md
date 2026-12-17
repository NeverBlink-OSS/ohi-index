NMDC Schema, by National Microbiome Data Collaborative. National Microbiome Data Collaborative schema for microbiome samples, studies and analyses. Schema id: https://raw.githubusercontent.com/microbiomedata/nmdc-schema/main/src/schema/nmdc

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-10-30.
The ontology file is from https://github.com/microbiomedata/nmdc-schema/blob/v7.4.13/nmdc_schema/nmdc_materialized_patterns.yaml.
The file is the one at the release tag `v7.4.13`.
The file is a remote source.

Notes:

- The schema states `version: v7.4.13`; the version is the release's, `7.4.13`.

# Copyright

Licensed under CC0 1.0: https://creativecommons.org/publicdomain/zero/1.0/ (as stated in the LICENSE of the repository, https://github.com/microbiomedata/nmdc-schema, not in the file).

# Changes

The changes below are in `nmdc_materialized_patterns.patch.yaml`, a JSON Patch applied to the file when the package is published.

- Added the 5 abstract slots `EMSL`, `JGI-Metagenomics`, `JGI-Metatranscriptomics`, `MIxS Inspired`, `Sample ID`. They name sections that `slot_group` points to, which must name a slot, and the file leaves them out, so those references point to nothing.
- Removed the permissible value `''`, an empty name, of `wall_texture_enum`. A permissible value needs a name.
- Split the 3 `see_also` CURIEs that join two terms with `|` (`MIxS:experimental_factor|additional_info`, `MIxS:biomass|microbial_biomass`, `MIxS:org_nitro|tot_nitro_cont_meth`) into one CURIE per term.
- Added the prefixes of CURIEs the schema uses but does not declare: from the version in the index, `MIxS` (`https://w3id.org/mixs/`, as `nmdc/nmdc-schema/11.25` declares `MIXS`), `RO` (`http://purl.obolibrary.org/obo/RO_`, as `nmdc/nmdc-schema/11.25` declares it), `SIO` (`http://semanticscience.org/resource/SIO_`, as `nmdc/nmdc-schema/11.25` declares it), `UO` (`http://purl.obolibrary.org/obo/UO_`, as `nmdc/nmdc-schema/11.25` declares it).

Revision 2026-12-17 of 7.4.13: the changes from "Revision 2026-12-17" on are new in it. The rest is as 7.4.13 was published.

Revision 2026-12-17:

- Removed the 3 slots `has numeric value`, `has raw value`, `has unit`, and their entries in `slots` of `Biosample`. They have no description, are owned by `QuantityValue`, which uses the same names with underscores instead, and became those same names in LinkML, so they clashed.
- Added the class `Any` (`class_uri: linkml:Any`), the range that holds any value, for the ranges below.
- Range of the slot `was_associated_with` changed from `Agent` to `Any`, so that `WorkflowExecutionActivity` (`WorkflowExecutionActivity`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `Agent`.
- Range of the slot `used` changed from `string` to `Any`, so that `MetabolomicsAnalysisActivity` (`Instrument`), `MetaproteomicsAnalysisActivity` (`Instrument`), `NomAnalysisActivity` (`Instrument`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `string`.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the microbiomedata/nmdc-schema repository at the release tag `v7.4.13`, https://github.com/microbiomedata/nmdc-schema/blob/v7.4.13/LICENSE. A source of the package, not kept in the folder.
