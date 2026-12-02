# Extended Hermann-Mauguin symbols in old notation of the alias labels (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/spacegroups/hm_extended_old_aliases`](https://schemas.httk.org/defs/v0.1/properties/spacegroups/hm_extended_old_aliases.md)**  
**Definition name:** `hm_extended_old_aliases`

**Property name:** Extended Hermann-Mauguin symbols in old notation of the alias labels  
**Description:** The older extended Hermann-Mauguin symbols, from before the `e`-glide notation, of the alias labels of a setting.  
**Type:** list  

The list is parallel to `hm_entry_aliases`: its i-th entry is the `hm_extended_old` symbol of the setting under the i-th alias label.

**Requirements/Conventions**:

- The field is present only where `hm_entry_aliases` is present and the setting has an older symbol (the three space group 68 origin-choice-1 settings with two labels), and then it has one entry per alias label.
- The entries follow the conventions of `hm_extended_old`.

**Examples:**

- `["C c c b\n n n a"]`

**Formats:** [[JSON](hm_extended_old_aliases.json)] [[MD](hm_extended_old_aliases.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/spacegroups/hm_extended_old_aliases",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Extended Hermann-Mauguin symbols in old notation of the alias labels",
    "x-optimade-type": "list",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "hm_extended_old_aliases",
        "label": "hm_extended_old_aliases_spacegroups"
    },
    "type": [
        "array",
        "null"
    ],
    "description": "The older extended Hermann-Mauguin symbols, from before the `e`-glide notation, of the alias labels of a setting.\n\nThe list is parallel to `hm_entry_aliases`: its i-th entry is the `hm_extended_old` symbol of the setting under the i-th alias label.\n\n**Requirements/Conventions**:\n\n- The field is present only where `hm_entry_aliases` is present and the setting has an older symbol (the three space group 68 origin-choice-1 settings with two labels), and then it has one entry per alias label.\n- The entries follow the conventions of `hm_extended_old`.",
    "x-optimade-unit": "inapplicable",
    "items": {
        "x-optimade-type": "string",
        "type": [
            "string",
            "null"
        ],
        "description": "The older extended symbol of one alias label.",
        "x-optimade-unit": "inapplicable"
    },
    "examples": [
        [
            "C c c b\n n n a"
        ]
    ]
}
```