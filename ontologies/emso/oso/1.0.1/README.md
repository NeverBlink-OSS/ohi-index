Observatories of the Seas Ontology (OSO), by Ifremer. Ontology describing coastal and open seas observatories, including all EMSO observatories as part of the European Multidisciplinary Seafloor and Water Column Observatories infrastructure. Ontology IRI: https://w3id.org/earthsemantics/OSO

Depends on `foaf/foaf@2014-01-14`, `w3c/owl@2009`, `w3c/rdfs@2026-10-20`, `w3c/skos-owl1-dl@2009`.

Package created (its files downloaded or sources' hashes created) on 2026-11-30.
The ontology file is from https://raw.githubusercontent.com/emso-eric/oso-ontology/v1.0.1/OSO.ttl.
That is the file `OSO.ttl` at the release tag `v1.0.1` of the emso-eric/oso-ontology repository, https://github.com/emso-eric/oso-ontology/blob/v1.0.1/OSO.ttl.
EarthPortal keeps the same file as submission 13 of OSO, https://earthportal.eu/ontologies/OSO.
The file is stored in this folder, because it was changed, see below.

Notes:

- 13 classes, 52 properties, 319 individuals in its own namespace, https://w3id.org/earthsemantics/OSO#; 1 of the terms deprecated.
- The version is the one the file states.
- EarthPortal acronym `OSO`.

# Copyright

Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ (as stated in the file itself).

# Changes

- Removed `dcterms:title rdfs:subPropertyOf dcterms:title`, and the same triple for `dcterms:date` and `dcterms:identifier`. Every property is a subproperty of itself, so the triple says nothing. The file states the same of 10 other Dublin Core terms, annotation properties; those triples stay.

Nothing else changed.

# License file

`legalcode.txt`: The plain-text legal code of the license, https://creativecommons.org/licenses/by/4.0/legalcode.txt. A source of the package, not kept in the folder.
