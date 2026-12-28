Plant Ontology (PO), by The Planteome Project. The Plant Ontology is a structured vocabulary and database resource that links plant anatomy, morphology and growth and development to plant genomics data. Ontology IRI: http://purl.obolibrary.org/obo/po.owl

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-12-23.
The file is stored in this folder, made one file from the release's files (see Changes); the original is from https://raw.githubusercontent.com/Planteome/plant-ontology/v2026-01-09/po.owl.

Notes:

- 1,996 classes, 2 properties in its own namespace, http://purl.obolibrary.org/obo/PO_, 337 of the terms deprecated.
- The version is the one the file states.
- Keywords picked by hand: PO, Plant Ontology, plant anatomy, plant development, growth stages, plant genomics, Planteome (from the vocabulary's title and description), and OBO Foundry's domain and tags: anatomy and development, OBO.

# Copyright

Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ (as stated in the file itself).

The file also holds terms copied from other ontologies, from the files merged into it (see Changes). Their licenses:

- NCBI organismal classification (NCBITAXON): CC0 1.0 (as stated by OBO Foundry)
- Relation Ontology (RO): CC0 1.0 (as stated by OBO Foundry)

# Changes

- Made one file of `po.owl` and the 2 files of the same release it imports. The file as published is `po.owl` (5,426,306 bytes, sha256 `a066a2091b96dc6c960683a67936ccda4926afd96e4edb22df9e30feec16e9e0`), https://raw.githubusercontent.com/Planteome/plant-ontology/31f361e9d21789132bb70599dd9ce4f7457b7ce4/po.owl; the files it imports, at the same commit:
  - `imports/ncbitaxon_import.owl` (19,808 bytes, sha256 `8174010212381f9b2ecc9e28d184d2585aac1a95460a39eb845b2724742a9d51`), https://raw.githubusercontent.com/Planteome/plant-ontology/31f361e9d21789132bb70599dd9ce4f7457b7ce4/imports/ncbitaxon_import.owl
  - `imports/ro_import.owl` (201,853 bytes, sha256 `a027a1911230186fecd6b2d4a06a84b0d2cb8bc76bdad90cc95e15679e806c70`), https://raw.githubusercontent.com/Planteome/plant-ontology/31f361e9d21789132bb70599dd9ce4f7457b7ce4/imports/ro_import.owl

  Everything in them is kept as it is, apart from the header of each imported file (its ontology IRI and what is said of it) and the `owl:imports` of those files in `po.owl`.
- Written as Turtle (the files as published are RDF/XML).

Nothing else changed.

# License file

`legalcode.txt`: The plain-text legal code of the license, https://creativecommons.org/licenses/by/4.0/legalcode.txt. A source of the package, not kept in the folder.
