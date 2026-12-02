# Dataset lookup indices (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/datasets/indicies`](https://schemas.httk.org/defs/v0.1/datasets/indicies.md)**  
**Definition name:** `indicies`

**Property name:** Dataset lookup indices  
**Description:** Lookup tables of a dataset document: for each index, a map from a key string to the zero-based position of a record in one of the record collections of the document.  
**Type:** dictionary  

A dataset document carries its records as ordered lists under `data`, one list per collection (see the other dataset definitions, such as `/defs/v0.1/datasets/spacegroups`); the records carry their own key fields and are not keyed by them.
The top-level member `indicies`, next to `data`, holds the lookups: the record of Hall entry `-p_2yac` is `data.spacegroups[indicies.index_hall_entry_to_spacegroups["-p_2yac"]]`.
The spelling `indicies` (not `indices`) is part of the cross-repository contract and MUST be kept.

**Requirements/Conventions**:

- It MUST be a dictionary whose keys are index names and whose values are dictionaries.
- Each index maps key strings to non-negative integers; every integer MUST be the position of an existing record in the collection the index points into, counted from 0 in the order of that list.
- Keys are always strings, also where the key field is an integer: IT numbers are written in decimal (`"1"` to `"230"`).
- An index name has the form `index_<key>_to_<collection>`, where `<collection>` is the name of the collection under `data` and `<key>` names the key; the one exception, kept for compatibility, is `hall_symbol_to_affine_normalizer_coset_data`, keyed by `hall_entry`.
- The record at a key's position carries that key, either as its key field or as one of its aliases, and every key that the records define for the index is present.
  Several keys can point at one record (aliases), and an index can select one of several records that share a key value (for example the IT-standard setting of an IT number); where an index is keyed by a field that is unique per record and has no aliases, it addresses every record exactly once.
- The indices of a document are lookup aids, not data: they are derived from the records, carry no information the records lack, and are carried whole as one JSON literal when a document is read as JSON-LD.
  Rows keep their order when a JSON-LD processor round-trips a document, but RDF does not order the members of a collection, so a consumer that goes through RDF selects records by their key fields rather than by position.
- Each index is an open-keyed map: its keys are the key values of the records (Hall entries, H-M entries, setting codes, IT numbers, operation-set keys), which a property definition cannot enumerate.
  The entries under `properties` therefore name and describe the indices, and each index has an empty `properties` dictionary; the keys and values of an index are specified by its description and the rules above, not by an enumeration.
- A document carries the indices of the collections it contains; the indices listed under `properties` are all that are currently published.

**Examples:**

- `{"index_supergroup_it_number_to_maximal_subgroup_relations": {"1": 0, "2": 1, "3": 2}}`
- `{"index_hm_entry_to_spacegroups": {"P 1": 0, "P -1": 1, "P 2 1 1": 2}}`

