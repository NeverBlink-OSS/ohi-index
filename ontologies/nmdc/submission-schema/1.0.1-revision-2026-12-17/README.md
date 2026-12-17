submission-schema, by microbiomedata. The NMDC submission schema. Schema id: https://example.com/nmdc_submission_schema

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-11-04.
The schema file is from https://github.com/microbiomedata/submission-schema/blob/v1.0.1/src/nmdc_submission_schema/schema/nmdc_submission_schema.yaml.
The file at the release tag `v1.0.1`.
The file is a remote source.

Notes:

- 21 classes, 588 slots, 125 enums; schema id https://example.com/nmdc_submission_schema.
- The version is the release tag.

# Copyright

Licensed under the MIT License: https://opensource.org/licenses/MIT (as stated in the LICENSE of the repository at the release tag, not in the schema).

# Changes

The changes below are in `submission-schema.patch.yaml`, a JSON Patch applied to the file when the package is published.

- Added the 5 abstract slots `EMSL`, `JGI-Metagenomics`, `JGI-Metatranscriptomics`, `MIxS Inspired`, `Sample ID`. They name sections that `slot_group` points to, which must name a slot, and the file leaves them out, so those references point to nothing.
- Removed the permissible value `''`, an empty name, of `wall_texture_enum`. A permissible value needs a name.
- Removed `slot_usage: []` of the 4 classes `DhInterface`, `SampIdNewTermsMixin`, `SampleData`, `NamedThing`. `slot_usage` takes a map, and an empty list says nothing.
- Split the 3 `see_also` CURIEs that join two terms with `|` (`MIxS:experimental_factor|additional_info`, `MIxS:biomass|microbial_biomass`, `MIxS:org_nitro|tot_nitro_cont_meth`) into one CURIE per term, in 9 places (3 slots and their slot usages).
- Added the prefix `MIxS` (`https://w3id.org/mixs/`, the namespace the schema declares as `MIXS`), which the schema uses in `see_also` but does not declare. Prefixes are case-sensitive.

- Removed `domain_of` (1,204) and `owner` (1,205) from the slot usages where they name classes the schema doesn't have (`Biosample`, `Study`, classes of `nmdc/nmdc-schema`). The LinkML loader fills both itself; upstream's file carries them over from nmdc-schema with the slot usages it copies. No slot usage named a class of the schema there.

Revision 2026-12-17 of 1.0.1: the changes from "Revision 2026-12-17" on are new in it. The rest is as 1.0.1 was published.

Revision 2026-12-17:

- Removed the enum `AnalysisTypeEnum`, a second copy of `analysis_type_enum`, which no slot uses. Both became the LinkML name `analysis_type_enum`, so they clashed.
- Removed the enum `BioticRelationshipEnum`, a second copy of `biotic_relationship_enum`, which no slot uses. Both became the LinkML name `biotic_relationship_enum`, so they clashed.
- Removed the enum `DnaSampleFormatEnum`, a second copy of `dna_sample_format_enum`, which no slot uses. Both became the LinkML name `dna_sample_format_enum`, so they clashed.
- Removed the enum `RelToOxygenEnum`, a second copy of `rel_to_oxygen_enum`, which no slot uses. Both became the LinkML name `rel_to_oxygen_enum`, so they clashed.
- Removed the enum `RnaSampleFormatEnum`, a second copy of `rna_sample_format_enum`, which no slot uses. Both became the LinkML name `rna_sample_format_enum`, so they clashed.
- Removed the enum `SampleTypeEnum`, a second copy of `sample_type_enum`, which no slot uses. Both became the LinkML name `sample_type_enum`, so they clashed.
- Removed 1 permissible value of `SpecificEcosystemEnum` that repeats another one of it, kept as an alias of the value repeated: `Forest soil` (alias of `Forest Soil`). LinkML names ignore case, so each pair became one name and clashed.
- Removed 15 permissible values of `EnvBroadScaleSoilEnum` that repeat another one of it, kept as an alias of the value repeated: `________mediterranean savanna biome [ENVO:01000229]` (alias of `________________mediterranean savanna biome [ENVO:01000229]`); `________mediterranean shrubland biome [ENVO:01000217]` (alias of `____________mediterranean shrubland biome [ENVO:01000217]`); `________mediterranean woodland biome [ENVO:01000208]` (alias of `____________mediterranean woodland biome [ENVO:01000208]`); `____montane savanna biome [ENVO:01000223]` (alias of `____________montane savanna biome [ENVO:01000223]`); `____subtropical savanna biome [ENVO:01000187]` (alias of `____________subtropical savanna biome [ENVO:01000187]`); `____temperate savanna biome [ENVO:01000189]` (alias of `____________temperate savanna biome [ENVO:01000189]`); `____tropical savanna biome [ENVO:01000188]` (alias of `____________tropical savanna biome [ENVO:01000188]`); `____alpine tundra biome [ENVO:01001505]` (alias of `________alpine tundra biome [ENVO:01001505]`); `____montane shrubland biome [ENVO:01000216]` (alias of `________montane shrubland biome [ENVO:01000216]`); `____subtropical shrubland biome [ENVO:01000213]` (alias of `________subtropical shrubland biome [ENVO:01000213]`); `____subtropical woodland biome [ENVO:01000222]` (alias of `________subtropical woodland biome [ENVO:01000222]`); `____temperate shrubland biome [ENVO:01000215]` (alias of `________temperate shrubland biome [ENVO:01000215]`); `____temperate woodland biome [ENVO:01000221]` (alias of `________temperate woodland biome [ENVO:01000221]`); `____tropical shrubland biome [ENVO:01000214]` (alias of `________tropical shrubland biome [ENVO:01000214]`); `____tropical woodland biome [ENVO:01000220]` (alias of `________tropical woodland biome [ENVO:01000220]`). The leading underscores show the depth in the tree of terms, and LinkML names drop them, so each pair became one name and clashed.
- Removed 1 permissible value of `EnvMediumSoilEnum` that repeats another one of it, kept as an alias of the value repeated: `____alluvial paddy field soil [ENVO:00005759]` (alias of `________alluvial paddy field soil [ENVO:00005759]`). The leading underscores show the depth in the tree of terms, and LinkML names drop them, so each pair became one name and clashed.
- Removed 1 permissible value of `EnvLocalScaleSoilEnum` that repeats another one of it, kept as an alias of the value repeated: `______________peninsula [ENVO:00000305]` (alias of `__________________peninsula [ENVO:00000305]`). The leading underscores show the depth in the tree of terms, and LinkML names drop them, so each pair became one name and clashed.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the microbiomedata/submission-schema repository, at the same tag as the schema, https://github.com/microbiomedata/submission-schema/blob/v1.0.1/LICENSE. A source of the package, not kept in the folder.
