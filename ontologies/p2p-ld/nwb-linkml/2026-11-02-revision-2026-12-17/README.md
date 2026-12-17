nwb-schema-language, by p2p-ld. Translating NWB schema language to linkml. Schema id: https://w3id.org/p2p_ld/nwb-schema-language

Depends on no other package.

Package created (its files downloaded or sources' hashes created) on 2026-11-02.
The schema file is from https://github.com/p2p-ld/nwb-linkml/blob/77a852913c0ae036ca7285a3e5e5dc04fa3e8954/nwb_schema_language/src/nwb_schema_language/schema/nwb_schema_language.yaml, the file at commit 77a852913c0ae036ca7285a3e5e5dc04fa3e8954 of the default branch (the repository has no stable release tag).
The file is a remote source.

Notes:

- 13 classes, 31 slots, 3 enums; schema id https://w3id.org/p2p_ld/nwb-schema-language.
- Listed in the LinkML Schema Registry as `nwb-linkml`, https://github.com/p2p-ld/nwb-linkml.
- The version is the download date.

# Copyright

Licensed under the GNU General Public License 3.0, version 3 only: https://www.gnu.org/licenses/gpl-3.0.html (as stated in the schema itself). No notice says "or any later version", so by section 14 of the GPL only version 3 applies (SPDX `GPL-3.0-only`).

# Changes

The changes below are in `nwb-linkml.patch.yaml`, a JSON Patch applied to the file when the package is published.

- Permissible values `*`, `?` and `+` of `QuantityEnum` renamed to `asterisk`, `question_mark` and `plus_sign`, each with the original as an alias.

Revision 2026-12-17 of 2026-11-02: the changes from "Revision 2026-12-17" on are new in it. The rest is as 2026-11-02 was published.

Revision 2026-12-17:

- Removed the permissible value `utf-8` of `FlatDtype`, kept as an alias of `utf8`, which has the same description (8-bit Unicode). It became `utf8` as a LinkML name, the same as `utf8`, so they clashed.

Nothing else changed.

# License file

`LICENSE`: The LICENSE of the p2p-ld/nwb-linkml repository, at the same commit as the schema, https://github.com/p2p-ld/nwb-linkml/blob/77a852913c0ae036ca7285a3e5e5dc04fa3e8954/LICENSE. A source of the package, not kept in the folder.
