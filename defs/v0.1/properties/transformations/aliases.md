# Setting-label aliases of a setting transform (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/transformations/aliases`](https://schemas.httk.org/defs/v0.1/properties/transformations/aliases.md)**  
**Definition name:** `aliases`

**Property name:** Setting-label aliases of a setting transform  
**Description:** Further International Tables setting labels of a Hall setting, each with the setting transform that belongs to that label.  
**Type:** list  

Three Hall settings of space group 68 (origin choice 1) carry two International Tables setting labels each (`68:1`/`68:1ba-c`, `68:1cab`/`68:1-cba`, `68:1bca`/`68:1a-cb`).
Their symmetry operations are identical, but the conventional transforms to the standard setting differ between the two labels, by an element of the normalizer of the standard group, and so do the Wyckoff letters of some positions.
The containing setting-transform record describes the primary label (its own `hm_entry`); this list describes the other label.

**Requirements/Conventions**:

- It is present only on the setting-transform records of Hall settings with more than one setting label, and MUST be omitted, not empty, otherwise.
- Each item MUST contain `setting_it_nc` and `hm_entry` (the alias label), `transform_convention` and `affine_transformation` (the transform belonging to that label).
- `affine_transformation` holds `matrix` P and `vector` p with `x_setting = P*x_standard + p`, as for the containing record, which it shares `hall_entry`, `it_number` and `to_hall_entry` with.
- The alias `hm_entry` values are keys of the H-M-entry index of the dataset and resolve to the containing record.
- The Wyckoff letters a position has under an alias label are listed in `setting_alias_wyckoff_letters` of the space-group record.

**Examples:**

- `[{"setting_it_nc": "68:1ba-c", "hm_entry": "C c c b:1", "transform_convention": "ita_origin_shift_and_axis_permutation", "affine_transformation": {"matrix": [["0", "1", "0"], ["1", "0", "0"], ["0", "0", "-1"]], "vector": ["3/4", "0", "1/4"]}}]`

