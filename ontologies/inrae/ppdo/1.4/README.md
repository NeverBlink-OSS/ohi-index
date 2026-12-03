BBCH-based Plant Phenological Description Ontology, by INRAE. This RDF file contains an extension of the SKOS model to model the development stages (or phenological stages) of cultivated plants. Ontology IRI: https://opendata.inrae.fr/ppd-def

Depends on `w3c/prov-o@2013`, `w3c/skos-owl1-dl@2009`.

Package created (its files downloaded or sources' hashes created) on 2026-12-01.
The ontology file is from https://forge.inrae.fr/bsv/phenologicalstages/-/raw/master/ppdo_ontology_latest.owl.
That is upstream's file. AgroPortal keeps the same file as submission 26 of PPDO, https://agroportal.eu/ontologies/PPDO, taken from that URL on 2026-01-23.
The file is stored in this folder, because it was changed, see below.

Notes:

- 537 classes, 3 properties, 6 individuals in its own namespace, https://opendata.inrae.fr/ppd-def#.
- The version is the one the file states.
- AgroPortal acronym `PPDO`.

# Copyright

Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ (as stated by AgroPortal, https://agroportal.eu/ontologies/PPDO. Neither the ontology file nor its repository states a license, so the registry's is taken).

# Changes

- Converted from OWL/XML to Turtle with ROBOT, as the index takes no OWL/XML. The file as published is `ppdo_ontology_latest.owl` (1,305,124 bytes, sha256 `aa07c48eb314cb8169459f925eaf023806c4123d7ac89eda62677d59764df0a4`). Both hold the same axioms, except that the Turtle file declares 6 entities the original uses without declaring them.
- 2 `xsd:decimal` literals, which the conversion wrote bare, as integers (read as `xsd:integer` in Turtle), written with quote marks and their type.
- Removed the prefix `1.4:` (`https://opendata.inrae.fr/ppd-def/1.4#`), declared but not used: a Turtle prefix name can't start with a digit, so the converted file doesn't parse with it.

Nothing else changed.

# License file

`legalcode.txt`: The plain-text legal code of the license, https://creativecommons.org/licenses/by/4.0/legalcode.txt. A source of the package, not kept in the folder.
