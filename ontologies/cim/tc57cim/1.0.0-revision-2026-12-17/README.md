IEC Common Information Model, by Netbeheer Nederland. IEC TC57 CIM for power system and electricity grid data, as a LinkML schema generated from the official Sparx EA UML project. Schema id: https://cim.ucaiug.io/ns#TC57CIM

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-10-30.
The ontology file is from https://github.com/netbeheernederland/tc57cim/releases/download/v1.0.0/im_tc57cim.schema.linkml.yml, the asset of release `v1.0.0` (2025-03-19).
The release download redirects to a signed URL that expires, so it cannot be a source.
The repository's `information_models/im_tc57cim.schema.linkml.yml` at `v1.0.0` is not the same file as the release asset: it has no `version`.
So the file is stored in this folder.

Notes:

- Release `v1.1.0` (2025-07-16) holds the same schema; its asset differs only in `version`.

# Copyright

Copyright Netbeheer Nederland. Licensed under the Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0 (as stated in the LICENSE of the repository, https://github.com/netbeheernederland/tc57cim, not in the file).

# Changes

The changes below are in `im_tc57cim.schema.linkml.patch.yaml`, a JSON Patch applied to the file when the package is published. The file in this folder is the release asset as published.

- Renamed the permissible value `%` of `UOMType` and `OASISMeasType` to `PERCENT`, with `%` as an alias.

Revision 2026-12-17 of 1.0.0: the changes from "Revision 2026-12-17" on are new in it. The rest is as 1.0.0 was published.

Revision 2026-12-17:

- Permissible values renamed, each with the original as an alias and its `meaning` kept: `M` of `UnitMultiplier` to `mega`; `P` of `UnitMultiplier` to `peta`; `Y` of `UnitMultiplier` to `yotta`; `Z` of `UnitMultiplier` to `zetta`; `M` of `TimeIntervalKind` to `month`; `H` of `UnitSymbol` to `henry`; `M` of `UnitSymbol` to `nautical_mile` (the ohi-hub interpretation, as the schema does not describe it: in IEC CIM `UnitSymbol` `M` is the nautical mile; a comment on the value says so); `S` of `UnitSymbol` to `siemens`. Each had the same name as another value but for case (such as `p`, pico, and `P`, peta), and LinkML names ignore case, so they clashed.
- Attributes `DER Function` of `EndDeviceGroup` and `Quantity` of `Point` renamed to `DERFunctions` and `Quantities`, each with the original as an alias and its `slot_uri` kept. They became the same LinkML names as the attributes `DERFunction` and `quantity` of the same classes, so they clashed. Both are the multivalued one of their pair.
- Added the class `Any` (`class_uri: linkml:Any`), the range that holds any value, for the ranges below.
- `TroubleTicket` in `attributes` of `Location` made multivalued (was `0..1`), so that `ServiceLocation` (`0..*`) does not allow more values than it. A class may only narrow the number of values of an inherited slot.
- Range of `kind` in `attributes` of `Asset` changed from `AssetKind` to `Any`, so that `FACTSDevice` (`FACTSDeviceKind`), `Facility` (`string`), `StructureSupport` (`StructureSupportKind`), `UndergroundStructure` (`UndergroundStructureKind`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `AssetKind`.
- Range of `Controls` in `attributes` of `PowerSystemResource` changed from `Control` to `IdentifiedObject`, so that `HostControlArea` (`ControlAreaOperator`) can narrow it. A class may only narrow an inherited range, and those ranges are not derived from `Control`.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the netbeheernederland/tc57cim repository at the release tag `v1.0.0`, https://github.com/netbeheernederland/tc57cim/blob/v1.0.0/LICENSE. A source of the package, not kept in the folder.
