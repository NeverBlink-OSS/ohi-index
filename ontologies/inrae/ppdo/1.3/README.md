BBCH-based Plant Phenological Description Ontology, by INRAE. This RDF file contains an extension of the SKOS model to model the development stages (or phenological stages) of cultivated plants. Ontology IRI: https://opendata.inrae.fr/ppd-def

Depends on `w3c/prov-o@2013`, `w3c/skos-owl1-dl@2009`.

Package created (its files downloaded or sources' hashes created) on 2026-12-01.
The ontology file is from https://data.agroportal.eu/ontologies/PPDO/submissions/10/download.
That is the file AgroPortal keeps as submission 10 of PPDO, https://agroportal.eu/ontologies/PPDO, of 2024-04-30.
AgroPortal took it from https://forgemia.inra.fr/bsv/phenologicalstages/-/raw/master/ppdo_ontology_latest.owl, which serves another file now or answers only with a redirect, so the portal's copy is used.
AgroPortal serves its files only with an API key.
The file is stored in this folder, because it was changed, see below.

Notes:

- 535 classes, 3 properties, 4 individuals in its own namespace, https://opendata.inrae.fr/ppd-def#.
- The version is the one the file states.
- AgroPortal acronym `PPDO`.

# Copyright

Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ (as stated by AgroPortal, https://agroportal.eu/ontologies/PPDO. Neither the ontology file nor its repository states a license, so the registry's is taken).

# Changes

- Converted from OWL/XML to Turtle with ROBOT, as the index takes no OWL/XML. The file as published is `ppdo_ontology_latest.owl` (1,258,698 bytes, sha256 `88ddb03ee3e4e771344cb3035f5c3050898eb2c9fcd65cfdb7c3d95e18c4d460`). Both hold the same axioms, except that the Turtle file declares 6 entities the original uses without declaring them.
- Removed the prefix `1.3:` (`https://opendata.inrae.fr/ppd-def/1.3#`), declared but not used: a Turtle prefix name can't start with a digit, so the converted file doesn't parse with it.

Nothing else changed.

# License file

`legalcode.txt`: The plain-text legal code of the license, https://creativecommons.org/licenses/by/4.0/legalcode.txt. A source of the package, not kept in the folder.
