Ctenophore Ontology (CTENO), by obophenotype. An anatomical and developmental ontology for ctenophores (Comb Jellies). Ontology IRI: http://purl.obolibrary.org/obo/cteno.owl

Depends on `obo/bspo@2023-05-27`.

Package created (its files downloaded or sources' hashes created) on 2026-12-23.
The file is stored in this folder, made one file from the release's files (see Changes); the original is from https://raw.githubusercontent.com/obophenotype/ctenophore-ontology/v2016-10-19/cteno.owl.

Notes:

- 151 classes in its own namespace, http://purl.obolibrary.org/obo/CTENO_.
- The version is the one the file states.
- Keywords picked by hand: CTENO, Ctenophore Ontology, ctenophores, comb jellies, anatomy, development (from the vocabulary's title and description), and OBO Foundry's domain and tags: anatomy and development, OBO.

# Copyright

Licensed under CC BY 3.0: https://creativecommons.org/licenses/by/3.0/ (the file states no license; this is the license of the obophenotype/ctenophore-ontology repository the original is from, in its LICENSE.txt file).

The file also holds terms copied from other ontologies, from the files merged into it (see Changes). Their licenses:

- Biological Spatial Ontology (BSPO): CC BY 3.0 (as stated by OBO Foundry)
- Cell Ontology (CL): CC BY 4.0 (as stated by OBO Foundry)
- Chemical Entities of Biological Interest (CHEBI): CC BY 4.0 (as stated by OBO Foundry)
- Gene Ontology (GO): CC BY 4.0 (as stated by OBO Foundry)
- NCBI organismal classification (NCBITAXON): CC0 1.0 (as stated by OBO Foundry)
- Relation Ontology (RO): CC0 1.0 (as stated by OBO Foundry)
- Uberon multi-species anatomy ontology (UBERON): CC BY 3.0 (as stated by OBO Foundry)

# Changes

- Made one file of `cteno.owl` and the 7 files of the same release it imports. The file as published is `cteno.owl` (289,634 bytes, sha256 `ba13033301422dd3e6cdb52855fc98d1ffaa010951507921416a7a4453d2a43e`), https://raw.githubusercontent.com/obophenotype/ctenophore-ontology/820dcd62287281b9e7ea5fdde887beaf014ce477/cteno.owl; the files it imports, at the same commit:
  - `imports/bspo_import.owl` (4,601 bytes, sha256 `8f06fe97752ce3b0c9acea9dfd555993eff70bc3bdec708e4c8f28d01fe0011c`), https://raw.githubusercontent.com/obophenotype/ctenophore-ontology/820dcd62287281b9e7ea5fdde887beaf014ce477/imports/bspo_import.owl
  - `imports/chebi_import.owl` (4,675 bytes, sha256 `78d78be349b6141f4240eca042211eb88e0a6dc6f417ec78d2a5a40d0a28e0ef`), https://raw.githubusercontent.com/obophenotype/ctenophore-ontology/820dcd62287281b9e7ea5fdde887beaf014ce477/imports/chebi_import.owl
  - `imports/cl_import.owl` (61,993 bytes, sha256 `5ac7e4ceff1146bb6d17cff9f2556485b295a3ebf54f7d1b5b2e042443839326`), https://raw.githubusercontent.com/obophenotype/ctenophore-ontology/820dcd62287281b9e7ea5fdde887beaf014ce477/imports/cl_import.owl
  - `imports/go_import.owl` (20,117 bytes, sha256 `61acb57d24d80f0f9d151748b78268958f69b09bff65fad07044b43901c71b28`), https://raw.githubusercontent.com/obophenotype/ctenophore-ontology/820dcd62287281b9e7ea5fdde887beaf014ce477/imports/go_import.owl
  - `imports/ro_import.owl` (9,102 bytes, sha256 `5e53268c07c121eb21619f22704b7ba04745c17028716c905c5bb484f4c1bd83`), https://raw.githubusercontent.com/obophenotype/ctenophore-ontology/820dcd62287281b9e7ea5fdde887beaf014ce477/imports/ro_import.owl
  - `imports/uberon_import.owl` (126,882 bytes, sha256 `ca1d81104c7d6d7d8326cf582841016be106c06ee159046250369c38e8587222`), https://raw.githubusercontent.com/obophenotype/ctenophore-ontology/820dcd62287281b9e7ea5fdde887beaf014ce477/imports/uberon_import.owl
  - `taxonomy.owl` (66,519 bytes, sha256 `8161b92a9282ff28e64f4ff26fba6d275a21c6de9af8892cc7a39cc3d364de87`), https://raw.githubusercontent.com/obophenotype/ctenophore-ontology/820dcd62287281b9e7ea5fdde887beaf014ce477/taxonomy.owl

  Everything in them is kept as it is, apart from the header of each imported file (its ontology IRI and what is said of it) and the `owl:imports` of those files in `cteno.owl`.
- The import of `http://purl.obolibrary.org/obo/bspo.owl`, a whole ontology, is kept (see the dependencies).
- Written as Turtle (the files as published are RDF/XML).

Nothing else changed.

# License file

`LICENSE.txt`: The LICENSE.txt of the obophenotype/ctenophore-ontology repository, which the original file is from, https://github.com/obophenotype/ctenophore-ontology/blob/820dcd62287281b9e7ea5fdde887beaf014ce477/LICENSE.txt. A source of the package, not kept in the folder.
