# Setting transform convention (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/transformations/transform_convention`](https://schemas.httk.org/defs/v0.1/properties/transformations/transform_convention.md)**  
**Definition name:** `transform_convention`

**Property name:** Setting transform convention  
**Description:** The rule that fixed a published setting transform among the valid ones.  
**Type:** string  

The change of basis from the IT-standard setting of a space-group type to another setting is defined only up to an element of the normalizer of the standard group, and normalizer elements can permute Wyckoff letters within a Wyckoff set.
The published transforms make one documented choice per setting, and the published Wyckoff letters of every setting are derived from the same choice, so a position keeps its letter when it is mapped between settings with the published transforms.
This field names the rule that made the choice for the transform it accompanies, whose `affine_transformation` holds `matrix` P and `vector` p with `x_setting = P*x_standard + p`.

**Requirements/Conventions**:

- The value MUST be one of:

    - `identity`: the setting is the IT-standard (reference) setting itself; the transform is the identity.
    - `ita_axis_permutation`: an orthorhombic setting (space groups 16 to 74) named by an axis permutation (`ba-c`, `cab`, `-cba`, `bca`, `a-cb`); the transform is the pure signed axis permutation named by the setting code, with no origin shift.
    - `ita_origin_shift`: origin choice 1 of one of the 24 space-group types with two origin choices, whose reference setting is origin choice 2; the transform is the pure translation that moves the origin to the inversion centre.
      Of the translations that do so, the one for which the transported Wyckoff letters agree with the International Tables tabulation of the origin-choice-1 setting is used.
    - `ita_origin_shift_and_axis_permutation`: an orthorhombic origin-choice-1 setting in a permuted axis setting; the origin shift above followed by the axis permutation.
    - `cctbx`: every remaining setting (monoclinic cell choices and unique axes, rhombohedral axes); the change-of-basis operator computed by cctbx.
      The International Tables tabulate Wyckoff letters for monoclinic settings only for unique axis b and unique axis c, cell choice 1, where this choice agrees with them; for the other monoclinic settings no tabulation exists, and other software can make another choice.

- The field accompanies the transform of a setting (`hall_to_it_std_transform`, the records of `spacegroup_setting_transforms`) and the transform of an alias setting label (`aliases`, `setting_alias_wyckoff_letters`).

**Examples:**

- `"identity"`
- `"ita_origin_shift"`

**Formats:** [[JSON](transform_convention.json)] [[MD](transform_convention.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/transform_convention",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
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
}
```