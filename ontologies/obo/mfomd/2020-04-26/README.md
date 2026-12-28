Mental Disease Ontology (MFOMD), by Janna Hastings. An ontology to describe and classify mental diseases such as schizophrenia, annotated with DSM-IV and ICD codes where applicable. Ontology IRI: http://purl.obolibrary.org/obo/MFOMD.owl

Depends on `obo/mf@2025-07-08`, `obo/ogms@2021-08-19`.

Package created (its files downloaded or sources' hashes created) on 2026-12-28.
The file is stored in this folder, made one file from the release's files (see Changes); the original is from https://raw.githubusercontent.com/jannahastings/mental-functioning-ontology/ba59d2c92dfa5c3190c8cba636687c1ef2fa06f2/ontology/MFOMD.owl.

Notes:

- 134 classes, 6 properties in its own namespace, http://purl.obolibrary.org/obo/MFOMD_.
- The version is the one the file states.
- The files merged into it were changed after that version, last on 2023-03-04 (MD-core.owl).
- Keywords picked by hand: MFOMD, Mental Disease Ontology, mental disorders, mental diseases, psychiatry, DSM, ICD (from the vocabulary's title and description), and OBO Foundry's domain and tags: health, OBO.

# Copyright

Licensed under CC BY 3.0: https://creativecommons.org/licenses/by/3.0/ (as stated by OBO Foundry, https://obofoundry.org/ontology/mfomd; also Bioregistry. The ontology file states none). The LICENSE of the repository says CC BY 4.0.

The file also holds terms copied from other ontologies, from the files merged into it (see Changes). Their licenses:

- Basic Formal Ontology (BFO): CC BY 4.0 (as stated by OBO Foundry)
- Human Disease Ontology (DOID): CC0 1.0 (as stated by OBO Foundry); the header of the copy, `ontology/external/doid-slim.owl`, states CC BY 3.0
- Information Artifact Ontology (IAO): CC BY 4.0 (as stated by OBO Foundry)

# Changes

- Made one file of `MFOMD.owl`, the file of the same release it imports (`MD-core.owl`), and the 3 files that one imports in turn. The file as published is `MFOMD.owl` (7,116 bytes, sha256 `378d88f742231ffe249ce2b0b42283f3126f427f70962de087d89b05a5582534`), https://raw.githubusercontent.com/jannahastings/mental-functioning-ontology/ba59d2c92dfa5c3190c8cba636687c1ef2fa06f2/ontology/MFOMD.owl; the files merged into it:
  - `ontology/internal/MD-core.owl` (206,744 bytes, sha256 `4d743e3d346c88a12f757f03c5c9faed2238cb714ca87f714a96c58b33bfde5d`), https://raw.githubusercontent.com/jannahastings/mental-functioning-ontology/ba59d2c92dfa5c3190c8cba636687c1ef2fa06f2/ontology/internal/MD-core.owl (of the same release, at the same commit)
  - `ontology/external/bfo-properties-slim.owl` (8,883 bytes, sha256 `374ad68dd6fe73e2222f1872d532b2d9aec3f51f1b20ce2a80124d5379f3c11c`), https://raw.githubusercontent.com/jannahastings/mental-functioning-ontology/ba59d2c92dfa5c3190c8cba636687c1ef2fa06f2/ontology/external/bfo-properties-slim.owl (of the same release, at the same commit)
  - `ontology/external/doid-slim.owl` (477,781 bytes, sha256 `d6a89d7f6c7c9caa156f3f26f8e8253ece6e5282d53d919b40b90043ced738ae`), https://raw.githubusercontent.com/jannahastings/mental-functioning-ontology/ba59d2c92dfa5c3190c8cba636687c1ef2fa06f2/ontology/external/doid-slim.owl (of the same release, at the same commit)
  - `ontology-metadata.owl` (74,339 bytes, sha256 `63c6d8ee767d16a3cddec52fc94beb47836ee682c54ce409652a9f9cfe3c55af`), https://raw.githubusercontent.com/information-artifact-ontology/ontology-metadata/df95ab2e067ddfbdc7ecb4455ce5875d19551c05/ontology-metadata.owl (IAO's metadata module of 2019-08-26, from its own repository, tag v2019-08-26)

  Everything in them is kept as it is, apart from the header of each imported file (its ontology IRI, what is said of it and its `owl:imports`) and the `owl:imports` of those files in `MFOMD.owl`.
- The import of `http://purl.obolibrary.org/obo/MF/internal/MF-core.owl` (`ontology/internal/MF-core.owl`, 68,170 bytes, sha256 `2c08d6c6b9ccb2113bd9e0e881e88015a5291b853a4089874a90d992621e5a5e`, https://raw.githubusercontent.com/jannahastings/mental-functioning-ontology/ba59d2c92dfa5c3190c8cba636687c1ef2fa06f2/ontology/internal/MF-core.owl), the core module of the Mental Functioning Ontology (MF), which MFOMD also imports whole, replaced with an import of `http://purl.obolibrary.org/obo/MF.owl`, the package `obo/mf@2025-07-08`, which holds everything in it apart from 3 annotations that `MF.owl`, edited later, words differently:
  - the definition of MF_0000044: "A capability that …" in MF-core.owl, "A personal capability that …" in MF.owl
  - the definition of MF_0000070 (memory): MF.owl adds "which creates and sustains a cognitive representation of X for the duration of remembering"
  - the label of MF_0000043: "capability" in MF-core.owl, "personal capability" in MF.owl
- The import of `http://purl.obolibrary.org/obo/MF.owl`, a whole ontology, is kept (see the dependencies).
- The import of `http://purl.obolibrary.org/obo/ogms.owl`, a whole ontology, is kept (see the dependencies).
- Written as Turtle (the files as published are RDF/XML).

Nothing else changed.

# License file

`legalcode.txt`: The plain-text legal code of the license, https://creativecommons.org/licenses/by/3.0/legalcode.txt. A source of the package, not kept in the folder.
