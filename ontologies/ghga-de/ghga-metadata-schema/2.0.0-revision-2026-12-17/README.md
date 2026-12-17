ghga-metadata-schema, by ghga-de. Metadata schema for the German Human Genome-Phenome Archive (GHGA). Schema id: https://w3id.org/GHGA-Submission-Metadata-Schema

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-11-04.
The schema file is from https://github.com/ghga-de/ghga-metadata-schema/blob/2.0.0/src/schema/submission.yaml.
The file at the release tag `2.0.0`.
The file is a remote source.

Notes:

- 22 classes, 104 slots, 28 enums; schema id https://w3id.org/GHGA-Submission-Metadata-Schema.
- The version is the release tag.

# Copyright

Licensed under the Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0 (as stated in the LICENSE of the repository at the release tag, not in the schema).

# Changes

The changes below are in `ghga-metadata-schema.patch.yaml`, a JSON Patch applied to the file when the package is published.

Revision 2026-12-17 of 2.0.0: the changes from "Revision 2026-12-17" on are new in it. The rest is as 2.0.0 was published.

Revision 2026-12-17:

- Permissible value `454_GS_FLX+` of `InstrumentModelEnum` renamed to `454_GS_FLX_Plus`, with the original as an alias. It became `454_gs_flx` as a LinkML name, the same as `454_GS_FLX`, so they clashed.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the ghga-de/ghga-metadata-schema repository, at the same tag as the schema, https://github.com/ghga-de/ghga-metadata-schema/blob/2.0.0/LICENSE. A source of the package, not kept in the folder.
