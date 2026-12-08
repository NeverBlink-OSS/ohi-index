QUDT SCHEMA - Datatypes, by QUDT.org. The QUDT 'Datatype' ontology is a specification of scalar and structured data types. Ontology IRI: http://qudt.org/3.5.1/schema/datatype

Depends on `linkedmodel/dtype@2.1`, `linkedmodel/vaem@2.0`, `w3c/skos-owl1-dl@2009`.

Package created (its files downloaded or sources' hashes created) on 2026-12-07.
The ontology file is from https://qudt.org/3.5.1/schema/datatype.ttl.
That is the file QUDT.org publishes for the release tag `v3.5.1` of the qudt/qudt-public-repo repository, https://github.com/qudt/qudt-public-repo/releases/tag/v3.5.1.
The repository's `src/main/rdf/schema/SCHEMA_QUDT-DATATYPE.ttl` at `v3.5.1` is not the same file: QUDT.org's is built from it.
The file is stored in this folder, because it was changed, see below.

Notes:

- 165 classes, 124 properties in its own namespace, http://qudt.org/schema/qudt/.
- QUDT's schemas share this namespace.
- The description is the one of the release's SHACL schema, https://qudt.org/3.5.1/schema/shacl/datatype.ttl: the file's own says only that it is derived from that schema.
- The version is the one the file states.

# Copyright

Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ (as stated in the LICENSE.md of the repository at the release tag, not in the file).

# Changes

- Removed `qudt:elementKind rdfs:subPropertyOf qudt:elementKind` (http://qudt.org/schema/qudt/elementKind). Every property is a subproperty of itself, so the triple says nothing.

Nothing else changed.

# License file

`LICENSE.md`: The LICENSE.md of the qudt/qudt-public-repo repository, at the release tag `v3.5.1`, https://github.com/qudt/qudt-public-repo/blob/v3.5.1/LICENSE.md. A source of the package, not kept in the folder.
