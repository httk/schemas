# Maximal subgroup relations (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/transformations/maximal_subgroup_relations`](https://schemas.httk.org/defs/v0.1/properties/transformations/maximal_subgroup_relations.md)**  
**Definition name:** `maximal_subgroup_relations`

**Property name:** Maximal subgroup relations  
**Description:** Maximal subgroup relations for International Tables space-group types, projected to subgroup type, index and kind.  
**Type:** list  

Each list item lists the maximal subgroup relations of one supergroup IT number.
The supergroup IT number is stored in `supergroup_it_number` rather than as a JSON dictionary key.

**Requirements/Conventions**:

- It MUST be a list of dictionaries.
- Each dictionary MUST contain `supergroup_it_number`, an International Tables space-group number.
- Each dictionary MUST contain `relations`, a list of subgroup-relation records for that supergroup.
- Each relation record MUST include the subgroup IT number, subgroup index, subgroup type, klassengleiche subtype (null for `t`) and the number of conjugacy classes of such subgroups.
- There is one relation record per (subgroup type, `index`, `subgroup_type`, `k_subtype`) that occurs among the maximal subgroups of the supergroup.

A maximal subgroup H of G is proper and admits no intermediate subgroup K with `H < K < G`.
The table lists all translationengleiche maximal subgroups and the klassengleiche ones of index 2, 3, 4, 5, 7 and 9, isomorphic subgroups (H of the same type as G) included; no maximal subgroup has index 6 or 8.
Maximal isomorphic subgroups of higher prime index exist for every space group, form infinite series, and are outside the table.
The subgroups are constructed explicitly (all maximal point-group subgroups, all maximal invariant sublattices with every choice of translation cosets) and every constructed subgroup is classified, so a relation within this scope is never omitted.
One relation record stands for all maximal subgroups of that type, index and kind; `n_subgroup_conjugacy_classes` counts their conjugacy classes under G, and the `baernighausen` table of G holds one transform per class, with its basis/origin transformation and Wyckoff splitting.
The isomorphic relations agree with the `is_maximal` records of `isomorphic_subgroups`: a type has a record with `is_maximal` true at an index exactly when its relations list it as its own klassengleiche subgroup of that index.
The two tables count with different equivalences (conjugation by G here, conjugation by the Euclidean normalizer there), so the number of such `isomorphic_subgroups` records of an index is at most `n_subgroup_conjugacy_classes`.
Maximal subgroups of the enantiomorphic type (P4₁ ⊃ P4₃) are listed here as a different subgroup type.

**Examples:**

- `[{"supergroup_it_number": 62, "relations": [{"subgroup_it_number": 11, "index": 2, "subgroup_type": "t", "n_subgroup_conjugacy_classes": 1}, {"subgroup_it_number": 14, "index": 2, "subgroup_type": "t", "n_subgroup_conjugacy_classes": 2}, {"subgroup_it_number": 62, "index": 3, "subgroup_type": "k", "k_subtype": "enlarged_unit_cell", "n_subgroup_conjugacy_classes": 3}]}]`

