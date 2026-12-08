QUDT Schema - Version 2.1.47, by QUDT.org. The QUDT, or "Quantity, Unit, Dimension and Type" schema defines the base classes properties, and restrictions used for modeling physical quantities, units of measure, and their dimensions in various measurement systems. Ontology IRI: http://qudt.org/2.1/schema/qudt

Depends on `linkedmodel/dtype@2.1`, `linkedmodel/vaem@2.0`, `w3c/skos-owl1-dl@2009`.

Package created (its files downloaded or sources' hashes created) on 2026-12-07.
The ontology file is from https://qudt.org/2.1/schema/qudt.ttl.
That is the file QUDT.org publishes for the release tag `v2.1.47` of the qudt/qudt-public-repo repository, https://github.com/qudt/qudt-public-repo/releases/tag/v2.1.47.
The repository's `src/main/rdf/schema/SCHEMA_QUDT.ttl` at `v2.1.47` is not the same file: QUDT.org's is built from it.
The file is stored in this folder, because it was changed, see below.

Notes:

- 71 classes, 186 properties in its own namespace, http://qudt.org/schema/qudt/.
- QUDT's schemas share this namespace.
- The version is the one the file's title states (QUDT Schema - Version 2.1.47).
- QUDT.org serves the 2.1 series at https://qudt.org/2.1/schema/qudt.ttl, built for its last release, 2.1.47. The URL is not tied to the release, so its file could change.

# Copyright

Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ (as stated in the LICENSE.md of the repository at the release tag, not in the file).

# Changes

- Removed `dtype:literal rdfs:subPropertyOf dtype:literal` (http://www.linkedmodel.org/schema/dtype#literal). Every property is a subproperty of itself, so the triple says nothing.

Nothing else changed.

# License file

`LICENSE.md`: The LICENSE.md of the qudt/qudt-public-repo repository, at the release tag `v2.1.47`, https://github.com/qudt/qudt-public-repo/blob/v2.1.47/LICENSE.md. A source of the package, not kept in the folder.
