NMDC Schema, by National Microbiome Data Collaborative. National Microbiome Data Collaborative schema for microbiome samples, studies and analyses. Schema id: https://w3id.org/nmdc/nmdc

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-10-30.
The ontology file is from https://github.com/microbiomedata/nmdc-schema/blob/v11.5.1/nmdc_schema/nmdc_materialized_patterns.yaml.
The file is the one at the release tag `v11.5.1`.
The file is a remote source.

Notes:

- The schema states `version: 0.0.0`; the version is the release's, `11.5.1`.

# Copyright

Licensed under CC0 1.0: https://creativecommons.org/publicdomain/zero/1.0/ (as stated in the LICENSE of the repository, https://github.com/microbiomedata/nmdc-schema, not in the file).

# Changes

The changes below are in `nmdc_materialized_patterns.patch.yaml`, a JSON Patch applied to the file when the package is published.

- Added the 5 abstract slots `EMSL`, `JGI-Metagenomics`, `JGI-Metatranscriptomics`, `MIxS Inspired`, `Sample ID`. They name sections that `slot_group` points to, which must name a slot, and the file leaves them out, so those references point to nothing.
- Removed the permissible value `''`, an empty name, of `wall_texture_enum`. A permissible value needs a name.
- Wrote the 12 `structured_aliases` given as a map by their `literal_form` as a list.
- Added the prefixes of CURIEs the schema uses but does not declare: from the version in the index, `GENEPIO` (`http://purl.obolibrary.org/obo/GENEPIO_`, as `nmdc/nmdc-schema/11.25` declares it), `MIxS` (`https://w3id.org/mixs/`, as `nmdc/nmdc-schema/11.25` declares `MIXS`), `OMIT` (`http://purl.obolibrary.org/obo/OMIT_`, as `nmdc/nmdc-schema/11.25` declares it), `edam.format` (`http://edamontology.org/format_`, as `nmdc/nmdc-schema/11.25` declares it).

Revision 2026-12-17 of 11.5.1: the changes from "Revision 2026-12-17" on are new in it. The rest is as 11.5.1 was published.

Revision 2026-12-17:

- Added the class `Any` (`class_uri: linkml:Any`), the range that holds any value, for the ranges below.
- Range of the slot `analyte_category` changed from `string` to `Any`, so that `MassSpectrometry` (`MassSpectrometryEnum`), `NucleotideSequencing` (`NucleotideSequencingEnum`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `string`.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the microbiomedata/nmdc-schema repository at the release tag `v11.5.1`, https://github.com/microbiomedata/nmdc-schema/blob/v11.5.1/LICENSE. A source of the package, not kept in the folder.
