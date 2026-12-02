# Full Hermann-Mauguin symbols in old notation of the alias labels (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/spacegroups/hm_full_old_aliases`](https://schemas.httk.org/defs/v0.1/properties/spacegroups/hm_full_old_aliases.md)**  
**Definition name:** `hm_full_old_aliases`

**Property name:** Full Hermann-Mauguin symbols in old notation of the alias labels  
**Description:** The older full Hermann-Mauguin symbols, from before the `e`-glide notation, of the alias labels of a setting.  
**Type:** list  

The list is parallel to `hm_entry_aliases`: its i-th entry is the `hm_full_old` symbol of the setting under the i-th alias label.

**Requirements/Conventions**:

- The field is present only where `hm_entry_aliases` is present and the setting has an older symbol (the three space group 68 origin-choice-1 settings with two labels), and then it has one entry per alias label.
- The entries follow the conventions of `hm_full_old`.

**Examples:**

- `["C 2/c 2/c 2/b"]`
- `["B 2/b 2/a 2/b"]`

**Formats:** [[JSON](hm_full_old_aliases.json)] [[MD](hm_full_old_aliases.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/spacegroups/hm_full_old_aliases",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Full Hermann-Mauguin symbols in old notation of the alias labels",
    "x-optimade-type": "list",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "hm_full_old_aliases",
        "label": "hm_full_old_aliases_spacegroups"
    },
    "type": [
        "array",
        "null"
    ],
    "description": "The older full Hermann-Mauguin symbols, from before the `e`-glide notation, of the alias labels of a setting.\n\nThe list is parallel to `hm_entry_aliases`: its i-th entry is the `hm_full_old` symbol of the setting under the i-th alias label.\n\n**Requirements/Conventions**:\n\n- The field is present only where `hm_entry_aliases` is present and the setting has an older symbol (the three space group 68 origin-choice-1 settings with two labels), and then it has one entry per alias label.\n- The entries follow the conventions of `hm_full_old`.",
    "x-optimade-unit": "inapplicable",
    "items": {
        "x-optimade-type": "string",
        "type": [
            "string",
            "null"
        ],
        "description": "The older full symbol of one alias label.",
        "x-optimade-unit": "inapplicable"
    },
    "examples": [
        [
            "C 2/c 2/c 2/b"
        ],
        [
            "B 2/b 2/a 2/b"
        ]
    ]
}
```