Data Definition Specification (DDS), by TeMeta. Metadata exchange model for Data Contracts and specs. Schema id: https://w3id.org/dds

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-11-02.
The schema file is from https://github.com/TeMeta/data-definition-spec/blob/ce6a2b4af465c8fd1e08ac68548460bacf1a0bb4/dds.yaml, the file at commit ce6a2b4af465c8fd1e08ac68548460bacf1a0bb4 of the default branch (the repository has no stable release tag).
The file is a remote source.

Notes:

- 73 classes, 0 slots, 23 enums; schema id https://w3id.org/dds.
- Listed in the LinkML Schema Registry as `data-definition-spec`, https://github.com/TeMeta/data-definition-spec.
- The version is the download date.

# Copyright

Licensed under the MIT License: https://opensource.org/licenses/MIT (as stated in the schema itself).

# Changes

The changes below are in `data-definition-spec.patch.yaml`, a JSON Patch applied to the file when the package is published.

- `from_schema: sdtm` of the class `Relationship` and the enums `LinkingPhraseEnum` and `PredicateTermEnum` set to `https://cdisc.org/cosmos/sdtm_v1.0#`, the namespace the schema declares as `sdtm`. `from_schema` takes a URI.

Revision 2026-12-17 of 2026-11-02: the changes from "Revision 2026-12-17" on are new in it. The rest is as 2026-11-02 was published.

Revision 2026-12-17:

- Added the class `Any` (`class_uri: linkml:Any`), the range that holds any value, for the ranges below.
- Range of `name` in `attributes` of `Labelled` changed from `string` to `Any`, so that `Standard` (`StandardName`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `string`.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the TeMeta/data-definition-spec repository, at the same commit as the schema, https://github.com/TeMeta/data-definition-spec/blob/ce6a2b4af465c8fd1e08ac68548460bacf1a0bb4/LICENSE. A source of the package, not kept in the folder.
