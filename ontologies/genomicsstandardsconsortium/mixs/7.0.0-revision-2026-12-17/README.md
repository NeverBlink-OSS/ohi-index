mixs, by GenomicsStandardsConsortium. Minimum Information about any (X) Sequence” (MIxS) specification. Schema id: https://w3id.org/mixs

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-11-04.
The schema file is from https://github.com/GenomicsStandardsConsortium/mixs/blob/v7.0.0/src/mixs/schema/mixs.yaml.
The file at the release tag `v7.0.0`.
The file is a remote source.

Notes:

- 347 classes, 1,178 slots, 144 enums; schema id https://w3id.org/mixs.
- The version is the release tag.

# Copyright

Licensed under CC0 1.0: https://creativecommons.org/publicdomain/zero/1.0/ (as stated in the LICENSE of the repository at the release tag, not in the schema).

# Changes

The changes below are in `mixs.patch.yaml`, a JSON Patch applied to the file when the package is published.

- Added the 5 abstract slots `Data analysis`, `Environment`, `Investigation`, `Nucleic acid source`, `Sequencing`. They name sections that `slot_group` points to, which must name a slot, and the file leaves them out, so those references point to nothing.

Revision 2026-12-17 of 7.0.0: the changes from "Revision 2026-12-17" on are new in it. The rest is as 7.0.0 was published.

Revision 2026-12-17:

- Permissible values `ssRNA (+)` and `ssRNA (-)` of `ViralGenomeTypeEnum` renamed to `ssRNA_positive_sense` and `ssRNA_negative_sense`, each with the original as an alias. Both became `ss_rna` as LinkML names, the same as `ssRNA`, so they clashed.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the GenomicsStandardsConsortium/mixs repository, at the same tag as the schema, https://github.com/GenomicsStandardsConsortium/mixs/blob/v7.0.0/LICENSE. A source of the package, not kept in the folder.
