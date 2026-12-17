OpenCloning_LinkML, by OpenCloning. A LinkML data model for OpenCloning. Schema id: https://opencloning.github.io/OpenCloning_LinkML

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-11-02.
The schema file is from https://github.com/OpenCloning/OpenCloning_LinkML/blob/v1.0.0/src/opencloning_linkml/schema/opencloning_linkml.yaml, the file at the release tag `v1.0.0`.
The file is a remote source.

Notes:

- 53 classes, 12 slots, 7 enums; schema id https://opencloning.github.io/OpenCloning_LinkML.
- Listed in the LinkML Schema Registry as `OpenCloning_LinkML`, https://github.com/OpenCloning/OpenCloning_LinkML.

# Copyright

Licensed under the MIT License: https://opensource.org/licenses/MIT (as stated in the schema itself).

# Changes

The changes below are in `opencloning-linkml.patch.yaml`, a JSON Patch applied to the file when the package is published.

- `attributes` of 25 classes written as a map by name instead of a list of one-key maps.

Revision 2026-12-17 of 1.0.0: the changes from "Revision 2026-12-17" on are new in it. The rest is as 1.0.0 was published.

Revision 2026-12-17:

- Attribute `Type` of `PlannotateAnnotationReport` renamed to `feature_type`, with `Type` as an alias. It became `type` as a LinkML name, the same as the slot `type` the class inherits from `AnnotationReport`, so they clashed. It holds the feature type column of pLannotate's report.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the OpenCloning/OpenCloning_LinkML repository, at the same tag as the schema, https://github.com/OpenCloning/OpenCloning_LinkML/blob/v1.0.0/LICENSE. A source of the package, not kept in the folder.
