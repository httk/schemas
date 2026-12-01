# Inferred symbol row (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/spacegroups/inferred`](https://schemas.httk.org/defs/v0.1/properties/spacegroups/inferred.md)**  
**Definition name:** `inferred`

**Property name:** Inferred symbol row  
**Description:** Whether the Hermann-Mauguin symbols of a space-group symbol row were synthesized rather than transcribed from the International Tables symbol table.  
**Type:** boolean  

**Requirements/Conventions**:

- The value is true when International Tables Volume A table 1.5.4.4 has no row of its own for this exact setting, so that the symbols of the row were synthesized from a sibling setting of the same space-group type, and false when they are transcribed from the setting's own row.
- The synthesized rows are origin choice 1 of the space-group types whose standard setting is origin choice 2, the rhombohedral-axes settings, and settings that the table collapses into one row (three origin-choice-2 settings of No. 68); in the published table they are 40 of the 527 rows.
- It is present on every row of `spacegroup_symbols`.

Examples: true for `R 3:r` (setting `146:R`) and `C c c a:1` (setting `68:1`); false for `P 1`.

**Examples:**

- `true`
- `false`

**Formats:** [[JSON](inferred.json)] [[MD](inferred.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/spacegroups/inferred",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Inferred symbol row",
    "x-optimade-type": "boolean",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "inferred",
        "label": "inferred_spacegroups"
    },
    "type": [
        "boolean",
        "null"
    ],
    "description": "Whether the Hermann-Mauguin symbols of a space-group symbol row were synthesized rather than transcribed from the International Tables symbol table.\n\n**Requirements/Conventions**:\n\n- The value is true when International Tables Volume A table 1.5.4.4 has no row of its own for this exact setting, so that the symbols of the row were synthesized from a sibling setting of the same space-group type, and false when they are transcribed from the setting's own row.\n- The synthesized rows are origin choice 1 of the space-group types whose standard setting is origin choice 2, the rhombohedral-axes settings, and settings that the table collapses into one row (three origin-choice-2 settings of No. 68); in the published table they are 40 of the 527 rows.\n- It is present on every row of `spacegroup_symbols`.\n\nExamples: true for `R 3:r` (setting `146:R`) and `C c c a:1` (setting `68:1`); false for `P 1`.",
    "x-optimade-unit": "inapplicable",
    "examples": [
        true,
        false
    ]
}
```