submission-schema, by microbiomedata. The NMDC submission schema. Schema id: https://example.com/nmdc_submission_schema

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-11-04.
The schema file is from https://github.com/microbiomedata/submission-schema/blob/v1.0.0/src/nmdc_submission_schema/schema/nmdc_submission_schema.yaml.
The file at the release tag `v1.0.0`.
The file is a remote source.

Notes:

- 21 classes, 589 slots, 119 enums; schema id https://example.com/nmdc_submission_schema.
- The version is the release tag.

# Copyright

Licensed under the MIT License: https://opensource.org/licenses/MIT (as stated in the LICENSE of the repository at the release tag, not in the schema).

# Changes

The changes below are in `submission-schema.patch.yaml`, a JSON Patch applied to the file when the package is published.

- Removed the permissible value `''`, an empty name, of `wall_texture_enum`. A permissible value needs a name.
- The file writes the removed value as an explicit key (`? ''`); the patched file, written out as YAML again, has no such key.

- Removed `domain_of` (1,080) and `owner` (1,080) from the slot usages where they name classes the schema doesn't have (`Biosample`, `Study`, classes of `nmdc/nmdc-schema`). The LinkML loader fills both itself; upstream's file carries them over from nmdc-schema with the slot usages it copies. No slot usage named a class of the schema there.

Revision 2026-12-17 of 1.0.0: the changes from "Revision 2026-12-17" on are new in it. The rest is as 1.0.0 was published.

Revision 2026-12-17:

- Removed the enum `BioticRelationshipEnum`, a second copy of `biotic_relationship_enum`, which no slot uses. Both became the LinkML name `biotic_relationship_enum`, so they clashed.
- Removed the enum `rel_to_oxygen_enum`, a second copy of `RelToOxygenEnum` with the same permissible values; the 13 ranges that named it now name `RelToOxygenEnum`. Both became the LinkML name `rel_to_oxygen_enum`, so they clashed.
- Removed 1 permissible value of `SpecificEcosystemEnum` that repeats another one of it, kept as an alias of the value repeated: `Forest soil` (alias of `Forest Soil`). LinkML names ignore case, so each pair became one name and clashed.
- Removed 5 permissible values of `EnvBroadScaleSoilEnum` that repeat another one of it, kept as an alias of the value repeated: `____mediterranean savanna biome [ENVO:01000229]` (alias of `______mediterranean savanna biome [ENVO:01000229]`); `__montane savanna biome [ENVO:01000223]` (alias of `____montane savanna biome [ENVO:01000223]`); `__subtropical savanna biome [ENVO:01000187]` (alias of `____subtropical savanna biome [ENVO:01000187]`); `__temperate savanna biome [ENVO:01000189]` (alias of `____temperate savanna biome [ENVO:01000189]`); `__tropical savanna biome [ENVO:01000188]` (alias of `____tropical savanna biome [ENVO:01000188]`). The leading underscores show the depth in the tree of terms, and LinkML names drop them, so each pair became one name and clashed.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the microbiomedata/submission-schema repository, at the same tag as the schema, https://github.com/microbiomedata/submission-schema/blob/v1.0.0/LICENSE. A source of the package, not kept in the folder.
