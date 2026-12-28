Organic Flow Battery Ontology (OFBO), by Fraunhofer Institute for Algorithms and Scientific Computing SCAI. Represents molecular, electrochemical, computational, degradation, and provenance information relevant to organic redox flow battery research. Ontology IRI: https://w3id.org/ofbo

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-12-23.
The file is stored in this folder, made one file from the release's files (see Changes); the original is from https://raw.githubusercontent.com/rfb-predictor/OFBO/v1.2.1/ontology/OFBO.ttl.

Notes:

- 128 classes, 11 properties in its own namespace, https://w3id.org/ofbo#.
- The version is the one the file states.
- Keywords picked by hand: OFBO, Organic Flow Battery Ontology, redox flow batteries, electrochemistry, energy storage, molecular properties (from the vocabulary's title and description), and Bioregistry's keywords: battery, ontology.

# Copyright

Licensed under CC0 1.0: https://creativecommons.org/publicdomain/zero/1.0/ (as stated in the file itself).

The file also holds terms copied from other ontologies, from the files merged into it (see Changes). Their licenses:

- Chemical Methods Ontology (CHMO): CC BY 4.0 (as stated by OBO Foundry)
- Materials Design Ontology (MDO): MIT License (as stated by the index's package `mdo/mdo-full@1.0`)
- PROV-O, the PROV Ontology: W3C Software and Document License (2015-05-13) (as stated by the index's package `w3c/prov-o@2013`)
- QUDT (Quantities, Units, Dimensions and Types): CC BY 4.0 (as stated by Bioregistry)

# Changes

- Made one file of `OFBO.ttl` and the 4 files of the same release it imports. The file as published is `OFBO.ttl` (277,791 bytes, sha256 `51c946082d291341139b3a3271f016171f8b217b745576871030cac308f4f09c`), https://raw.githubusercontent.com/rfb-predictor/OFBO/v1.2.1/ontology/OFBO.ttl; the files it imports, at the same tag, `v1.2.1`:
  - `ontology/imports/chmo-subset.ttl` (3,995 bytes, sha256 `708cda37c22dfd1e8f1c3fd2be9e462a5e7230ff01943d26674628ca72728216`), https://raw.githubusercontent.com/rfb-predictor/OFBO/v1.2.1/ontology/imports/chmo-subset.ttl
  - `ontology/imports/mdo-subset.ttl` (4,871 bytes, sha256 `382ee1063fc888c92145d343d39add69f941a7fd1a48a3d7426fb9552e7e8416`), https://raw.githubusercontent.com/rfb-predictor/OFBO/v1.2.1/ontology/imports/mdo-subset.ttl
  - `ontology/imports/prov-o-subset.ttl` (27,895 bytes, sha256 `7aab9b1c5aaa6ef8c93fcc773c85a8f63358bf89d71aad8d68b7c686f82610a8`), https://raw.githubusercontent.com/rfb-predictor/OFBO/v1.2.1/ontology/imports/prov-o-subset.ttl
  - `ontology/imports/qudt-subset.ttl` (5,386 bytes, sha256 `8c627fa3caa0eb7362b118ea743bb656786fe610cff700f8feb3d2ddd184f2f6`), https://raw.githubusercontent.com/rfb-predictor/OFBO/v1.2.1/ontology/imports/qudt-subset.ttl

  Everything in them is kept as it is, apart from the header of each imported file (its ontology IRI and what is said of it) and the `owl:imports` of those files in `OFBO.ttl`.

Nothing else changed.

# License file

`legalcode.txt`: The plain-text legal code of the license, https://creativecommons.org/publicdomain/zero/1.0/legalcode.txt. A source of the package, not kept in the folder.
