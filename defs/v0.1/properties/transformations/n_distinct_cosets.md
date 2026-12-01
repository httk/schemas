# Number of distinct cosets (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/transformations/n_distinct_cosets`](https://schemas.httk.org/defs/v0.1/properties/transformations/n_distinct_cosets.md)**  
**Definition name:** `n_distinct_cosets`

**Property name:** Number of distinct cosets  
**Description:** Number of affine-normalizer cosets listed in the `affine_normalizer_cosets` list of the containing record.  
**Type:** integer  

The cosets are those of the affine normalizer of the space group G modulo G and the continuous normalizer translations; see `/defs/v0.1/properties/symmetry/basis_transform` (`coset_id`).

**Requirements/Conventions**:

- This value MUST equal the number of distinct `coset_id` values in `affine_normalizer_cosets`; the identifiers are 0 to this value minus one.
- It counts cosets, whereas `n_cosets` counts the listed records: a coset is listed once per metric witness (see `compatible_systems`), so `n_cosets` is at least this value and larger wherever a coset has several records.
- The trivial coset (G itself) is excluded, and the count is for the metric-filtered list: for triclinic and monoclinic groups it is not the cardinality of the infinite affine-normalizer quotient.
- It is the same for every setting of a space-group type.

Examples: 7 for P4 (No. 75, 11 records); 63 for P1 (No. 1, 63 records).

**Examples:**

- `7`
- `63`

**Formats:** [[JSON](n_distinct_cosets.json)] [[MD](n_distinct_cosets.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/n_distinct_cosets",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Number of distinct cosets",
    "x-optimade-type": "integer",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "n_distinct_cosets",
        "label": "n_distinct_cosets_transformations"
    },
    "type": [
        "integer",
        "null"
    ],
    "description": "Number of affine-normalizer cosets listed in the `affine_normalizer_cosets` list of the containing record.\n\nThe cosets are those of the affine normalizer of the space group G modulo G and the continuous normalizer translations; see `/defs/v0.1/properties/symmetry/basis_transform` (`coset_id`).\n\n**Requirements/Conventions**:\n\n- This value MUST equal the number of distinct `coset_id` values in `affine_normalizer_cosets`; the identifiers are 0 to this value minus one.\n- It counts cosets, whereas `n_cosets` counts the listed records: a coset is listed once per metric witness (see `compatible_systems`), so `n_cosets` is at least this value and larger wherever a coset has several records.\n- The trivial coset (G itself) is excluded, and the count is for the metric-filtered list: for triclinic and monoclinic groups it is not the cardinality of the infinite affine-normalizer quotient.\n- It is the same for every setting of a space-group type.\n\nExamples: 7 for P4 (No. 75, 11 records); 63 for P1 (No. 1, 63 records).",
    "x-optimade-unit": "inapplicable",
    "examples": [
        7,
        63
    ]
}
```