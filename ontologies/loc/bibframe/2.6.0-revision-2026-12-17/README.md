BIBFRAME vocabulary, by Network Development and MARC Standards Office. The Bibframe vocabulary consists of RDF classes and properties used for the description of items cataloged principally by libraries, but may also be used to describe items cataloged by museums and archives. Ontology IRI: http://id.loc.gov/ontologies/bibframe/

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-11-30.
The ontology file is from https://raw.githubusercontent.com/lcnetdev/bibframe-ontology/v2.6/bibframe.rdf.
That is the file `bibframe.rdf` at the release tag `v2.6` of the lcnetdev/bibframe-ontology repository, https://github.com/lcnetdev/bibframe-ontology/blob/v2.6/bibframe.rdf.
BioPortal keeps the same file as submission 11 of BIBFRAME, https://bioportal.bioontology.org/ontologies/BIBFRAME.
The file is stored in this folder, because it was changed, see below.

Notes:

- 214 classes, 219 properties in its own namespace, http://id.loc.gov/ontologies/bibframe/.
- The version is the one the file states.
- BioPortal acronym `BIBFRAME`.

# Copyright

Licensed under CC0 1.0: https://creativecommons.org/publicdomain/zero/1.0/ (as stated in the file itself).

# Changes

- `dcterms:issued` and `dcterms:modified` of the ontology, typed `xsd:dateTime`, written without the type. Each value stands on a line of its own, with the line breaks and spaces around it part of the text. The text doesn't fit the type, so the type is dropped and the text kept as it is.

Nothing else changed.

Revision 2026-12-17 of 2.6.0: the files are as 2.6.0 was published. Only `ohi-package.yaml` changed: it gives each license with its file (`licensing`), which the hub now requires.

# License file

`legalcode.txt`: The plain-text legal code of the license, https://creativecommons.org/publicdomain/zero/1.0/legalcode.txt. A source of the package, not kept in the folder.