**Formats:** [[JSON](maximal_subgroup_relations.json)] [[MD](maximal_subgroup_relations.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/maximal_subgroup_relations",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Maximal subgroup relations",
    "x-optimade-type": "list",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "maximal_subgroup_relations",
        "label": "maximal_subgroup_relations_transformations"
    },
    "x-optimade-unit": "inapplicable",
    "type": [
        "array",
        "null"
    ],
    "description": "Maximal subgroup relations for International Tables space-group types, projected to subgroup type, index and kind.\n\nEach list item lists the maximal subgroup relations of one supergroup IT number.\nThe supergroup IT number is stored in `supergroup_it_number` rather than as a JSON dictionary key.\n\n**Requirements/Conventions**:\n\n- It MUST be a list of dictionaries.\n- Each dictionary MUST contain `supergroup_it_number`, an International Tables space-group number.\n- Each dictionary MUST contain `relations`, a list of subgroup-relation records for that supergroup.\n- Each relation record MUST include the subgroup IT number, subgroup index, subgroup type, klassengleiche subtype (null for `t`) and the number of conjugacy classes of such subgroups.\n- There is one relation record per (subgroup type, `index`, `subgroup_type`, `k_subtype`) that occurs among the maximal subgroups of the supergroup.\n\nA maximal subgroup H of G is proper and admits no intermediate subgroup K with `H < K < G`.\nThe table lists all translationengleiche maximal subgroups and the klassengleiche ones of index 2, 3, 4, 5, 7 and 9, isomorphic subgroups (H of the same type as G) included; no maximal subgroup has index 6 or 8.\nMaximal isomorphic subgroups of higher prime index exist for every space group, form infinite series, and are outside the table.\nThe subgroups are constructed explicitly (all maximal point-group subgroups, all maximal invariant sublattices with every choice of translation cosets) and every constructed subgroup is classified, so a relation within this scope is never omitted.\nOne relation record stands for all maximal subgroups of that type, index and kind; `n_subgroup_conjugacy_classes` counts their conjugacy classes under G, and the `baernighausen` table of G holds one transform per class, with its basis/origin transformation and Wyckoff splitting.\nThe isomorphic relations agree with the `is_maximal` records of `isomorphic_subgroups`: a type has a record with `is_maximal` true at an index exactly when its relations list it as its own klassengleiche subgroup of that index.\nThe two tables count with different equivalences (conjugation by G here, conjugation by the Euclidean normalizer there), so the number of such `isomorphic_subgroups` records of an index is at most `n_subgroup_conjugacy_classes`.\nMaximal subgroups of the enantiomorphic type (P4\u2081 \u2283 P4\u2083) are listed here as a different subgroup type.",
    "items": {
        "x-optimade-type": "dictionary",
        "x-optimade-unit": "inapplicable",
        "type": [
            "object"
        ],
        "description": "Maximal subgroup relations for one supergroup IT number.",
        "required": [
            "supergroup_it_number",
            "relations"
        ],
        "properties": {
            "supergroup_it_number": {
                "x-optimade-type": "integer",
                "x-optimade-unit": "inapplicable",
                "type": [
                    "integer"
                ],
                "description": "International Tables number of the supergroup."
            },
            "relations": {
                "x-optimade-type": "list",
                "x-optimade-unit": "inapplicable",
                "type": [
                    "array"
                ],
                "description": "Maximal subgroup relation records for this supergroup.",
                "items": {
                    "x-optimade-type": "dictionary",
                    "x-optimade-unit": "inapplicable",
                    "type": [
                        "object"
                    ],
                    "description": "One maximal subgroup relation.",
                    "required": [
                        "subgroup_it_number",
                        "index",
                        "subgroup_type",
                        "n_subgroup_conjugacy_classes"
                    ],
                    "properties": {
                        "subgroup_it_number": {
                            "x-optimade-type": "integer",
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "integer"
                            ],
                            "description": "International Tables number of the subgroup."
                        },
                        "index": {
                            "x-optimade-type": "integer",
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "integer"
                            ],
                            "description": "Index of the subgroup in the supergroup."
                        },
                        "subgroup_type": {
                            "x-optimade-type": "string",
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "string"
                            ],
                            "description": "ITA maximal subgroup class, such as `t` or `k`."
                        },
                        "k_subtype": {
                            "x-optimade-type": "string",
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "string",
                                "null"
                            ],
                            "description": "Further classification for klassengleiche subgroup relations, when applicable."
                        },
                        "n_subgroup_conjugacy_classes": {
                            "x-optimade-type": "integer",
                            "x-optimade-unit": "inapplicable",
                            "type": [
                                "integer"
                            ],
                            "description": "Number of conjugacy classes, under the supergroup G, of the maximal subgroups of G with this subgroup type, index and kind.\n\n**Requirements/Conventions**:\n\n- Two subgroups are in the same class exactly when one is the image of the other under an operation of G, lattice translations included; subgroups related only by an element of the affine normalizer of G that is not in G are counted as different classes.\n- The value is at least 1 and equals the number of `baernighausen` transforms of G for this subgroup type, index, `subgroup_type` and `k_subtype`, which carry the `conjugacy_class` values 1 to this number.\n\nExample: Pnma (No. 62) has two classes of index-2 translationengleiche subgroups of type P2\u2081/c (No. 14)."
                        }
                    }
                }
            }
        }
    },
    "examples": [
        [
            {
                "supergroup_it_number": 62,
                "relations": [
                    {
                        "subgroup_it_number": 11,
                        "index": 2,
                        "subgroup_type": "t",
                        "n_subgroup_conjugacy_classes": 1
                    },
                    {
                        "subgroup_it_number": 14,
                        "index": 2,
                        "subgroup_type": "t",
                        "n_subgroup_conjugacy_classes": 2
                    },
                    {
                        "subgroup_it_number": 62,
                        "index": 3,
                        "subgroup_type": "k",
                        "k_subtype": "enlarged_unit_cell",
                        "n_subgroup_conjugacy_classes": 3
                    }
                ]
            }
        ]
    ]
}
```