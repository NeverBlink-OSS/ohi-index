QUDT Schema - Version 3.1.10, by QUDT.org. The QUDT, or "Quantity, Unit, Dimension and Type" schema defines the base classes properties, and restrictions used for modeling physical quantities, units of measure, and their dimensions in various measurement systems. Ontology IRI: http://qudt.org/3.1.10/schema/qudt

Depends on `linkedmodel/dtype@2.1`, `linkedmodel/vaem@2.0`, `w3c/skos-owl1-dl@2009`.

Package created (its files downloaded or sources' hashes created) on 2026-12-07.
The ontology file is from https://qudt.org/3.1.10/schema/qudt.ttl.
That is the file QUDT.org publishes for the release tag `v3.1.10` of the qudt/qudt-public-repo repository, https://github.com/qudt/qudt-public-repo/releases/tag/v3.1.10.
The repository's `src/main/rdf/schema/SCHEMA_QUDT.ttl` at `v3.1.10` is not the same file: QUDT.org's is built from it.
The file is stored in this folder, because it was changed, see below.

Notes:

- 74 classes, 181 properties in its own namespace, http://qudt.org/schema/qudt/.
- QUDT's schemas share this namespace.
- The version is the one the file states.

# Copyright

Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ (as stated in the LICENSE.md of the repository at the release tag, not in the file).

# Changes

- Removed `dtype:literal rdfs:subPropertyOf dtype:literal` (http://www.linkedmodel.org/schema/dtype#literal). Every property is a subproperty of itself, so the triple says nothing.

Nothing else changed.

# License file

`LICENSE.md`: The LICENSE.md of the qudt/qudt-public-repo repository, at the release tag `v3.1.10`, https://github.com/qudt/qudt-public-repo/blob/v3.1.10/LICENSE.md. A source of the package, not kept in the folder.