**Formats:** [[JSON](aliases.json)] [[MD](aliases.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/aliases",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Setting-label aliases of a setting transform",
    "x-optimade-type": "list",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "aliases",
        "label": "aliases_transformations"
    },
    "x-optimade-unit": "inapplicable",
    "type": [
        "array",
        "null"
    ],
    "description": "Further International Tables setting labels of a Hall setting, each with the setting transform that belongs to that label.\n\nThree Hall settings of space group 68 (origin choice 1) carry two International Tables setting labels each (`68:1`/`68:1ba-c`, `68:1cab`/`68:1-cba`, `68:1bca`/`68:1a-cb`).\nTheir symmetry operations are identical, but the conventional transforms to the standard setting differ between the two labels, by an element of the normalizer of the standard group, and so do the Wyckoff letters of some positions.\nThe containing setting-transform record describes the primary label (its own `hm_entry`); this list describes the other label.\n\n**Requirements/Conventions**:\n\n- It is present only on the setting-transform records of Hall settings with more than one setting label, and MUST be omitted, not empty, otherwise.\n- Each item MUST contain `setting_it_nc` and `hm_entry` (the alias label), `transform_convention` and `affine_transformation` (the transform belonging to that label).\n- `affine_transformation` holds `matrix` P and `vector` p with `x_setting = P*x_standard + p`, as for the containing record, which it shares `hall_entry`, `it_number` and `to_hall_entry` with.\n- The alias `hm_entry` values are keys of the H-M-entry index of the dataset and resolve to the containing record.\n- The Wyckoff letters a position has under an alias label are listed in `setting_alias_wyckoff_letters` of the space-group record.",
    "items": {
        "x-optimade-type": "dictionary",
        "x-optimade-unit": "inapplicable",
        "type": [
            "object"
        ],
        "description": "One alias setting label with its own setting transform.",
        "required": [
            "setting_it_nc",
            "hm_entry",
            "transform_convention",
            "affine_transformation"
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
            "affine_transformation": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/symmetry/affine_transformation",
                "title": "Affine transformation",
                "x-optimade-type": "dictionary",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "affine_transformation",
                    "label": "affine_transformation_symmetry"
                },
                "x-optimade-unit": "inapplicable",
                "type": [
                    "object",
                    "null"
                ],
                "description": "An affine transformation acting on fractional crystallographic coordinates.\n\nAn invertible affine transformation preserves collinearity and parallelism, but need not preserve Euclidean distances or angles.\nA singular affine map can collapse a line or plane to a lower-dimensional image.\nThe transformation is represented by a 3 by 3 matrix and a 3-vector, both serialized with exact string entries.\nWith column vectors, the map is `u_out = matrix * u_in + vector`; matrix rows specify the three output components.\nThe containing property identifies whether `u_in` denotes fractional coordinates or abstract Wyckoff parameters and identifies the input and output settings.\nNo wrapping modulo lattice translations is implicit in this equation; apply any required periodic reduction only in the specified output setting.\nThe transformation may, for example, represent an operation within one setting, a setting transform, a subgroup embedding, a normalizer representative, or a parametric coordinate map for a Wyckoff-position orbit representative.\nWhen used as a parametric coordinate map, the matrix may be singular because special Wyckoff positions can constrain or identify parameters.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary with the following keys:\n\n    - **matrix**: REQUIRED; Exact 3x3 matrix.\n      Matrix part of the affine transformation.\n      It MUST be represented as a list of three row lists, each containing three exact rational entries represented as strings.\n\n    - **vector**: REQUIRED; List of 3 Fractions (String).\n      Translation or origin-shift vector of the affine transformation in fractional coordinates.\n\n    - **xyz**: OPTIONAL; String.\n      Coordinate expression for the affine transformation in `x,y,z` notation when available.\n      It MUST express the same affine map as `matrix` and `vector`, using `x,y,z` for the input components.\n\n    - **det**: OPTIONAL; Integer.\n      Determinant of `matrix` when the generator emits it.\n\n    - **is\\_orthogonal**: OPTIONAL; Boolean.\n      Whether the linear part preserves the crystallographic metric family specified by the containing setting; this is not a test of the fractional matrix against the Cartesian identity metric.",
                "properties": {
                    "matrix": {
                        "x-optimade-type": "list",
                        "x-optimade-unit": "inapplicable",
                        "x-optimade-dimensions": {
                            "names": [
                                "dim_lattice",
                                "dim_lattice"
                            ],
                            "sizes": [
                                3,
                                3
                            ]
                        },
                        "type": [
                            "array",
                            "null"
                        ],
                        "description": "Exact 3 by 3 matrix part of the affine transformation.",
                        "items": {
                            "x-optimade-type": "list",
                            "x-optimade-unit": "inapplicable",
                            "x-optimade-dimensions": {
                                "names": [
                                    "dim_lattice"
                                ],
                                "sizes": [
                                    3
                                ]
                            },
                            "type": [
                                "array"
                            ],
                            "description": "One row of the exact 3 by 3 matrix.",
                            "items": {
                                "$id": "https://schemas.httk.org/defs/v0.1/properties/core/fraction",
                                "title": "Fraction",
                                "x-optimade-type": "string",
                                "x-optimade-definition": {
                                    "label": "fraction_core",
                                    "kind": "property",
                                    "version": "0.1.0",
                                    "format": "1.3",
                                    "name": "fraction"
                                },
                                "type": [
                                    "string",
                                    "null"
                                ],
                                "description": "A numerical representation formed as the quotient of two numbers represented as a string.",
                                "examples": [
                                    "2/3",
                                    "5/42",
                                    "10",
                                    "0"
                                ],
                                "x-optimade-unit": "inapplicable"
                            }
                        }
                    },
                    "vector": {
                        "x-optimade-type": "list",
                        "x-optimade-unit": "inapplicable",
                        "x-optimade-dimensions": {
                            "names": [
                                "dim_lattice"
                            ],
                            "sizes": [
                                3
                            ]
                        },
                        "type": [
                            "array",
                            "null"
                        ],
                        "description": "Exact fractional-coordinate vector part of the affine transformation.",
                        "items": {
                            "$id": "https://schemas.httk.org/defs/v0.1/properties/core/fraction",
                            "title": "Fraction",
                            "x-optimade-type": "string",
                            "x-optimade-definition": {
                                "label": "fraction_core",
                                "kind": "property",
                                "version": "0.1.0",
                                "format": "1.3",
                                "name": "fraction"
                            },
                            "type": [
                                "string",
                                "null"
                            ],
                            "description": "A numerical representation formed as the quotient of two numbers represented as a string.",
                            "examples": [
                                "2/3",
                                "5/42",
                                "10",
                                "0"
                            ],
                            "x-optimade-unit": "inapplicable"
                        }
                    },
                    "xyz": {
                        "$id": "https://schemas.httk.org/defs/v0.1/properties/symmetry/op_xyz",
                        "title": "Operation xyz",
                        "x-optimade-type": "string",
                        "x-compatibility": [
                            "https://schemas.optimade.org/defs/v1.2/properties/optimade/common/symmetry_operation_xyz",
                            "https://www.iucr.org/__data/iucr/cifdic_html/2/cif_sym.dic/Ispace_group_symop.operation_xyz.html"
                        ],
                        "x-optimade-definition": {
                            "kind": "property",
                            "version": "0.1.0",
                            "format": "1.3",
                            "name": "op_xyz",
                            "label": "op_xyz_symmetry"
                        },
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Coordinate operation expressed in the algebraic xyz form, also known as Jones' faithful representation (Bradley & Cracknell, 1972: pp. 35-37; adapted for computer strings).\n\nThe following definition is adapted from (and meant to be compatible with) the IUCr symCIF version 1.0.1 dictionary definition of `_space_group_symop.operation_xyz` referenced to: International Tables for Crystallography (2002). Volume A, Space-group symmetry, edited by Th. Hahn, 5th. ed. (Kluwer Academic Publishers).\nIt is available at: https://www.iucr.org/__data/iucr/cifdic_html/2/cif_sym.dic/Ispace_group_symop.operation_xyz.html\n\nIf W is a matrix representation of the rotational part of the symmetry operation defined by the positions and signs of x, y and z, and w is a column of translations defined by the fractions, an equivalent position X' is generated from a given position X by the equation: X' = WX + w.",
                        "x-undef-pattern": "^([-+]?[xyz]([-+][xyz])?([-+](1/2|[12]/3|[1-3]/4|[1-5]/6))?|[-+]?(1/2|[12]/3|[1-3]/4|[1-5]/6)([-+][xyz]([-+][xyz])?)?),([-+]?[xyz]([-+][xyz])?([-+](1/2|[12]/3|[1-3]/4|[1-5]/6))?|[-+]?(1/2|[12]/3|[1-3]/4|[1-5]/6)([-+][xyz]([-+][xyz])?)?),([-+]?[xyz]([-+][xyz])?([-+](1/2|[12]/3|[1-3]/4|[1-5]/6))?|[-+]?(1/2|[12]/3|[1-3]/4|[1-5]/6)([-+][xyz]([-+][xyz])?)?)$",
                        "examples": [
                            "-x,-y,z",
                            "x,1/2-y,1/2+z"
                        ]
                    },
                    "det": {
                        "x-optimade-type": "integer",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Determinant of the matrix part when emitted by the generator.\nThis optional integer annotation MUST equal the exact determinant of `matrix`; its absence does not imply determinant one.\nRational matrices can have noninteger determinants, in which case this integer annotation is omitted."
                    },
                    "is_orthogonal": {
                        "x-optimade-type": "boolean",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "boolean",
                            "null"
                        ],
                        "description": "Whether the matrix part is an isometry of the setting's metric, i.e. it preserves every metric tensor of the setting's crystal family expressed in this basis.\nFor a same-setting matrix `M` and metric tensor `g`, the criterion is `M^T g M = g` for every positive-definite metric in that family.\nThis is orthogonality with respect to the actual (generally non-Cartesian) lattice metric, not orthogonality of the matrix as a plain array: hexagonal sixfold rotations are isometries, whereas a cell-enlarging transform is not."
                    }
                },
                "examples": [
                    {
                        "matrix": [
                            [
                                "-1",
                                "0",
                                "0"
                            ],
                            [
                                "0",
                                "-1",
                                "0"
                            ],
                            [
                                "0",
                                "0",
                                "1"
                            ]
                        ],
                        "vector": [
                            "0",
                            "0",
                            "0"
                        ],
                        "xyz": "-x,-y,z",
                        "det": 1,
                        "is_orthogonal": true
                    }
                ]
            }
        }
    },
    "examples": [
        [
            {
                "setting_it_nc": "68:1ba-c",
                "hm_entry": "C c c b:1",
                "transform_convention": "ita_origin_shift_and_axis_permutation",
                "affine_transformation": {
                    "matrix": [
                        [
                            "0",
                            "1",
                            "0"
                        ],
                        [
                            "1",
                            "0",
                            "0"
                        ],
                        [
                            "0",
                            "0",
                            "-1"
                        ]
                    ],
                    "vector": [
                        "3/4",
                        "0",
                        "1/4"
                    ]
                }
            }
        ]
    ]
}
```