**Formats:** [[JSON](indicies.json)] [[MD](indicies.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/datasets/indicies",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Dataset lookup indices",
    "$comment": "Lookup tables accompanying the record collections of a dataset document.",
    "x-optimade-type": "dictionary",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "indicies",
        "label": "indicies_dataset"
    },
    "x-optimade-unit": "inapplicable",
    "type": [
        "object",
        "null"
    ],
    "description": "Lookup tables of a dataset document: for each index, a map from a key string to the zero-based position of a record in one of the record collections of the document.\n\nA dataset document carries its records as ordered lists under `data`, one list per collection (see the other dataset definitions, such as `/defs/v0.1/datasets/spacegroups`); the records carry their own key fields and are not keyed by them.\nThe top-level member `indicies`, next to `data`, holds the lookups: the record of Hall entry `-p_2yac` is `data.spacegroups[indicies.index_hall_entry_to_spacegroups[\"-p_2yac\"]]`.\nThe spelling `indicies` (not `indices`) is part of the cross-repository contract and MUST be kept.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary whose keys are index names and whose values are dictionaries.\n- Each index maps key strings to non-negative integers; every integer MUST be the position of an existing record in the collection the index points into, counted from 0 in the order of that list.\n- Keys are always strings, also where the key field is an integer: IT numbers are written in decimal (`\"1\"` to `\"230\"`).\n- An index name has the form `index_<key>_to_<collection>`, where `<collection>` is the name of the collection under `data` and `<key>` names the key; the one exception, kept for compatibility, is `hall_symbol_to_affine_normalizer_coset_data`, keyed by `hall_entry`.\n- The record at a key's position carries that key, either as its key field or as one of its aliases, and every key that the records define for the index is present.\n  Several keys can point at one record (aliases), and an index can select one of several records that share a key value (for example the IT-standard setting of an IT number); where an index is keyed by a field that is unique per record and has no aliases, it addresses every record exactly once.\n- The indices of a document are lookup aids, not data: they are derived from the records, carry no information the records lack, and are carried whole as one JSON literal when a document is read as JSON-LD.\n  Rows keep their order when a JSON-LD processor round-trips a document, but RDF does not order the members of a collection, so a consumer that goes through RDF selects records by their key fields rather than by position.\n- Each index is an open-keyed map: its keys are the key values of the records (Hall entries, H-M entries, setting codes, IT numbers, operation-set keys), which a property definition cannot enumerate.\n  The entries under `properties` therefore name and describe the indices, and each index has an empty `properties` dictionary; the keys and values of an index are specified by its description and the rules above, not by an enumeration.\n- A document carries the indices of the collections it contains; the indices listed under `properties` are all that are currently published.",
    "properties": {
        "index_hall_entry_to_spacegroups": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroups`: maps each key to the zero-based position of its record in `data.spacegroups`.\nKeys: `hall_entry`; every record exactly once.",
            "properties": {}
        },
        "index_hm_entry_to_spacegroups": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroups`: maps each key to the zero-based position of its record in `data.spacegroups`.\nKeys: `hm_entry` and the entries of `hm_entry_aliases`.",
            "properties": {}
        },
        "index_setting_it_nc_to_spacegroups": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroups`: maps each key to the zero-based position of its record in `data.spacegroups`.\nKeys: `setting_it_nc` and the entries of `setting_it_nc_aliases`.",
            "properties": {}
        },
        "index_it_number_to_std_spacegroups": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroups`: maps each key to the zero-based position of its record in `data.spacegroups`.\nKeys: `it_number`, to the record of the IT-standard (reference) setting of the space-group type.",
            "properties": {}
        },
        "index_it_number_to_spglib_default_spacegroups": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroups`: maps each key to the zero-based position of its record in `data.spacegroups`.\nKeys: `it_number`, to the record of the setting that spglib uses by default for the space-group type.",
            "properties": {}
        },
        "index_symop_key_to_spacegroups": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroups`: maps each key to the zero-based position of its record in `data.spacegroups`.\nKeys: a SHA-256 key of the operation set (64 lowercase hexadecimal digits) following the httk symmetry-operation key recipe v1: the hash of the sorted, deduplicated serialization of every operation of `symops`, with exact integer matrices and exact translations reduced modulo 1; every record exactly once.",
            "properties": {}
        },
        "index_hm_entry_to_spacegroups_per_hm_entry": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroups_per_hm_entry`: maps each key to the zero-based position of its record in `data.spacegroups_per_hm_entry`.\nKeys: `hm_entry`; every record exactly once.",
            "properties": {}
        },
        "index_setting_it_nc_to_spacegroups_per_hm_entry": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroups_per_hm_entry`: maps each key to the zero-based position of its record in `data.spacegroups_per_hm_entry`.\nKeys: `setting_it_nc`; every record exactly once.",
            "properties": {}
        },
        "index_hall_entry_to_spacegroups_per_hm_entry": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroups_per_hm_entry`: maps each key to the zero-based position of its record in `data.spacegroups_per_hm_entry`.\nKeys: `hall_entry`. A Hall entry with two setting labels (three space group 68 settings) points to the record of its primary label, the label of its record in `spacegroups`, whose Wyckoff letters are those used by data keyed by Hall entry.",
            "properties": {}
        },
        "index_it_number_to_std_spacegroups_per_hm_entry": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroups_per_hm_entry`: maps each key to the zero-based position of its record in `data.spacegroups_per_hm_entry`.\nKeys: `it_number`; the record of the IT-standard setting of each IT number, as in `index_it_number_to_std_spacegroups`.",
            "properties": {}
        },
        "index_it_number_to_spglib_default_spacegroups_per_hm_entry": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroups_per_hm_entry`: maps each key to the zero-based position of its record in `data.spacegroups_per_hm_entry`.\nKeys: `it_number`; the record of the setting spglib uses by default for each IT number (for a Hall setting with two labels, the record of its primary label), as in `index_it_number_to_spglib_default_spacegroups`.",
            "properties": {}
        },
        "index_hall_entry_to_spacegroup_symbols": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroup_symbols`: maps each key to the zero-based position of its record in `data.spacegroup_symbols`.\nKeys: `hall_entry`; every record exactly once.",
            "properties": {}
        },
        "index_hm_entry_to_spacegroup_symbols": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroup_symbols`: maps each key to the zero-based position of its record in `data.spacegroup_symbols`.\nKeys: `hm_entry` and the entries of `hm_entry_aliases`.",
            "properties": {}
        },
        "index_setting_it_nc_to_spacegroup_symbols": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroup_symbols`: maps each key to the zero-based position of its record in `data.spacegroup_symbols`.\nKeys: `setting_it_nc` and the entries of `setting_it_nc_aliases`.",
            "properties": {}
        },
        "index_supergroup_it_number_to_maximal_subgroup_relations": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `maximal_subgroup_relations`: maps each key to the zero-based position of its record in `data.maximal_subgroup_relations`.\nKeys: `supergroup_it_number`; every record exactly once.",
            "properties": {}
        },
        "hall_symbol_to_affine_normalizer_coset_data": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `affine_normalizer_coset_data`: maps each key to the zero-based position of its record in `data.affine_normalizer_coset_data`.\nKeys: `hall_entry`; every record exactly once. The name predates the `index_` prefix convention and is kept for compatibility.",
            "properties": {}
        },
        "index_hall_entry_to_spacegroup_setting_transforms": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroup_setting_transforms`: maps each key to the zero-based position of its record in `data.spacegroup_setting_transforms`.\nKeys: `hall_entry`; every record exactly once.",
            "properties": {}
        },
        "index_hm_entry_to_spacegroup_setting_transforms": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `spacegroup_setting_transforms`: maps each key to the zero-based position of its record in `data.spacegroup_setting_transforms`.\nKeys: `hm_entry` and the `hm_entry` of each item of `aliases`.",
            "properties": {}
        },
        "index_hm_entry_to_transformations_per_hm_entry": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `transformations_per_hm_entry`: maps each key to the zero-based position of its record in `data.transformations_per_hm_entry`.\nKeys: `hm_entry`; every record exactly once.",
            "properties": {}
        },
        "index_it_number_to_transformations_per_it_number": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `transformations_per_it_number`: maps each key to the zero-based position of its record in `data.transformations_per_it_number`.\nKeys: `it_number`; every record exactly once.",
            "properties": {}
        },
        "index_it_number_to_baernighausen_std": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `baernighausen_std`: maps each key to the zero-based position of its record in `data.baernighausen_std`.\nKeys: `it_number`; every record exactly once.",
            "properties": {}
        },
        "index_it_number_to_backward_lift_criteria_std": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `backward_lift_criteria_std`: maps each key to the zero-based position of its record in `data.backward_lift_criteria_std`.\nKeys: `it_number`; every record exactly once.",
            "properties": {}
        },
        "index_it_number_to_isomorphic_subgroups_std": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `isomorphic_subgroups_std`: maps each key to the zero-based position of its record in `data.isomorphic_subgroups_std`.\nKeys: `it_number`; every record exactly once.",
            "properties": {}
        },
        "index_it_number_to_continuous_euclidean_normalizer_std": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `continuous_euclidean_normalizer_std`: maps each key to the zero-based position of its record in `data.continuous_euclidean_normalizer_std`.\nKeys: `it_number`; every record exactly once.",
            "properties": {}
        },
        "index_it_number_to_same_space_group_affine_images_per_it_number": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `same_space_group_affine_images_per_it_number`: maps each key to the zero-based position of its record in `data.same_space_group_affine_images_per_it_number`.\nKeys: `it_number` (IT numbers 3 to 230); every record exactly once.",
            "properties": {}
        },
        "index_it_number_to_same_space_group_affine_images_triclinic_per_it_number": {
            "x-optimade-type": "dictionary",
            "x-optimade-unit": "inapplicable",
            "type": [
                "object"
            ],
            "description": "Lookup into the collection `same_space_group_affine_images_triclinic_per_it_number`: maps each key to the zero-based position of its record in `data.same_space_group_affine_images_triclinic_per_it_number`.\nKeys: `it_number` (IT numbers 1 and 2); every record exactly once.",
            "properties": {}
        }
    },
    "examples": [
        {
            "index_supergroup_it_number_to_maximal_subgroup_relations": {
                "1": 0,
                "2": 1,
                "3": 2
            }
        },
        {
            "index_hm_entry_to_spacegroups": {
                "P 1": 0,
                "P -1": 1,
                "P 2 1 1": 2
            }
        }
    ]
}
```