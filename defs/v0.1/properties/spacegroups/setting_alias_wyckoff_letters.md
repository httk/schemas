# Wyckoff letters under alias setting labels (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/spacegroups/setting_alias_wyckoff_letters`](https://schemas.httk.org/defs/v0.1/properties/spacegroups/setting_alias_wyckoff_letters.md)**  
**Definition name:** `setting_alias_wyckoff_letters`

**Property name:** Wyckoff letters under alias setting labels  
**Description:** Wyckoff letters of the positions of a Hall setting under each of its other International Tables setting labels.  
**Type:** list  

Three Hall settings of space group 68 (origin choice 1) carry two International Tables setting labels each (`68:1`/`68:1ba-c`, `68:1cab`/`68:1-cba`, `68:1bca`/`68:1a-cb`).
The symmetry operations are the same, but the conventional transforms to the standard setting differ between the two labels (see `/defs/v0.1/properties/transformations/aliases`), and since Wyckoff letters are transported through the published setting transform, so do the letters of some positions.
The record's own `wyckoff` letters are those of its own label (`setting_it_nc`, `hm_entry`); this list gives, for each other label of the Hall setting, the letter every position carries under that label.
In a collection with one record per Hall setting (`spacegroups`) the record's label is the primary label and the list names the alias labels (`hm_entry_aliases`); in a collection with one record per label (`spacegroups_per_hm_entry`) each label has its own record, and the list of the alias label's record names the primary label.

**Requirements/Conventions**:

- It is present only on the records of Hall settings with alias setting labels (the three settings above), and MUST be omitted, not empty, otherwise.
- There is one item per other label; where the record carries `setting_it_nc_aliases` and `hm_entry_aliases`, the items are in their order.
- Each item MUST contain:

    - **setting\_it\_nc** and **hm\_entry**: the other label.
    - **transform\_convention**: the rule that fixed the setting transform of the other label.
    - **letters**: one pair for every Wyckoff position of the record, with `letter`, the position's letter in this record, and `alias_letter`, its letter under the other label.
      The pairs are in the order of the `wyckoff` list (reverse alphabetical by `letter`, `α` first), every letter of the record occurs exactly once as `letter`, and the `alias_letter` values are a permutation of the same letters.

Example: in `C c c a:1` (Hall `C 2 2 -1ac`) the positions `e` and `f`, and `c` and `d`, exchange their letters under the alias label `C c c b:1`; the other positions keep theirs.

**Examples:**

- `[{"setting_it_nc": "68:1ba-c", "hm_entry": "C c c b:1", "transform_convention": "ita_origin_shift_and_axis_permutation", "letters": [{"letter": "i", "alias_letter": "i"}, {"letter": "h", "alias_letter": "h"}, {"letter": "g", "alias_letter": "g"}, {"letter": "f", "alias_letter": "e"}, {"letter": "e", "alias_letter": "f"}, {"letter": "d", "alias_letter": "c"}, {"letter": "c", "alias_letter": "d"}, {"letter": "b", "alias_letter": "b"}, {"letter": "a", "alias_letter": "a"}]}]`

