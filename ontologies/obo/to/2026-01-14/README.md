Plant Trait Ontology (TO), by The Planteome Project. A controlled vocabulary to describe phenotypic traits in plants. Ontology IRI: http://purl.obolibrary.org/obo/to.owl

Depends on `obo/po@2026-01-09`.

Package created (its files downloaded or sources' hashes created) on 2026-12-23.
The file is stored in this folder, made one file from the release's files (see Changes); the original is from https://raw.githubusercontent.com/Planteome/plant-trait-ontology/v2026-01-14/to.owl.

Notes:

- 1,722 classes, 2 properties in its own namespace, http://purl.obolibrary.org/obo/TO_, 135 of the terms deprecated.
- The version is the one the file states.
- Keywords picked by hand: TO, Plant Trait Ontology, plant traits, phenotypes, crop traits, Planteome (from the vocabulary's title and description), and OBO Foundry's domain and tags: phenotype, OBO.

# Copyright

Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ (as stated in the file itself).

The file also holds terms copied from other ontologies, from the files merged into it (see Changes). Their licenses:

- Chemical Entities of Biological Interest (CHEBI): CC BY 4.0 (as stated by OBO Foundry)
- Gene Ontology (GO): CC BY 4.0 (as stated by OBO Foundry)
- NCBI organismal classification (NCBITAXON): CC0 1.0 (as stated by OBO Foundry)
- Phenotype And Trait Ontology (PATO): CC BY 3.0 (as stated by OBO Foundry)

# Changes

- Made one file of `to.owl` and the 5 files of the same release it imports. The file as published is `to.owl` (3,219,310 bytes, sha256 `369d261d9262fe750c5b1593f92ee3028111e77104b2cfd5a03551cbcb2a16bd`), https://raw.githubusercontent.com/Planteome/plant-trait-ontology/79b37249c6d0697882a1351c991b7a40fe558645/to.owl; the files it imports, at the same commit:
  - `imports/chebi_import.owl` (2,336,979 bytes, sha256 `0551dad0b09fc068a660cde284106a4ad61796cff7104badfda8e6329de2fced`), https://raw.githubusercontent.com/Planteome/plant-trait-ontology/79b37249c6d0697882a1351c991b7a40fe558645/imports/chebi_import.owl
  - `imports/go_import.owl` (430,785 bytes, sha256 `4e2fc23190620d2f322cfb7c18e9f8fbc4ea5bcb4dec4bdbd94c64c951703dbd`), https://raw.githubusercontent.com/Planteome/plant-trait-ontology/79b37249c6d0697882a1351c991b7a40fe558645/imports/go_import.owl
  - `imports/ncbitaxon_import.owl` (44,355 bytes, sha256 `aa3fb1dbb0cfc8caa15b07f080f7d43f2747e456119e59cb308d98314a271203`), https://raw.githubusercontent.com/Planteome/plant-trait-ontology/79b37249c6d0697882a1351c991b7a40fe558645/imports/ncbitaxon_import.owl
  - `imports/pato_import.owl` (137,797 bytes, sha256 `51729e48aefc8e9e61c1f0d3059484446a8d4c642fd4e7830f409e66631e8b55`), https://raw.githubusercontent.com/Planteome/plant-trait-ontology/79b37249c6d0697882a1351c991b7a40fe558645/imports/pato_import.owl
  - `patterns/merge_patterns.owl` (705,346 bytes, sha256 `d2b22c9d1cafb941c9664f6b882f630f833ac1d6c4f31e7a76b1328d1856e67e`), https://raw.githubusercontent.com/Planteome/plant-trait-ontology/79b37249c6d0697882a1351c991b7a40fe558645/patterns/merge_patterns.owl

  Everything in them is kept as it is, apart from the header of each imported file (its ontology IRI and what is said of it) and the `owl:imports` of those files in `to.owl`.
- The import of `http://purl.obolibrary.org/obo/po.owl`, a whole ontology, is kept (see the dependencies).
- Written as Turtle (the files as published are RDF/XML).

Nothing else changed.

# License file

`legalcode.txt`: The plain-text legal code of the license, https://creativecommons.org/licenses/by/4.0/legalcode.txt. A source of the package, not kept in the folder.
