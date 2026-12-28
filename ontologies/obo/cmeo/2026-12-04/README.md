Clinical Metadata Exploration Ontology (CMEO), by Komal Gilani. CMEO (Clinical Metadata Exploration Ontology) is a semantic model for representing and querying clinical cohort study metadata to support cross-study discovery and metadata-driven harmonization. Ontology IRI: http://purl.obolibrary.org/obo/cmeo.owl

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-12-23.
The file is stored in this folder, made one file from the release's files (see Changes); the original is from https://raw.githubusercontent.com/komi786/cmeo/v2.0.0/cmeo.owl.

Notes:

- 74 classes, 3 properties in its own namespace, http://purl.obolibrary.org/obo/CMEO_, 6 of the terms deprecated.
- The version is the one the file states.
- Keywords picked by hand: CMEO, Clinical Metadata Exploration Ontology, clinical cohort studies, study metadata, data harmonization (from the vocabulary's title and description), and OBO Foundry's domain and tags: health, OBO.

# Copyright

Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ (as stated in the file itself).

The file also holds terms copied from other ontologies, from the files merged into it (see Changes). Their licenses:

- Basic Formal Ontology (BFO): CC BY 4.0 (as stated by OBO Foundry)
- Core Ontology for Biology and Biomedicine (COB): CC0 1.0 (as stated by OBO Foundry)
- Core Ontology of Clinical Trials (CTO): CC BY 4.0 (as stated by OBO Foundry)
- Data Use Ontology (DUO): CC BY 4.0 (as stated by OBO Foundry)
- Experimental Factor Ontology (EFO): Apache License 2.0 (as stated by Bioregistry)
- Information Artifact Ontology (IAO): CC BY 4.0 (as stated by OBO Foundry)
- NCBI organismal classification (NCBITAXON): CC0 1.0 (as stated by OBO Foundry)
- NCI Thesaurus OBO Edition (NCIT): CC BY 4.0 (as stated by OBO Foundry)
- OBO Metadata Ontology (OMO): CC0 1.0 (as stated by OBO Foundry)
- Ontology for Biomedical Investigations (OBI): CC BY 4.0 (as stated by OBO Foundry)
- Ontology for General Medical Science (OGMS): CC BY 4.0 (as stated by OBO Foundry)
- Ontology of Adverse Events (OAE): CC BY 4.0 (as stated by OBO Foundry)
- Ontology of Biological and Clinical Statistics (OBCS): CC BY 4.0 (as stated by OBO Foundry)
- Phenotype And Trait Ontology (PATO): CC BY 3.0 (as stated by OBO Foundry)
- Relation Ontology (RO): CC0 1.0 (as stated by OBO Foundry)
- Semanticscience Integrated Ontology (SIO): CC BY 4.0 (as stated by Bioregistry)
- Sickle Cell Disease Ontology (SCDO): GNU General Public License v3.0 (as stated by OBO Foundry)
- Symptom Ontology (SYMP): CC0 1.0 (as stated by OBO Foundry)
- The Statistical Methods Ontology (STATO): CC BY 3.0 (as stated by OBO Foundry)
- Uberon multi-species anatomy ontology (UBERON): CC BY 3.0 (as stated by OBO Foundry)

# Changes

- Made one file of `cmeo.owl` and the 20 files of the same release it imports. The file as published is `cmeo.owl` (104,389 bytes, sha256 `bd9bff23f6547e80b691dfbd5ae14714ec575f9b85583a4d3f40d0272e495c9a`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/cmeo.owl; the files it imports, at the same commit:
  - `imports/bfo_import.owl` (76,456 bytes, sha256 `2974fd3e0e8614c3c925071e2748bd3782073d9acfce66fc4fbe279365ae4f06`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/bfo_import.owl
  - `imports/cob_import.owl` (11,905 bytes, sha256 `4d3133bfe76a0358f4dacf1c33ac8518e267d3310d8beefc6a72d71013113305`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/cob_import.owl
  - `imports/cto_import.owl` (3,941 bytes, sha256 `997f2f97527218a9c534eed203a6bd6b6c36b6dd93e9395c3bc84aa32c1c4e65`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/cto_import.owl
  - `imports/duo_import.owl` (21,595 bytes, sha256 `68e83cd09c93087070af974c2f03ae24256d8d0c9d87b652b23036f8cb70b8c2`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/duo_import.owl
  - `imports/efo_import.owl` (6,008 bytes, sha256 `9e872e098f2e12f22444b5e089703e92d00652c6a69aa27341ce16425dd73189`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/efo_import.owl
  - `imports/iao_import.owl` (120,701 bytes, sha256 `baee3fd8f288a7a6c62ce33791204c4685420a9330434bd454d0e53c91c0d5c1`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/iao_import.owl
  - `imports/ncbitaxon_import.owl` (53,398 bytes, sha256 `71853668c4e18e0d84c54b9efd9877f790012a24ddb7b7bbc328a59f44145da9`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/ncbitaxon_import.owl
  - `imports/ncit_import.owl` (171,133 bytes, sha256 `c24b442ac6ba0af299f0bd2f1398cc208d92bff3bf883e8d419c2c2520c7abb0`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/ncit_import.owl
  - `imports/oae_import.owl` (31,842 bytes, sha256 `1b86c3fd810e6ec69bfc22f3aee5a800bf219c337370bf913483005d0fa39fe2`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/oae_import.owl
  - `imports/obcs_import.owl` (27,233 bytes, sha256 `ebeed5425dbef63c69891053a640f6915ee3096ccfc27339be4ad80b9f7db8dc`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/obcs_import.owl
  - `imports/obi_import.owl` (404,233 bytes, sha256 `01af40abaa447ca462b79fb1e2a6aca81f663ec685f9407326553f5134a7b664`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/obi_import.owl
  - `imports/ogms_import.owl` (4,506 bytes, sha256 `177fba91136bf960e25655075335e4fea54c8ad8f6b984d4c4935219b3dee956`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/ogms_import.owl
  - `imports/omo_import.owl` (8,714 bytes, sha256 `91ed0cfbbdddfbb48779558b968b44fcd117d74d575579a707a5dd2da9b0896d`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/omo_import.owl
  - `imports/pato_import.owl` (20,094 bytes, sha256 `06d8dffdc7505931846ec00223e160b93e635993ae02bdf8a7fbb7e5e4e44cfc`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/pato_import.owl
  - `imports/ro_import.owl` (208,132 bytes, sha256 `7abd22ff0ac24ba20eb4920a01e7dcd1cd67c38010d7ee27f219adaefea05956`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/ro_import.owl
  - `imports/scdo_import.owl` (7,546 bytes, sha256 `c38e0edc96df9bb36b2744410ca3d6f049d901d465776b882a58f6b466400d21`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/scdo_import.owl
  - `imports/sio_import.owl` (57,007 bytes, sha256 `531a30b09ddbfa0a9ca0a9684fc71a711c46ab7d99bd39a435716326e27ece67`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/sio_import.owl
  - `imports/stato_import.owl` (52,652 bytes, sha256 `c62b0faffc0b347441e141b110ae61aefe3c1f5b4ae88f1e3e941ab00c5f9716`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/stato_import.owl
  - `imports/symp_import.owl` (3,248 bytes, sha256 `48914f407c352d7e695c454e9c2dc49e0c261e0100bdd45e94fc96d0ceb020b3`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/symp_import.owl
  - `imports/uberon_import.owl` (111,839 bytes, sha256 `9743661b4615579fa499327952f4d2b2b0a8d98703a77b7f8ef18fcbc46fb33c`), https://raw.githubusercontent.com/komi786/cmeo/5bc556a62b7baacf6590065c2b1d7487a02304a5/imports/uberon_import.owl

  Everything in them is kept as it is, apart from the header of each imported file (its ontology IRI and what is said of it) and the `owl:imports` of those files in `cmeo.owl`.
- Written as Turtle (the files as published are RDF/XML).

Nothing else changed.

# License file

`legalcode.txt`: The plain-text legal code of the license, https://creativecommons.org/licenses/by/4.0/legalcode.txt. A source of the package, not kept in the folder.