**Formats:** [[JSON](setting_alias_wyckoff_letters.json)] [[MD](setting_alias_wyckoff_letters.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/spacegroups/setting_alias_wyckoff_letters",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Wyckoff letters under alias setting labels",
    "x-optimade-type": "list",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "setting_alias_wyckoff_letters",
        "label": "setting_alias_wyckoff_letters_spacegroups"
    },
    "x-optimade-unit": "inapplicable",
    "type": [
        "array",
        "null"
    ],
    "description": "Wyckoff letters of the positions of a Hall setting under each of its other International Tables setting labels.\n\nThree Hall settings of space group 68 (origin choice 1) carry two International Tables setting labels each (`68:1`/`68:1ba-c`, `68:1cab`/`68:1-cba`, `68:1bca`/`68:1a-cb`).\nThe symmetry operations are the same, but the conventional transforms to the standard setting differ between the two labels (see `/defs/v0.1/properties/transformations/aliases`), and since Wyckoff letters are transported through the published setting transform, so do the letters of some positions.\nThe record's own `wyckoff` letters are those of its own label (`setting_it_nc`, `hm_entry`); this list gives, for each other label of the Hall setting, the letter every position carries under that label.\nIn a collection with one record per Hall setting (`spacegroups`) the record's label is the primary label and the list names the alias labels (`hm_entry_aliases`); in a collection with one record per label (`spacegroups_per_hm_entry`) each label has its own record, and the list of the alias label's record names the primary label.\n\n**Requirements/Conventions**:\n\n- It is present only on the records of Hall settings with alias setting labels (the three settings above), and MUST be omitted, not empty, otherwise.\n- There is one item per other label; where the record carries `setting_it_nc_aliases` and `hm_entry_aliases`, the items are in their order.\n- Each item MUST contain:\n\n    - **setting\\_it\\_nc** and **hm\\_entry**: the other label.\n    - **transform\\_convention**: the rule that fixed the setting transform of the other label.\n    - **letters**: one pair for every Wyckoff position of the record, with `letter`, the position's letter in this record, and `alias_letter`, its letter under the other label.\n      The pairs are in the order of the `wyckoff` list (reverse alphabetical by `letter`, `\u03b1` first), every letter of the record occurs exactly once as `letter`, and the `alias_letter` values are a permutation of the same letters.\n\nExample: in `C c c a:1` (Hall `C 2 2 -1ac`) the positions `e` and `f`, and `c` and `d`, exchange their letters under the alias label `C c c b:1`; the other positions keep theirs.",
    "items": {
        "x-optimade-type": "dictionary",
        "x-optimade-unit": "inapplicable",
        "type": [
            "object"
        ],
        "description": "Wyckoff letters under one other setting label.",
        "required": [
            "setting_it_nc",
            "hm_entry",
            "transform_convention",
            "letters"
        ],
        "properties": {
            "setting_it_nc": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/spacegroups/setting_it_nc",
                "title": "International Tables setting code n:c",
                "x-optimade-type": "string",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "setting_it_nc",
                    "label": "setting_it_nc_spacegroups"
                },
                "type": [
                    "string",
                    "null"
                ],
                "description": "International Tables setting identifier in `n:c` notation.\n\nThe part before the colon is the International Tables space-group number.\nThe part after the colon is the coordinate-system or origin-choice qualifier used to distinguish settings that share the same IT number.\n\n**Requirements/Conventions**:\n\n- Triclinic, hexagonal, and many unique settings use only the IT number, for example `1`.\n- Monoclinic settings use qualifiers such as `b1`, `-b1`, `c2`, or `a3`.\n- Orthorhombic settings use qualifiers such as `abc`, `cab`, `1abc`, or `2bca` when needed.\n- Tetragonal and cubic origin choices use qualifiers such as `1` and `2`; trigonal axis choices use qualifiers such as `H` and `R`.",
                "x-optimade-unit": "inapplicable",
                "examples": [
                    "1",
                    "2"
                ]
            },
            "hm_entry": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/spacegroups/hm_entry",
                "title": "Hermann-Mauguin entry",
                "x-optimade-type": "string",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "hm_entry",
                    "label": "hm_entry_spacegroups"
                },
                "type": [
                    "string",
                    "null"
                ],
                "description": "The Hermann-Mauguin entry label for a conventional space-group setting from table A1.4.2.7 of the [International Tables for Crystallography (2006). Volume B, Reciprocal space. ISBN: 978-0-7923-6592-1, doi:10.1107/97809553602060000102](https://doi.org/10.1107/97809553602060000102).\n\nThe symbol is a full Hermann-Mauguin-style setting label, except that:\n\n* The older glide-plane letters are used, rather than the newer `e` notation introduced in the Fourth Edition of the International Tables for Crystallography (1995) for the space groups Aem2 (39), Aea2 (41), Cmce (64), Cmme (67) and Ccce (68).\n* When necessary to disambiguate the 530 conventional settings, an origin-choice suffix (`:1`, `:2`) is used.\n\n**Requirements/Conventions**:\n\n- The value MUST be written as a plain string with spaces between Hermann-Mauguin symbol parts.\n- The disambiguation suffix MUST be a colon `:`  and an integer appended to the string without whitespace, for example `:1` or `:2`.\n\nThis lookup key preserves capitalization and spaces: unlike `hall_entry`, it is not lowercased or underscore-normalized.\nH-M entries and their aliases are resolved through the dataset's H-M-entry index; more than one conventional label can identify the same generated Hall record.\nThis label selects a setting convention; use the embedded affine operations to perform coordinate transformations.",
                "x-optimade-unit": "inapplicable",
                "examples": [
                    "P 1",
                    "C c c a:1",
                    "C c c b:2"
                ]
            },
            "transform_convention": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/transform_convention",
                "title": "Setting transform convention",
                "x-optimade-type": "string",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "transform_convention",
                    "label": "transform_convention_transformations"
                },
                "type": [
                    "string",
                    "null"
                ],
                "description": "The rule that fixed a published setting transform among the valid ones.\n\nThe change of basis from the IT-standard setting of a space-group type to another setting is defined only up to an element of the normalizer of the standard group, and normalizer elements can permute Wyckoff letters within a Wyckoff set.\nThe published transforms make one documented choice per setting, and the published Wyckoff letters of every setting are derived from the same choice, so a position keeps its letter when it is mapped between settings with the published transforms.\nThis field names the rule that made the choice for the transform it accompanies, whose `affine_transformation` holds `matrix` P and `vector` p with `x_setting = P*x_standard + p`.\n\n**Requirements/Conventions**:\n\n- The value MUST be one of:\n\n    - `identity`: the setting is the IT-standard (reference) setting itself; the transform is the identity.\n    - `ita_axis_permutation`: an orthorhombic setting (space groups 16 to 74) named by an axis permutation (`ba-c`, `cab`, `-cba`, `bca`, `a-cb`); the transform is the pure signed axis permutation named by the setting code, with no origin shift.\n    - `ita_origin_shift`: origin choice 1 of one of the 24 space-group types with two origin choices, whose reference setting is origin choice 2; the transform is the pure translation that moves the origin to the inversion centre.\n      Of the translations that do so, the one for which the transported Wyckoff letters agree with the International Tables tabulation of the origin-choice-1 setting is used.\n    - `ita_origin_shift_and_axis_permutation`: an orthorhombic origin-choice-1 setting in a permuted axis setting; the origin shift above followed by the axis permutation.\n    - `cctbx`: every remaining setting (monoclinic cell choices and unique axes, rhombohedral axes); the change-of-basis operator computed by cctbx.\n      The International Tables tabulate Wyckoff letters for monoclinic settings only for unique axis b and unique axis c, cell choice 1, where this choice agrees with them; for the other monoclinic settings no tabulation exists, and other software can make another choice.\n\n- The field accompanies the transform of a setting (`hall_to_it_std_transform`, the records of `spacegroup_setting_transforms`) and the transform of an alias setting label (`aliases`, `setting_alias_wyckoff_letters`).",
                "x-optimade-unit": "inapplicable",
                "enum": [
                    "identity",
                    "ita_axis_permutation",
                    "ita_origin_shift",
                    "ita_origin_shift_and_axis_permutation",
                    "cctbx",
                    null
                ],
                "examples": [
                    "identity",
                    "ita_origin_shift"
                ]
            },
            "letters": {
                "x-optimade-type": "list",
                "x-optimade-unit": "inapplicable",
                "type": [
                    "array"
                ],
                "description": "Pairs mapping each Wyckoff letter of the record to its letter under the other label, in the order of the `wyckoff` list.",
                "items": {
                    "x-optimade-type": "dictionary",
                    "x-optimade-unit": "inapplicable",
                    "type": [
                        "object"
                    ],
                    "description": "The letter of one Wyckoff position in this record and under the other label.",
                    "required": [
                        "letter",
                        "alias_letter"
                    ],
                    "properties": {
                        "letter": {
                            "x-optimade-type": "string",
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "string"
                            ],
                            "description": "Wyckoff letter of the position in this record, i.e. under the record's own setting label."
                        },
                        "alias_letter": {
                            "x-optimade-type": "string",
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "string"
                            ],
                            "description": "Wyckoff letter of the same position under the setting label of the containing item."
                        }
                    }
                }
            }
        }
    },
    "examples": [
        [
            {
                "setting_it_nc": "68:1ba-c",
                "hm_entry": "C c c b:1",
                "transform_convention": "ita_origin_shift_and_axis_permutation",
                "letters": [
                    {
                        "letter": "i",
                        "alias_letter": "i"
                    },
                    {
                        "letter": "h",
                        "alias_letter": "h"
                    },
                    {
                        "letter": "g",
                        "alias_letter": "g"
                    },
                    {
                        "letter": "f",
                        "alias_letter": "e"
                    },
                    {
                        "letter": "e",
                        "alias_letter": "f"
                    },
                    {
                        "letter": "d",
                        "alias_letter": "c"
                    },
                    {
                        "letter": "c",
                        "alias_letter": "d"
                    },
                    {
                        "letter": "b",
                        "alias_letter": "b"
                    },
                    {
                        "letter": "a",
                        "alias_letter": "a"
                    }
                ]
            }
        ]
    ]
}
```