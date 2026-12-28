Contributor Role Ontology (CRO), by CD2H (Data2Health). A classification of the diverse roles performed in the work leading to a published research output in the sciences. Ontology IRI: http://purl.obolibrary.org/obo/cro.owl

Depends on `bfo/bfo@2019-08-26`.

Package created (its files downloaded or sources' hashes created) on 2026-12-23.
The file is stored in this folder, made one file from the release's files (see Changes); the original is from https://raw.githubusercontent.com/data2health/contributor-role-ontology/v2019-12-11/cro.owl.

Notes:

- 98 classes in its own namespace, http://purl.obolibrary.org/obo/CRO_, 17 of the terms deprecated.
- The version is the one the file states.
- Keywords picked by hand: CRO, Contributor Role Ontology, contributor roles, CRediT, research contributions, authorship (from the vocabulary's title and description), and OBO Foundry's domain and tags: information, scholarly contribution roles, OBO.

# Copyright

Licensed under CC BY 2.0: https://creativecommons.org/licenses/by/2.0/ (as stated by OBO Foundry, https://obofoundry.org/ontology/cro; also Bioregistry. Neither the ontology file nor its repository states a license).

The file also holds terms copied from other ontologies, from the files merged into it (see Changes). Their licenses:

- Contributor Roles Taxonomy (CRediT): CC BY 4.0 (as stated by Bioregistry, for the taxonomy; the repository of the OWL file CRO's copy is made from, github.com/data2health/credit-ontology, states no license)
- Information Artifact Ontology (IAO): CC BY 4.0 (as stated by OBO Foundry)

# Changes

- Made one file of `cro.owl` and the 2 files of the same release it imports. The file as published is `cro.owl` (111,351 bytes, sha256 `1b4b43424d951e2880163cb870737b1c48e50f8ad76f50b5dccfb6af9958fe4c`), https://raw.githubusercontent.com/data2health/contributor-role-ontology/c7d4c22dde04d1b7d7acaf5ba4e561e8230528e0/cro.owl; the files it imports, at the same commit:
  - `imports/credit_import.owl` (84,547 bytes, sha256 `3c9f72e92d4a42953513fa856fce99bee804e0170dfde81639cd093b6e08e681`), https://raw.githubusercontent.com/data2health/contributor-role-ontology/c7d4c22dde04d1b7d7acaf5ba4e561e8230528e0/imports/credit_import.owl
  - `imports/iao_import.owl` (75,726 bytes, sha256 `2339b981c1cc23beffa45c1c0a8d1dedc4c1a5ad83e64a20890981c40142055b`), https://raw.githubusercontent.com/data2health/contributor-role-ontology/c7d4c22dde04d1b7d7acaf5ba4e561e8230528e0/imports/iao_import.owl

  Everything in them is kept as it is, apart from the header of each imported file (its ontology IRI and what is said of it) and the `owl:imports` of those files in `cro.owl`.
- The import of `http://purl.obolibrary.org/obo/cro/imports/bfo_import.owl` (`imports/bfo_import.owl` of the release, 25,494 bytes, sha256 `84724361ea8d51fd11abf787249832c38d9f3c980c7cfe86370b90f822d4e1d0`), a copy of terms of another ontology, replaced with an import of `http://purl.obolibrary.org/obo/bfo/2019-08-26/bfo.owl`, the package `bfo/bfo@2019-08-26`, which holds every axiom of the copy.
- Written as Turtle (the files as published are RDF/XML).

Nothing else changed.

# License file

`legalcode.txt`: Text of https://creativecommons.org/licenses/by/2.0/legalcode, converted from the page on 2026-12-07. No plain-text version is published.
