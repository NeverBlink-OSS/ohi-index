submission-schema, by microbiomedata. The NMDC submission schema. Schema id: https://example.com/nmdc_submission_schema

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-11-04.
The schema file is from https://github.com/microbiomedata/submission-schema/blob/v7.8.0/src/nmdc_submission_schema/schema/nmdc_submission_schema.yaml.
The file at the release tag `v7.8.0`.
The file is a remote source.

Notes:

- 21 classes, 584 slots, 121 enums; schema id https://example.com/nmdc_submission_schema.
- The version is the release tag.

# Copyright

Licensed under the MIT License: https://opensource.org/licenses/MIT (as stated in the LICENSE of the repository at the release tag, not in the schema).

# Changes

The changes below are in `submission-schema.patch.yaml`, a JSON Patch applied to the file when the package is published.

- Added the 5 abstract slots `EMSL`, `JGI-Metagenomics`, `JGI-Metatranscriptomics`, `MIxS Inspired`, `Sample ID`. They name sections that `slot_group` points to, which must name a slot, and the file leaves them out, so those references point to nothing.
- Removed the permissible value `''`, an empty name, of `wall_texture_enum`. A permissible value needs a name.
- Removed `slot_usage: []` of the 4 classes `SampIdNewTermsMixin`, `DhInterface`, `SampleData`, `NamedThing`. `slot_usage` takes a map, and an empty list says nothing.
- Split the 3 `see_also` CURIEs that join two terms with `|` (`MIxS:experimental_factor|additional_info`, `MIxS:biomass|microbial_biomass`, `MIxS:org_nitro|tot_nitro_cont_meth`) into one CURIE per term, in 9 places (3 slots and their slot usages).
- Added the prefix `MIxS` (`https://w3id.org/mixs/`, the namespace the schema declares as `MIXS`), which the schema uses in `see_also` but does not declare. Prefixes are case-sensitive.

- Removed `domain_of` (1,159) and `owner` (1,160) from the slot usages where they name classes the schema doesn't have (`Biosample`, `FieldResearchSite`, `ProcessedSample`, `Study`, classes of `nmdc/nmdc-schema`). The LinkML loader fills both itself; upstream's file carries them over from nmdc-schema with the slot usages it copies. No slot usage named a class of the schema there.

Revision 2026-12-17 of 7.8.0: the changes from "Revision 2026-12-17" on are new in it. The rest is as 7.8.0 was published.

Revision 2026-12-17:

- Removed the enum `AnalysisTypeEnum`, a second copy of `analysis_type_enum`, which no slot uses. Both became the LinkML name `analysis_type_enum`, so they clashed.
- Removed the enum `BioticRelationshipEnum`, a second copy of `biotic_relationship_enum`, which no slot uses. Both became the LinkML name `biotic_relationship_enum`, so they clashed.
- Removed the enum `DnaSampleFormatEnum`, a second copy of `dna_sample_format_enum`, which no slot uses. Both became the LinkML name `dna_sample_format_enum`, so they clashed.
- Removed the enum `RnaSampleFormatEnum`, a second copy of `rna_sample_format_enum`, which no slot uses. Both became the LinkML name `rna_sample_format_enum`, so they clashed.
- Removed the enum `SampleTypeEnum`, a second copy of `sample_type_enum`, which no slot uses. Both became the LinkML name `sample_type_enum`, so they clashed.
- Removed the enum `oxy_stat_samp_enum`, a second copy of `OxyStatSampEnum`, which no slot uses. Both became the LinkML name `oxy_stat_samp_enum`, so they clashed.
- Removed 1 permissible value of `SpecificEcosystemEnum` that repeats another one of it, kept as an alias of the value repeated: `Forest Soil` (alias of `Forest soil`). LinkML names ignore case, so each pair became one name and clashed.
- Removed 15 permissible values of `EnvBroadScaleSoilEnum` that repeat another one of it, kept as an alias of the value repeated: `______montane savanna biome [ENVO:01000223]` (alias of `__montane savanna biome [ENVO:01000223]`); `____montane shrubland biome [ENVO:01000216]` (alias of `__montane shrubland biome [ENVO:01000216]`); `____alpine tundra biome [ENVO:01001505]` (alias of `__alpine tundra biome [ENVO:01001505]`); `________mediterranean savanna biome [ENVO:01000229]` (alias of `____mediterranean savanna biome [ENVO:01000229]`); `______mediterranean shrubland biome [ENVO:01000217]` (alias of `____mediterranean shrubland biome [ENVO:01000217]`); `______mediterranean woodland biome [ENVO:01000208]` (alias of `____mediterranean woodland biome [ENVO:01000208]`); `____subtropical woodland biome [ENVO:01000222]` (alias of `__subtropical woodland biome [ENVO:01000222]`); `____subtropical shrubland biome [ENVO:01000213]` (alias of `__subtropical shrubland biome [ENVO:01000213]`); `______subtropical savanna biome [ENVO:01000187]` (alias of `__subtropical savanna biome [ENVO:01000187]`); `____temperate woodland biome [ENVO:01000221]` (alias of `__temperate woodland biome [ENVO:01000221]`); `____temperate shrubland biome [ENVO:01000215]` (alias of `__temperate shrubland biome [ENVO:01000215]`); `______temperate savanna biome [ENVO:01000189]` (alias of `__temperate savanna biome [ENVO:01000189]`); `____tropical woodland biome [ENVO:01000220]` (alias of `__tropical woodland biome [ENVO:01000220]`); `____tropical shrubland biome [ENVO:01000214]` (alias of `__tropical shrubland biome [ENVO:01000214]`); `______tropical savanna biome [ENVO:01000188]` (alias of `__tropical savanna biome [ENVO:01000188]`). The leading underscores show the depth in the tree of terms, and LinkML names drop them, so each pair became one name and clashed.
- Removed 1 permissible value of `EnvMediumSoilEnum` that repeats another one of it, kept as an alias of the value repeated: `__alluvial paddy field soil [ENVO:00005759]` (alias of `____alluvial paddy field soil [ENVO:00005759]`). The leading underscores show the depth in the tree of terms, and LinkML names drop them, so each pair became one name and clashed.
- Removed 1 permissible value of `EnvLocalScaleSoilEnum` that repeats another one of it, kept as an alias of the value repeated: `______peninsula [ENVO:00000305]` (alias of `________peninsula [ENVO:00000305]`). The leading underscores show the depth in the tree of terms, and LinkML names drop them, so each pair became one name and clashed.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the microbiomedata/submission-schema repository, at the same tag as the schema, https://github.com/microbiomedata/submission-schema/blob/v7.8.0/LICENSE. A source of the package, not kept in the folder.
