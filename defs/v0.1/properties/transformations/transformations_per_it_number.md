# Transformations per IT number (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/transformations/transformations_per_it_number`](https://schemas.httk.org/defs/v0.1/properties/transformations/transformations_per_it_number.md)**  
**Definition name:** `transformations_per_it_number`

**Property name:** Transformations per IT number  
**Description:** Standard-setting transformation data grouped by International Tables space-group number.  
**Type:** list  

Each list item contains the IT number as ordinary data together with all standard-setting transformation sections generated for that space-group type.
This representation avoids using IT numbers as JSON dictionary keys in the OPTIMADE-described payload.

**Requirements/Conventions**:

- It MUST be a list of dictionaries.
- Each dictionary MUST contain `it_number`.
- Each dictionary SHOULD contain the generated standard-setting transformation sections for that IT number.

**Examples:**

- `[{"it_number": 1, "continuous_normalizer": {"dimension": 3, "coordinate_system": "fractional", "basis_vectors": [["0", "0", "1"], ["0", "1", "0"], ["1", "0", "0"]]}}]`

**Formats:** [[JSON](transformations_per_it_number.json)] [[MD](transformations_per_it_number.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/transformations_per_it_number",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Transformations per IT number",
    "x-optimade-type": "list",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "transformations_per_it_number",
        "label": "transformations_per_it_number_transformations"
    },
    "x-optimade-unit": "inapplicable",
    "type": [
        "array",
        "null"
    ],
    "description": "Standard-setting transformation data grouped by International Tables space-group number.\n\nEach list item contains the IT number as ordinary data together with all standard-setting transformation sections generated for that space-group type.\nThis representation avoids using IT numbers as JSON dictionary keys in the OPTIMADE-described payload.\n\n**Requirements/Conventions**:\n\n- It MUST be a list of dictionaries.\n- Each dictionary MUST contain `it_number`.\n- Each dictionary SHOULD contain the generated standard-setting transformation sections for that IT number.",
    "items": {
        "x-optimade-type": "dictionary",
        "x-optimade-unit": "inapplicable",
        "type": [
            "object"
        ],
        "description": "Transformation record for one International Tables number.",
        "required": [
            "it_number"
        ],
        "properties": {
            "it_number": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/spacegroups/it_number",
                "title": "International Tables space-group number",
                "x-optimade-type": "integer",
                "x-compatibility": [
                    "https://schemas.optimade.org/defs/v1.2/properties/optimade/structures/space_group_it_number"
                ],
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "it_number",
                    "label": "it_number_spacegroups"
                },
                "type": [
                    "integer",
                    "null"
                ],
                "description": "The International Tables space-group number.\n\nThis integer identifies the space-group type numbered 1 through 230 in International Tables for Crystallography. Multiple Hall settings can share the same `it_number`.",
                "x-optimade-unit": "inapplicable",
                "examples": [
                    1,
                    5
                ]
            },
            "baernighausen": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/baernighausen",
                "title": "B\u00e4rnighausen subgroup transforms",
                "x-optimade-type": "list",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "baernighausen",
                    "label": "baernighausen_transformations"
                },
                "x-optimade-unit": "inapplicable",
                "type": [
                    "array",
                    "null"
                ],
                "description": "B\u00e4rnighausen subgroup transform table for one parent setting or space-group type.\n\nEntries describe generated embeddings of subgroup settings into the containing parent setting.\nEach list item groups transform records for one target subgroup, with the target stored as ordinary data rather than as a JSON dictionary key.\nTransform records follow `/defs/v0.1/properties/symmetry/basis_transform`.\n\n**Requirements/Conventions**:\n\n- It MUST be a list of dictionaries.\n- Each dictionary MUST contain either `target_hall_entry` or `target_it_number`, depending on whether the containing dataset is Hall-setting keyed or IT-number keyed.\n- Each dictionary MUST contain `transforms`, a list of basis-transform records.\n\nWriting the parent as G and the subgroup as H, the stored convention is `x_G = P*x_H + p` with column coordinate vectors.\nThe group index is `[G:H] = abs(det(P)) * n_symops(G) / n_symops(H)`, using the finite operation counts in each recorded cell.\nThe table covers exactly the relations of `maximal_subgroup_relations`: all translationengleiche maximal subgroups and the klassengleiche maximal subgroups of index 2, 3, 4, 5, 7 and 9, isomorphic ones included.\nThere is one transform record per conjugacy class, under G, of maximal subgroups of each (G, H, `index`): two subgroups are in the same class exactly when one is the image of the other under an operation of G (lattice translations included), so every maximal subgroup of G within that scope is obtained by conjugating the subgroup of exactly one record with an operation of G.\nSubgroups related only by an element of the affine normalizer of G that is not in G are different embeddings for a structure with a given cell and have records of their own.\nEach record carries `conjugacy_class` (1, 2, ...) and `n_conjugate_subgroups`; records of one target are ordered by (`index`, `conjugacy_class`), and their number for a relation equals its `n_subgroup_conjugacy_classes`.\nThe transformation of class 1 agrees with the International Tables subgroup listing where there is one; every record is derived from or verified against an explicitly constructed subgroup.\nIn an IT-number keyed (standard-setting) table, a target with the same IT number as the parent lists the maximal isomorphic subgroups.\nIn a Hall-setting keyed table, every record is the exact transport of the standard-setting record to the parent Hall setting and to each Hall setting of the subgroup type, with the same `index`, `conjugacy_class` and `n_conjugate_subgroups`; pairs with the same Hall setting on both sides are not listed there (they are in `isomorphic_subgroups`), so the list is empty for P1.\nMaximal isomorphic subgroups of higher prime index form infinite series and are not listed.\n`wyckoff_splitting` uses the published representative conventions in both settings, including when a Hall-setting row is transported from the standard setting.",
                "items": {
                    "x-optimade-type": "dictionary",
                    "x-optimade-unit": "inapplicable",
                    "type": [
                        "object"
                    ],
                    "description": "B\u00e4rnighausen transform group for one target subgroup.",
                    "required": [
                        "transforms"
                    ],
                    "properties": {
                        "target_hall_entry": {
                            "x-optimade-type": "string",
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "string",
                                "null"
                            ],
                            "description": "Target Hall entry when the containing dataset is Hall-setting keyed."
                        },
                        "target_it_number": {
                            "x-optimade-type": "integer",
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "integer",
                                "null"
                            ],
                            "description": "Target International Tables number when the containing dataset is IT-number keyed."
                        },
                        "transforms": {
                            "x-optimade-type": "list",
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "array"
                            ],
                            "description": "Basis transforms for this target subgroup.",
                            "items": {
                                "$id": "https://schemas.httk.org/defs/v0.1/properties/symmetry/basis_transform",
                                "title": "Basis transformation",
                                "x-optimade-type": "dictionary",
                                "x-optimade-definition": {
                                    "kind": "property",
                                    "version": "0.1.0",
                                    "format": "1.3",
                                    "name": "basis_transform",
                                    "label": "basis_transform_symmetry"
                                },
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "object",
                                    "null"
                                ],
                                "description": "One crystallographic transform between coordinate descriptions, settings, cells, or related group embeddings.\n\nThe affine map itself is stored in the embedded `affine_transformation` field.\nThe parent property defines the source and target coordinate systems and the precise role of the transform.\nFor a subgroup embedding the convention is `x_G = P*x_H + p`, where `P = affine_transformation.matrix` and `p = affine_transformation.vector`.\nThe columns of `P` are the subgroup cell vectors expressed in the parent fractional basis, and `p` is the subgroup origin expressed in that basis.\nThus conversion of parent coordinates to subgroup coordinates uses `x_H = P^-1*(x_G-p)`, not the forward affine map.\nUseful, for example, for representing setting changes, subgroup embeddings, isomorphic subgroup transforms, normalizer representatives, and same-space-group affine images.\nThis property is not limited to symmetry operations within one fixed setting; the matrix may be non-orthogonal or have determinant different from one when the transform changes cell or basis.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary with the following keys:\n\n    - **affine\\_transformation**: REQUIRED; Dictionary.\n      Exact affine map for the transform, using exact rational matrix and vector entries.\n      The coordinate convention and source/target interpretation are supplied by the parent property.\n\n    - **index**: OPTIONAL; Integer or null.\n      Index metadata whose interpretation is defined by the parent property.\n      Common uses include the subgroup index for subgroup embeddings, the cell index for isomorphic subgroup transforms, or an ordinal representative index in a finite transform table.\n\n    - **subgroup\\_type**: OPTIONAL; String.\n      Translation/point-symmetry classification when supplied for a subgroup embedding.\n      The value MUST be `t` for a translationengleiche subgroup or `k` for a klassengleiche subgroup.\n      It MUST be omitted for identity embeddings and general subgroups that lose both translations and point symmetry, and for transforms that are not subgroup embeddings.\n      Presence of `t` or `k` alone does not certify maximality; the containing relation table supplies that information.\n\n    - **k\\_subtype**: OPTIONAL; String or null.\n      Klassengleiche subtype when the transform describes a klassengleiche subgroup relation.\n      The value MUST be `loss_of_centering_translation` or `enlarged_unit_cell` for klassengleiche relations and null or omitted otherwise.\n\n    - **conjugacy\\_class**: OPTIONAL; Integer.\n      1-based ordinal of the conjugacy class, under the parent group, of the maximal subgroups that the transform represents within its relation (parent, subgroup type, `index`).\n      Present on B\u00e4rnighausen subgroup transforms and on backward-lift transforms, where it joins the criteria to the B\u00e4rnighausen record they belong to.\n\n    - **n\\_conjugate\\_subgroups**: OPTIONAL; Integer.\n      Number of subgroups in the conjugacy class identified by `conjugacy_class`.\n\n    - **is\\_maximal**: OPTIONAL; Boolean.\n      Whether the subgroup described by an isomorphic-subgroup transform is a maximal subgroup of the parent.\n\n    - **coset\\_id**: OPTIONAL; Integer.\n      Identifier of the affine-normalizer coset represented by a normalizer coset record; records with the same value represent the same coset.\n\n    - **compatible\\_systems**: OPTIONAL; List of strings.\n      Reference-setting metric families whose every metric tensor is preserved by the linear part of this very record after transport to the actual setting basis.\n      This is used for bounded affine normalizer representatives.\n\n    - **operation\\_kind**: OPTIONAL; String.\n      Categorical label for normalizer-type representatives.\n      The value MUST be `euclidean` for Euclidean normalizer operations, `orthogonal_affine` for the signed-permutation affine normalizer subset, or `affine` for the bounded unimodular affine normalizer table.\n      It MUST be omitted when the transform is a setting transform, subgroup embedding, or other transform for which no normalizer operation class applies.\n\n    - **wyckoff\\_splitting**: OPTIONAL; List.\n      Wyckoff-position splitting metadata induced by the transform when available.\n      The list is grouped by explicit parent Wyckoff letter.\n\n    - **criteria**: OPTIONAL; List.\n      Backward-lift constraint metadata induced by the transform when available.\n      The list is grouped by explicit parent Wyckoff letter.",
                                "properties": {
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
                                    },
                                    "index": {
                                        "x-optimade-type": "integer",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "integer",
                                            "null"
                                        ],
                                        "description": "Index metadata whose interpretation is supplied by the parent property."
                                    },
                                    "subgroup_type": {
                                        "x-optimade-type": "string",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "string"
                                        ],
                                        "description": "International Tables subgroup-type label when applicable.",
                                        "enum": [
                                            "t",
                                            "k"
                                        ]
                                    },
                                    "k_subtype": {
                                        "x-optimade-type": "string",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "string",
                                            "null"
                                        ],
                                        "description": "Klassengleiche subtype when applicable; follows the cell-dependent convention defined in `/defs/v0.1/properties/transformations/k_subtype`.",
                                        "enum": [
                                            "loss_of_centering_translation",
                                            "enlarged_unit_cell",
                                            null
                                        ]
                                    },
                                    "conjugacy_class": {
                                        "x-optimade-type": "integer",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "integer",
                                            "null"
                                        ],
                                        "description": "1-based ordinal of the conjugacy class, under the parent group G, of the maximal subgroups represented by this subgroup transform within its relation (G, H, `index`), where H is the space-group type of the subgroup.\n\n**Requirements/Conventions**:\n\n- Two subgroups of G are in the same class exactly when one is the image of the other under an operation of G, lattice translations included.\n  Subgroups related only by an element of the affine normalizer of G that is not in G are in different classes: for a structure with a given cell they are different symmetry reductions, in general with different Wyckoff splittings.\n- Every maximal subgroup of G of type H and the given index is obtained by conjugating the subgroup of exactly one record with an operation of G.\n- The classes of one relation are numbered 1, 2, ..., `n_subgroup_conjugacy_classes` of the corresponding `maximal_subgroup_relations` record, without gaps, and the transforms of one target are ordered by (`index`, `conjugacy_class`).\n- Class 1 is the representative whose transformation agrees with the International Tables subgroup listing where there is one; the further classes follow in a deterministic order without further meaning.\n- In `baernighausen` the field is present on every record, and a Hall-setting record keeps the ordinal of the standard-setting record it is transported from.\n  In `backward_lift_criteria` it identifies, together with the parent IT number, `target_it_number` and `index`, the `baernighausen` record whose splitting the criteria refer to; the first three alone do not identify a record.\n- It MUST be omitted on transforms that are not maximal-subgroup embeddings of a B\u00e4rnighausen table.\n\nExample: Pnma (No. 62) has two classes of index-2 subgroups of type P2\u2081/c (P2\u2081/n11 and P112\u2081/a), with `conjugacy_class` 1 and 2.",
                                        "examples": [
                                            1,
                                            2
                                        ]
                                    },
                                    "n_conjugate_subgroups": {
                                        "x-optimade-type": "integer",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "integer",
                                            "null"
                                        ],
                                        "description": "Number of subgroups in the conjugacy class, under the parent group G, of the subgroup described by this transform.\n\n**Requirements/Conventions**:\n\n- It is the number of distinct subgroups obtained by conjugating the listed subgroup with the operations of G, lattice translations included, i.e. the index of the normalizer of the subgroup in G; it is 1 exactly when the subgroup is normal in G.\n- It is present together with `conjugacy_class` and MUST be omitted where that field is.\n\nExamples: 1 for P-1 (No. 2) to P1 (index 2); 3 for each of the three classes of index-3 subgroups of Pnma of the same type (cell tripled along one axis).",
                                        "examples": [
                                            1,
                                            3
                                        ]
                                    },
                                    "is_maximal": {
                                        "x-optimade-type": "boolean",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "boolean",
                                            "null"
                                        ],
                                        "description": "Whether the subgroup H described by an isomorphic-subgroup transform is a maximal subgroup of the parent G: H is a proper subgroup and no subgroup lies strictly between H and G.\n\n**Requirements/Conventions**:\n\n- It is present on every record of `isomorphic_subgroups` and MUST be omitted elsewhere.\n- An isomorphic subgroup has the full point group of G, so H is maximal exactly when no lattice that is invariant under the point group lies strictly between the translation lattices of H and G; the value is decided by that criterion, not by the index.\n- Subgroups of index 2, 3, 5 and 7 are always maximal, those of index 6 and 8 never, and those of index 4 and 9 in some cases only.\n- The index-1 record describes G itself and has the value false.\n\nExample: in P4 (No. 75) the index-9 subgroup with a' = 3a, b' = 3b is maximal (true), while the one with c' = 9c is not (false).",
                                        "examples": [
                                            true,
                                            false
                                        ]
                                    },
                                    "coset_id": {
                                        "x-optimade-type": "integer",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "integer",
                                            "null"
                                        ],
                                        "description": "Identifier of the affine-normalizer coset that a normalizer coset record represents.\n\nThe cosets are those of the affine normalizer of the space group G modulo G and the continuous normalizer translations.\nTwo records of one setting have the same `coset_id` exactly when they differ by an operation of G combined with a continuous normalizer translation, i.e. when they represent the same coset.\n\n**Requirements/Conventions**:\n\n- It is the zero-based ordinal of the coset among the distinct cosets of the bounded unimodular-integer list (`affine_normalizer_cosets`, or `symops` of `affine_normalizer`), from 0 to `n_distinct_cosets` - 1.\n  The cosets are numbered in the order of the `xyz` of their first record in the reference setting in which the search is done (`search_hall_entry`).\n- The signed-permutation list (`orthogonal_affine_normalizer_cosets`, or `symops` of `orthogonal_affine_normalizer`) uses the same identifiers for the same cosets and need not contain every identifier.\n- Every setting of a space-group type lists the conjugates of the reference-setting records record by record, so a coset has the same identifier in every setting of the type.\n- It is not a list position: a coset is listed once per metric witness (see `compatible_systems`), all its records carry its identifier, and both lists are ordered by `coset_id`.\n  Consumers MUST select or group records by the value of `coset_id`.\n  To use one operation per coset, take the first record of each `coset_id`; to filter on a target metric family, take per `coset_id` the first record whose `compatible_systems` lists it.\n- It is present on every affine-normalizer coset record and MUST be omitted elsewhere.\n\nExample: P4 (No. 75) lists 11 records for 7 cosets, with the identifiers 0, 1, 1, 2, 3, 3, 4, 5, 5, 6, 6.",
                                        "examples": [
                                            0,
                                            6
                                        ]
                                    },
                                    "compatible_systems": {
                                        "x-optimade-type": "list",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "array",
                                            "null"
                                        ],
                                        "description": "Crystal metric families, named by reference-setting crystal system, whose metric tensors are all preserved by the linear part of this record.\nEach family is the full linear space of metric tensors of that crystal system in the reference setting (including unconstrained cross terms), transported to the basis of the actual setting.\nMonoclinic reference metrics use unique axis b; trigonal and hexagonal reference metrics both use hexagonal axes with a = b and gamma = 120 degrees.\nThese labels describe the tested metric families, not a reassignment of the space group's crystal system or the accidental metric symmetry of a particular specimen.\nThe list is exactly the set of families preserved by the stored matrix, in the order triclinic to cubic.\nOther elements of the same affine-normalizer coset have other linear parts and can preserve other families; a coset is therefore listed with further records (same `coset_id`) until every family preserved by some element of the coset is listed by a record whose own matrix preserves it.\nThe first record of a coset is the element preserving the most families, and a further record is added only for a family that no earlier record of the coset lists.",
                                        "items": {
                                            "x-optimade-type": "string",
                                            "x-optimade-unit": "inapplicable",
                                            "type": [
                                                "string"
                                            ],
                                            "description": "One compatible crystal-system label.",
                                            "enum": [
                                                "triclinic",
                                                "monoclinic",
                                                "orthorhombic",
                                                "tetragonal",
                                                "trigonal",
                                                "hexagonal",
                                                "cubic"
                                            ]
                                        }
                                    },
                                    "operation_kind": {
                                        "x-optimade-type": "string",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "string"
                                        ],
                                        "description": "Categorical label for normalizer-type representatives.",
                                        "enum": [
                                            "euclidean",
                                            "orthogonal_affine",
                                            "affine"
                                        ]
                                    },
                                    "wyckoff_splitting": {
                                        "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/wyckoff_splitting",
                                        "title": "Wyckoff splitting",
                                        "x-optimade-type": "list",
                                        "x-optimade-definition": {
                                            "kind": "property",
                                            "version": "0.2.0",
                                            "format": "1.3",
                                            "name": "wyckoff_splitting",
                                            "label": "wyckoff_splitting_transformations"
                                        },
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "array",
                                            "null"
                                        ],
                                        "description": "Wyckoff-position splitting data associated with a subgroup or same-space-group transform.\n\nEach list item gives the split of one parent Wyckoff position.\nThe parent Wyckoff letter is stored in the `parent` field rather than as a JSON dictionary key.\n\n**Requirements/Conventions**:\n\n- It MUST be a list of dictionaries.\n- Each dictionary MUST contain `parent`, the Wyckoff letter in the parent setting.\n- Each dictionary MUST contain `splits`, an ordered list of subgroup Wyckoff-position assignments, each carrying its target representative expression and exact affine map.\n\nFor an embedding `x_G = P*x_H + p`, the split records partition the parent orbit, expressed in the subgroup cell, into distinct subgroup orbits.\nFor each piece let `A` be the first three columns of `affine` and `b` its last column.\nThen `q_H = A*q_G + b`, where `q_G` is a fractional coordinate on the parent's published `first_orbit` branch and `q_H` is on the child's published representative branch.\nThe input is the actual parent representative coordinate, not its free-parameter vector; first evaluate the parent's `orbit[0]` map when starting from parameters.\nThe piece's `xyz` names the child representative branch and MUST equal that child's `first_orbit`; it is not a rendering of the piece's `affine` map on parent coordinates.\nRepeated child letters are meaningful: they identify different child orbits with the same Wyckoff type and MUST NOT be deduplicated by letter.\nFor generic parent parameters, expanding all split pieces under the subgroup gives disjoint orbits whose union is the transformed parent orbit in the subgroup cell.\nTheir multiplicities sum to `abs(det(P)) * parent_multiplicity`; this factor accounts for the cells and is not generally the full subgroup index.\nKeep the exact affine offsets when evaluating the maps; wrapping parent coordinates before applying a non-unimodular map can select a different child orbit.",
                                        "items": {
                                            "x-optimade-type": "dictionary",
                                            "x-optimade-unit": "inapplicable",
                                            "type": [
                                                "object"
                                            ],
                                            "description": "Splitting data for one parent Wyckoff position.",
                                            "required": [
                                                "parent",
                                                "splits"
                                            ],
                                            "properties": {
                                                "parent": {
                                                    "x-optimade-type": "string",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "string"
                                                    ],
                                                    "description": "Parent Wyckoff letter."
                                                },
                                                "splits": {
                                                    "x-optimade-type": "list",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "array"
                                                    ],
                                                    "description": "Ordered split records for this parent Wyckoff letter.",
                                                    "items": {
                                                        "x-optimade-type": "dictionary",
                                                        "x-optimade-unit": "inapplicable",
                                                        "type": [
                                                            "object"
                                                        ],
                                                        "description": "One Wyckoff split record.",
                                                        "required": [
                                                            "letter",
                                                            "xyz",
                                                            "affine"
                                                        ],
                                                        "properties": {
                                                            "letter": {
                                                                "x-optimade-type": "string",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "string"
                                                                ],
                                                                "description": "Subgroup Wyckoff letter assigned by this split branch."
                                                            },
                                                            "xyz": {
                                                                "x-optimade-type": "string",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "string"
                                                                ],
                                                                "description": "Coordinate expression for the split branch."
                                                            },
                                                            "affine": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "x-optimade-dimensions": {
                                                                    "names": [
                                                                        "dim_lattice",
                                                                        "_httk_dim_affine"
                                                                    ],
                                                                    "sizes": [
                                                                        3,
                                                                        4
                                                                    ]
                                                                },
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "Exact affine representation for the split branch as a 3 by 4 augmented matrix.\nEach row holds the three linear coefficients followed by the translation component, all as exact fraction strings.",
                                                                "items": {
                                                                    "x-optimade-type": "list",
                                                                    "x-optimade-unit": "inapplicable",
                                                                    "x-optimade-dimensions": {
                                                                        "names": [
                                                                            "_httk_dim_affine"
                                                                        ],
                                                                        "sizes": [
                                                                            4
                                                                        ]
                                                                    },
                                                                    "type": [
                                                                        "array"
                                                                    ],
                                                                    "description": "One row of the augmented affine matrix.",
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
                                                            }
                                                        }
                                                    }
                                                }
                                            }
                                        },
                                        "examples": [
                                            [
                                                {
                                                    "parent": "a",
                                                    "splits": [
                                                        {
                                                            "letter": "a",
                                                            "xyz": "x,y,z",
                                                            "affine": [
                                                                [
                                                                    "1",
                                                                    "0",
                                                                    "0",
                                                                    "0"
                                                                ],
                                                                [
                                                                    "0",
                                                                    "1",
                                                                    "0",
                                                                    "0"
                                                                ],
                                                                [
                                                                    "0",
                                                                    "0",
                                                                    "1/2",
                                                                    "0"
                                                                ]
                                                            ]
                                                        },
                                                        {
                                                            "letter": "a",
                                                            "xyz": "x,y,z",
                                                            "affine": [
                                                                [
                                                                    "1",
                                                                    "0",
                                                                    "0",
                                                                    "0"
                                                                ],
                                                                [
                                                                    "0",
                                                                    "1",
                                                                    "0",
                                                                    "0"
                                                                ],
                                                                [
                                                                    "0",
                                                                    "0",
                                                                    "1/2",
                                                                    "1/2"
                                                                ]
                                                            ]
                                                        }
                                                    ]
                                                }
                                            ]
                                        ]
                                    },
                                    "criteria": {
                                        "x-optimade-type": "list",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "array",
                                            "null"
                                        ],
                                        "description": "Backward-lift constraints for each parent Wyckoff position under this particular subgroup embedding.\nFor a fixed parent entry, every constraint MUST hold on the assigned subgroup representative coordinates modulo integer cell translations.\nThese are geometric coordinate conditions, conditional on the specified split roles and their Wyckoff branches; chemical species, occupancies, and matching an entire structure require separate checks.\nAn empty `constraints` list means no additional equations beyond the selected subgroup branches; it does not mean that no split roles are needed.\nThe constraints of one parent are a minimal basis in a canonical form, and the rows are equations on particular branch representatives rather than on arbitrary representatives of the subgroup orbits; the basis, the canonical form and the procedure for evaluating the rows are specified in `/defs/v0.1/properties/transformations/backward_lift_criteria`.\nThe first two examples are the `baernighausen` and `backward_lift_criteria` records of the generated I4/mmm (139) to P4/mmm (123) index-2 embedding (class 1, parents `a` and `n` shown): parent `a` splits into `a` and `d` with no equations, and parent `n` splits into `s` and `t` with the two rows `q_s.z - q_t.z = 1/2` and `q_s.y - q_t.x = 1/2` (mod 1).",
                                        "items": {
                                            "x-optimade-type": "dictionary",
                                            "x-optimade-unit": "inapplicable",
                                            "type": [
                                                "object"
                                            ],
                                            "description": "Backward-lift constraints for one parent Wyckoff position.",
                                            "required": [
                                                "parent",
                                                "constraints"
                                            ],
                                            "properties": {
                                                "parent": {
                                                    "x-optimade-type": "string",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "string"
                                                    ],
                                                    "description": "Parent Wyckoff letter."
                                                },
                                                "constraints": {
                                                    "x-optimade-type": "list",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "array"
                                                    ],
                                                    "description": "Constraint records for this parent Wyckoff letter.",
                                                    "items": {
                                                        "x-optimade-type": "dictionary",
                                                        "x-optimade-unit": "inapplicable",
                                                        "type": [
                                                            "object"
                                                        ],
                                                        "description": "One modular equation `sum_i dot(coeffs[i][0], q_i) = target[0] (mod 1)`.\nHere `q_i` is the three-component fractional coordinate on the published subgroup representative branch selected by `roles[i]`, not a local parameter vector or an arbitrary symmetry-equivalent site.\nThe current generator emits one scalar equation per record: `target` has length one, `coeffs` has one item per role, and each item contains one three-component row.\nThe coefficient entries are integer-valued exact strings, which makes the equation invariant under independent integer translations of the role coordinates.",
                                                        "properties": {
                                                            "roles": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "Wyckoff-position role references entering the constraint.",
                                                                "items": {
                                                                    "x-optimade-type": "dictionary",
                                                                    "x-optimade-unit": "inapplicable",
                                                                    "type": [
                                                                        "object"
                                                                    ],
                                                                    "description": "One role reference.",
                                                                    "required": [
                                                                        "letter",
                                                                        "index"
                                                                    ],
                                                                    "properties": {
                                                                        "letter": {
                                                                            "x-optimade-type": "string",
                                                                            "x-optimade-unit": "inapplicable",
                                                                            "type": [
                                                                                "string"
                                                                            ],
                                                                            "description": "Wyckoff letter for the referenced role."
                                                                        },
                                                                        "index": {
                                                                            "x-optimade-type": "integer",
                                                                            "x-optimade-unit": "inapplicable",
                                                                            "type": [
                                                                                "integer"
                                                                            ],
                                                                            "description": "Zero-based occurrence index among split pieces having this same letter in the corresponding parent's ordered `splits` list, not an index into all pieces or into the overall Wyckoff table."
                                                                        }
                                                                    }
                                                                }
                                                            },
                                                            "coeffs": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "Exact integer-valued coefficient rows, in the same order as `roles`.",
                                                                "items": {
                                                                    "x-optimade-type": "list",
                                                                    "x-optimade-unit": "inapplicable",
                                                                    "type": [
                                                                        "array"
                                                                    ],
                                                                    "description": "Coefficients associated with one role.",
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
                                                                        "description": "One exact coefficient vector.",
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
                                                                }
                                                            },
                                                            "target": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "One-element list containing the exact right-hand side modulo one, normalized to the interval [0,1).",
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
                                                        }
                                                    }
                                                }
                                            }
                                        }
                                    }
                                },
                                "examples": [
                                    {
                                        "index": 2,
                                        "subgroup_type": "k",
                                        "k_subtype": "loss_of_centering_translation",
                                        "conjugacy_class": 1,
                                        "n_conjugate_subgroups": 1,
                                        "wyckoff_splitting": [
                                            {
                                                "parent": "a",
                                                "splits": [
                                                    {
                                                        "letter": "a",
                                                        "xyz": "0,0,0",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "1",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "1",
                                                                "0"
                                                            ]
                                                        ]
                                                    },
                                                    {
                                                        "letter": "d",
                                                        "xyz": "1/2,1/2,1/2",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "1/2"
                                                            ],
                                                            [
                                                                "0",
                                                                "1",
                                                                "0",
                                                                "1/2"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "1",
                                                                "1/2"
                                                            ]
                                                        ]
                                                    }
                                                ]
                                            },
                                            {
                                                "parent": "n",
                                                "splits": [
                                                    {
                                                        "letter": "s",
                                                        "xyz": "0,-x,-z",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "-1",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "-1",
                                                                "0"
                                                            ]
                                                        ]
                                                    },
                                                    {
                                                        "letter": "t",
                                                        "xyz": "x,1/2,z",
                                                        "affine": [
                                                            [
                                                                "0",
                                                                "-1",
                                                                "0",
                                                                "1/2"
                                                            ],
                                                            [
                                                                "-1",
                                                                "0",
                                                                "0",
                                                                "1/2"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "-1",
                                                                "1/2"
                                                            ]
                                                        ]
                                                    }
                                                ]
                                            }
                                        ],
                                        "affine_transformation": {
                                            "matrix": [
                                                [
                                                    "1",
                                                    "0",
                                                    "0"
                                                ],
                                                [
                                                    "0",
                                                    "1",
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
                                            ]
                                        }
                                    },
                                    {
                                        "index": 2,
                                        "conjugacy_class": 1,
                                        "criteria": [
                                            {
                                                "parent": "a",
                                                "constraints": []
                                            },
                                            {
                                                "parent": "n",
                                                "constraints": [
                                                    {
                                                        "roles": [
                                                            {
                                                                "letter": "s",
                                                                "index": 0
                                                            },
                                                            {
                                                                "letter": "t",
                                                                "index": 0
                                                            }
                                                        ],
                                                        "coeffs": [
                                                            [
                                                                [
                                                                    "0",
                                                                    "0",
                                                                    "1"
                                                                ]
                                                            ],
                                                            [
                                                                [
                                                                    "0",
                                                                    "0",
                                                                    "-1"
                                                                ]
                                                            ]
                                                        ],
                                                        "target": [
                                                            "1/2"
                                                        ]
                                                    },
                                                    {
                                                        "roles": [
                                                            {
                                                                "letter": "s",
                                                                "index": 0
                                                            },
                                                            {
                                                                "letter": "t",
                                                                "index": 0
                                                            }
                                                        ],
                                                        "coeffs": [
                                                            [
                                                                [
                                                                    "0",
                                                                    "1",
                                                                    "0"
                                                                ]
                                                            ],
                                                            [
                                                                [
                                                                    "-1",
                                                                    "0",
                                                                    "0"
                                                                ]
                                                            ]
                                                        ],
                                                        "target": [
                                                            "1/2"
                                                        ]
                                                    }
                                                ]
                                            }
                                        ],
                                        "affine_transformation": {
                                            "matrix": [
                                                [
                                                    "1",
                                                    "0",
                                                    "0"
                                                ],
                                                [
                                                    "0",
                                                    "1",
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
                                            ]
                                        }
                                    },
                                    {
                                        "index": 2,
                                        "is_maximal": true,
                                        "affine_transformation": {
                                            "matrix": [
                                                [
                                                    "1",
                                                    "-1",
                                                    "0"
                                                ],
                                                [
                                                    "1",
                                                    "1",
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
                                            ]
                                        }
                                    },
                                    {
                                        "coset_id": 6,
                                        "affine_transformation": {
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
                                                    "-1"
                                                ]
                                            ],
                                            "vector": [
                                                "0",
                                                "0",
                                                "0"
                                            ],
                                            "xyz": "-x,-y,-z",
                                            "det": -1,
                                            "is_orthogonal": true
                                        },
                                        "compatible_systems": [
                                            "triclinic",
                                            "monoclinic",
                                            "orthorhombic",
                                            "tetragonal",
                                            "trigonal",
                                            "hexagonal",
                                            "cubic"
                                        ],
                                        "operation_kind": "affine"
                                    }
                                ]
                            }
                        }
                    }
                },
                "examples": [
                    [
                        {
                            "target_it_number": 14,
                            "transforms": [
                                {
                                    "index": 2,
                                    "subgroup_type": "t",
                                    "conjugacy_class": 1,
                                    "n_conjugate_subgroups": 1,
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "0",
                                                "1",
                                                "0"
                                            ],
                                            [
                                                "-1",
                                                "0",
                                                "1"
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
                                        ]
                                    }
                                },
                                {
                                    "index": 2,
                                    "subgroup_type": "t",
                                    "conjugacy_class": 2,
                                    "n_conjugate_subgroups": 1,
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "0",
                                                "0",
                                                "1"
                                            ],
                                            [
                                                "1",
                                                "0",
                                                "0"
                                            ],
                                            [
                                                "0",
                                                "1",
                                                "0"
                                            ]
                                        ],
                                        "vector": [
                                            "0",
                                            "0",
                                            "0"
                                        ]
                                    }
                                }
                            ]
                        }
                    ]
                ]
            },
            "backward_lift_criteria": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/backward_lift_criteria",
                "title": "Backward lift criteria",
                "x-optimade-type": "list",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "backward_lift_criteria",
                    "label": "backward_lift_criteria_transformations"
                },
                "x-optimade-unit": "inapplicable",
                "type": [
                    "array",
                    "null"
                ],
                "description": "Criteria table for one supergroup IT number used to lift occupied Wyckoff data from a subgroup back to that supergroup along a chosen B\u00e4rnighausen transform.\n\nEach list item groups transform records for one target subgroup IT number.\nThe target subgroup IT number is stored in `target_it_number` rather than as a JSON dictionary key.\n\n**Requirements/Conventions**:\n\n- It MUST be a list of dictionaries.\n- Each dictionary MUST contain `target_it_number`, the subgroup IT number.\n- Each dictionary MUST contain `transforms`, a list of basis-transform records carrying backward-lift criteria.\n\nThe forward embedding still uses `x_G = P*x_H + p`; the word backward describes the inference from subgroup coordinates to a possible parent orbit, not a reversal of that stored matrix convention.\nEach transform's `criteria` field groups exact modular equations by parent Wyckoff letter, in the format documented by `/defs/v0.1/properties/symmetry/basis_transform`.\nBackward-lift transform records carry `index`, `conjugacy_class`, `affine_transformation`, and `criteria`; the splitting itself and the t/k metadata are stored in the `baernighausen` table.\nThere is exactly one criteria record per `baernighausen` record of the same parent, joined on the full key (parent IT number, `target_it_number`, `index`, `conjugacy_class`): a relation with several conjugacy classes of subgroups has several records with the same `index`, each with criteria of its own, so the first three alone do not identify a record.\nThe `affine_transformation` repeats that of the joined `baernighausen` record, and `criteria` has one entry for every Wyckoff position of the parent.\n\nA constraint is a congruence `sum_i dot(c_i, q_i) = t (mod 1)` over the representative coordinates `q_i` of child orbits: `roles` names the child orbits by Wyckoff `letter` and by `index`, the zero-based ordinal among the splits with that letter in the corresponding `wyckoff_splitting` entry; `coeffs` holds one row vector `c_i` per role; and `target` holds `t`.\nAn empty `constraints` list means that membership of the child branches is the only condition.\n\nThe constraints of one parent position are a minimal basis.\nAmong all integer congruences that hold on the images of the parent representative, those that hold for any points on the child `first_orbit` branches are not stored; the stored rows generate all the others together with them, and no stored row follows from the other rows and the child branches.\nTheir number is therefore fixed (the number of independent conditions beyond branch membership), and the rows themselves are fixed by a canonical form reached in three steps:\n\n1. Reduction: the coefficients of the rows on the free parameters of the child branches, taken in role order, are brought to row Hermite normal form (positive pivots, entries above a pivot reduced to [-p/2, p/2)).\n2. Placement: the coefficients of each role are written on the coordinates that carry its free parameters where that is possible with integers.\n3. Serialization: each row is multiplied by -1 if its first non-zero coefficient (roles in the order listed in the row, coordinates x, y, z) is negative; `target` is reduced into [0, 1); and the rows are sorted in ascending order of the tuple (roles, coefficients, target), where roles is the list of (letter, index) pairs of the row, the coefficients are compared as exact rationals role by role, and letters compare as strings.\n\nThe published rows are therefore the Hermite basis of step 1 up to the sign of each row and the order of the rows; they are not listed in pivot order.\nFor P-1 (2) to P1 (1), index 2, class 1, parent `a`, the three rows read z, y, x in that order.\n\nThe rows are equations on particular points of the subgroup orbits, the images of the parent representative under the split maps, not on arbitrary representatives, and they are necessary and sufficient only together with membership of the child branches.\nTo test whether a set of orbits of the subgroup H is the split of one orbit of G at parent letter L:\n\n1. Take the ordered roles of L from the `wyckoff_splitting` of the joined `baernighausen` record; role (letter, k) is the k-th split with that child letter.\n2. For each orbit, form its branch representatives: every point `g*x`, with g running over all symmetry operations of H including centering translations, that lies on the `first_orbit` manifold of the child letter modulo integer translations.\n3. Accept if and only if some assignment of the orbits to the roles (any bijection among orbits and roles of the same letter) and some choice of one branch representative per role satisfies every row modulo 1.\n\nEvaluating the rows on one arbitrary representative per orbit rejects true lifts.\nInteger translation of any role coordinate leaves the equations unchanged.\nThe tests supplement membership of the declared child Wyckoff branches; they do not validate species, occupancies, or tolerance-based matching.\nThe example is the generated I4/mmm (139) to P4/mmm (123) index-2 embedding, class 1, with parents `a` and `n` shown: parent `n` splits into `s` and `t`, and the rows require `q_s.z - q_t.z = 1/2` and `q_s.y - q_t.x = 1/2` (mod 1).",
                "items": {
                    "x-optimade-type": "dictionary",
                    "x-optimade-unit": "inapplicable",
                    "type": [
                        "object"
                    ],
                    "description": "Backward-lift criteria group for one target subgroup IT number.",
                    "required": [
                        "target_it_number",
                        "transforms"
                    ],
                    "properties": {
                        "target_it_number": {
                            "x-optimade-type": "integer",
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "integer"
                            ],
                            "description": "Target subgroup International Tables number."
                        },
                        "transforms": {
                            "x-optimade-type": "list",
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "array"
                            ],
                            "description": "Basis transforms and criteria for this target subgroup.",
                            "items": {
                                "$id": "https://schemas.httk.org/defs/v0.1/properties/symmetry/basis_transform",
                                "title": "Basis transformation",
                                "x-optimade-type": "dictionary",
                                "x-optimade-definition": {
                                    "kind": "property",
                                    "version": "0.1.0",
                                    "format": "1.3",
                                    "name": "basis_transform",
                                    "label": "basis_transform_symmetry"
                                },
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "object",
                                    "null"
                                ],
                                "description": "One crystallographic transform between coordinate descriptions, settings, cells, or related group embeddings.\n\nThe affine map itself is stored in the embedded `affine_transformation` field.\nThe parent property defines the source and target coordinate systems and the precise role of the transform.\nFor a subgroup embedding the convention is `x_G = P*x_H + p`, where `P = affine_transformation.matrix` and `p = affine_transformation.vector`.\nThe columns of `P` are the subgroup cell vectors expressed in the parent fractional basis, and `p` is the subgroup origin expressed in that basis.\nThus conversion of parent coordinates to subgroup coordinates uses `x_H = P^-1*(x_G-p)`, not the forward affine map.\nUseful, for example, for representing setting changes, subgroup embeddings, isomorphic subgroup transforms, normalizer representatives, and same-space-group affine images.\nThis property is not limited to symmetry operations within one fixed setting; the matrix may be non-orthogonal or have determinant different from one when the transform changes cell or basis.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary with the following keys:\n\n    - **affine\\_transformation**: REQUIRED; Dictionary.\n      Exact affine map for the transform, using exact rational matrix and vector entries.\n      The coordinate convention and source/target interpretation are supplied by the parent property.\n\n    - **index**: OPTIONAL; Integer or null.\n      Index metadata whose interpretation is defined by the parent property.\n      Common uses include the subgroup index for subgroup embeddings, the cell index for isomorphic subgroup transforms, or an ordinal representative index in a finite transform table.\n\n    - **subgroup\\_type**: OPTIONAL; String.\n      Translation/point-symmetry classification when supplied for a subgroup embedding.\n      The value MUST be `t` for a translationengleiche subgroup or `k` for a klassengleiche subgroup.\n      It MUST be omitted for identity embeddings and general subgroups that lose both translations and point symmetry, and for transforms that are not subgroup embeddings.\n      Presence of `t` or `k` alone does not certify maximality; the containing relation table supplies that information.\n\n    - **k\\_subtype**: OPTIONAL; String or null.\n      Klassengleiche subtype when the transform describes a klassengleiche subgroup relation.\n      The value MUST be `loss_of_centering_translation` or `enlarged_unit_cell` for klassengleiche relations and null or omitted otherwise.\n\n    - **conjugacy\\_class**: OPTIONAL; Integer.\n      1-based ordinal of the conjugacy class, under the parent group, of the maximal subgroups that the transform represents within its relation (parent, subgroup type, `index`).\n      Present on B\u00e4rnighausen subgroup transforms and on backward-lift transforms, where it joins the criteria to the B\u00e4rnighausen record they belong to.\n\n    - **n\\_conjugate\\_subgroups**: OPTIONAL; Integer.\n      Number of subgroups in the conjugacy class identified by `conjugacy_class`.\n\n    - **is\\_maximal**: OPTIONAL; Boolean.\n      Whether the subgroup described by an isomorphic-subgroup transform is a maximal subgroup of the parent.\n\n    - **coset\\_id**: OPTIONAL; Integer.\n      Identifier of the affine-normalizer coset represented by a normalizer coset record; records with the same value represent the same coset.\n\n    - **compatible\\_systems**: OPTIONAL; List of strings.\n      Reference-setting metric families whose every metric tensor is preserved by the linear part of this very record after transport to the actual setting basis.\n      This is used for bounded affine normalizer representatives.\n\n    - **operation\\_kind**: OPTIONAL; String.\n      Categorical label for normalizer-type representatives.\n      The value MUST be `euclidean` for Euclidean normalizer operations, `orthogonal_affine` for the signed-permutation affine normalizer subset, or `affine` for the bounded unimodular affine normalizer table.\n      It MUST be omitted when the transform is a setting transform, subgroup embedding, or other transform for which no normalizer operation class applies.\n\n    - **wyckoff\\_splitting**: OPTIONAL; List.\n      Wyckoff-position splitting metadata induced by the transform when available.\n      The list is grouped by explicit parent Wyckoff letter.\n\n    - **criteria**: OPTIONAL; List.\n      Backward-lift constraint metadata induced by the transform when available.\n      The list is grouped by explicit parent Wyckoff letter.",
                                "properties": {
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
                                    },
                                    "index": {
                                        "x-optimade-type": "integer",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "integer",
                                            "null"
                                        ],
                                        "description": "Index metadata whose interpretation is supplied by the parent property."
                                    },
                                    "subgroup_type": {
                                        "x-optimade-type": "string",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "string"
                                        ],
                                        "description": "International Tables subgroup-type label when applicable.",
                                        "enum": [
                                            "t",
                                            "k"
                                        ]
                                    },
                                    "k_subtype": {
                                        "x-optimade-type": "string",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "string",
                                            "null"
                                        ],
                                        "description": "Klassengleiche subtype when applicable; follows the cell-dependent convention defined in `/defs/v0.1/properties/transformations/k_subtype`.",
                                        "enum": [
                                            "loss_of_centering_translation",
                                            "enlarged_unit_cell",
                                            null
                                        ]
                                    },
                                    "conjugacy_class": {
                                        "x-optimade-type": "integer",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "integer",
                                            "null"
                                        ],
                                        "description": "1-based ordinal of the conjugacy class, under the parent group G, of the maximal subgroups represented by this subgroup transform within its relation (G, H, `index`), where H is the space-group type of the subgroup.\n\n**Requirements/Conventions**:\n\n- Two subgroups of G are in the same class exactly when one is the image of the other under an operation of G, lattice translations included.\n  Subgroups related only by an element of the affine normalizer of G that is not in G are in different classes: for a structure with a given cell they are different symmetry reductions, in general with different Wyckoff splittings.\n- Every maximal subgroup of G of type H and the given index is obtained by conjugating the subgroup of exactly one record with an operation of G.\n- The classes of one relation are numbered 1, 2, ..., `n_subgroup_conjugacy_classes` of the corresponding `maximal_subgroup_relations` record, without gaps, and the transforms of one target are ordered by (`index`, `conjugacy_class`).\n- Class 1 is the representative whose transformation agrees with the International Tables subgroup listing where there is one; the further classes follow in a deterministic order without further meaning.\n- In `baernighausen` the field is present on every record, and a Hall-setting record keeps the ordinal of the standard-setting record it is transported from.\n  In `backward_lift_criteria` it identifies, together with the parent IT number, `target_it_number` and `index`, the `baernighausen` record whose splitting the criteria refer to; the first three alone do not identify a record.\n- It MUST be omitted on transforms that are not maximal-subgroup embeddings of a B\u00e4rnighausen table.\n\nExample: Pnma (No. 62) has two classes of index-2 subgroups of type P2\u2081/c (P2\u2081/n11 and P112\u2081/a), with `conjugacy_class` 1 and 2.",
                                        "examples": [
                                            1,
                                            2
                                        ]
                                    },
                                    "n_conjugate_subgroups": {
                                        "x-optimade-type": "integer",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "integer",
                                            "null"
                                        ],
                                        "description": "Number of subgroups in the conjugacy class, under the parent group G, of the subgroup described by this transform.\n\n**Requirements/Conventions**:\n\n- It is the number of distinct subgroups obtained by conjugating the listed subgroup with the operations of G, lattice translations included, i.e. the index of the normalizer of the subgroup in G; it is 1 exactly when the subgroup is normal in G.\n- It is present together with `conjugacy_class` and MUST be omitted where that field is.\n\nExamples: 1 for P-1 (No. 2) to P1 (index 2); 3 for each of the three classes of index-3 subgroups of Pnma of the same type (cell tripled along one axis).",
                                        "examples": [
                                            1,
                                            3
                                        ]
                                    },
                                    "is_maximal": {
                                        "x-optimade-type": "boolean",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "boolean",
                                            "null"
                                        ],
                                        "description": "Whether the subgroup H described by an isomorphic-subgroup transform is a maximal subgroup of the parent G: H is a proper subgroup and no subgroup lies strictly between H and G.\n\n**Requirements/Conventions**:\n\n- It is present on every record of `isomorphic_subgroups` and MUST be omitted elsewhere.\n- An isomorphic subgroup has the full point group of G, so H is maximal exactly when no lattice that is invariant under the point group lies strictly between the translation lattices of H and G; the value is decided by that criterion, not by the index.\n- Subgroups of index 2, 3, 5 and 7 are always maximal, those of index 6 and 8 never, and those of index 4 and 9 in some cases only.\n- The index-1 record describes G itself and has the value false.\n\nExample: in P4 (No. 75) the index-9 subgroup with a' = 3a, b' = 3b is maximal (true), while the one with c' = 9c is not (false).",
                                        "examples": [
                                            true,
                                            false
                                        ]
                                    },
                                    "coset_id": {
                                        "x-optimade-type": "integer",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "integer",
                                            "null"
                                        ],
                                        "description": "Identifier of the affine-normalizer coset that a normalizer coset record represents.\n\nThe cosets are those of the affine normalizer of the space group G modulo G and the continuous normalizer translations.\nTwo records of one setting have the same `coset_id` exactly when they differ by an operation of G combined with a continuous normalizer translation, i.e. when they represent the same coset.\n\n**Requirements/Conventions**:\n\n- It is the zero-based ordinal of the coset among the distinct cosets of the bounded unimodular-integer list (`affine_normalizer_cosets`, or `symops` of `affine_normalizer`), from 0 to `n_distinct_cosets` - 1.\n  The cosets are numbered in the order of the `xyz` of their first record in the reference setting in which the search is done (`search_hall_entry`).\n- The signed-permutation list (`orthogonal_affine_normalizer_cosets`, or `symops` of `orthogonal_affine_normalizer`) uses the same identifiers for the same cosets and need not contain every identifier.\n- Every setting of a space-group type lists the conjugates of the reference-setting records record by record, so a coset has the same identifier in every setting of the type.\n- It is not a list position: a coset is listed once per metric witness (see `compatible_systems`), all its records carry its identifier, and both lists are ordered by `coset_id`.\n  Consumers MUST select or group records by the value of `coset_id`.\n  To use one operation per coset, take the first record of each `coset_id`; to filter on a target metric family, take per `coset_id` the first record whose `compatible_systems` lists it.\n- It is present on every affine-normalizer coset record and MUST be omitted elsewhere.\n\nExample: P4 (No. 75) lists 11 records for 7 cosets, with the identifiers 0, 1, 1, 2, 3, 3, 4, 5, 5, 6, 6.",
                                        "examples": [
                                            0,
                                            6
                                        ]
                                    },
                                    "compatible_systems": {
                                        "x-optimade-type": "list",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "array",
                                            "null"
                                        ],
                                        "description": "Crystal metric families, named by reference-setting crystal system, whose metric tensors are all preserved by the linear part of this record.\nEach family is the full linear space of metric tensors of that crystal system in the reference setting (including unconstrained cross terms), transported to the basis of the actual setting.\nMonoclinic reference metrics use unique axis b; trigonal and hexagonal reference metrics both use hexagonal axes with a = b and gamma = 120 degrees.\nThese labels describe the tested metric families, not a reassignment of the space group's crystal system or the accidental metric symmetry of a particular specimen.\nThe list is exactly the set of families preserved by the stored matrix, in the order triclinic to cubic.\nOther elements of the same affine-normalizer coset have other linear parts and can preserve other families; a coset is therefore listed with further records (same `coset_id`) until every family preserved by some element of the coset is listed by a record whose own matrix preserves it.\nThe first record of a coset is the element preserving the most families, and a further record is added only for a family that no earlier record of the coset lists.",
                                        "items": {
                                            "x-optimade-type": "string",
                                            "x-optimade-unit": "inapplicable",
                                            "type": [
                                                "string"
                                            ],
                                            "description": "One compatible crystal-system label.",
                                            "enum": [
                                                "triclinic",
                                                "monoclinic",
                                                "orthorhombic",
                                                "tetragonal",
                                                "trigonal",
                                                "hexagonal",
                                                "cubic"
                                            ]
                                        }
                                    },
                                    "operation_kind": {
                                        "x-optimade-type": "string",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "string"
                                        ],
                                        "description": "Categorical label for normalizer-type representatives.",
                                        "enum": [
                                            "euclidean",
                                            "orthogonal_affine",
                                            "affine"
                                        ]
                                    },
                                    "wyckoff_splitting": {
                                        "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/wyckoff_splitting",
                                        "title": "Wyckoff splitting",
                                        "x-optimade-type": "list",
                                        "x-optimade-definition": {
                                            "kind": "property",
                                            "version": "0.2.0",
                                            "format": "1.3",
                                            "name": "wyckoff_splitting",
                                            "label": "wyckoff_splitting_transformations"
                                        },
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "array",
                                            "null"
                                        ],
                                        "description": "Wyckoff-position splitting data associated with a subgroup or same-space-group transform.\n\nEach list item gives the split of one parent Wyckoff position.\nThe parent Wyckoff letter is stored in the `parent` field rather than as a JSON dictionary key.\n\n**Requirements/Conventions**:\n\n- It MUST be a list of dictionaries.\n- Each dictionary MUST contain `parent`, the Wyckoff letter in the parent setting.\n- Each dictionary MUST contain `splits`, an ordered list of subgroup Wyckoff-position assignments, each carrying its target representative expression and exact affine map.\n\nFor an embedding `x_G = P*x_H + p`, the split records partition the parent orbit, expressed in the subgroup cell, into distinct subgroup orbits.\nFor each piece let `A` be the first three columns of `affine` and `b` its last column.\nThen `q_H = A*q_G + b`, where `q_G` is a fractional coordinate on the parent's published `first_orbit` branch and `q_H` is on the child's published representative branch.\nThe input is the actual parent representative coordinate, not its free-parameter vector; first evaluate the parent's `orbit[0]` map when starting from parameters.\nThe piece's `xyz` names the child representative branch and MUST equal that child's `first_orbit`; it is not a rendering of the piece's `affine` map on parent coordinates.\nRepeated child letters are meaningful: they identify different child orbits with the same Wyckoff type and MUST NOT be deduplicated by letter.\nFor generic parent parameters, expanding all split pieces under the subgroup gives disjoint orbits whose union is the transformed parent orbit in the subgroup cell.\nTheir multiplicities sum to `abs(det(P)) * parent_multiplicity`; this factor accounts for the cells and is not generally the full subgroup index.\nKeep the exact affine offsets when evaluating the maps; wrapping parent coordinates before applying a non-unimodular map can select a different child orbit.",
                                        "items": {
                                            "x-optimade-type": "dictionary",
                                            "x-optimade-unit": "inapplicable",
                                            "type": [
                                                "object"
                                            ],
                                            "description": "Splitting data for one parent Wyckoff position.",
                                            "required": [
                                                "parent",
                                                "splits"
                                            ],
                                            "properties": {
                                                "parent": {
                                                    "x-optimade-type": "string",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "string"
                                                    ],
                                                    "description": "Parent Wyckoff letter."
                                                },
                                                "splits": {
                                                    "x-optimade-type": "list",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "array"
                                                    ],
                                                    "description": "Ordered split records for this parent Wyckoff letter.",
                                                    "items": {
                                                        "x-optimade-type": "dictionary",
                                                        "x-optimade-unit": "inapplicable",
                                                        "type": [
                                                            "object"
                                                        ],
                                                        "description": "One Wyckoff split record.",
                                                        "required": [
                                                            "letter",
                                                            "xyz",
                                                            "affine"
                                                        ],
                                                        "properties": {
                                                            "letter": {
                                                                "x-optimade-type": "string",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "string"
                                                                ],
                                                                "description": "Subgroup Wyckoff letter assigned by this split branch."
                                                            },
                                                            "xyz": {
                                                                "x-optimade-type": "string",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "string"
                                                                ],
                                                                "description": "Coordinate expression for the split branch."
                                                            },
                                                            "affine": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "x-optimade-dimensions": {
                                                                    "names": [
                                                                        "dim_lattice",
                                                                        "_httk_dim_affine"
                                                                    ],
                                                                    "sizes": [
                                                                        3,
                                                                        4
                                                                    ]
                                                                },
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "Exact affine representation for the split branch as a 3 by 4 augmented matrix.\nEach row holds the three linear coefficients followed by the translation component, all as exact fraction strings.",
                                                                "items": {
                                                                    "x-optimade-type": "list",
                                                                    "x-optimade-unit": "inapplicable",
                                                                    "x-optimade-dimensions": {
                                                                        "names": [
                                                                            "_httk_dim_affine"
                                                                        ],
                                                                        "sizes": [
                                                                            4
                                                                        ]
                                                                    },
                                                                    "type": [
                                                                        "array"
                                                                    ],
                                                                    "description": "One row of the augmented affine matrix.",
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
                                                            }
                                                        }
                                                    }
                                                }
                                            }
                                        },
                                        "examples": [
                                            [
                                                {
                                                    "parent": "a",
                                                    "splits": [
                                                        {
                                                            "letter": "a",
                                                            "xyz": "x,y,z",
                                                            "affine": [
                                                                [
                                                                    "1",
                                                                    "0",
                                                                    "0",
                                                                    "0"
                                                                ],
                                                                [
                                                                    "0",
                                                                    "1",
                                                                    "0",
                                                                    "0"
                                                                ],
                                                                [
                                                                    "0",
                                                                    "0",
                                                                    "1/2",
                                                                    "0"
                                                                ]
                                                            ]
                                                        },
                                                        {
                                                            "letter": "a",
                                                            "xyz": "x,y,z",
                                                            "affine": [
                                                                [
                                                                    "1",
                                                                    "0",
                                                                    "0",
                                                                    "0"
                                                                ],
                                                                [
                                                                    "0",
                                                                    "1",
                                                                    "0",
                                                                    "0"
                                                                ],
                                                                [
                                                                    "0",
                                                                    "0",
                                                                    "1/2",
                                                                    "1/2"
                                                                ]
                                                            ]
                                                        }
                                                    ]
                                                }
                                            ]
                                        ]
                                    },
                                    "criteria": {
                                        "x-optimade-type": "list",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "array",
                                            "null"
                                        ],
                                        "description": "Backward-lift constraints for each parent Wyckoff position under this particular subgroup embedding.\nFor a fixed parent entry, every constraint MUST hold on the assigned subgroup representative coordinates modulo integer cell translations.\nThese are geometric coordinate conditions, conditional on the specified split roles and their Wyckoff branches; chemical species, occupancies, and matching an entire structure require separate checks.\nAn empty `constraints` list means no additional equations beyond the selected subgroup branches; it does not mean that no split roles are needed.\nThe constraints of one parent are a minimal basis in a canonical form, and the rows are equations on particular branch representatives rather than on arbitrary representatives of the subgroup orbits; the basis, the canonical form and the procedure for evaluating the rows are specified in `/defs/v0.1/properties/transformations/backward_lift_criteria`.\nThe first two examples are the `baernighausen` and `backward_lift_criteria` records of the generated I4/mmm (139) to P4/mmm (123) index-2 embedding (class 1, parents `a` and `n` shown): parent `a` splits into `a` and `d` with no equations, and parent `n` splits into `s` and `t` with the two rows `q_s.z - q_t.z = 1/2` and `q_s.y - q_t.x = 1/2` (mod 1).",
                                        "items": {
                                            "x-optimade-type": "dictionary",
                                            "x-optimade-unit": "inapplicable",
                                            "type": [
                                                "object"
                                            ],
                                            "description": "Backward-lift constraints for one parent Wyckoff position.",
                                            "required": [
                                                "parent",
                                                "constraints"
                                            ],
                                            "properties": {
                                                "parent": {
                                                    "x-optimade-type": "string",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "string"
                                                    ],
                                                    "description": "Parent Wyckoff letter."
                                                },
                                                "constraints": {
                                                    "x-optimade-type": "list",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "array"
                                                    ],
                                                    "description": "Constraint records for this parent Wyckoff letter.",
                                                    "items": {
                                                        "x-optimade-type": "dictionary",
                                                        "x-optimade-unit": "inapplicable",
                                                        "type": [
                                                            "object"
                                                        ],
                                                        "description": "One modular equation `sum_i dot(coeffs[i][0], q_i) = target[0] (mod 1)`.\nHere `q_i` is the three-component fractional coordinate on the published subgroup representative branch selected by `roles[i]`, not a local parameter vector or an arbitrary symmetry-equivalent site.\nThe current generator emits one scalar equation per record: `target` has length one, `coeffs` has one item per role, and each item contains one three-component row.\nThe coefficient entries are integer-valued exact strings, which makes the equation invariant under independent integer translations of the role coordinates.",
                                                        "properties": {
                                                            "roles": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "Wyckoff-position role references entering the constraint.",
                                                                "items": {
                                                                    "x-optimade-type": "dictionary",
                                                                    "x-optimade-unit": "inapplicable",
                                                                    "type": [
                                                                        "object"
                                                                    ],
                                                                    "description": "One role reference.",
                                                                    "required": [
                                                                        "letter",
                                                                        "index"
                                                                    ],
                                                                    "properties": {
                                                                        "letter": {
                                                                            "x-optimade-type": "string",
                                                                            "x-optimade-unit": "inapplicable",
                                                                            "type": [
                                                                                "string"
                                                                            ],
                                                                            "description": "Wyckoff letter for the referenced role."
                                                                        },
                                                                        "index": {
                                                                            "x-optimade-type": "integer",
                                                                            "x-optimade-unit": "inapplicable",
                                                                            "type": [
                                                                                "integer"
                                                                            ],
                                                                            "description": "Zero-based occurrence index among split pieces having this same letter in the corresponding parent's ordered `splits` list, not an index into all pieces or into the overall Wyckoff table."
                                                                        }
                                                                    }
                                                                }
                                                            },
                                                            "coeffs": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "Exact integer-valued coefficient rows, in the same order as `roles`.",
                                                                "items": {
                                                                    "x-optimade-type": "list",
                                                                    "x-optimade-unit": "inapplicable",
                                                                    "type": [
                                                                        "array"
                                                                    ],
                                                                    "description": "Coefficients associated with one role.",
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
                                                                        "description": "One exact coefficient vector.",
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
                                                                }
                                                            },
                                                            "target": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "One-element list containing the exact right-hand side modulo one, normalized to the interval [0,1).",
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
                                                        }
                                                    }
                                                }
                                            }
                                        }
                                    }
                                },
                                "examples": [
                                    {
                                        "index": 2,
                                        "subgroup_type": "k",
                                        "k_subtype": "loss_of_centering_translation",
                                        "conjugacy_class": 1,
                                        "n_conjugate_subgroups": 1,
                                        "wyckoff_splitting": [
                                            {
                                                "parent": "a",
                                                "splits": [
                                                    {
                                                        "letter": "a",
                                                        "xyz": "0,0,0",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "1",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "1",
                                                                "0"
                                                            ]
                                                        ]
                                                    },
                                                    {
                                                        "letter": "d",
                                                        "xyz": "1/2,1/2,1/2",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "1/2"
                                                            ],
                                                            [
                                                                "0",
                                                                "1",
                                                                "0",
                                                                "1/2"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "1",
                                                                "1/2"
                                                            ]
                                                        ]
                                                    }
                                                ]
                                            },
                                            {
                                                "parent": "n",
                                                "splits": [
                                                    {
                                                        "letter": "s",
                                                        "xyz": "0,-x,-z",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "-1",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "-1",
                                                                "0"
                                                            ]
                                                        ]
                                                    },
                                                    {
                                                        "letter": "t",
                                                        "xyz": "x,1/2,z",
                                                        "affine": [
                                                            [
                                                                "0",
                                                                "-1",
                                                                "0",
                                                                "1/2"
                                                            ],
                                                            [
                                                                "-1",
                                                                "0",
                                                                "0",
                                                                "1/2"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "-1",
                                                                "1/2"
                                                            ]
                                                        ]
                                                    }
                                                ]
                                            }
                                        ],
                                        "affine_transformation": {
                                            "matrix": [
                                                [
                                                    "1",
                                                    "0",
                                                    "0"
                                                ],
                                                [
                                                    "0",
                                                    "1",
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
                                            ]
                                        }
                                    },
                                    {
                                        "index": 2,
                                        "conjugacy_class": 1,
                                        "criteria": [
                                            {
                                                "parent": "a",
                                                "constraints": []
                                            },
                                            {
                                                "parent": "n",
                                                "constraints": [
                                                    {
                                                        "roles": [
                                                            {
                                                                "letter": "s",
                                                                "index": 0
                                                            },
                                                            {
                                                                "letter": "t",
                                                                "index": 0
                                                            }
                                                        ],
                                                        "coeffs": [
                                                            [
                                                                [
                                                                    "0",
                                                                    "0",
                                                                    "1"
                                                                ]
                                                            ],
                                                            [
                                                                [
                                                                    "0",
                                                                    "0",
                                                                    "-1"
                                                                ]
                                                            ]
                                                        ],
                                                        "target": [
                                                            "1/2"
                                                        ]
                                                    },
                                                    {
                                                        "roles": [
                                                            {
                                                                "letter": "s",
                                                                "index": 0
                                                            },
                                                            {
                                                                "letter": "t",
                                                                "index": 0
                                                            }
                                                        ],
                                                        "coeffs": [
                                                            [
                                                                [
                                                                    "0",
                                                                    "1",
                                                                    "0"
                                                                ]
                                                            ],
                                                            [
                                                                [
                                                                    "-1",
                                                                    "0",
                                                                    "0"
                                                                ]
                                                            ]
                                                        ],
                                                        "target": [
                                                            "1/2"
                                                        ]
                                                    }
                                                ]
                                            }
                                        ],
                                        "affine_transformation": {
                                            "matrix": [
                                                [
                                                    "1",
                                                    "0",
                                                    "0"
                                                ],
                                                [
                                                    "0",
                                                    "1",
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
                                            ]
                                        }
                                    },
                                    {
                                        "index": 2,
                                        "is_maximal": true,
                                        "affine_transformation": {
                                            "matrix": [
                                                [
                                                    "1",
                                                    "-1",
                                                    "0"
                                                ],
                                                [
                                                    "1",
                                                    "1",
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
                                            ]
                                        }
                                    },
                                    {
                                        "coset_id": 6,
                                        "affine_transformation": {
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
                                                    "-1"
                                                ]
                                            ],
                                            "vector": [
                                                "0",
                                                "0",
                                                "0"
                                            ],
                                            "xyz": "-x,-y,-z",
                                            "det": -1,
                                            "is_orthogonal": true
                                        },
                                        "compatible_systems": [
                                            "triclinic",
                                            "monoclinic",
                                            "orthorhombic",
                                            "tetragonal",
                                            "trigonal",
                                            "hexagonal",
                                            "cubic"
                                        ],
                                        "operation_kind": "affine"
                                    }
                                ]
                            }
                        }
                    }
                },
                "examples": [
                    [
                        {
                            "target_it_number": 123,
                            "transforms": [
                                {
                                    "index": 2,
                                    "conjugacy_class": 1,
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "1",
                                                "0",
                                                "0"
                                            ],
                                            [
                                                "0",
                                                "1",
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
                                        ]
                                    },
                                    "criteria": [
                                        {
                                            "parent": "a",
                                            "constraints": []
                                        },
                                        {
                                            "parent": "n",
                                            "constraints": [
                                                {
                                                    "roles": [
                                                        {
                                                            "letter": "s",
                                                            "index": 0
                                                        },
                                                        {
                                                            "letter": "t",
                                                            "index": 0
                                                        }
                                                    ],
                                                    "coeffs": [
                                                        [
                                                            [
                                                                "0",
                                                                "0",
                                                                "1"
                                                            ]
                                                        ],
                                                        [
                                                            [
                                                                "0",
                                                                "0",
                                                                "-1"
                                                            ]
                                                        ]
                                                    ],
                                                    "target": [
                                                        "1/2"
                                                    ]
                                                },
                                                {
                                                    "roles": [
                                                        {
                                                            "letter": "s",
                                                            "index": 0
                                                        },
                                                        {
                                                            "letter": "t",
                                                            "index": 0
                                                        }
                                                    ],
                                                    "coeffs": [
                                                        [
                                                            [
                                                                "0",
                                                                "1",
                                                                "0"
                                                            ]
                                                        ],
                                                        [
                                                            [
                                                                "-1",
                                                                "0",
                                                                "0"
                                                            ]
                                                        ]
                                                    ],
                                                    "target": [
                                                        "1/2"
                                                    ]
                                                }
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    ]
                ]
            },
            "isomorphic_subgroups": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/isomorphic_subgroups",
                "title": "Isomorphic subgroup transforms",
                "x-optimade-type": "dictionary",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "isomorphic_subgroups",
                    "label": "isomorphic_subgroups_transformations"
                },
                "x-optimade-unit": "inapplicable",
                "type": [
                    "object",
                    "null"
                ],
                "description": "Isomorphic subgroup transforms of bounded index for one parent setting or space-group type.\n\nAn isomorphic subgroup has the same space-group type as the parent but is embedded with a finite index, usually corresponding to an enlarged unit cell or a sublattice choice.\nThese transforms are useful for algorithms that need to enumerate same-type subgroup embeddings, compare structures under supercell changes, or construct bounded same-space-group refinement paths.\n\nThe transform records use `x_parent = P*x_subgroup + p`, with `P` and `p` stored inside `affine_transformation` as `matrix` and `vector`.\nThe `index` field is the subgroup index and equals `abs(det(P))` because both sides use the same space-group setting and centering convention.\nIndex one is allowed and does not describe a proper subgroup.\nThe listed subgroup is `(P,p) G (P,p)^-1`.\nOne transform is listed per class of subgroups of the same space-group type and index 1 to 9, where two subgroups are in the same class when they are conjugate under the Euclidean normalizer of G for a generic metric of its lattice type (the operations of G including its lattice translations, the additional normalizer generators and the normalizer translations).\nThe table is complete for index at most 9, non-maximal subgroups included: it is built by enumerating every sublattice of the index that is invariant under the point group and every klassengleiche subgroup on it, not by a bounded search.\nEnantiomorphic subgroups (for example P4\u2081 \u2283 P4\u2083 with c' = 3c) are of a different space-group type and appear in `baernighausen` instead.\nFor triclinic, monoclinic and orthorhombic groups, classes related only by a specialised metric or by the affine normalizer are listed separately.\nItems are ordered by index; the index-1 item is G itself.\nEach item carries `is_maximal`; the items with `is_maximal` true are the isomorphic part of `maximal_subgroup_relations`, which counts conjugacy classes under G rather than under the Euclidean normalizer, so an index can have fewer such items than `n_subgroup_conjugacy_classes` of the corresponding relation.\nHall-setting tables are exact transports of the standard-setting table through the published setting transforms, with the same items in the same order.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary containing an `items` list.\n- Each item in `items` MUST describe one exact isomorphic subgroup transform.\n- Each item MUST carry `index`, `is_maximal`, `affine_transformation` and `wyckoff_splitting`.\n- Matrix and vector entries MUST be exact strings, using integer strings or fraction strings as appropriate.",
                "properties": {
                    "items": {
                        "x-optimade-type": "list",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "array",
                            "null"
                        ],
                        "description": "Isomorphic subgroup transform records for one parent key.",
                        "items": {
                            "$id": "https://schemas.httk.org/defs/v0.1/properties/symmetry/basis_transform",
                            "title": "Basis transformation",
                            "x-optimade-type": "dictionary",
                            "x-optimade-definition": {
                                "kind": "property",
                                "version": "0.1.0",
                                "format": "1.3",
                                "name": "basis_transform",
                                "label": "basis_transform_symmetry"
                            },
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "object",
                                "null"
                            ],
                            "description": "One crystallographic transform between coordinate descriptions, settings, cells, or related group embeddings.\n\nThe affine map itself is stored in the embedded `affine_transformation` field.\nThe parent property defines the source and target coordinate systems and the precise role of the transform.\nFor a subgroup embedding the convention is `x_G = P*x_H + p`, where `P = affine_transformation.matrix` and `p = affine_transformation.vector`.\nThe columns of `P` are the subgroup cell vectors expressed in the parent fractional basis, and `p` is the subgroup origin expressed in that basis.\nThus conversion of parent coordinates to subgroup coordinates uses `x_H = P^-1*(x_G-p)`, not the forward affine map.\nUseful, for example, for representing setting changes, subgroup embeddings, isomorphic subgroup transforms, normalizer representatives, and same-space-group affine images.\nThis property is not limited to symmetry operations within one fixed setting; the matrix may be non-orthogonal or have determinant different from one when the transform changes cell or basis.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary with the following keys:\n\n    - **affine\\_transformation**: REQUIRED; Dictionary.\n      Exact affine map for the transform, using exact rational matrix and vector entries.\n      The coordinate convention and source/target interpretation are supplied by the parent property.\n\n    - **index**: OPTIONAL; Integer or null.\n      Index metadata whose interpretation is defined by the parent property.\n      Common uses include the subgroup index for subgroup embeddings, the cell index for isomorphic subgroup transforms, or an ordinal representative index in a finite transform table.\n\n    - **subgroup\\_type**: OPTIONAL; String.\n      Translation/point-symmetry classification when supplied for a subgroup embedding.\n      The value MUST be `t` for a translationengleiche subgroup or `k` for a klassengleiche subgroup.\n      It MUST be omitted for identity embeddings and general subgroups that lose both translations and point symmetry, and for transforms that are not subgroup embeddings.\n      Presence of `t` or `k` alone does not certify maximality; the containing relation table supplies that information.\n\n    - **k\\_subtype**: OPTIONAL; String or null.\n      Klassengleiche subtype when the transform describes a klassengleiche subgroup relation.\n      The value MUST be `loss_of_centering_translation` or `enlarged_unit_cell` for klassengleiche relations and null or omitted otherwise.\n\n    - **conjugacy\\_class**: OPTIONAL; Integer.\n      1-based ordinal of the conjugacy class, under the parent group, of the maximal subgroups that the transform represents within its relation (parent, subgroup type, `index`).\n      Present on B\u00e4rnighausen subgroup transforms and on backward-lift transforms, where it joins the criteria to the B\u00e4rnighausen record they belong to.\n\n    - **n\\_conjugate\\_subgroups**: OPTIONAL; Integer.\n      Number of subgroups in the conjugacy class identified by `conjugacy_class`.\n\n    - **is\\_maximal**: OPTIONAL; Boolean.\n      Whether the subgroup described by an isomorphic-subgroup transform is a maximal subgroup of the parent.\n\n    - **coset\\_id**: OPTIONAL; Integer.\n      Identifier of the affine-normalizer coset represented by a normalizer coset record; records with the same value represent the same coset.\n\n    - **compatible\\_systems**: OPTIONAL; List of strings.\n      Reference-setting metric families whose every metric tensor is preserved by the linear part of this very record after transport to the actual setting basis.\n      This is used for bounded affine normalizer representatives.\n\n    - **operation\\_kind**: OPTIONAL; String.\n      Categorical label for normalizer-type representatives.\n      The value MUST be `euclidean` for Euclidean normalizer operations, `orthogonal_affine` for the signed-permutation affine normalizer subset, or `affine` for the bounded unimodular affine normalizer table.\n      It MUST be omitted when the transform is a setting transform, subgroup embedding, or other transform for which no normalizer operation class applies.\n\n    - **wyckoff\\_splitting**: OPTIONAL; List.\n      Wyckoff-position splitting metadata induced by the transform when available.\n      The list is grouped by explicit parent Wyckoff letter.\n\n    - **criteria**: OPTIONAL; List.\n      Backward-lift constraint metadata induced by the transform when available.\n      The list is grouped by explicit parent Wyckoff letter.",
                            "properties": {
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
                                },
                                "index": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "Index metadata whose interpretation is supplied by the parent property."
                                },
                                "subgroup_type": {
                                    "x-optimade-type": "string",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "string"
                                    ],
                                    "description": "International Tables subgroup-type label when applicable.",
                                    "enum": [
                                        "t",
                                        "k"
                                    ]
                                },
                                "k_subtype": {
                                    "x-optimade-type": "string",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "string",
                                        "null"
                                    ],
                                    "description": "Klassengleiche subtype when applicable; follows the cell-dependent convention defined in `/defs/v0.1/properties/transformations/k_subtype`.",
                                    "enum": [
                                        "loss_of_centering_translation",
                                        "enlarged_unit_cell",
                                        null
                                    ]
                                },
                                "conjugacy_class": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "1-based ordinal of the conjugacy class, under the parent group G, of the maximal subgroups represented by this subgroup transform within its relation (G, H, `index`), where H is the space-group type of the subgroup.\n\n**Requirements/Conventions**:\n\n- Two subgroups of G are in the same class exactly when one is the image of the other under an operation of G, lattice translations included.\n  Subgroups related only by an element of the affine normalizer of G that is not in G are in different classes: for a structure with a given cell they are different symmetry reductions, in general with different Wyckoff splittings.\n- Every maximal subgroup of G of type H and the given index is obtained by conjugating the subgroup of exactly one record with an operation of G.\n- The classes of one relation are numbered 1, 2, ..., `n_subgroup_conjugacy_classes` of the corresponding `maximal_subgroup_relations` record, without gaps, and the transforms of one target are ordered by (`index`, `conjugacy_class`).\n- Class 1 is the representative whose transformation agrees with the International Tables subgroup listing where there is one; the further classes follow in a deterministic order without further meaning.\n- In `baernighausen` the field is present on every record, and a Hall-setting record keeps the ordinal of the standard-setting record it is transported from.\n  In `backward_lift_criteria` it identifies, together with the parent IT number, `target_it_number` and `index`, the `baernighausen` record whose splitting the criteria refer to; the first three alone do not identify a record.\n- It MUST be omitted on transforms that are not maximal-subgroup embeddings of a B\u00e4rnighausen table.\n\nExample: Pnma (No. 62) has two classes of index-2 subgroups of type P2\u2081/c (P2\u2081/n11 and P112\u2081/a), with `conjugacy_class` 1 and 2.",
                                    "examples": [
                                        1,
                                        2
                                    ]
                                },
                                "n_conjugate_subgroups": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "Number of subgroups in the conjugacy class, under the parent group G, of the subgroup described by this transform.\n\n**Requirements/Conventions**:\n\n- It is the number of distinct subgroups obtained by conjugating the listed subgroup with the operations of G, lattice translations included, i.e. the index of the normalizer of the subgroup in G; it is 1 exactly when the subgroup is normal in G.\n- It is present together with `conjugacy_class` and MUST be omitted where that field is.\n\nExamples: 1 for P-1 (No. 2) to P1 (index 2); 3 for each of the three classes of index-3 subgroups of Pnma of the same type (cell tripled along one axis).",
                                    "examples": [
                                        1,
                                        3
                                    ]
                                },
                                "is_maximal": {
                                    "x-optimade-type": "boolean",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "boolean",
                                        "null"
                                    ],
                                    "description": "Whether the subgroup H described by an isomorphic-subgroup transform is a maximal subgroup of the parent G: H is a proper subgroup and no subgroup lies strictly between H and G.\n\n**Requirements/Conventions**:\n\n- It is present on every record of `isomorphic_subgroups` and MUST be omitted elsewhere.\n- An isomorphic subgroup has the full point group of G, so H is maximal exactly when no lattice that is invariant under the point group lies strictly between the translation lattices of H and G; the value is decided by that criterion, not by the index.\n- Subgroups of index 2, 3, 5 and 7 are always maximal, those of index 6 and 8 never, and those of index 4 and 9 in some cases only.\n- The index-1 record describes G itself and has the value false.\n\nExample: in P4 (No. 75) the index-9 subgroup with a' = 3a, b' = 3b is maximal (true), while the one with c' = 9c is not (false).",
                                    "examples": [
                                        true,
                                        false
                                    ]
                                },
                                "coset_id": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "Identifier of the affine-normalizer coset that a normalizer coset record represents.\n\nThe cosets are those of the affine normalizer of the space group G modulo G and the continuous normalizer translations.\nTwo records of one setting have the same `coset_id` exactly when they differ by an operation of G combined with a continuous normalizer translation, i.e. when they represent the same coset.\n\n**Requirements/Conventions**:\n\n- It is the zero-based ordinal of the coset among the distinct cosets of the bounded unimodular-integer list (`affine_normalizer_cosets`, or `symops` of `affine_normalizer`), from 0 to `n_distinct_cosets` - 1.\n  The cosets are numbered in the order of the `xyz` of their first record in the reference setting in which the search is done (`search_hall_entry`).\n- The signed-permutation list (`orthogonal_affine_normalizer_cosets`, or `symops` of `orthogonal_affine_normalizer`) uses the same identifiers for the same cosets and need not contain every identifier.\n- Every setting of a space-group type lists the conjugates of the reference-setting records record by record, so a coset has the same identifier in every setting of the type.\n- It is not a list position: a coset is listed once per metric witness (see `compatible_systems`), all its records carry its identifier, and both lists are ordered by `coset_id`.\n  Consumers MUST select or group records by the value of `coset_id`.\n  To use one operation per coset, take the first record of each `coset_id`; to filter on a target metric family, take per `coset_id` the first record whose `compatible_systems` lists it.\n- It is present on every affine-normalizer coset record and MUST be omitted elsewhere.\n\nExample: P4 (No. 75) lists 11 records for 7 cosets, with the identifiers 0, 1, 1, 2, 3, 3, 4, 5, 5, 6, 6.",
                                    "examples": [
                                        0,
                                        6
                                    ]
                                },
                                "compatible_systems": {
                                    "x-optimade-type": "list",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "array",
                                        "null"
                                    ],
                                    "description": "Crystal metric families, named by reference-setting crystal system, whose metric tensors are all preserved by the linear part of this record.\nEach family is the full linear space of metric tensors of that crystal system in the reference setting (including unconstrained cross terms), transported to the basis of the actual setting.\nMonoclinic reference metrics use unique axis b; trigonal and hexagonal reference metrics both use hexagonal axes with a = b and gamma = 120 degrees.\nThese labels describe the tested metric families, not a reassignment of the space group's crystal system or the accidental metric symmetry of a particular specimen.\nThe list is exactly the set of families preserved by the stored matrix, in the order triclinic to cubic.\nOther elements of the same affine-normalizer coset have other linear parts and can preserve other families; a coset is therefore listed with further records (same `coset_id`) until every family preserved by some element of the coset is listed by a record whose own matrix preserves it.\nThe first record of a coset is the element preserving the most families, and a further record is added only for a family that no earlier record of the coset lists.",
                                    "items": {
                                        "x-optimade-type": "string",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "string"
                                        ],
                                        "description": "One compatible crystal-system label.",
                                        "enum": [
                                            "triclinic",
                                            "monoclinic",
                                            "orthorhombic",
                                            "tetragonal",
                                            "trigonal",
                                            "hexagonal",
                                            "cubic"
                                        ]
                                    }
                                },
                                "operation_kind": {
                                    "x-optimade-type": "string",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "string"
                                    ],
                                    "description": "Categorical label for normalizer-type representatives.",
                                    "enum": [
                                        "euclidean",
                                        "orthogonal_affine",
                                        "affine"
                                    ]
                                },
                                "wyckoff_splitting": {
                                    "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/wyckoff_splitting",
                                    "title": "Wyckoff splitting",
                                    "x-optimade-type": "list",
                                    "x-optimade-definition": {
                                        "kind": "property",
                                        "version": "0.2.0",
                                        "format": "1.3",
                                        "name": "wyckoff_splitting",
                                        "label": "wyckoff_splitting_transformations"
                                    },
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "array",
                                        "null"
                                    ],
                                    "description": "Wyckoff-position splitting data associated with a subgroup or same-space-group transform.\n\nEach list item gives the split of one parent Wyckoff position.\nThe parent Wyckoff letter is stored in the `parent` field rather than as a JSON dictionary key.\n\n**Requirements/Conventions**:\n\n- It MUST be a list of dictionaries.\n- Each dictionary MUST contain `parent`, the Wyckoff letter in the parent setting.\n- Each dictionary MUST contain `splits`, an ordered list of subgroup Wyckoff-position assignments, each carrying its target representative expression and exact affine map.\n\nFor an embedding `x_G = P*x_H + p`, the split records partition the parent orbit, expressed in the subgroup cell, into distinct subgroup orbits.\nFor each piece let `A` be the first three columns of `affine` and `b` its last column.\nThen `q_H = A*q_G + b`, where `q_G` is a fractional coordinate on the parent's published `first_orbit` branch and `q_H` is on the child's published representative branch.\nThe input is the actual parent representative coordinate, not its free-parameter vector; first evaluate the parent's `orbit[0]` map when starting from parameters.\nThe piece's `xyz` names the child representative branch and MUST equal that child's `first_orbit`; it is not a rendering of the piece's `affine` map on parent coordinates.\nRepeated child letters are meaningful: they identify different child orbits with the same Wyckoff type and MUST NOT be deduplicated by letter.\nFor generic parent parameters, expanding all split pieces under the subgroup gives disjoint orbits whose union is the transformed parent orbit in the subgroup cell.\nTheir multiplicities sum to `abs(det(P)) * parent_multiplicity`; this factor accounts for the cells and is not generally the full subgroup index.\nKeep the exact affine offsets when evaluating the maps; wrapping parent coordinates before applying a non-unimodular map can select a different child orbit.",
                                    "items": {
                                        "x-optimade-type": "dictionary",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "object"
                                        ],
                                        "description": "Splitting data for one parent Wyckoff position.",
                                        "required": [
                                            "parent",
                                            "splits"
                                        ],
                                        "properties": {
                                            "parent": {
                                                "x-optimade-type": "string",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "string"
                                                ],
                                                "description": "Parent Wyckoff letter."
                                            },
                                            "splits": {
                                                "x-optimade-type": "list",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "array"
                                                ],
                                                "description": "Ordered split records for this parent Wyckoff letter.",
                                                "items": {
                                                    "x-optimade-type": "dictionary",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "object"
                                                    ],
                                                    "description": "One Wyckoff split record.",
                                                    "required": [
                                                        "letter",
                                                        "xyz",
                                                        "affine"
                                                    ],
                                                    "properties": {
                                                        "letter": {
                                                            "x-optimade-type": "string",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "string"
                                                            ],
                                                            "description": "Subgroup Wyckoff letter assigned by this split branch."
                                                        },
                                                        "xyz": {
                                                            "x-optimade-type": "string",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "string"
                                                            ],
                                                            "description": "Coordinate expression for the split branch."
                                                        },
                                                        "affine": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "x-optimade-dimensions": {
                                                                "names": [
                                                                    "dim_lattice",
                                                                    "_httk_dim_affine"
                                                                ],
                                                                "sizes": [
                                                                    3,
                                                                    4
                                                                ]
                                                            },
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "Exact affine representation for the split branch as a 3 by 4 augmented matrix.\nEach row holds the three linear coefficients followed by the translation component, all as exact fraction strings.",
                                                            "items": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "x-optimade-dimensions": {
                                                                    "names": [
                                                                        "_httk_dim_affine"
                                                                    ],
                                                                    "sizes": [
                                                                        4
                                                                    ]
                                                                },
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "One row of the augmented affine matrix.",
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
                                                        }
                                                    }
                                                }
                                            }
                                        }
                                    },
                                    "examples": [
                                        [
                                            {
                                                "parent": "a",
                                                "splits": [
                                                    {
                                                        "letter": "a",
                                                        "xyz": "x,y,z",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "1",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "1/2",
                                                                "0"
                                                            ]
                                                        ]
                                                    },
                                                    {
                                                        "letter": "a",
                                                        "xyz": "x,y,z",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "1",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "1/2",
                                                                "1/2"
                                                            ]
                                                        ]
                                                    }
                                                ]
                                            }
                                        ]
                                    ]
                                },
                                "criteria": {
                                    "x-optimade-type": "list",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "array",
                                        "null"
                                    ],
                                    "description": "Backward-lift constraints for each parent Wyckoff position under this particular subgroup embedding.\nFor a fixed parent entry, every constraint MUST hold on the assigned subgroup representative coordinates modulo integer cell translations.\nThese are geometric coordinate conditions, conditional on the specified split roles and their Wyckoff branches; chemical species, occupancies, and matching an entire structure require separate checks.\nAn empty `constraints` list means no additional equations beyond the selected subgroup branches; it does not mean that no split roles are needed.\nThe constraints of one parent are a minimal basis in a canonical form, and the rows are equations on particular branch representatives rather than on arbitrary representatives of the subgroup orbits; the basis, the canonical form and the procedure for evaluating the rows are specified in `/defs/v0.1/properties/transformations/backward_lift_criteria`.\nThe first two examples are the `baernighausen` and `backward_lift_criteria` records of the generated I4/mmm (139) to P4/mmm (123) index-2 embedding (class 1, parents `a` and `n` shown): parent `a` splits into `a` and `d` with no equations, and parent `n` splits into `s` and `t` with the two rows `q_s.z - q_t.z = 1/2` and `q_s.y - q_t.x = 1/2` (mod 1).",
                                    "items": {
                                        "x-optimade-type": "dictionary",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "object"
                                        ],
                                        "description": "Backward-lift constraints for one parent Wyckoff position.",
                                        "required": [
                                            "parent",
                                            "constraints"
                                        ],
                                        "properties": {
                                            "parent": {
                                                "x-optimade-type": "string",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "string"
                                                ],
                                                "description": "Parent Wyckoff letter."
                                            },
                                            "constraints": {
                                                "x-optimade-type": "list",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "array"
                                                ],
                                                "description": "Constraint records for this parent Wyckoff letter.",
                                                "items": {
                                                    "x-optimade-type": "dictionary",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "object"
                                                    ],
                                                    "description": "One modular equation `sum_i dot(coeffs[i][0], q_i) = target[0] (mod 1)`.\nHere `q_i` is the three-component fractional coordinate on the published subgroup representative branch selected by `roles[i]`, not a local parameter vector or an arbitrary symmetry-equivalent site.\nThe current generator emits one scalar equation per record: `target` has length one, `coeffs` has one item per role, and each item contains one three-component row.\nThe coefficient entries are integer-valued exact strings, which makes the equation invariant under independent integer translations of the role coordinates.",
                                                    "properties": {
                                                        "roles": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "Wyckoff-position role references entering the constraint.",
                                                            "items": {
                                                                "x-optimade-type": "dictionary",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "object"
                                                                ],
                                                                "description": "One role reference.",
                                                                "required": [
                                                                    "letter",
                                                                    "index"
                                                                ],
                                                                "properties": {
                                                                    "letter": {
                                                                        "x-optimade-type": "string",
                                                                        "x-optimade-unit": "inapplicable",
                                                                        "type": [
                                                                            "string"
                                                                        ],
                                                                        "description": "Wyckoff letter for the referenced role."
                                                                    },
                                                                    "index": {
                                                                        "x-optimade-type": "integer",
                                                                        "x-optimade-unit": "inapplicable",
                                                                        "type": [
                                                                            "integer"
                                                                        ],
                                                                        "description": "Zero-based occurrence index among split pieces having this same letter in the corresponding parent's ordered `splits` list, not an index into all pieces or into the overall Wyckoff table."
                                                                    }
                                                                }
                                                            }
                                                        },
                                                        "coeffs": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "Exact integer-valued coefficient rows, in the same order as `roles`.",
                                                            "items": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "Coefficients associated with one role.",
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
                                                                    "description": "One exact coefficient vector.",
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
                                                            }
                                                        },
                                                        "target": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "One-element list containing the exact right-hand side modulo one, normalized to the interval [0,1).",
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
                                                    }
                                                }
                                            }
                                        }
                                    }
                                }
                            },
                            "examples": [
                                {
                                    "index": 2,
                                    "subgroup_type": "k",
                                    "k_subtype": "loss_of_centering_translation",
                                    "conjugacy_class": 1,
                                    "n_conjugate_subgroups": 1,
                                    "wyckoff_splitting": [
                                        {
                                            "parent": "a",
                                            "splits": [
                                                {
                                                    "letter": "a",
                                                    "xyz": "0,0,0",
                                                    "affine": [
                                                        [
                                                            "1",
                                                            "0",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "1",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "1",
                                                            "0"
                                                        ]
                                                    ]
                                                },
                                                {
                                                    "letter": "d",
                                                    "xyz": "1/2,1/2,1/2",
                                                    "affine": [
                                                        [
                                                            "1",
                                                            "0",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "0",
                                                            "1",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "1",
                                                            "1/2"
                                                        ]
                                                    ]
                                                }
                                            ]
                                        },
                                        {
                                            "parent": "n",
                                            "splits": [
                                                {
                                                    "letter": "s",
                                                    "xyz": "0,-x,-z",
                                                    "affine": [
                                                        [
                                                            "1",
                                                            "0",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "-1",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "-1",
                                                            "0"
                                                        ]
                                                    ]
                                                },
                                                {
                                                    "letter": "t",
                                                    "xyz": "x,1/2,z",
                                                    "affine": [
                                                        [
                                                            "0",
                                                            "-1",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "-1",
                                                            "0",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "-1",
                                                            "1/2"
                                                        ]
                                                    ]
                                                }
                                            ]
                                        }
                                    ],
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "1",
                                                "0",
                                                "0"
                                            ],
                                            [
                                                "0",
                                                "1",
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
                                        ]
                                    }
                                },
                                {
                                    "index": 2,
                                    "conjugacy_class": 1,
                                    "criteria": [
                                        {
                                            "parent": "a",
                                            "constraints": []
                                        },
                                        {
                                            "parent": "n",
                                            "constraints": [
                                                {
                                                    "roles": [
                                                        {
                                                            "letter": "s",
                                                            "index": 0
                                                        },
                                                        {
                                                            "letter": "t",
                                                            "index": 0
                                                        }
                                                    ],
                                                    "coeffs": [
                                                        [
                                                            [
                                                                "0",
                                                                "0",
                                                                "1"
                                                            ]
                                                        ],
                                                        [
                                                            [
                                                                "0",
                                                                "0",
                                                                "-1"
                                                            ]
                                                        ]
                                                    ],
                                                    "target": [
                                                        "1/2"
                                                    ]
                                                },
                                                {
                                                    "roles": [
                                                        {
                                                            "letter": "s",
                                                            "index": 0
                                                        },
                                                        {
                                                            "letter": "t",
                                                            "index": 0
                                                        }
                                                    ],
                                                    "coeffs": [
                                                        [
                                                            [
                                                                "0",
                                                                "1",
                                                                "0"
                                                            ]
                                                        ],
                                                        [
                                                            [
                                                                "-1",
                                                                "0",
                                                                "0"
                                                            ]
                                                        ]
                                                    ],
                                                    "target": [
                                                        "1/2"
                                                    ]
                                                }
                                            ]
                                        }
                                    ],
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "1",
                                                "0",
                                                "0"
                                            ],
                                            [
                                                "0",
                                                "1",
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
                                        ]
                                    }
                                },
                                {
                                    "index": 2,
                                    "is_maximal": true,
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "1",
                                                "-1",
                                                "0"
                                            ],
                                            [
                                                "1",
                                                "1",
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
                                        ]
                                    }
                                },
                                {
                                    "coset_id": 6,
                                    "affine_transformation": {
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
                                                "-1"
                                            ]
                                        ],
                                        "vector": [
                                            "0",
                                            "0",
                                            "0"
                                        ],
                                        "xyz": "-x,-y,-z",
                                        "det": -1,
                                        "is_orthogonal": true
                                    },
                                    "compatible_systems": [
                                        "triclinic",
                                        "monoclinic",
                                        "orthorhombic",
                                        "tetragonal",
                                        "trigonal",
                                        "hexagonal",
                                        "cubic"
                                    ],
                                    "operation_kind": "affine"
                                }
                            ]
                        }
                    }
                },
                "examples": [
                    {
                        "items": [
                            {
                                "index": 2,
                                "is_maximal": true,
                                "wyckoff_splitting": [
                                    {
                                        "parent": "a",
                                        "splits": [
                                            {
                                                "letter": "a",
                                                "xyz": "0,0,z",
                                                "affine": [
                                                    [
                                                        "1/2",
                                                        "1/2",
                                                        "0",
                                                        "0"
                                                    ],
                                                    [
                                                        "-1/2",
                                                        "1/2",
                                                        "0",
                                                        "0"
                                                    ],
                                                    [
                                                        "0",
                                                        "0",
                                                        "1",
                                                        "0"
                                                    ]
                                                ]
                                            },
                                            {
                                                "letter": "b",
                                                "xyz": "1/2,1/2,z",
                                                "affine": [
                                                    [
                                                        "1/2",
                                                        "1/2",
                                                        "0",
                                                        "1/2"
                                                    ],
                                                    [
                                                        "-1/2",
                                                        "1/2",
                                                        "0",
                                                        "1/2"
                                                    ],
                                                    [
                                                        "0",
                                                        "0",
                                                        "1",
                                                        "0"
                                                    ]
                                                ]
                                            }
                                        ]
                                    },
                                    {
                                        "parent": "b",
                                        "splits": [
                                            {
                                                "letter": "c",
                                                "xyz": "1/2,0,z",
                                                "affine": [
                                                    [
                                                        "1/2",
                                                        "-1/2",
                                                        "0",
                                                        "1/2"
                                                    ],
                                                    [
                                                        "1/2",
                                                        "1/2",
                                                        "0",
                                                        "-1/2"
                                                    ],
                                                    [
                                                        "0",
                                                        "0",
                                                        "1",
                                                        "0"
                                                    ]
                                                ]
                                            }
                                        ]
                                    },
                                    {
                                        "parent": "c",
                                        "splits": [
                                            {
                                                "letter": "d",
                                                "xyz": "x,y,z",
                                                "affine": [
                                                    [
                                                        "1/2",
                                                        "-1/2",
                                                        "0",
                                                        "0"
                                                    ],
                                                    [
                                                        "1/2",
                                                        "1/2",
                                                        "0",
                                                        "0"
                                                    ],
                                                    [
                                                        "0",
                                                        "0",
                                                        "1",
                                                        "0"
                                                    ]
                                                ]
                                            }
                                        ]
                                    },
                                    {
                                        "parent": "d",
                                        "splits": [
                                            {
                                                "letter": "d",
                                                "xyz": "x,y,z",
                                                "affine": [
                                                    [
                                                        "-1/2",
                                                        "-1/2",
                                                        "0",
                                                        "0"
                                                    ],
                                                    [
                                                        "1/2",
                                                        "-1/2",
                                                        "0",
                                                        "0"
                                                    ],
                                                    [
                                                        "0",
                                                        "0",
                                                        "1",
                                                        "0"
                                                    ]
                                                ]
                                            },
                                            {
                                                "letter": "d",
                                                "xyz": "x,y,z",
                                                "affine": [
                                                    [
                                                        "-1/2",
                                                        "-1/2",
                                                        "0",
                                                        "1/2"
                                                    ],
                                                    [
                                                        "1/2",
                                                        "-1/2",
                                                        "0",
                                                        "1/2"
                                                    ],
                                                    [
                                                        "0",
                                                        "0",
                                                        "1",
                                                        "0"
                                                    ]
                                                ]
                                            }
                                        ]
                                    }
                                ],
                                "affine_transformation": {
                                    "matrix": [
                                        [
                                            "1",
                                            "-1",
                                            "0"
                                        ],
                                        [
                                            "1",
                                            "1",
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
                                    ]
                                }
                            }
                        ]
                    }
                ]
            },
            "same_space_group_affine_images_std": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/same_space_group_affine_images_std",
                "title": "Same-space-group affine images in the standard setting",
                "x-optimade-type": "dictionary",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "same_space_group_affine_images_std",
                    "label": "same_space_group_affine_images_std_transformations"
                },
                "x-optimade-unit": "inapplicable",
                "type": [
                    "object",
                    "null"
                ],
                "description": "Same-space-group affine-image record for one International Tables standard setting.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary with the following keys:\n\n    - **it\\_number**: REQUIRED; Integer.\n      International Tables space-group number for the standard setting.\n\n    - **hall**: REQUIRED; String.\n      Normalized Hall-entry key of the reference setting used for the standard setting.\n      This historical field name contains a lookup key, following `hall_entry`, rather than the display Hall symbol normally stored as `hall`.\n\n    - **affine\\_images**: REQUIRED; List of dictionaries.\n      Same-space-group affine images represented by exact `matrix` and `vector` transforms.\n\nThe list holds the Euclidean-normalizer double-coset images `X = n_2 \u2218 Y_0 \u2218 (I, u) \u2218 n_1` over the isomorphic-subgroup embeddings `(P_0, p_0)` of index 1 to 9 (plus the identity), where `Y_0 = (P_0, p_0)^-1`, `n_1` and `n_2` run over the generic-metric discrete Euclidean normalizer operations, and `u` runs over one integer translation per coset of `(P_0^-1 Z^3 + T_G) / T_G`.\nEvery item satisfies `X^-1 G X <= G`, but the list is not every such map: it leaves out images of index above 9, images whose left factor is an affine-normalizer element outside the Euclidean normalizer, and images through continuous normalizer translations; along a polar direction it can hold several images of one subgroup that differ by such a translation.\nThe translation of every item is reduced modulo the full translation lattice `T_G` of the group, centring translations included, and no two items are equal after that reduction.\nEach item acts directly as `x_image = matrix*x + vector` in the named standard basis.\nInverse subgroup embeddings can have noninteger determinants and change the periodic cell description, so these maps must not all be interpreted as same-cell symmetry or normalizer operations.",
                "properties": {
                    "it_number": {
                        "$id": "https://schemas.httk.org/defs/v0.1/properties/spacegroups/it_number",
                        "title": "International Tables space-group number",
                        "x-optimade-type": "integer",
                        "x-compatibility": [
                            "https://schemas.optimade.org/defs/v1.2/properties/optimade/structures/space_group_it_number"
                        ],
                        "x-optimade-definition": {
                            "kind": "property",
                            "version": "0.1.0",
                            "format": "1.3",
                            "name": "it_number",
                            "label": "it_number_spacegroups"
                        },
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "The International Tables space-group number.\n\nThis integer identifies the space-group type numbered 1 through 230 in International Tables for Crystallography. Multiple Hall settings can share the same `it_number`.",
                        "x-optimade-unit": "inapplicable",
                        "examples": [
                            1,
                            5
                        ]
                    },
                    "hall": {
                        "$id": "https://schemas.httk.org/defs/v0.1/properties/spacegroups/hall_entry",
                        "title": "Hall entry",
                        "x-optimade-type": "string",
                        "x-optimade-definition": {
                            "kind": "property",
                            "version": "0.1.0",
                            "format": "1.3",
                            "name": "hall_entry",
                            "label": "hall_entry_spacegroups"
                        },
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Normalized Hall-table entry key used internally by the generated datasets.\n\nThe value is derived from the Hall symbol by using lowercase letters and underscores in place of spaces. It is stable for lookup within these data files, while the display Hall symbol is provided separately by `hall` and its formatted variants.\n\n**Requirements/Conventions**:\n\n- This field identifies a concrete Hall setting, not only an IT space-group type.\n- The same value is normally used as the key of the containing `spacegroups` map.\n\nThe normalization is `hall.strip().replace(\" \", \"_\").lower()`; signs, quotes, asterisks, and origin-shift notation are retained.\nThe key is a coordinate-setting identifier, not a numeric spglib Hall number.\nDifferent conventional H-M entry labels can resolve to the same Hall-entry record.",
                        "x-optimade-unit": "inapplicable",
                        "examples": [
                            "p_1",
                            "-p_1"
                        ]
                    },
                    "affine_images": {
                        "x-optimade-type": "list",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "array",
                            "null"
                        ],
                        "description": "Same-space-group affine image transforms.",
                        "items": {
                            "$id": "https://schemas.httk.org/defs/v0.1/properties/symmetry/basis_transform",
                            "title": "Basis transformation",
                            "x-optimade-type": "dictionary",
                            "x-optimade-definition": {
                                "kind": "property",
                                "version": "0.1.0",
                                "format": "1.3",
                                "name": "basis_transform",
                                "label": "basis_transform_symmetry"
                            },
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "object",
                                "null"
                            ],
                            "description": "One crystallographic transform between coordinate descriptions, settings, cells, or related group embeddings.\n\nThe affine map itself is stored in the embedded `affine_transformation` field.\nThe parent property defines the source and target coordinate systems and the precise role of the transform.\nFor a subgroup embedding the convention is `x_G = P*x_H + p`, where `P = affine_transformation.matrix` and `p = affine_transformation.vector`.\nThe columns of `P` are the subgroup cell vectors expressed in the parent fractional basis, and `p` is the subgroup origin expressed in that basis.\nThus conversion of parent coordinates to subgroup coordinates uses `x_H = P^-1*(x_G-p)`, not the forward affine map.\nUseful, for example, for representing setting changes, subgroup embeddings, isomorphic subgroup transforms, normalizer representatives, and same-space-group affine images.\nThis property is not limited to symmetry operations within one fixed setting; the matrix may be non-orthogonal or have determinant different from one when the transform changes cell or basis.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary with the following keys:\n\n    - **affine\\_transformation**: REQUIRED; Dictionary.\n      Exact affine map for the transform, using exact rational matrix and vector entries.\n      The coordinate convention and source/target interpretation are supplied by the parent property.\n\n    - **index**: OPTIONAL; Integer or null.\n      Index metadata whose interpretation is defined by the parent property.\n      Common uses include the subgroup index for subgroup embeddings, the cell index for isomorphic subgroup transforms, or an ordinal representative index in a finite transform table.\n\n    - **subgroup\\_type**: OPTIONAL; String.\n      Translation/point-symmetry classification when supplied for a subgroup embedding.\n      The value MUST be `t` for a translationengleiche subgroup or `k` for a klassengleiche subgroup.\n      It MUST be omitted for identity embeddings and general subgroups that lose both translations and point symmetry, and for transforms that are not subgroup embeddings.\n      Presence of `t` or `k` alone does not certify maximality; the containing relation table supplies that information.\n\n    - **k\\_subtype**: OPTIONAL; String or null.\n      Klassengleiche subtype when the transform describes a klassengleiche subgroup relation.\n      The value MUST be `loss_of_centering_translation` or `enlarged_unit_cell` for klassengleiche relations and null or omitted otherwise.\n\n    - **conjugacy\\_class**: OPTIONAL; Integer.\n      1-based ordinal of the conjugacy class, under the parent group, of the maximal subgroups that the transform represents within its relation (parent, subgroup type, `index`).\n      Present on B\u00e4rnighausen subgroup transforms and on backward-lift transforms, where it joins the criteria to the B\u00e4rnighausen record they belong to.\n\n    - **n\\_conjugate\\_subgroups**: OPTIONAL; Integer.\n      Number of subgroups in the conjugacy class identified by `conjugacy_class`.\n\n    - **is\\_maximal**: OPTIONAL; Boolean.\n      Whether the subgroup described by an isomorphic-subgroup transform is a maximal subgroup of the parent.\n\n    - **coset\\_id**: OPTIONAL; Integer.\n      Identifier of the affine-normalizer coset represented by a normalizer coset record; records with the same value represent the same coset.\n\n    - **compatible\\_systems**: OPTIONAL; List of strings.\n      Reference-setting metric families whose every metric tensor is preserved by the linear part of this very record after transport to the actual setting basis.\n      This is used for bounded affine normalizer representatives.\n\n    - **operation\\_kind**: OPTIONAL; String.\n      Categorical label for normalizer-type representatives.\n      The value MUST be `euclidean` for Euclidean normalizer operations, `orthogonal_affine` for the signed-permutation affine normalizer subset, or `affine` for the bounded unimodular affine normalizer table.\n      It MUST be omitted when the transform is a setting transform, subgroup embedding, or other transform for which no normalizer operation class applies.\n\n    - **wyckoff\\_splitting**: OPTIONAL; List.\n      Wyckoff-position splitting metadata induced by the transform when available.\n      The list is grouped by explicit parent Wyckoff letter.\n\n    - **criteria**: OPTIONAL; List.\n      Backward-lift constraint metadata induced by the transform when available.\n      The list is grouped by explicit parent Wyckoff letter.",
                            "properties": {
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
                                },
                                "index": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "Index metadata whose interpretation is supplied by the parent property."
                                },
                                "subgroup_type": {
                                    "x-optimade-type": "string",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "string"
                                    ],
                                    "description": "International Tables subgroup-type label when applicable.",
                                    "enum": [
                                        "t",
                                        "k"
                                    ]
                                },
                                "k_subtype": {
                                    "x-optimade-type": "string",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "string",
                                        "null"
                                    ],
                                    "description": "Klassengleiche subtype when applicable; follows the cell-dependent convention defined in `/defs/v0.1/properties/transformations/k_subtype`.",
                                    "enum": [
                                        "loss_of_centering_translation",
                                        "enlarged_unit_cell",
                                        null
                                    ]
                                },
                                "conjugacy_class": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "1-based ordinal of the conjugacy class, under the parent group G, of the maximal subgroups represented by this subgroup transform within its relation (G, H, `index`), where H is the space-group type of the subgroup.\n\n**Requirements/Conventions**:\n\n- Two subgroups of G are in the same class exactly when one is the image of the other under an operation of G, lattice translations included.\n  Subgroups related only by an element of the affine normalizer of G that is not in G are in different classes: for a structure with a given cell they are different symmetry reductions, in general with different Wyckoff splittings.\n- Every maximal subgroup of G of type H and the given index is obtained by conjugating the subgroup of exactly one record with an operation of G.\n- The classes of one relation are numbered 1, 2, ..., `n_subgroup_conjugacy_classes` of the corresponding `maximal_subgroup_relations` record, without gaps, and the transforms of one target are ordered by (`index`, `conjugacy_class`).\n- Class 1 is the representative whose transformation agrees with the International Tables subgroup listing where there is one; the further classes follow in a deterministic order without further meaning.\n- In `baernighausen` the field is present on every record, and a Hall-setting record keeps the ordinal of the standard-setting record it is transported from.\n  In `backward_lift_criteria` it identifies, together with the parent IT number, `target_it_number` and `index`, the `baernighausen` record whose splitting the criteria refer to; the first three alone do not identify a record.\n- It MUST be omitted on transforms that are not maximal-subgroup embeddings of a B\u00e4rnighausen table.\n\nExample: Pnma (No. 62) has two classes of index-2 subgroups of type P2\u2081/c (P2\u2081/n11 and P112\u2081/a), with `conjugacy_class` 1 and 2.",
                                    "examples": [
                                        1,
                                        2
                                    ]
                                },
                                "n_conjugate_subgroups": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "Number of subgroups in the conjugacy class, under the parent group G, of the subgroup described by this transform.\n\n**Requirements/Conventions**:\n\n- It is the number of distinct subgroups obtained by conjugating the listed subgroup with the operations of G, lattice translations included, i.e. the index of the normalizer of the subgroup in G; it is 1 exactly when the subgroup is normal in G.\n- It is present together with `conjugacy_class` and MUST be omitted where that field is.\n\nExamples: 1 for P-1 (No. 2) to P1 (index 2); 3 for each of the three classes of index-3 subgroups of Pnma of the same type (cell tripled along one axis).",
                                    "examples": [
                                        1,
                                        3
                                    ]
                                },
                                "is_maximal": {
                                    "x-optimade-type": "boolean",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "boolean",
                                        "null"
                                    ],
                                    "description": "Whether the subgroup H described by an isomorphic-subgroup transform is a maximal subgroup of the parent G: H is a proper subgroup and no subgroup lies strictly between H and G.\n\n**Requirements/Conventions**:\n\n- It is present on every record of `isomorphic_subgroups` and MUST be omitted elsewhere.\n- An isomorphic subgroup has the full point group of G, so H is maximal exactly when no lattice that is invariant under the point group lies strictly between the translation lattices of H and G; the value is decided by that criterion, not by the index.\n- Subgroups of index 2, 3, 5 and 7 are always maximal, those of index 6 and 8 never, and those of index 4 and 9 in some cases only.\n- The index-1 record describes G itself and has the value false.\n\nExample: in P4 (No. 75) the index-9 subgroup with a' = 3a, b' = 3b is maximal (true), while the one with c' = 9c is not (false).",
                                    "examples": [
                                        true,
                                        false
                                    ]
                                },
                                "coset_id": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "Identifier of the affine-normalizer coset that a normalizer coset record represents.\n\nThe cosets are those of the affine normalizer of the space group G modulo G and the continuous normalizer translations.\nTwo records of one setting have the same `coset_id` exactly when they differ by an operation of G combined with a continuous normalizer translation, i.e. when they represent the same coset.\n\n**Requirements/Conventions**:\n\n- It is the zero-based ordinal of the coset among the distinct cosets of the bounded unimodular-integer list (`affine_normalizer_cosets`, or `symops` of `affine_normalizer`), from 0 to `n_distinct_cosets` - 1.\n  The cosets are numbered in the order of the `xyz` of their first record in the reference setting in which the search is done (`search_hall_entry`).\n- The signed-permutation list (`orthogonal_affine_normalizer_cosets`, or `symops` of `orthogonal_affine_normalizer`) uses the same identifiers for the same cosets and need not contain every identifier.\n- Every setting of a space-group type lists the conjugates of the reference-setting records record by record, so a coset has the same identifier in every setting of the type.\n- It is not a list position: a coset is listed once per metric witness (see `compatible_systems`), all its records carry its identifier, and both lists are ordered by `coset_id`.\n  Consumers MUST select or group records by the value of `coset_id`.\n  To use one operation per coset, take the first record of each `coset_id`; to filter on a target metric family, take per `coset_id` the first record whose `compatible_systems` lists it.\n- It is present on every affine-normalizer coset record and MUST be omitted elsewhere.\n\nExample: P4 (No. 75) lists 11 records for 7 cosets, with the identifiers 0, 1, 1, 2, 3, 3, 4, 5, 5, 6, 6.",
                                    "examples": [
                                        0,
                                        6
                                    ]
                                },
                                "compatible_systems": {
                                    "x-optimade-type": "list",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "array",
                                        "null"
                                    ],
                                    "description": "Crystal metric families, named by reference-setting crystal system, whose metric tensors are all preserved by the linear part of this record.\nEach family is the full linear space of metric tensors of that crystal system in the reference setting (including unconstrained cross terms), transported to the basis of the actual setting.\nMonoclinic reference metrics use unique axis b; trigonal and hexagonal reference metrics both use hexagonal axes with a = b and gamma = 120 degrees.\nThese labels describe the tested metric families, not a reassignment of the space group's crystal system or the accidental metric symmetry of a particular specimen.\nThe list is exactly the set of families preserved by the stored matrix, in the order triclinic to cubic.\nOther elements of the same affine-normalizer coset have other linear parts and can preserve other families; a coset is therefore listed with further records (same `coset_id`) until every family preserved by some element of the coset is listed by a record whose own matrix preserves it.\nThe first record of a coset is the element preserving the most families, and a further record is added only for a family that no earlier record of the coset lists.",
                                    "items": {
                                        "x-optimade-type": "string",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "string"
                                        ],
                                        "description": "One compatible crystal-system label.",
                                        "enum": [
                                            "triclinic",
                                            "monoclinic",
                                            "orthorhombic",
                                            "tetragonal",
                                            "trigonal",
                                            "hexagonal",
                                            "cubic"
                                        ]
                                    }
                                },
                                "operation_kind": {
                                    "x-optimade-type": "string",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "string"
                                    ],
                                    "description": "Categorical label for normalizer-type representatives.",
                                    "enum": [
                                        "euclidean",
                                        "orthogonal_affine",
                                        "affine"
                                    ]
                                },
                                "wyckoff_splitting": {
                                    "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/wyckoff_splitting",
                                    "title": "Wyckoff splitting",
                                    "x-optimade-type": "list",
                                    "x-optimade-definition": {
                                        "kind": "property",
                                        "version": "0.2.0",
                                        "format": "1.3",
                                        "name": "wyckoff_splitting",
                                        "label": "wyckoff_splitting_transformations"
                                    },
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "array",
                                        "null"
                                    ],
                                    "description": "Wyckoff-position splitting data associated with a subgroup or same-space-group transform.\n\nEach list item gives the split of one parent Wyckoff position.\nThe parent Wyckoff letter is stored in the `parent` field rather than as a JSON dictionary key.\n\n**Requirements/Conventions**:\n\n- It MUST be a list of dictionaries.\n- Each dictionary MUST contain `parent`, the Wyckoff letter in the parent setting.\n- Each dictionary MUST contain `splits`, an ordered list of subgroup Wyckoff-position assignments, each carrying its target representative expression and exact affine map.\n\nFor an embedding `x_G = P*x_H + p`, the split records partition the parent orbit, expressed in the subgroup cell, into distinct subgroup orbits.\nFor each piece let `A` be the first three columns of `affine` and `b` its last column.\nThen `q_H = A*q_G + b`, where `q_G` is a fractional coordinate on the parent's published `first_orbit` branch and `q_H` is on the child's published representative branch.\nThe input is the actual parent representative coordinate, not its free-parameter vector; first evaluate the parent's `orbit[0]` map when starting from parameters.\nThe piece's `xyz` names the child representative branch and MUST equal that child's `first_orbit`; it is not a rendering of the piece's `affine` map on parent coordinates.\nRepeated child letters are meaningful: they identify different child orbits with the same Wyckoff type and MUST NOT be deduplicated by letter.\nFor generic parent parameters, expanding all split pieces under the subgroup gives disjoint orbits whose union is the transformed parent orbit in the subgroup cell.\nTheir multiplicities sum to `abs(det(P)) * parent_multiplicity`; this factor accounts for the cells and is not generally the full subgroup index.\nKeep the exact affine offsets when evaluating the maps; wrapping parent coordinates before applying a non-unimodular map can select a different child orbit.",
                                    "items": {
                                        "x-optimade-type": "dictionary",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "object"
                                        ],
                                        "description": "Splitting data for one parent Wyckoff position.",
                                        "required": [
                                            "parent",
                                            "splits"
                                        ],
                                        "properties": {
                                            "parent": {
                                                "x-optimade-type": "string",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "string"
                                                ],
                                                "description": "Parent Wyckoff letter."
                                            },
                                            "splits": {
                                                "x-optimade-type": "list",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "array"
                                                ],
                                                "description": "Ordered split records for this parent Wyckoff letter.",
                                                "items": {
                                                    "x-optimade-type": "dictionary",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "object"
                                                    ],
                                                    "description": "One Wyckoff split record.",
                                                    "required": [
                                                        "letter",
                                                        "xyz",
                                                        "affine"
                                                    ],
                                                    "properties": {
                                                        "letter": {
                                                            "x-optimade-type": "string",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "string"
                                                            ],
                                                            "description": "Subgroup Wyckoff letter assigned by this split branch."
                                                        },
                                                        "xyz": {
                                                            "x-optimade-type": "string",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "string"
                                                            ],
                                                            "description": "Coordinate expression for the split branch."
                                                        },
                                                        "affine": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "x-optimade-dimensions": {
                                                                "names": [
                                                                    "dim_lattice",
                                                                    "_httk_dim_affine"
                                                                ],
                                                                "sizes": [
                                                                    3,
                                                                    4
                                                                ]
                                                            },
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "Exact affine representation for the split branch as a 3 by 4 augmented matrix.\nEach row holds the three linear coefficients followed by the translation component, all as exact fraction strings.",
                                                            "items": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "x-optimade-dimensions": {
                                                                    "names": [
                                                                        "_httk_dim_affine"
                                                                    ],
                                                                    "sizes": [
                                                                        4
                                                                    ]
                                                                },
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "One row of the augmented affine matrix.",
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
                                                        }
                                                    }
                                                }
                                            }
                                        }
                                    },
                                    "examples": [
                                        [
                                            {
                                                "parent": "a",
                                                "splits": [
                                                    {
                                                        "letter": "a",
                                                        "xyz": "x,y,z",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "1",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "1/2",
                                                                "0"
                                                            ]
                                                        ]
                                                    },
                                                    {
                                                        "letter": "a",
                                                        "xyz": "x,y,z",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "1",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "1/2",
                                                                "1/2"
                                                            ]
                                                        ]
                                                    }
                                                ]
                                            }
                                        ]
                                    ]
                                },
                                "criteria": {
                                    "x-optimade-type": "list",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "array",
                                        "null"
                                    ],
                                    "description": "Backward-lift constraints for each parent Wyckoff position under this particular subgroup embedding.\nFor a fixed parent entry, every constraint MUST hold on the assigned subgroup representative coordinates modulo integer cell translations.\nThese are geometric coordinate conditions, conditional on the specified split roles and their Wyckoff branches; chemical species, occupancies, and matching an entire structure require separate checks.\nAn empty `constraints` list means no additional equations beyond the selected subgroup branches; it does not mean that no split roles are needed.\nThe constraints of one parent are a minimal basis in a canonical form, and the rows are equations on particular branch representatives rather than on arbitrary representatives of the subgroup orbits; the basis, the canonical form and the procedure for evaluating the rows are specified in `/defs/v0.1/properties/transformations/backward_lift_criteria`.\nThe first two examples are the `baernighausen` and `backward_lift_criteria` records of the generated I4/mmm (139) to P4/mmm (123) index-2 embedding (class 1, parents `a` and `n` shown): parent `a` splits into `a` and `d` with no equations, and parent `n` splits into `s` and `t` with the two rows `q_s.z - q_t.z = 1/2` and `q_s.y - q_t.x = 1/2` (mod 1).",
                                    "items": {
                                        "x-optimade-type": "dictionary",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "object"
                                        ],
                                        "description": "Backward-lift constraints for one parent Wyckoff position.",
                                        "required": [
                                            "parent",
                                            "constraints"
                                        ],
                                        "properties": {
                                            "parent": {
                                                "x-optimade-type": "string",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "string"
                                                ],
                                                "description": "Parent Wyckoff letter."
                                            },
                                            "constraints": {
                                                "x-optimade-type": "list",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "array"
                                                ],
                                                "description": "Constraint records for this parent Wyckoff letter.",
                                                "items": {
                                                    "x-optimade-type": "dictionary",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "object"
                                                    ],
                                                    "description": "One modular equation `sum_i dot(coeffs[i][0], q_i) = target[0] (mod 1)`.\nHere `q_i` is the three-component fractional coordinate on the published subgroup representative branch selected by `roles[i]`, not a local parameter vector or an arbitrary symmetry-equivalent site.\nThe current generator emits one scalar equation per record: `target` has length one, `coeffs` has one item per role, and each item contains one three-component row.\nThe coefficient entries are integer-valued exact strings, which makes the equation invariant under independent integer translations of the role coordinates.",
                                                    "properties": {
                                                        "roles": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "Wyckoff-position role references entering the constraint.",
                                                            "items": {
                                                                "x-optimade-type": "dictionary",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "object"
                                                                ],
                                                                "description": "One role reference.",
                                                                "required": [
                                                                    "letter",
                                                                    "index"
                                                                ],
                                                                "properties": {
                                                                    "letter": {
                                                                        "x-optimade-type": "string",
                                                                        "x-optimade-unit": "inapplicable",
                                                                        "type": [
                                                                            "string"
                                                                        ],
                                                                        "description": "Wyckoff letter for the referenced role."
                                                                    },
                                                                    "index": {
                                                                        "x-optimade-type": "integer",
                                                                        "x-optimade-unit": "inapplicable",
                                                                        "type": [
                                                                            "integer"
                                                                        ],
                                                                        "description": "Zero-based occurrence index among split pieces having this same letter in the corresponding parent's ordered `splits` list, not an index into all pieces or into the overall Wyckoff table."
                                                                    }
                                                                }
                                                            }
                                                        },
                                                        "coeffs": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "Exact integer-valued coefficient rows, in the same order as `roles`.",
                                                            "items": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "Coefficients associated with one role.",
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
                                                                    "description": "One exact coefficient vector.",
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
                                                            }
                                                        },
                                                        "target": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "One-element list containing the exact right-hand side modulo one, normalized to the interval [0,1).",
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
                                                    }
                                                }
                                            }
                                        }
                                    }
                                }
                            },
                            "examples": [
                                {
                                    "index": 2,
                                    "subgroup_type": "k",
                                    "k_subtype": "loss_of_centering_translation",
                                    "conjugacy_class": 1,
                                    "n_conjugate_subgroups": 1,
                                    "wyckoff_splitting": [
                                        {
                                            "parent": "a",
                                            "splits": [
                                                {
                                                    "letter": "a",
                                                    "xyz": "0,0,0",
                                                    "affine": [
                                                        [
                                                            "1",
                                                            "0",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "1",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "1",
                                                            "0"
                                                        ]
                                                    ]
                                                },
                                                {
                                                    "letter": "d",
                                                    "xyz": "1/2,1/2,1/2",
                                                    "affine": [
                                                        [
                                                            "1",
                                                            "0",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "0",
                                                            "1",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "1",
                                                            "1/2"
                                                        ]
                                                    ]
                                                }
                                            ]
                                        },
                                        {
                                            "parent": "n",
                                            "splits": [
                                                {
                                                    "letter": "s",
                                                    "xyz": "0,-x,-z",
                                                    "affine": [
                                                        [
                                                            "1",
                                                            "0",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "-1",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "-1",
                                                            "0"
                                                        ]
                                                    ]
                                                },
                                                {
                                                    "letter": "t",
                                                    "xyz": "x,1/2,z",
                                                    "affine": [
                                                        [
                                                            "0",
                                                            "-1",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "-1",
                                                            "0",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "-1",
                                                            "1/2"
                                                        ]
                                                    ]
                                                }
                                            ]
                                        }
                                    ],
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "1",
                                                "0",
                                                "0"
                                            ],
                                            [
                                                "0",
                                                "1",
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
                                        ]
                                    }
                                },
                                {
                                    "index": 2,
                                    "conjugacy_class": 1,
                                    "criteria": [
                                        {
                                            "parent": "a",
                                            "constraints": []
                                        },
                                        {
                                            "parent": "n",
                                            "constraints": [
                                                {
                                                    "roles": [
                                                        {
                                                            "letter": "s",
                                                            "index": 0
                                                        },
                                                        {
                                                            "letter": "t",
                                                            "index": 0
                                                        }
                                                    ],
                                                    "coeffs": [
                                                        [
                                                            [
                                                                "0",
                                                                "0",
                                                                "1"
                                                            ]
                                                        ],
                                                        [
                                                            [
                                                                "0",
                                                                "0",
                                                                "-1"
                                                            ]
                                                        ]
                                                    ],
                                                    "target": [
                                                        "1/2"
                                                    ]
                                                },
                                                {
                                                    "roles": [
                                                        {
                                                            "letter": "s",
                                                            "index": 0
                                                        },
                                                        {
                                                            "letter": "t",
                                                            "index": 0
                                                        }
                                                    ],
                                                    "coeffs": [
                                                        [
                                                            [
                                                                "0",
                                                                "1",
                                                                "0"
                                                            ]
                                                        ],
                                                        [
                                                            [
                                                                "-1",
                                                                "0",
                                                                "0"
                                                            ]
                                                        ]
                                                    ],
                                                    "target": [
                                                        "1/2"
                                                    ]
                                                }
                                            ]
                                        }
                                    ],
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "1",
                                                "0",
                                                "0"
                                            ],
                                            [
                                                "0",
                                                "1",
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
                                        ]
                                    }
                                },
                                {
                                    "index": 2,
                                    "is_maximal": true,
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "1",
                                                "-1",
                                                "0"
                                            ],
                                            [
                                                "1",
                                                "1",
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
                                        ]
                                    }
                                },
                                {
                                    "coset_id": 6,
                                    "affine_transformation": {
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
                                                "-1"
                                            ]
                                        ],
                                        "vector": [
                                            "0",
                                            "0",
                                            "0"
                                        ],
                                        "xyz": "-x,-y,-z",
                                        "det": -1,
                                        "is_orthogonal": true
                                    },
                                    "compatible_systems": [
                                        "triclinic",
                                        "monoclinic",
                                        "orthorhombic",
                                        "tetragonal",
                                        "trigonal",
                                        "hexagonal",
                                        "cubic"
                                    ],
                                    "operation_kind": "affine"
                                }
                            ]
                        }
                    }
                },
                "examples": [
                    {
                        "it_number": 1,
                        "hall": "p_1",
                        "affine_images": [
                            {
                                "affine_transformation": {
                                    "matrix": [
                                        [
                                            "1",
                                            "0",
                                            "0"
                                        ],
                                        [
                                            "0",
                                            "1",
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
                                    ]
                                }
                            }
                        ]
                    }
                ]
            },
            "continuous_normalizer": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/continuous_normalizer",
                "title": "Continuous normalizer",
                "x-optimade-type": "dictionary",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "continuous_normalizer",
                    "label": "continuous_normalizer_transformations"
                },
                "x-optimade-unit": "inapplicable",
                "type": [
                    "object",
                    "null"
                ],
                "description": "Parameterized continuous normalizer subspace for a setting.\n\nIt describes continuous origin-shift freedoms by dimension and fractional-coordinate basis vectors rather than by enumerating infinitely many operations.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary with the following keys:\n\n    - **dimension**: OPTIONAL; Integer.\n      Dimension of the continuous parameter subspace.\n      When present, it MUST equal the length of `basis_vectors`.\n\n    - **basis\\_vectors**: REQUIRED; List of vectors.\n      Basis vectors spanning the continuous normalizer parameter space.\n      Each basis vector is represented as exact fractional-coordinate components.\n\n    - **coordinate\\_system**: OPTIONAL; String.\n      Coordinate system used for the parameter vectors.\n\n    - **representation**: OPTIONAL; String.\n      Textual description of the parameterized representation.\n\nThe represented shifts are `t = sum_i u_i*basis_vectors[i]`, with arbitrary real coefficients `u_i`, acting on fractional coordinates as `x -> x+t`.\nTheir span is the common fixed subspace of all space-group rotations: `(W-I)*t = 0` for every linear part `W`.\nThe basis vectors are exact and independent but need not be normalized or orthogonal.\nA dimension of zero and an empty basis list mean there is no continuous origin-shift freedom; discrete allowed shifts can still exist.\nThis property describes continuous translations only, not arbitrary continuous rotations, strains, or the full affine normalizer.",
                "properties": {
                    "dimension": {
                        "x-optimade-type": "integer",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Dimension of the continuous parameter subspace. When present, it MUST equal the length of `basis_vectors`."
                    },
                    "basis_vectors": {
                        "x-optimade-type": "list",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "array",
                            "null"
                        ],
                        "description": "Basis vectors spanning the continuous normalizer parameter space.",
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
                            "description": "One basis vector in fractional coordinates.",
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
                    "coordinate_system": {
                        "x-optimade-type": "string",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Coordinate system used for the parameter vectors; fractional components in the containing setting's cell.",
                        "enum": [
                            "fractional",
                            null
                        ]
                    },
                    "representation": {
                        "x-optimade-type": "string",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Textual description of the parameterized representation."
                    }
                },
                "examples": [
                    {
                        "dimension": 3,
                        "coordinate_system": "fractional",
                        "basis_vectors": [
                            [
                                "1",
                                "0",
                                "0"
                            ],
                            [
                                "0",
                                "1",
                                "0"
                            ],
                            [
                                "0",
                                "0",
                                "1"
                            ]
                        ]
                    }
                ]
            },
            "orthogonal_affine_normalizer": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/orthogonal_affine_normalizer",
                "title": "Orthogonal affine normalizer",
                "x-optimade-type": "dictionary",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "orthogonal_affine_normalizer",
                    "label": "orthogonal_affine_normalizer_transformations"
                },
                "x-optimade-unit": "inapplicable",
                "type": [
                    "object",
                    "null"
                ],
                "description": "Orthogonal affine normalizer coset representatives for one crystallographic space-group setting.\n\nThe representatives are listed modulo the space group G and the continuous normalizer translations, so each listed operation represents an equivalence class of affine normalizer operations rather than every operation in that class.\nA coset can be listed with more than one representative (metric witnesses, see `compatible_systems`); the records of one coset share its `coset_id`.\nThis property contains the signed-permutation subset of affine normalizer representatives.\n\nThe `candidate_set` field belongs in this property because the listed representatives are produced from a deliberately restricted finite candidate set.\nFor this property `candidate_set` is `signed_permutation_matrices`, meaning 3 by 3 integer matrices with exactly one nonzero entry in each row and column and each nonzero entry equal to `-1` or `1`.\nThe plural field `candidate_sets` is not part of the emitted data and MUST NOT be used here.\n\nThis property is one of three related normalizer tables for a setting:\n`euclidean_normalizer` holds the finite Euclidean normalizer operations obtained from cctbx,\nthis property holds the older bounded table restricted to signed-permutation linear parts,\nand `affine_normalizer` holds the bounded table generated from unimodular integer linear parts, whose linear candidate set contains the signed-permutation set.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary with the following keys:\n\n    - **normalizer\\_kind**: REQUIRED; String.\n      Kind label for this normalizer contribution.\n\n    - **representation**: REQUIRED; String.\n      Representation label for the listed data.\n\n    - **candidate\\_set**: REQUIRED; String.\n      Name of the finite linear candidate set used for generation.\n\n    - **n\\_symops**: REQUIRED; Integer.\n      Number of listed coset records after metric-compatibility filtering.\n      It MUST equal the length of `symops`.\n      It counts records, not cosets: a coset is listed once per metric witness.\n\n    - **n\\_distinct\\_cosets**: REQUIRED; Integer.\n      Number of cosets listed in `symops`.\n      It MUST equal the number of distinct `coset_id` values in `symops` and is at most `n_symops`.\n\n    - **n\\_linear\\_parts**: REQUIRED; Integer.\n      Number of distinct exact linear matrix parts represented in `symops`.\n      This count ignores translation differences and can be smaller than `n_symops`.\n\n    - **n\\_raw\\_candidates**: REQUIRED; Integer.\n      Number of accepted affine normalizer candidates generated before quotienting by the space group and metric filtering; the candidate list itself is not stored.\n\n    - **n\\_unique\\_candidates**: OPTIONAL; Integer.\n      Legacy count of unique affine candidates before quotienting by the space group.\n      The current canonical-coset composition does not emit this field; it is retained to describe older records.\n\n    - **n\\_coset\\_representatives**: REQUIRED; Integer.\n      Number of non-trivial cosets found by the bounded search before metric-compatibility filtering, one representative each.\n      It MUST equal `n_coset_representatives_before_metric_filter`, the explicit name under which the same number is repeated.\n\n    - **n\\_coset\\_representatives\\_before\\_metric\\_filter**: REQUIRED; Integer.\n      The same number as `n_coset_representatives`.\n\n    - **search\\_hall\\_entry**: REQUIRED; String.\n      Hall entry of the reference setting of the space-group type in which the search was done.\n\n    - **metric\\_filter**: REQUIRED; String.\n      Human-readable statement of the metric-compatibility filter applied to the listed cosets.\n\n    - **bounds**: REQUIRED; Dictionary.\n      Simple numerical bounds satisfied by the signed-permutation candidate matrices, in reference-setting axes.\n\n    - **symops**: REQUIRED; List of dictionaries.\n      Listed orthogonal affine normalizer coset representatives.\n      Each item follows `/defs/v0.1/properties/symmetry/basis_transform`.\n      Each item MUST carry `compatible_systems`, the list of reference-setting metric families whose every metric tensor is preserved after transport to the actual setting basis.\n\nFor the infinite space group G, an affine map A normalizes G when `A*G*A^-1 = G`, including its full translation lattice.\nRepresentatives differing by multiplication by an element of G, combined with a continuous normalizer translation, describe the same coset; a pure rotation is therefore not listed for a polar group whose own screw or glide operation has the same linear part.\nThe search is done once per space-group type, in the reference setting named by `search_hall_entry`; the records of any other setting are the conjugates of the reference-setting records through the published setting transform (`hall_to_it_std_transform`), record by record, so all settings of a type have the same cosets, counts, `coset_id` values and annotations.\nThe identity coset G itself is omitted, but a nonzero pure translation can represent a nontrivial coset and MUST NOT be discarded just because its matrix is identity.\nContinuous origin shifts are represented separately by `continuous_normalizer`; this finite list is not all of `N_A(G)/G`.\nOnly cosets containing an element whose linear part is a signed permutation matrix in reference-setting axes are listed, with records chosen among those elements; every such matrix preserves at least the cubic reference metric family, so the metric filter removes none of them.\nThe cosets and their `coset_id` values are those of `affine_normalizer` for the same setting, of which this list is the signed-permutation part; `n_distinct_cosets` is therefore at most that of `affine_normalizer`.\nThe `compatible_systems` list of a record is exactly the set of reference-setting families preserved by its own linear part after transport to the recorded Hall basis.\nA coset is listed with as many records as are needed for every family preserved by some element of the coset to appear in the `compatible_systems` of a record that preserves it; the first record of a coset preserves the most families.\nThe linear part of a record need not preserve the actual setting's general metric; that distinction is recorded by `affine_transformation.is_orthogonal`, which is the same for every record of a coset.\nThe signed-permutation candidate set is contained in the bounded integer candidate set, but independently chosen coset representatives need not appear as identical affine matrices and vectors in both lists.\n\nThe historical word orthogonal names the signed-permutation search: `M^T*M = I` as a numerical matrix condition.\nIn a fractional basis this is not sufficient for physical orthogonality, which instead requires `M^T*g*M = g` for the relevant lattice metric g.\n\nThe example is the nontrivial half-cell origin-shift coset for Pm-3m (No. 221); multiplication by inversion in the space group explains the displayed linear part `-I`.",
                "properties": {
                    "normalizer_kind": {
                        "x-optimade-type": "string",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Kind label for this normalizer contribution.",
                        "enum": [
                            "orthogonal_affine",
                            null
                        ]
                    },
                    "representation": {
                        "x-optimade-type": "string",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Representation label for the listed normalizer data.",
                        "enum": [
                            "orthogonal_coset_representatives",
                            null
                        ]
                    },
                    "candidate_set": {
                        "x-optimade-type": "string",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Name of the finite linear candidate set used for generation.",
                        "enum": [
                            "signed_permutation_matrices",
                            null
                        ]
                    },
                    "n_symops": {
                        "$id": "https://schemas.httk.org/defs/v0.1/properties/spacegroups/n_symops",
                        "title": "Number of symops",
                        "x-optimade-type": "integer",
                        "x-optimade-definition": {
                            "kind": "property",
                            "version": "0.1.0",
                            "format": "1.3",
                            "name": "n_symops",
                            "label": "n_symops_spacegroups"
                        },
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Number of symmetry operations in the finite operation list of the generated entry.\n\nWhen the entry contains a `symops` list, this value MUST equal its length.",
                        "x-optimade-unit": "inapplicable",
                        "examples": [
                            1,
                            2
                        ]
                    },
                    "n_distinct_cosets": {
                        "x-optimade-type": "integer",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Number of cosets listed in `symops`: the number of distinct `coset_id` values among its records.\nIt is at most `n_symops`, which counts the records, and smaller wherever a coset is listed with several metric witnesses."
                    },
                    "n_linear_parts": {
                        "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/n_linear_parts",
                        "title": "Number of linear parts",
                        "x-optimade-type": "integer",
                        "x-optimade-definition": {
                            "kind": "property",
                            "version": "0.1.0",
                            "format": "1.3",
                            "name": "n_linear_parts",
                            "label": "n_linear_parts_transformations"
                        },
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Number of distinct linear matrix parts represented in a normalizer or transform table.\n\nDistinctness is determined by exact element-wise comparison of the 3 by 3 matrix parts of the listed operations.\n\nThis value MUST equal the number of distinct `affine_transformation.matrix` values in the containing `symops` list when that list is present; translation differences do not increase it.",
                        "x-optimade-unit": "inapplicable",
                        "examples": [
                            2,
                            4
                        ]
                    },
                    "n_raw_candidates": {
                        "x-optimade-type": "integer",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Number of accepted affine normalizer candidates generated before quotienting by the space group and metric filtering; the candidate list itself is not stored."
                    },
                    "n_unique_candidates": {
                        "x-optimade-type": "integer",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Legacy count of unique affine candidates before quotienting by the space group; omitted by the current generator."
                    },
                    "n_coset_representatives": {
                        "x-optimade-type": "integer",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Number of non-trivial cosets (modulo the space group and the continuous normalizer translations) found by the bounded search before metric-compatibility filtering, one representative each.\nIt equals `n_coset_representatives_before_metric_filter`, which repeats the same number under an explicit name; it is not the length of `symops`, which counts listed records after the filter."
                    },
                    "n_coset_representatives_before_metric_filter": {
                        "x-optimade-type": "integer",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Number of non-trivial cosets (modulo the space group and the continuous normalizer translations) found by the bounded search before metric-compatibility filtering, one representative each.\n\n**Requirements/Conventions**:\n\n- It MUST equal `n_coset_representatives`, of which it is the explicit name, and the `n_coset_representatives_before_metric_filter` of the corresponding search in `affine_normalizer_coset_data` (`candidate_sets`).\n- It is at least `n_distinct_cosets`; it is larger only where the metric filter removed cosets, which happens only for triclinic and monoclinic groups.\n- It counts cosets of the search in the reference setting (`search_hall_entry`) and is the same for every setting of the space-group type."
                    },
                    "search_hall_entry": {
                        "x-optimade-type": "string",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Hall entry of the reference setting of the space-group type in which the coset search was done.\n\n**Requirements/Conventions**:\n\n- It is the IT-standard Hall setting of the type, i.e. `to_hall_entry` of the setting's `hall_to_it_std_transform`, and is the same for every setting of the type.\n- The records of a setting other than this one are not searched independently: they are the conjugates of the reference-setting records through the published setting transform, record by record.\n  \"Reference-setting axes\" in `compatible_systems` and `bounds` means the axes reached through that transform.",
                        "examples": [
                            "p_4",
                            "-p_2ybc"
                        ]
                    },
                    "metric_filter": {
                        "x-optimade-type": "string",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Human-readable statement of the metric-compatibility filter applied to the listed cosets and of how many records a coset gets.\nIt is informational: the filter is the one specified in the description of this property and of `compatible_systems`.\nThe current generator writes one fixed text for every record, given as the example.",
                        "examples": [
                            "Listed representatives preserve at least one of the seven reference metric families in reference-setting axes (see compatible_systems); cosets without such an operation are omitted. A coset is listed once for each representative needed to advertise every family that one of its elements preserves (records sharing a coset_id)."
                        ]
                    },
                    "bounds": {
                        "x-optimade-type": "dictionary",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "object",
                            "null"
                        ],
                        "description": "Simple numerical bounds satisfied by the signed-permutation candidate matrices.",
                        "properties": {
                            "det_abs": {
                                "x-optimade-type": "integer",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "integer",
                                    "null"
                                ],
                                "description": "Absolute determinant of every signed-permutation candidate matrix."
                            },
                            "max_abs_linear_entry": {
                                "x-optimade-type": "integer",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "integer",
                                    "null"
                                ],
                                "description": "Maximum absolute entry value in the signed-permutation candidate matrices."
                            },
                            "basis": {
                                "x-optimade-type": "string",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "string",
                                    "null"
                                ],
                                "description": "Basis in which the bounds apply.\nThe value `reference_setting` means the axes of the reference setting named by `search_hall_entry`, in which the search was done.\nThe current generator omits this field here; the signed-permutation search is nevertheless done in reference-setting axes, so the stored linear parts of a non-reference setting are conjugates of signed permutation matrices and need not be signed permutation matrices themselves.",
                                "enum": [
                                    "reference_setting",
                                    null
                                ]
                            }
                        }
                    },
                    "symops": {
                        "x-optimade-type": "list",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "array",
                            "null"
                        ],
                        "description": "Listed orthogonal affine normalizer coset representatives.",
                        "items": {
                            "$id": "https://schemas.httk.org/defs/v0.1/properties/symmetry/basis_transform",
                            "title": "Basis transformation",
                            "x-optimade-type": "dictionary",
                            "x-optimade-definition": {
                                "kind": "property",
                                "version": "0.1.0",
                                "format": "1.3",
                                "name": "basis_transform",
                                "label": "basis_transform_symmetry"
                            },
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "object",
                                "null"
                            ],
                            "description": "One crystallographic transform between coordinate descriptions, settings, cells, or related group embeddings.\n\nThe affine map itself is stored in the embedded `affine_transformation` field.\nThe parent property defines the source and target coordinate systems and the precise role of the transform.\nFor a subgroup embedding the convention is `x_G = P*x_H + p`, where `P = affine_transformation.matrix` and `p = affine_transformation.vector`.\nThe columns of `P` are the subgroup cell vectors expressed in the parent fractional basis, and `p` is the subgroup origin expressed in that basis.\nThus conversion of parent coordinates to subgroup coordinates uses `x_H = P^-1*(x_G-p)`, not the forward affine map.\nUseful, for example, for representing setting changes, subgroup embeddings, isomorphic subgroup transforms, normalizer representatives, and same-space-group affine images.\nThis property is not limited to symmetry operations within one fixed setting; the matrix may be non-orthogonal or have determinant different from one when the transform changes cell or basis.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary with the following keys:\n\n    - **affine\\_transformation**: REQUIRED; Dictionary.\n      Exact affine map for the transform, using exact rational matrix and vector entries.\n      The coordinate convention and source/target interpretation are supplied by the parent property.\n\n    - **index**: OPTIONAL; Integer or null.\n      Index metadata whose interpretation is defined by the parent property.\n      Common uses include the subgroup index for subgroup embeddings, the cell index for isomorphic subgroup transforms, or an ordinal representative index in a finite transform table.\n\n    - **subgroup\\_type**: OPTIONAL; String.\n      Translation/point-symmetry classification when supplied for a subgroup embedding.\n      The value MUST be `t` for a translationengleiche subgroup or `k` for a klassengleiche subgroup.\n      It MUST be omitted for identity embeddings and general subgroups that lose both translations and point symmetry, and for transforms that are not subgroup embeddings.\n      Presence of `t` or `k` alone does not certify maximality; the containing relation table supplies that information.\n\n    - **k\\_subtype**: OPTIONAL; String or null.\n      Klassengleiche subtype when the transform describes a klassengleiche subgroup relation.\n      The value MUST be `loss_of_centering_translation` or `enlarged_unit_cell` for klassengleiche relations and null or omitted otherwise.\n\n    - **conjugacy\\_class**: OPTIONAL; Integer.\n      1-based ordinal of the conjugacy class, under the parent group, of the maximal subgroups that the transform represents within its relation (parent, subgroup type, `index`).\n      Present on B\u00e4rnighausen subgroup transforms and on backward-lift transforms, where it joins the criteria to the B\u00e4rnighausen record they belong to.\n\n    - **n\\_conjugate\\_subgroups**: OPTIONAL; Integer.\n      Number of subgroups in the conjugacy class identified by `conjugacy_class`.\n\n    - **is\\_maximal**: OPTIONAL; Boolean.\n      Whether the subgroup described by an isomorphic-subgroup transform is a maximal subgroup of the parent.\n\n    - **coset\\_id**: OPTIONAL; Integer.\n      Identifier of the affine-normalizer coset represented by a normalizer coset record; records with the same value represent the same coset.\n\n    - **compatible\\_systems**: OPTIONAL; List of strings.\n      Reference-setting metric families whose every metric tensor is preserved by the linear part of this very record after transport to the actual setting basis.\n      This is used for bounded affine normalizer representatives.\n\n    - **operation\\_kind**: OPTIONAL; String.\n      Categorical label for normalizer-type representatives.\n      The value MUST be `euclidean` for Euclidean normalizer operations, `orthogonal_affine` for the signed-permutation affine normalizer subset, or `affine` for the bounded unimodular affine normalizer table.\n      It MUST be omitted when the transform is a setting transform, subgroup embedding, or other transform for which no normalizer operation class applies.\n\n    - **wyckoff\\_splitting**: OPTIONAL; List.\n      Wyckoff-position splitting metadata induced by the transform when available.\n      The list is grouped by explicit parent Wyckoff letter.\n\n    - **criteria**: OPTIONAL; List.\n      Backward-lift constraint metadata induced by the transform when available.\n      The list is grouped by explicit parent Wyckoff letter.",
                            "properties": {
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
                                },
                                "index": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "Index metadata whose interpretation is supplied by the parent property."
                                },
                                "subgroup_type": {
                                    "x-optimade-type": "string",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "string"
                                    ],
                                    "description": "International Tables subgroup-type label when applicable.",
                                    "enum": [
                                        "t",
                                        "k"
                                    ]
                                },
                                "k_subtype": {
                                    "x-optimade-type": "string",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "string",
                                        "null"
                                    ],
                                    "description": "Klassengleiche subtype when applicable; follows the cell-dependent convention defined in `/defs/v0.1/properties/transformations/k_subtype`.",
                                    "enum": [
                                        "loss_of_centering_translation",
                                        "enlarged_unit_cell",
                                        null
                                    ]
                                },
                                "conjugacy_class": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "1-based ordinal of the conjugacy class, under the parent group G, of the maximal subgroups represented by this subgroup transform within its relation (G, H, `index`), where H is the space-group type of the subgroup.\n\n**Requirements/Conventions**:\n\n- Two subgroups of G are in the same class exactly when one is the image of the other under an operation of G, lattice translations included.\n  Subgroups related only by an element of the affine normalizer of G that is not in G are in different classes: for a structure with a given cell they are different symmetry reductions, in general with different Wyckoff splittings.\n- Every maximal subgroup of G of type H and the given index is obtained by conjugating the subgroup of exactly one record with an operation of G.\n- The classes of one relation are numbered 1, 2, ..., `n_subgroup_conjugacy_classes` of the corresponding `maximal_subgroup_relations` record, without gaps, and the transforms of one target are ordered by (`index`, `conjugacy_class`).\n- Class 1 is the representative whose transformation agrees with the International Tables subgroup listing where there is one; the further classes follow in a deterministic order without further meaning.\n- In `baernighausen` the field is present on every record, and a Hall-setting record keeps the ordinal of the standard-setting record it is transported from.\n  In `backward_lift_criteria` it identifies, together with the parent IT number, `target_it_number` and `index`, the `baernighausen` record whose splitting the criteria refer to; the first three alone do not identify a record.\n- It MUST be omitted on transforms that are not maximal-subgroup embeddings of a B\u00e4rnighausen table.\n\nExample: Pnma (No. 62) has two classes of index-2 subgroups of type P2\u2081/c (P2\u2081/n11 and P112\u2081/a), with `conjugacy_class` 1 and 2.",
                                    "examples": [
                                        1,
                                        2
                                    ]
                                },
                                "n_conjugate_subgroups": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "Number of subgroups in the conjugacy class, under the parent group G, of the subgroup described by this transform.\n\n**Requirements/Conventions**:\n\n- It is the number of distinct subgroups obtained by conjugating the listed subgroup with the operations of G, lattice translations included, i.e. the index of the normalizer of the subgroup in G; it is 1 exactly when the subgroup is normal in G.\n- It is present together with `conjugacy_class` and MUST be omitted where that field is.\n\nExamples: 1 for P-1 (No. 2) to P1 (index 2); 3 for each of the three classes of index-3 subgroups of Pnma of the same type (cell tripled along one axis).",
                                    "examples": [
                                        1,
                                        3
                                    ]
                                },
                                "is_maximal": {
                                    "x-optimade-type": "boolean",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "boolean",
                                        "null"
                                    ],
                                    "description": "Whether the subgroup H described by an isomorphic-subgroup transform is a maximal subgroup of the parent G: H is a proper subgroup and no subgroup lies strictly between H and G.\n\n**Requirements/Conventions**:\n\n- It is present on every record of `isomorphic_subgroups` and MUST be omitted elsewhere.\n- An isomorphic subgroup has the full point group of G, so H is maximal exactly when no lattice that is invariant under the point group lies strictly between the translation lattices of H and G; the value is decided by that criterion, not by the index.\n- Subgroups of index 2, 3, 5 and 7 are always maximal, those of index 6 and 8 never, and those of index 4 and 9 in some cases only.\n- The index-1 record describes G itself and has the value false.\n\nExample: in P4 (No. 75) the index-9 subgroup with a' = 3a, b' = 3b is maximal (true), while the one with c' = 9c is not (false).",
                                    "examples": [
                                        true,
                                        false
                                    ]
                                },
                                "coset_id": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "Identifier of the affine-normalizer coset that a normalizer coset record represents.\n\nThe cosets are those of the affine normalizer of the space group G modulo G and the continuous normalizer translations.\nTwo records of one setting have the same `coset_id` exactly when they differ by an operation of G combined with a continuous normalizer translation, i.e. when they represent the same coset.\n\n**Requirements/Conventions**:\n\n- It is the zero-based ordinal of the coset among the distinct cosets of the bounded unimodular-integer list (`affine_normalizer_cosets`, or `symops` of `affine_normalizer`), from 0 to `n_distinct_cosets` - 1.\n  The cosets are numbered in the order of the `xyz` of their first record in the reference setting in which the search is done (`search_hall_entry`).\n- The signed-permutation list (`orthogonal_affine_normalizer_cosets`, or `symops` of `orthogonal_affine_normalizer`) uses the same identifiers for the same cosets and need not contain every identifier.\n- Every setting of a space-group type lists the conjugates of the reference-setting records record by record, so a coset has the same identifier in every setting of the type.\n- It is not a list position: a coset is listed once per metric witness (see `compatible_systems`), all its records carry its identifier, and both lists are ordered by `coset_id`.\n  Consumers MUST select or group records by the value of `coset_id`.\n  To use one operation per coset, take the first record of each `coset_id`; to filter on a target metric family, take per `coset_id` the first record whose `compatible_systems` lists it.\n- It is present on every affine-normalizer coset record and MUST be omitted elsewhere.\n\nExample: P4 (No. 75) lists 11 records for 7 cosets, with the identifiers 0, 1, 1, 2, 3, 3, 4, 5, 5, 6, 6.",
                                    "examples": [
                                        0,
                                        6
                                    ]
                                },
                                "compatible_systems": {
                                    "x-optimade-type": "list",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "array",
                                        "null"
                                    ],
                                    "description": "Crystal metric families, named by reference-setting crystal system, whose metric tensors are all preserved by the linear part of this record.\nEach family is the full linear space of metric tensors of that crystal system in the reference setting (including unconstrained cross terms), transported to the basis of the actual setting.\nMonoclinic reference metrics use unique axis b; trigonal and hexagonal reference metrics both use hexagonal axes with a = b and gamma = 120 degrees.\nThese labels describe the tested metric families, not a reassignment of the space group's crystal system or the accidental metric symmetry of a particular specimen.\nThe list is exactly the set of families preserved by the stored matrix, in the order triclinic to cubic.\nOther elements of the same affine-normalizer coset have other linear parts and can preserve other families; a coset is therefore listed with further records (same `coset_id`) until every family preserved by some element of the coset is listed by a record whose own matrix preserves it.\nThe first record of a coset is the element preserving the most families, and a further record is added only for a family that no earlier record of the coset lists.",
                                    "items": {
                                        "x-optimade-type": "string",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "string"
                                        ],
                                        "description": "One compatible crystal-system label.",
                                        "enum": [
                                            "triclinic",
                                            "monoclinic",
                                            "orthorhombic",
                                            "tetragonal",
                                            "trigonal",
                                            "hexagonal",
                                            "cubic"
                                        ]
                                    }
                                },
                                "operation_kind": {
                                    "x-optimade-type": "string",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "string"
                                    ],
                                    "description": "Categorical label for normalizer-type representatives.",
                                    "enum": [
                                        "euclidean",
                                        "orthogonal_affine",
                                        "affine"
                                    ]
                                },
                                "wyckoff_splitting": {
                                    "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/wyckoff_splitting",
                                    "title": "Wyckoff splitting",
                                    "x-optimade-type": "list",
                                    "x-optimade-definition": {
                                        "kind": "property",
                                        "version": "0.2.0",
                                        "format": "1.3",
                                        "name": "wyckoff_splitting",
                                        "label": "wyckoff_splitting_transformations"
                                    },
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "array",
                                        "null"
                                    ],
                                    "description": "Wyckoff-position splitting data associated with a subgroup or same-space-group transform.\n\nEach list item gives the split of one parent Wyckoff position.\nThe parent Wyckoff letter is stored in the `parent` field rather than as a JSON dictionary key.\n\n**Requirements/Conventions**:\n\n- It MUST be a list of dictionaries.\n- Each dictionary MUST contain `parent`, the Wyckoff letter in the parent setting.\n- Each dictionary MUST contain `splits`, an ordered list of subgroup Wyckoff-position assignments, each carrying its target representative expression and exact affine map.\n\nFor an embedding `x_G = P*x_H + p`, the split records partition the parent orbit, expressed in the subgroup cell, into distinct subgroup orbits.\nFor each piece let `A` be the first three columns of `affine` and `b` its last column.\nThen `q_H = A*q_G + b`, where `q_G` is a fractional coordinate on the parent's published `first_orbit` branch and `q_H` is on the child's published representative branch.\nThe input is the actual parent representative coordinate, not its free-parameter vector; first evaluate the parent's `orbit[0]` map when starting from parameters.\nThe piece's `xyz` names the child representative branch and MUST equal that child's `first_orbit`; it is not a rendering of the piece's `affine` map on parent coordinates.\nRepeated child letters are meaningful: they identify different child orbits with the same Wyckoff type and MUST NOT be deduplicated by letter.\nFor generic parent parameters, expanding all split pieces under the subgroup gives disjoint orbits whose union is the transformed parent orbit in the subgroup cell.\nTheir multiplicities sum to `abs(det(P)) * parent_multiplicity`; this factor accounts for the cells and is not generally the full subgroup index.\nKeep the exact affine offsets when evaluating the maps; wrapping parent coordinates before applying a non-unimodular map can select a different child orbit.",
                                    "items": {
                                        "x-optimade-type": "dictionary",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "object"
                                        ],
                                        "description": "Splitting data for one parent Wyckoff position.",
                                        "required": [
                                            "parent",
                                            "splits"
                                        ],
                                        "properties": {
                                            "parent": {
                                                "x-optimade-type": "string",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "string"
                                                ],
                                                "description": "Parent Wyckoff letter."
                                            },
                                            "splits": {
                                                "x-optimade-type": "list",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "array"
                                                ],
                                                "description": "Ordered split records for this parent Wyckoff letter.",
                                                "items": {
                                                    "x-optimade-type": "dictionary",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "object"
                                                    ],
                                                    "description": "One Wyckoff split record.",
                                                    "required": [
                                                        "letter",
                                                        "xyz",
                                                        "affine"
                                                    ],
                                                    "properties": {
                                                        "letter": {
                                                            "x-optimade-type": "string",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "string"
                                                            ],
                                                            "description": "Subgroup Wyckoff letter assigned by this split branch."
                                                        },
                                                        "xyz": {
                                                            "x-optimade-type": "string",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "string"
                                                            ],
                                                            "description": "Coordinate expression for the split branch."
                                                        },
                                                        "affine": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "x-optimade-dimensions": {
                                                                "names": [
                                                                    "dim_lattice",
                                                                    "_httk_dim_affine"
                                                                ],
                                                                "sizes": [
                                                                    3,
                                                                    4
                                                                ]
                                                            },
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "Exact affine representation for the split branch as a 3 by 4 augmented matrix.\nEach row holds the three linear coefficients followed by the translation component, all as exact fraction strings.",
                                                            "items": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "x-optimade-dimensions": {
                                                                    "names": [
                                                                        "_httk_dim_affine"
                                                                    ],
                                                                    "sizes": [
                                                                        4
                                                                    ]
                                                                },
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "One row of the augmented affine matrix.",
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
                                                        }
                                                    }
                                                }
                                            }
                                        }
                                    },
                                    "examples": [
                                        [
                                            {
                                                "parent": "a",
                                                "splits": [
                                                    {
                                                        "letter": "a",
                                                        "xyz": "x,y,z",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "1",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "1/2",
                                                                "0"
                                                            ]
                                                        ]
                                                    },
                                                    {
                                                        "letter": "a",
                                                        "xyz": "x,y,z",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "1",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "1/2",
                                                                "1/2"
                                                            ]
                                                        ]
                                                    }
                                                ]
                                            }
                                        ]
                                    ]
                                },
                                "criteria": {
                                    "x-optimade-type": "list",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "array",
                                        "null"
                                    ],
                                    "description": "Backward-lift constraints for each parent Wyckoff position under this particular subgroup embedding.\nFor a fixed parent entry, every constraint MUST hold on the assigned subgroup representative coordinates modulo integer cell translations.\nThese are geometric coordinate conditions, conditional on the specified split roles and their Wyckoff branches; chemical species, occupancies, and matching an entire structure require separate checks.\nAn empty `constraints` list means no additional equations beyond the selected subgroup branches; it does not mean that no split roles are needed.\nThe constraints of one parent are a minimal basis in a canonical form, and the rows are equations on particular branch representatives rather than on arbitrary representatives of the subgroup orbits; the basis, the canonical form and the procedure for evaluating the rows are specified in `/defs/v0.1/properties/transformations/backward_lift_criteria`.\nThe first two examples are the `baernighausen` and `backward_lift_criteria` records of the generated I4/mmm (139) to P4/mmm (123) index-2 embedding (class 1, parents `a` and `n` shown): parent `a` splits into `a` and `d` with no equations, and parent `n` splits into `s` and `t` with the two rows `q_s.z - q_t.z = 1/2` and `q_s.y - q_t.x = 1/2` (mod 1).",
                                    "items": {
                                        "x-optimade-type": "dictionary",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "object"
                                        ],
                                        "description": "Backward-lift constraints for one parent Wyckoff position.",
                                        "required": [
                                            "parent",
                                            "constraints"
                                        ],
                                        "properties": {
                                            "parent": {
                                                "x-optimade-type": "string",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "string"
                                                ],
                                                "description": "Parent Wyckoff letter."
                                            },
                                            "constraints": {
                                                "x-optimade-type": "list",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "array"
                                                ],
                                                "description": "Constraint records for this parent Wyckoff letter.",
                                                "items": {
                                                    "x-optimade-type": "dictionary",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "object"
                                                    ],
                                                    "description": "One modular equation `sum_i dot(coeffs[i][0], q_i) = target[0] (mod 1)`.\nHere `q_i` is the three-component fractional coordinate on the published subgroup representative branch selected by `roles[i]`, not a local parameter vector or an arbitrary symmetry-equivalent site.\nThe current generator emits one scalar equation per record: `target` has length one, `coeffs` has one item per role, and each item contains one three-component row.\nThe coefficient entries are integer-valued exact strings, which makes the equation invariant under independent integer translations of the role coordinates.",
                                                    "properties": {
                                                        "roles": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "Wyckoff-position role references entering the constraint.",
                                                            "items": {
                                                                "x-optimade-type": "dictionary",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "object"
                                                                ],
                                                                "description": "One role reference.",
                                                                "required": [
                                                                    "letter",
                                                                    "index"
                                                                ],
                                                                "properties": {
                                                                    "letter": {
                                                                        "x-optimade-type": "string",
                                                                        "x-optimade-unit": "inapplicable",
                                                                        "type": [
                                                                            "string"
                                                                        ],
                                                                        "description": "Wyckoff letter for the referenced role."
                                                                    },
                                                                    "index": {
                                                                        "x-optimade-type": "integer",
                                                                        "x-optimade-unit": "inapplicable",
                                                                        "type": [
                                                                            "integer"
                                                                        ],
                                                                        "description": "Zero-based occurrence index among split pieces having this same letter in the corresponding parent's ordered `splits` list, not an index into all pieces or into the overall Wyckoff table."
                                                                    }
                                                                }
                                                            }
                                                        },
                                                        "coeffs": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "Exact integer-valued coefficient rows, in the same order as `roles`.",
                                                            "items": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "Coefficients associated with one role.",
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
                                                                    "description": "One exact coefficient vector.",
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
                                                            }
                                                        },
                                                        "target": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "One-element list containing the exact right-hand side modulo one, normalized to the interval [0,1).",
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
                                                    }
                                                }
                                            }
                                        }
                                    }
                                }
                            },
                            "examples": [
                                {
                                    "index": 2,
                                    "subgroup_type": "k",
                                    "k_subtype": "loss_of_centering_translation",
                                    "conjugacy_class": 1,
                                    "n_conjugate_subgroups": 1,
                                    "wyckoff_splitting": [
                                        {
                                            "parent": "a",
                                            "splits": [
                                                {
                                                    "letter": "a",
                                                    "xyz": "0,0,0",
                                                    "affine": [
                                                        [
                                                            "1",
                                                            "0",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "1",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "1",
                                                            "0"
                                                        ]
                                                    ]
                                                },
                                                {
                                                    "letter": "d",
                                                    "xyz": "1/2,1/2,1/2",
                                                    "affine": [
                                                        [
                                                            "1",
                                                            "0",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "0",
                                                            "1",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "1",
                                                            "1/2"
                                                        ]
                                                    ]
                                                }
                                            ]
                                        },
                                        {
                                            "parent": "n",
                                            "splits": [
                                                {
                                                    "letter": "s",
                                                    "xyz": "0,-x,-z",
                                                    "affine": [
                                                        [
                                                            "1",
                                                            "0",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "-1",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "-1",
                                                            "0"
                                                        ]
                                                    ]
                                                },
                                                {
                                                    "letter": "t",
                                                    "xyz": "x,1/2,z",
                                                    "affine": [
                                                        [
                                                            "0",
                                                            "-1",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "-1",
                                                            "0",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "-1",
                                                            "1/2"
                                                        ]
                                                    ]
                                                }
                                            ]
                                        }
                                    ],
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "1",
                                                "0",
                                                "0"
                                            ],
                                            [
                                                "0",
                                                "1",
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
                                        ]
                                    }
                                },
                                {
                                    "index": 2,
                                    "conjugacy_class": 1,
                                    "criteria": [
                                        {
                                            "parent": "a",
                                            "constraints": []
                                        },
                                        {
                                            "parent": "n",
                                            "constraints": [
                                                {
                                                    "roles": [
                                                        {
                                                            "letter": "s",
                                                            "index": 0
                                                        },
                                                        {
                                                            "letter": "t",
                                                            "index": 0
                                                        }
                                                    ],
                                                    "coeffs": [
                                                        [
                                                            [
                                                                "0",
                                                                "0",
                                                                "1"
                                                            ]
                                                        ],
                                                        [
                                                            [
                                                                "0",
                                                                "0",
                                                                "-1"
                                                            ]
                                                        ]
                                                    ],
                                                    "target": [
                                                        "1/2"
                                                    ]
                                                },
                                                {
                                                    "roles": [
                                                        {
                                                            "letter": "s",
                                                            "index": 0
                                                        },
                                                        {
                                                            "letter": "t",
                                                            "index": 0
                                                        }
                                                    ],
                                                    "coeffs": [
                                                        [
                                                            [
                                                                "0",
                                                                "1",
                                                                "0"
                                                            ]
                                                        ],
                                                        [
                                                            [
                                                                "-1",
                                                                "0",
                                                                "0"
                                                            ]
                                                        ]
                                                    ],
                                                    "target": [
                                                        "1/2"
                                                    ]
                                                }
                                            ]
                                        }
                                    ],
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "1",
                                                "0",
                                                "0"
                                            ],
                                            [
                                                "0",
                                                "1",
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
                                        ]
                                    }
                                },
                                {
                                    "index": 2,
                                    "is_maximal": true,
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "1",
                                                "-1",
                                                "0"
                                            ],
                                            [
                                                "1",
                                                "1",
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
                                        ]
                                    }
                                },
                                {
                                    "coset_id": 6,
                                    "affine_transformation": {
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
                                                "-1"
                                            ]
                                        ],
                                        "vector": [
                                            "0",
                                            "0",
                                            "0"
                                        ],
                                        "xyz": "-x,-y,-z",
                                        "det": -1,
                                        "is_orthogonal": true
                                    },
                                    "compatible_systems": [
                                        "triclinic",
                                        "monoclinic",
                                        "orthorhombic",
                                        "tetragonal",
                                        "trigonal",
                                        "hexagonal",
                                        "cubic"
                                    ],
                                    "operation_kind": "affine"
                                }
                            ]
                        }
                    }
                },
                "examples": [
                    {
                        "normalizer_kind": "orthogonal_affine",
                        "representation": "orthogonal_coset_representatives",
                        "candidate_set": "signed_permutation_matrices",
                        "n_symops": 1,
                        "n_distinct_cosets": 1,
                        "n_linear_parts": 1,
                        "n_raw_candidates": 96,
                        "n_coset_representatives": 1,
                        "n_coset_representatives_before_metric_filter": 1,
                        "search_hall_entry": "-p_4_2_3",
                        "metric_filter": "Listed representatives preserve at least one of the seven reference metric families in reference-setting axes (see compatible_systems); cosets without such an operation are omitted. A coset is listed once for each representative needed to advertise every family that one of its elements preserves (records sharing a coset_id).",
                        "bounds": {
                            "det_abs": 1,
                            "max_abs_linear_entry": 1
                        },
                        "symops": [
                            {
                                "coset_id": 0,
                                "compatible_systems": [
                                    "triclinic",
                                    "monoclinic",
                                    "orthorhombic",
                                    "tetragonal",
                                    "trigonal",
                                    "hexagonal",
                                    "cubic"
                                ],
                                "affine_transformation": {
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
                                            "-1"
                                        ]
                                    ],
                                    "vector": [
                                        "1/2",
                                        "1/2",
                                        "1/2"
                                    ],
                                    "xyz": "-x+1/2,-y+1/2,-z+1/2",
                                    "det": -1,
                                    "is_orthogonal": true
                                },
                                "operation_kind": "orthogonal_affine"
                            }
                        ]
                    }
                ]
            },
            "affine_normalizer": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/affine_normalizer",
                "title": "Affine normalizer",
                "x-optimade-type": "dictionary",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "affine_normalizer",
                    "label": "affine_normalizer_transformations"
                },
                "x-optimade-unit": "inapplicable",
                "type": [
                    "object",
                    "null"
                ],
                "description": "Affine normalizer coset representatives for one crystallographic space-group setting.\n\nThe representatives are listed modulo the space group G and the continuous normalizer translations, so each listed operation represents an equivalence class of affine normalizer operations rather than every operation in that class.\nA coset can be listed with more than one representative (metric witnesses, see `compatible_systems`); the records of one coset share its `coset_id`.\nThis property contains representatives generated from bounded unimodular integer linear parts. It is a finite bounded representative table, not a complete infinite affine normalizer.\n\nThe `candidate_set` field belongs in this property because the listed representatives are produced from a deliberately restricted finite candidate set.\nFor this property `candidate_set` is `bounded_unimodular_integer_matrices`, meaning unimodular 3 by 3 integer matrices satisfying the recorded `bounds`.\nThe plural field `candidate_sets` is not part of the emitted data and MUST NOT be used here.\n\nThis property is one of three related normalizer tables for a setting:\n`euclidean_normalizer` holds the finite Euclidean normalizer operations obtained from cctbx,\n`orthogonal_affine_normalizer` holds the older bounded table restricted to signed-permutation linear parts,\nand this property holds the bounded table generated from unimodular integer linear parts, whose linear candidate set contains the signed-permutation set.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary with the following keys:\n\n    - **normalizer\\_kind**: REQUIRED; String.\n      Kind label for this normalizer contribution.\n\n    - **representation**: REQUIRED; String.\n      Representation label for the listed data.\n\n    - **candidate\\_set**: REQUIRED; String.\n      Name of the finite linear candidate set used for generation.\n\n    - **n\\_symops**: REQUIRED; Integer.\n      Number of listed coset records after metric-compatibility filtering.\n      It MUST equal the length of `symops`.\n      It counts records, not cosets: a coset is listed once per metric witness.\n\n    - **n\\_distinct\\_cosets**: REQUIRED; Integer.\n      Number of cosets listed in `symops`.\n      It MUST equal the number of distinct `coset_id` values in `symops` and is at most `n_symops`.\n\n    - **n\\_linear\\_parts**: REQUIRED; Integer.\n      Number of distinct exact linear matrix parts represented in `symops`.\n      This count ignores translation differences and can be smaller than `n_symops`.\n\n    - **n\\_raw\\_candidates**: REQUIRED; Integer.\n      Number of accepted affine normalizer candidates generated before quotienting by the space group and metric filtering; the candidate list itself is not stored.\n\n    - **n\\_unique\\_candidates**: OPTIONAL; Integer.\n      Legacy count of unique affine candidates before quotienting by the space group.\n      The current canonical-coset composition does not emit this field; it is retained to describe older records.\n\n    - **n\\_coset\\_representatives**: REQUIRED; Integer.\n      Number of non-trivial cosets found by the bounded search before metric-compatibility filtering, one representative each.\n      It MUST equal `n_coset_representatives_before_metric_filter`, the explicit name under which the same number is repeated.\n\n    - **n\\_coset\\_representatives\\_before\\_metric\\_filter**: REQUIRED; Integer.\n      The same number as `n_coset_representatives`.\n\n    - **search\\_hall\\_entry**: REQUIRED; String.\n      Hall entry of the reference setting of the space-group type in which the search was done.\n\n    - **metric\\_filter**: REQUIRED; String.\n      Human-readable statement of the metric-compatibility filter applied to the listed cosets.\n\n    - **bounds**: REQUIRED; Dictionary.\n      Simple numerical bounds defining the bounded unimodular integer candidate matrices, together with the basis (`basis`) in which they apply.\n\n    - **symops**: REQUIRED; List of dictionaries.\n      Listed affine normalizer coset representatives.\n      Each item follows `/defs/v0.1/properties/symmetry/basis_transform`.\n      Each item MUST carry `compatible_systems`, the list of reference-setting metric families (transported to the actual setting's basis) whose every metric tensor is preserved by the representative's linear part.\n\nFor the infinite space group G, an affine map A normalizes G when `A*G*A^-1 = G`, including its full translation lattice.\nRepresentatives differing by multiplication by an element of G, combined with a continuous normalizer translation, describe the same coset; a pure rotation is therefore not listed for a polar group whose own screw or glide operation has the same linear part.\nThe search is done once per space-group type, in the reference setting named by `search_hall_entry`; the records of any other setting are the conjugates of the reference-setting records through the published setting transform (`hall_to_it_std_transform`), record by record, so all settings of a type have the same cosets, counts, `coset_id` values and annotations.\nThe identity coset G itself is omitted, but a nonzero pure translation can represent a nontrivial coset and MUST NOT be discarded just because its matrix is identity.\nContinuous origin shifts are represented separately by `continuous_normalizer`; this finite list is not all of `N_A(G)/G`.\nOnly cosets containing an operation that preserves at least one of the seven reference metric families (triclinic to cubic, in reference-setting axes) are listed, which is exactly the cosets with a linear part in the cubic or hexagonal holohedry of the reference axes.\nFor orthorhombic and higher symmetry this is the complete affine normalizer modulo G and the continuous translations; for triclinic and monoclinic groups the affine normalizer is infinite and the other cosets are omitted (`n_coset_representatives_before_metric_filter` counts the cosets found before the filter).\nThe `compatible_systems` list of a record is exactly the set of reference-setting families preserved by its own linear part after transport to the recorded Hall basis.\nA coset is listed with as many records as are needed for every family preserved by some element of the coset to appear in the `compatible_systems` of a record that preserves it; the first record of a coset preserves the most families.\nThe linear part of a record need not preserve the actual setting's general metric; that distinction is recorded by `affine_transformation.is_orthogonal`, which is the same for every record of a coset.\nThe signed-permutation candidate set is contained in the bounded integer candidate set, but independently chosen coset representatives need not appear as identical affine matrices and vectors in both lists.\n\nThe example is the nontrivial half-cell origin-shift coset for Pm-3m (No. 221); multiplication by inversion in the space group explains the displayed linear part `-I`.",
                "properties": {
                    "normalizer_kind": {
                        "x-optimade-type": "string",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Kind label for this normalizer contribution.",
                        "enum": [
                            "affine",
                            null
                        ]
                    },
                    "representation": {
                        "x-optimade-type": "string",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Representation label for the listed normalizer data.",
                        "enum": [
                            "coset_representatives",
                            null
                        ]
                    },
                    "candidate_set": {
                        "x-optimade-type": "string",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Name of the finite linear candidate set used for generation.",
                        "enum": [
                            "bounded_unimodular_integer_matrices",
                            null
                        ]
                    },
                    "n_symops": {
                        "$id": "https://schemas.httk.org/defs/v0.1/properties/spacegroups/n_symops",
                        "title": "Number of symops",
                        "x-optimade-type": "integer",
                        "x-optimade-definition": {
                            "kind": "property",
                            "version": "0.1.0",
                            "format": "1.3",
                            "name": "n_symops",
                            "label": "n_symops_spacegroups"
                        },
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Number of symmetry operations in the finite operation list of the generated entry.\n\nWhen the entry contains a `symops` list, this value MUST equal its length.",
                        "x-optimade-unit": "inapplicable",
                        "examples": [
                            1,
                            2
                        ]
                    },
                    "n_distinct_cosets": {
                        "x-optimade-type": "integer",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Number of cosets listed in `symops`: the number of distinct `coset_id` values among its records.\nIt is at most `n_symops`, which counts the records, and smaller wherever a coset is listed with several metric witnesses."
                    },
                    "n_linear_parts": {
                        "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/n_linear_parts",
                        "title": "Number of linear parts",
                        "x-optimade-type": "integer",
                        "x-optimade-definition": {
                            "kind": "property",
                            "version": "0.1.0",
                            "format": "1.3",
                            "name": "n_linear_parts",
                            "label": "n_linear_parts_transformations"
                        },
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Number of distinct linear matrix parts represented in a normalizer or transform table.\n\nDistinctness is determined by exact element-wise comparison of the 3 by 3 matrix parts of the listed operations.\n\nThis value MUST equal the number of distinct `affine_transformation.matrix` values in the containing `symops` list when that list is present; translation differences do not increase it.",
                        "x-optimade-unit": "inapplicable",
                        "examples": [
                            2,
                            4
                        ]
                    },
                    "n_raw_candidates": {
                        "x-optimade-type": "integer",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Number of accepted affine normalizer candidates generated before quotienting by the space group and metric filtering; the candidate list itself is not stored."
                    },
                    "n_unique_candidates": {
                        "x-optimade-type": "integer",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Legacy count of unique affine candidates before quotienting by the space group; omitted by the current generator."
                    },
                    "n_coset_representatives": {
                        "x-optimade-type": "integer",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Number of non-trivial cosets (modulo the space group and the continuous normalizer translations) found by the bounded search before metric-compatibility filtering, one representative each.\nIt equals `n_coset_representatives_before_metric_filter`, which repeats the same number under an explicit name; it is not the length of `symops`, which counts listed records after the filter."
                    },
                    "n_coset_representatives_before_metric_filter": {
                        "x-optimade-type": "integer",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "integer",
                            "null"
                        ],
                        "description": "Number of non-trivial cosets (modulo the space group and the continuous normalizer translations) found by the bounded search before metric-compatibility filtering, one representative each.\n\n**Requirements/Conventions**:\n\n- It MUST equal `n_coset_representatives`, of which it is the explicit name, and the `n_coset_representatives_before_metric_filter` of the corresponding search in `affine_normalizer_coset_data` (`candidate_sets`).\n- It is at least `n_distinct_cosets`; it is larger only where the metric filter removed cosets, which happens only for triclinic and monoclinic groups.\n- It counts cosets of the search in the reference setting (`search_hall_entry`) and is the same for every setting of the space-group type."
                    },
                    "search_hall_entry": {
                        "x-optimade-type": "string",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Hall entry of the reference setting of the space-group type in which the coset search was done.\n\n**Requirements/Conventions**:\n\n- It is the IT-standard Hall setting of the type, i.e. `to_hall_entry` of the setting's `hall_to_it_std_transform`, and is the same for every setting of the type.\n- The records of a setting other than this one are not searched independently: they are the conjugates of the reference-setting records through the published setting transform, record by record.\n  \"Reference-setting axes\" in `compatible_systems` and `bounds` means the axes reached through that transform.",
                        "examples": [
                            "p_4",
                            "-p_2ybc"
                        ]
                    },
                    "metric_filter": {
                        "x-optimade-type": "string",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "string",
                            "null"
                        ],
                        "description": "Human-readable statement of the metric-compatibility filter applied to the listed cosets and of how many records a coset gets.\nIt is informational: the filter is the one specified in the description of this property and of `compatible_systems`.\nThe current generator writes one fixed text for every record, given as the example.",
                        "examples": [
                            "Listed representatives preserve at least one of the seven reference metric families in reference-setting axes (see compatible_systems); cosets without such an operation are omitted. A coset is listed once for each representative needed to advertise every family that one of its elements preserves (records sharing a coset_id)."
                        ]
                    },
                    "bounds": {
                        "x-optimade-type": "dictionary",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "object",
                            "null"
                        ],
                        "description": "Simple numerical bounds defining the bounded unimodular integer candidate matrices.",
                        "properties": {
                            "det_abs": {
                                "x-optimade-type": "integer",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "integer",
                                    "null"
                                ],
                                "description": "Required absolute determinant of every candidate matrix."
                            },
                            "max_abs_linear_entry": {
                                "x-optimade-type": "integer",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "integer",
                                    "null"
                                ],
                                "description": "Maximum absolute entry value allowed in candidate matrices."
                            },
                            "basis": {
                                "x-optimade-type": "string",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "string",
                                    "null"
                                ],
                                "description": "Basis in which the bounds apply.\nThe value `reference_setting` means the axes of the reference setting named by `search_hall_entry`, in which the search was done; in a non-reference setting the stored linear parts are conjugates of the bounded matrices and need not satisfy the bounds themselves.\nThe current generator always writes `reference_setting`.",
                                "enum": [
                                    "reference_setting",
                                    null
                                ]
                            }
                        }
                    },
                    "symops": {
                        "x-optimade-type": "list",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "array",
                            "null"
                        ],
                        "description": "Listed affine normalizer coset representatives.",
                        "items": {
                            "$id": "https://schemas.httk.org/defs/v0.1/properties/symmetry/basis_transform",
                            "title": "Basis transformation",
                            "x-optimade-type": "dictionary",
                            "x-optimade-definition": {
                                "kind": "property",
                                "version": "0.1.0",
                                "format": "1.3",
                                "name": "basis_transform",
                                "label": "basis_transform_symmetry"
                            },
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "object",
                                "null"
                            ],
                            "description": "One crystallographic transform between coordinate descriptions, settings, cells, or related group embeddings.\n\nThe affine map itself is stored in the embedded `affine_transformation` field.\nThe parent property defines the source and target coordinate systems and the precise role of the transform.\nFor a subgroup embedding the convention is `x_G = P*x_H + p`, where `P = affine_transformation.matrix` and `p = affine_transformation.vector`.\nThe columns of `P` are the subgroup cell vectors expressed in the parent fractional basis, and `p` is the subgroup origin expressed in that basis.\nThus conversion of parent coordinates to subgroup coordinates uses `x_H = P^-1*(x_G-p)`, not the forward affine map.\nUseful, for example, for representing setting changes, subgroup embeddings, isomorphic subgroup transforms, normalizer representatives, and same-space-group affine images.\nThis property is not limited to symmetry operations within one fixed setting; the matrix may be non-orthogonal or have determinant different from one when the transform changes cell or basis.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary with the following keys:\n\n    - **affine\\_transformation**: REQUIRED; Dictionary.\n      Exact affine map for the transform, using exact rational matrix and vector entries.\n      The coordinate convention and source/target interpretation are supplied by the parent property.\n\n    - **index**: OPTIONAL; Integer or null.\n      Index metadata whose interpretation is defined by the parent property.\n      Common uses include the subgroup index for subgroup embeddings, the cell index for isomorphic subgroup transforms, or an ordinal representative index in a finite transform table.\n\n    - **subgroup\\_type**: OPTIONAL; String.\n      Translation/point-symmetry classification when supplied for a subgroup embedding.\n      The value MUST be `t` for a translationengleiche subgroup or `k` for a klassengleiche subgroup.\n      It MUST be omitted for identity embeddings and general subgroups that lose both translations and point symmetry, and for transforms that are not subgroup embeddings.\n      Presence of `t` or `k` alone does not certify maximality; the containing relation table supplies that information.\n\n    - **k\\_subtype**: OPTIONAL; String or null.\n      Klassengleiche subtype when the transform describes a klassengleiche subgroup relation.\n      The value MUST be `loss_of_centering_translation` or `enlarged_unit_cell` for klassengleiche relations and null or omitted otherwise.\n\n    - **conjugacy\\_class**: OPTIONAL; Integer.\n      1-based ordinal of the conjugacy class, under the parent group, of the maximal subgroups that the transform represents within its relation (parent, subgroup type, `index`).\n      Present on B\u00e4rnighausen subgroup transforms and on backward-lift transforms, where it joins the criteria to the B\u00e4rnighausen record they belong to.\n\n    - **n\\_conjugate\\_subgroups**: OPTIONAL; Integer.\n      Number of subgroups in the conjugacy class identified by `conjugacy_class`.\n\n    - **is\\_maximal**: OPTIONAL; Boolean.\n      Whether the subgroup described by an isomorphic-subgroup transform is a maximal subgroup of the parent.\n\n    - **coset\\_id**: OPTIONAL; Integer.\n      Identifier of the affine-normalizer coset represented by a normalizer coset record; records with the same value represent the same coset.\n\n    - **compatible\\_systems**: OPTIONAL; List of strings.\n      Reference-setting metric families whose every metric tensor is preserved by the linear part of this very record after transport to the actual setting basis.\n      This is used for bounded affine normalizer representatives.\n\n    - **operation\\_kind**: OPTIONAL; String.\n      Categorical label for normalizer-type representatives.\n      The value MUST be `euclidean` for Euclidean normalizer operations, `orthogonal_affine` for the signed-permutation affine normalizer subset, or `affine` for the bounded unimodular affine normalizer table.\n      It MUST be omitted when the transform is a setting transform, subgroup embedding, or other transform for which no normalizer operation class applies.\n\n    - **wyckoff\\_splitting**: OPTIONAL; List.\n      Wyckoff-position splitting metadata induced by the transform when available.\n      The list is grouped by explicit parent Wyckoff letter.\n\n    - **criteria**: OPTIONAL; List.\n      Backward-lift constraint metadata induced by the transform when available.\n      The list is grouped by explicit parent Wyckoff letter.",
                            "properties": {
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
                                },
                                "index": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "Index metadata whose interpretation is supplied by the parent property."
                                },
                                "subgroup_type": {
                                    "x-optimade-type": "string",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "string"
                                    ],
                                    "description": "International Tables subgroup-type label when applicable.",
                                    "enum": [
                                        "t",
                                        "k"
                                    ]
                                },
                                "k_subtype": {
                                    "x-optimade-type": "string",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "string",
                                        "null"
                                    ],
                                    "description": "Klassengleiche subtype when applicable; follows the cell-dependent convention defined in `/defs/v0.1/properties/transformations/k_subtype`.",
                                    "enum": [
                                        "loss_of_centering_translation",
                                        "enlarged_unit_cell",
                                        null
                                    ]
                                },
                                "conjugacy_class": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "1-based ordinal of the conjugacy class, under the parent group G, of the maximal subgroups represented by this subgroup transform within its relation (G, H, `index`), where H is the space-group type of the subgroup.\n\n**Requirements/Conventions**:\n\n- Two subgroups of G are in the same class exactly when one is the image of the other under an operation of G, lattice translations included.\n  Subgroups related only by an element of the affine normalizer of G that is not in G are in different classes: for a structure with a given cell they are different symmetry reductions, in general with different Wyckoff splittings.\n- Every maximal subgroup of G of type H and the given index is obtained by conjugating the subgroup of exactly one record with an operation of G.\n- The classes of one relation are numbered 1, 2, ..., `n_subgroup_conjugacy_classes` of the corresponding `maximal_subgroup_relations` record, without gaps, and the transforms of one target are ordered by (`index`, `conjugacy_class`).\n- Class 1 is the representative whose transformation agrees with the International Tables subgroup listing where there is one; the further classes follow in a deterministic order without further meaning.\n- In `baernighausen` the field is present on every record, and a Hall-setting record keeps the ordinal of the standard-setting record it is transported from.\n  In `backward_lift_criteria` it identifies, together with the parent IT number, `target_it_number` and `index`, the `baernighausen` record whose splitting the criteria refer to; the first three alone do not identify a record.\n- It MUST be omitted on transforms that are not maximal-subgroup embeddings of a B\u00e4rnighausen table.\n\nExample: Pnma (No. 62) has two classes of index-2 subgroups of type P2\u2081/c (P2\u2081/n11 and P112\u2081/a), with `conjugacy_class` 1 and 2.",
                                    "examples": [
                                        1,
                                        2
                                    ]
                                },
                                "n_conjugate_subgroups": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "Number of subgroups in the conjugacy class, under the parent group G, of the subgroup described by this transform.\n\n**Requirements/Conventions**:\n\n- It is the number of distinct subgroups obtained by conjugating the listed subgroup with the operations of G, lattice translations included, i.e. the index of the normalizer of the subgroup in G; it is 1 exactly when the subgroup is normal in G.\n- It is present together with `conjugacy_class` and MUST be omitted where that field is.\n\nExamples: 1 for P-1 (No. 2) to P1 (index 2); 3 for each of the three classes of index-3 subgroups of Pnma of the same type (cell tripled along one axis).",
                                    "examples": [
                                        1,
                                        3
                                    ]
                                },
                                "is_maximal": {
                                    "x-optimade-type": "boolean",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "boolean",
                                        "null"
                                    ],
                                    "description": "Whether the subgroup H described by an isomorphic-subgroup transform is a maximal subgroup of the parent G: H is a proper subgroup and no subgroup lies strictly between H and G.\n\n**Requirements/Conventions**:\n\n- It is present on every record of `isomorphic_subgroups` and MUST be omitted elsewhere.\n- An isomorphic subgroup has the full point group of G, so H is maximal exactly when no lattice that is invariant under the point group lies strictly between the translation lattices of H and G; the value is decided by that criterion, not by the index.\n- Subgroups of index 2, 3, 5 and 7 are always maximal, those of index 6 and 8 never, and those of index 4 and 9 in some cases only.\n- The index-1 record describes G itself and has the value false.\n\nExample: in P4 (No. 75) the index-9 subgroup with a' = 3a, b' = 3b is maximal (true), while the one with c' = 9c is not (false).",
                                    "examples": [
                                        true,
                                        false
                                    ]
                                },
                                "coset_id": {
                                    "x-optimade-type": "integer",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "integer",
                                        "null"
                                    ],
                                    "description": "Identifier of the affine-normalizer coset that a normalizer coset record represents.\n\nThe cosets are those of the affine normalizer of the space group G modulo G and the continuous normalizer translations.\nTwo records of one setting have the same `coset_id` exactly when they differ by an operation of G combined with a continuous normalizer translation, i.e. when they represent the same coset.\n\n**Requirements/Conventions**:\n\n- It is the zero-based ordinal of the coset among the distinct cosets of the bounded unimodular-integer list (`affine_normalizer_cosets`, or `symops` of `affine_normalizer`), from 0 to `n_distinct_cosets` - 1.\n  The cosets are numbered in the order of the `xyz` of their first record in the reference setting in which the search is done (`search_hall_entry`).\n- The signed-permutation list (`orthogonal_affine_normalizer_cosets`, or `symops` of `orthogonal_affine_normalizer`) uses the same identifiers for the same cosets and need not contain every identifier.\n- Every setting of a space-group type lists the conjugates of the reference-setting records record by record, so a coset has the same identifier in every setting of the type.\n- It is not a list position: a coset is listed once per metric witness (see `compatible_systems`), all its records carry its identifier, and both lists are ordered by `coset_id`.\n  Consumers MUST select or group records by the value of `coset_id`.\n  To use one operation per coset, take the first record of each `coset_id`; to filter on a target metric family, take per `coset_id` the first record whose `compatible_systems` lists it.\n- It is present on every affine-normalizer coset record and MUST be omitted elsewhere.\n\nExample: P4 (No. 75) lists 11 records for 7 cosets, with the identifiers 0, 1, 1, 2, 3, 3, 4, 5, 5, 6, 6.",
                                    "examples": [
                                        0,
                                        6
                                    ]
                                },
                                "compatible_systems": {
                                    "x-optimade-type": "list",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "array",
                                        "null"
                                    ],
                                    "description": "Crystal metric families, named by reference-setting crystal system, whose metric tensors are all preserved by the linear part of this record.\nEach family is the full linear space of metric tensors of that crystal system in the reference setting (including unconstrained cross terms), transported to the basis of the actual setting.\nMonoclinic reference metrics use unique axis b; trigonal and hexagonal reference metrics both use hexagonal axes with a = b and gamma = 120 degrees.\nThese labels describe the tested metric families, not a reassignment of the space group's crystal system or the accidental metric symmetry of a particular specimen.\nThe list is exactly the set of families preserved by the stored matrix, in the order triclinic to cubic.\nOther elements of the same affine-normalizer coset have other linear parts and can preserve other families; a coset is therefore listed with further records (same `coset_id`) until every family preserved by some element of the coset is listed by a record whose own matrix preserves it.\nThe first record of a coset is the element preserving the most families, and a further record is added only for a family that no earlier record of the coset lists.",
                                    "items": {
                                        "x-optimade-type": "string",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "string"
                                        ],
                                        "description": "One compatible crystal-system label.",
                                        "enum": [
                                            "triclinic",
                                            "monoclinic",
                                            "orthorhombic",
                                            "tetragonal",
                                            "trigonal",
                                            "hexagonal",
                                            "cubic"
                                        ]
                                    }
                                },
                                "operation_kind": {
                                    "x-optimade-type": "string",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "string"
                                    ],
                                    "description": "Categorical label for normalizer-type representatives.",
                                    "enum": [
                                        "euclidean",
                                        "orthogonal_affine",
                                        "affine"
                                    ]
                                },
                                "wyckoff_splitting": {
                                    "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/wyckoff_splitting",
                                    "title": "Wyckoff splitting",
                                    "x-optimade-type": "list",
                                    "x-optimade-definition": {
                                        "kind": "property",
                                        "version": "0.2.0",
                                        "format": "1.3",
                                        "name": "wyckoff_splitting",
                                        "label": "wyckoff_splitting_transformations"
                                    },
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "array",
                                        "null"
                                    ],
                                    "description": "Wyckoff-position splitting data associated with a subgroup or same-space-group transform.\n\nEach list item gives the split of one parent Wyckoff position.\nThe parent Wyckoff letter is stored in the `parent` field rather than as a JSON dictionary key.\n\n**Requirements/Conventions**:\n\n- It MUST be a list of dictionaries.\n- Each dictionary MUST contain `parent`, the Wyckoff letter in the parent setting.\n- Each dictionary MUST contain `splits`, an ordered list of subgroup Wyckoff-position assignments, each carrying its target representative expression and exact affine map.\n\nFor an embedding `x_G = P*x_H + p`, the split records partition the parent orbit, expressed in the subgroup cell, into distinct subgroup orbits.\nFor each piece let `A` be the first three columns of `affine` and `b` its last column.\nThen `q_H = A*q_G + b`, where `q_G` is a fractional coordinate on the parent's published `first_orbit` branch and `q_H` is on the child's published representative branch.\nThe input is the actual parent representative coordinate, not its free-parameter vector; first evaluate the parent's `orbit[0]` map when starting from parameters.\nThe piece's `xyz` names the child representative branch and MUST equal that child's `first_orbit`; it is not a rendering of the piece's `affine` map on parent coordinates.\nRepeated child letters are meaningful: they identify different child orbits with the same Wyckoff type and MUST NOT be deduplicated by letter.\nFor generic parent parameters, expanding all split pieces under the subgroup gives disjoint orbits whose union is the transformed parent orbit in the subgroup cell.\nTheir multiplicities sum to `abs(det(P)) * parent_multiplicity`; this factor accounts for the cells and is not generally the full subgroup index.\nKeep the exact affine offsets when evaluating the maps; wrapping parent coordinates before applying a non-unimodular map can select a different child orbit.",
                                    "items": {
                                        "x-optimade-type": "dictionary",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "object"
                                        ],
                                        "description": "Splitting data for one parent Wyckoff position.",
                                        "required": [
                                            "parent",
                                            "splits"
                                        ],
                                        "properties": {
                                            "parent": {
                                                "x-optimade-type": "string",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "string"
                                                ],
                                                "description": "Parent Wyckoff letter."
                                            },
                                            "splits": {
                                                "x-optimade-type": "list",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "array"
                                                ],
                                                "description": "Ordered split records for this parent Wyckoff letter.",
                                                "items": {
                                                    "x-optimade-type": "dictionary",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "object"
                                                    ],
                                                    "description": "One Wyckoff split record.",
                                                    "required": [
                                                        "letter",
                                                        "xyz",
                                                        "affine"
                                                    ],
                                                    "properties": {
                                                        "letter": {
                                                            "x-optimade-type": "string",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "string"
                                                            ],
                                                            "description": "Subgroup Wyckoff letter assigned by this split branch."
                                                        },
                                                        "xyz": {
                                                            "x-optimade-type": "string",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "string"
                                                            ],
                                                            "description": "Coordinate expression for the split branch."
                                                        },
                                                        "affine": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "x-optimade-dimensions": {
                                                                "names": [
                                                                    "dim_lattice",
                                                                    "_httk_dim_affine"
                                                                ],
                                                                "sizes": [
                                                                    3,
                                                                    4
                                                                ]
                                                            },
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "Exact affine representation for the split branch as a 3 by 4 augmented matrix.\nEach row holds the three linear coefficients followed by the translation component, all as exact fraction strings.",
                                                            "items": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "x-optimade-dimensions": {
                                                                    "names": [
                                                                        "_httk_dim_affine"
                                                                    ],
                                                                    "sizes": [
                                                                        4
                                                                    ]
                                                                },
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "One row of the augmented affine matrix.",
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
                                                        }
                                                    }
                                                }
                                            }
                                        }
                                    },
                                    "examples": [
                                        [
                                            {
                                                "parent": "a",
                                                "splits": [
                                                    {
                                                        "letter": "a",
                                                        "xyz": "x,y,z",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "1",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "1/2",
                                                                "0"
                                                            ]
                                                        ]
                                                    },
                                                    {
                                                        "letter": "a",
                                                        "xyz": "x,y,z",
                                                        "affine": [
                                                            [
                                                                "1",
                                                                "0",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "1",
                                                                "0",
                                                                "0"
                                                            ],
                                                            [
                                                                "0",
                                                                "0",
                                                                "1/2",
                                                                "1/2"
                                                            ]
                                                        ]
                                                    }
                                                ]
                                            }
                                        ]
                                    ]
                                },
                                "criteria": {
                                    "x-optimade-type": "list",
                                    "x-optimade-unit": "inapplicable",
                                    "type": [
                                        "array",
                                        "null"
                                    ],
                                    "description": "Backward-lift constraints for each parent Wyckoff position under this particular subgroup embedding.\nFor a fixed parent entry, every constraint MUST hold on the assigned subgroup representative coordinates modulo integer cell translations.\nThese are geometric coordinate conditions, conditional on the specified split roles and their Wyckoff branches; chemical species, occupancies, and matching an entire structure require separate checks.\nAn empty `constraints` list means no additional equations beyond the selected subgroup branches; it does not mean that no split roles are needed.\nThe constraints of one parent are a minimal basis in a canonical form, and the rows are equations on particular branch representatives rather than on arbitrary representatives of the subgroup orbits; the basis, the canonical form and the procedure for evaluating the rows are specified in `/defs/v0.1/properties/transformations/backward_lift_criteria`.\nThe first two examples are the `baernighausen` and `backward_lift_criteria` records of the generated I4/mmm (139) to P4/mmm (123) index-2 embedding (class 1, parents `a` and `n` shown): parent `a` splits into `a` and `d` with no equations, and parent `n` splits into `s` and `t` with the two rows `q_s.z - q_t.z = 1/2` and `q_s.y - q_t.x = 1/2` (mod 1).",
                                    "items": {
                                        "x-optimade-type": "dictionary",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "object"
                                        ],
                                        "description": "Backward-lift constraints for one parent Wyckoff position.",
                                        "required": [
                                            "parent",
                                            "constraints"
                                        ],
                                        "properties": {
                                            "parent": {
                                                "x-optimade-type": "string",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "string"
                                                ],
                                                "description": "Parent Wyckoff letter."
                                            },
                                            "constraints": {
                                                "x-optimade-type": "list",
                                                "x-optimade-unit": "inapplicable",
                                                "type": [
                                                    "array"
                                                ],
                                                "description": "Constraint records for this parent Wyckoff letter.",
                                                "items": {
                                                    "x-optimade-type": "dictionary",
                                                    "x-optimade-unit": "inapplicable",
                                                    "type": [
                                                        "object"
                                                    ],
                                                    "description": "One modular equation `sum_i dot(coeffs[i][0], q_i) = target[0] (mod 1)`.\nHere `q_i` is the three-component fractional coordinate on the published subgroup representative branch selected by `roles[i]`, not a local parameter vector or an arbitrary symmetry-equivalent site.\nThe current generator emits one scalar equation per record: `target` has length one, `coeffs` has one item per role, and each item contains one three-component row.\nThe coefficient entries are integer-valued exact strings, which makes the equation invariant under independent integer translations of the role coordinates.",
                                                    "properties": {
                                                        "roles": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "Wyckoff-position role references entering the constraint.",
                                                            "items": {
                                                                "x-optimade-type": "dictionary",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "object"
                                                                ],
                                                                "description": "One role reference.",
                                                                "required": [
                                                                    "letter",
                                                                    "index"
                                                                ],
                                                                "properties": {
                                                                    "letter": {
                                                                        "x-optimade-type": "string",
                                                                        "x-optimade-unit": "inapplicable",
                                                                        "type": [
                                                                            "string"
                                                                        ],
                                                                        "description": "Wyckoff letter for the referenced role."
                                                                    },
                                                                    "index": {
                                                                        "x-optimade-type": "integer",
                                                                        "x-optimade-unit": "inapplicable",
                                                                        "type": [
                                                                            "integer"
                                                                        ],
                                                                        "description": "Zero-based occurrence index among split pieces having this same letter in the corresponding parent's ordered `splits` list, not an index into all pieces or into the overall Wyckoff table."
                                                                    }
                                                                }
                                                            }
                                                        },
                                                        "coeffs": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "Exact integer-valued coefficient rows, in the same order as `roles`.",
                                                            "items": {
                                                                "x-optimade-type": "list",
                                                                "x-optimade-unit": "inapplicable",
                                                                "type": [
                                                                    "array"
                                                                ],
                                                                "description": "Coefficients associated with one role.",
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
                                                                    "description": "One exact coefficient vector.",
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
                                                            }
                                                        },
                                                        "target": {
                                                            "x-optimade-type": "list",
                                                            "x-optimade-unit": "inapplicable",
                                                            "type": [
                                                                "array"
                                                            ],
                                                            "description": "One-element list containing the exact right-hand side modulo one, normalized to the interval [0,1).",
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
                                                    }
                                                }
                                            }
                                        }
                                    }
                                }
                            },
                            "examples": [
                                {
                                    "index": 2,
                                    "subgroup_type": "k",
                                    "k_subtype": "loss_of_centering_translation",
                                    "conjugacy_class": 1,
                                    "n_conjugate_subgroups": 1,
                                    "wyckoff_splitting": [
                                        {
                                            "parent": "a",
                                            "splits": [
                                                {
                                                    "letter": "a",
                                                    "xyz": "0,0,0",
                                                    "affine": [
                                                        [
                                                            "1",
                                                            "0",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "1",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "1",
                                                            "0"
                                                        ]
                                                    ]
                                                },
                                                {
                                                    "letter": "d",
                                                    "xyz": "1/2,1/2,1/2",
                                                    "affine": [
                                                        [
                                                            "1",
                                                            "0",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "0",
                                                            "1",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "1",
                                                            "1/2"
                                                        ]
                                                    ]
                                                }
                                            ]
                                        },
                                        {
                                            "parent": "n",
                                            "splits": [
                                                {
                                                    "letter": "s",
                                                    "xyz": "0,-x,-z",
                                                    "affine": [
                                                        [
                                                            "1",
                                                            "0",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "-1",
                                                            "0",
                                                            "0"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "-1",
                                                            "0"
                                                        ]
                                                    ]
                                                },
                                                {
                                                    "letter": "t",
                                                    "xyz": "x,1/2,z",
                                                    "affine": [
                                                        [
                                                            "0",
                                                            "-1",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "-1",
                                                            "0",
                                                            "0",
                                                            "1/2"
                                                        ],
                                                        [
                                                            "0",
                                                            "0",
                                                            "-1",
                                                            "1/2"
                                                        ]
                                                    ]
                                                }
                                            ]
                                        }
                                    ],
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "1",
                                                "0",
                                                "0"
                                            ],
                                            [
                                                "0",
                                                "1",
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
                                        ]
                                    }
                                },
                                {
                                    "index": 2,
                                    "conjugacy_class": 1,
                                    "criteria": [
                                        {
                                            "parent": "a",
                                            "constraints": []
                                        },
                                        {
                                            "parent": "n",
                                            "constraints": [
                                                {
                                                    "roles": [
                                                        {
                                                            "letter": "s",
                                                            "index": 0
                                                        },
                                                        {
                                                            "letter": "t",
                                                            "index": 0
                                                        }
                                                    ],
                                                    "coeffs": [
                                                        [
                                                            [
                                                                "0",
                                                                "0",
                                                                "1"
                                                            ]
                                                        ],
                                                        [
                                                            [
                                                                "0",
                                                                "0",
                                                                "-1"
                                                            ]
                                                        ]
                                                    ],
                                                    "target": [
                                                        "1/2"
                                                    ]
                                                },
                                                {
                                                    "roles": [
                                                        {
                                                            "letter": "s",
                                                            "index": 0
                                                        },
                                                        {
                                                            "letter": "t",
                                                            "index": 0
                                                        }
                                                    ],
                                                    "coeffs": [
                                                        [
                                                            [
                                                                "0",
                                                                "1",
                                                                "0"
                                                            ]
                                                        ],
                                                        [
                                                            [
                                                                "-1",
                                                                "0",
                                                                "0"
                                                            ]
                                                        ]
                                                    ],
                                                    "target": [
                                                        "1/2"
                                                    ]
                                                }
                                            ]
                                        }
                                    ],
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "1",
                                                "0",
                                                "0"
                                            ],
                                            [
                                                "0",
                                                "1",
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
                                        ]
                                    }
                                },
                                {
                                    "index": 2,
                                    "is_maximal": true,
                                    "affine_transformation": {
                                        "matrix": [
                                            [
                                                "1",
                                                "-1",
                                                "0"
                                            ],
                                            [
                                                "1",
                                                "1",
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
                                        ]
                                    }
                                },
                                {
                                    "coset_id": 6,
                                    "affine_transformation": {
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
                                                "-1"
                                            ]
                                        ],
                                        "vector": [
                                            "0",
                                            "0",
                                            "0"
                                        ],
                                        "xyz": "-x,-y,-z",
                                        "det": -1,
                                        "is_orthogonal": true
                                    },
                                    "compatible_systems": [
                                        "triclinic",
                                        "monoclinic",
                                        "orthorhombic",
                                        "tetragonal",
                                        "trigonal",
                                        "hexagonal",
                                        "cubic"
                                    ],
                                    "operation_kind": "affine"
                                }
                            ]
                        }
                    }
                },
                "examples": [
                    {
                        "normalizer_kind": "affine",
                        "representation": "coset_representatives",
                        "candidate_set": "bounded_unimodular_integer_matrices",
                        "n_symops": 1,
                        "n_distinct_cosets": 1,
                        "n_linear_parts": 1,
                        "n_raw_candidates": 96,
                        "n_coset_representatives": 1,
                        "n_coset_representatives_before_metric_filter": 1,
                        "search_hall_entry": "-p_4_2_3",
                        "metric_filter": "Listed representatives preserve at least one of the seven reference metric families in reference-setting axes (see compatible_systems); cosets without such an operation are omitted. A coset is listed once for each representative needed to advertise every family that one of its elements preserves (records sharing a coset_id).",
                        "bounds": {
                            "det_abs": 1,
                            "max_abs_linear_entry": 1,
                            "basis": "reference_setting"
                        },
                        "symops": [
                            {
                                "coset_id": 0,
                                "compatible_systems": [
                                    "triclinic",
                                    "monoclinic",
                                    "orthorhombic",
                                    "tetragonal",
                                    "trigonal",
                                    "hexagonal",
                                    "cubic"
                                ],
                                "affine_transformation": {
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
                                            "-1"
                                        ]
                                    ],
                                    "vector": [
                                        "1/2",
                                        "1/2",
                                        "1/2"
                                    ],
                                    "xyz": "-x+1/2,-y+1/2,-z+1/2",
                                    "det": -1,
                                    "is_orthogonal": true
                                },
                                "operation_kind": "affine"
                            }
                        ]
                    }
                ]
            }
        }
    },
    "examples": [
        [
            {
                "it_number": 1,
                "continuous_normalizer": {
                    "dimension": 3,
                    "coordinate_system": "fractional",
                    "basis_vectors": [
                        [
                            "0",
                            "0",
                            "1"
                        ],
                        [
                            "0",
                            "1",
                            "0"
                        ],
                        [
                            "1",
                            "0",
                            "0"
                        ]
                    ]
                }
            }
        ]
    ]
}
```