# Extended Hermann-Mauguin symbol in old notation (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/spacegroups/hm_extended_old`](https://schemas.httk.org/defs/v0.1/properties/spacegroups/hm_extended_old.md)**  
**Definition name:** `hm_extended_old`

**Property name:** Extended Hermann-Mauguin symbol in old notation  
**Description:** The older extended Hermann-Mauguin symbol of the record's `hm_entry`, from before the `e`-glide notation of the International Tables (2002) replaced it.  
**Type:** string  

Hermann-Mauguin symbols describe crystallographic space groups using lattice-centering symbols and symmetry-element symbols. The setting-specific fields describe the concrete Hall/International Tables setting of the current record. The `*_std` fields describe the IT-standard setting for the space-group type and can therefore be identical across multiple settings with the same IT number.

**Requirements/Conventions**:

- The plain string form uses spaces between symbol parts where this is needed for unambiguous parsing.
- The extended symbol MAY contain multiple lines; line breaks and spacing encode the alignment used in International Tables extended symbols.
- Older-symbol fields are present only on the settings of the space-group types whose symbols the `e`-glide notation changed (Nos. 39, 41, 64, 67 and 68).
- The older symbols of the further labels of a setting (`hm_entry_aliases`) are in `hm_extended_old_aliases`.

**Examples:**

- `"A b m 2\n c c 21"`
- `"C 2 m b\n 21 a a"`

**Formats:** [[JSON](hm_extended_old.json)] [[MD](hm_extended_old.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/spacegroups/hm_extended_old",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Extended Hermann-Mauguin symbol in old notation",
    "x-optimade-type": "string",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "hm_extended_old",
        "label": "hm_extended_old_spacegroups"
    },
    "type": [
        "string",
        "null"
    ],
    "description": "The older extended Hermann-Mauguin symbol of the record's `hm_entry`, from before the `e`-glide notation of the International Tables (2002) replaced it.\n\nHermann-Mauguin symbols describe crystallographic space groups using lattice-centering symbols and symmetry-element symbols. The setting-specific fields describe the concrete Hall/International Tables setting of the current record. The `*_std` fields describe the IT-standard setting for the space-group type and can therefore be identical across multiple settings with the same IT number.\n\n**Requirements/Conventions**:\n\n- The plain string form uses spaces between symbol parts where this is needed for unambiguous parsing.\n- The extended symbol MAY contain multiple lines; line breaks and spacing encode the alignment used in International Tables extended symbols.\n- Older-symbol fields are present only on the settings of the space-group types whose symbols the `e`-glide notation changed (Nos. 39, 41, 64, 67 and 68).\n- The older symbols of the further labels of a setting (`hm_entry_aliases`) are in `hm_extended_old_aliases`.",
    "x-optimade-unit": "inapplicable",
    "examples": [
        "A b m 2\n c c 21",
        "C 2 m b\n 21 a a"
    ]
}
```