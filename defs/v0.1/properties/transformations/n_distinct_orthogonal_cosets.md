# Number of distinct orthogonal cosets (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/transformations/n_distinct_orthogonal_cosets`](https://schemas.httk.org/defs/v0.1/properties/transformations/n_distinct_orthogonal_cosets.md)**  
**Definition name:** `n_distinct_orthogonal_cosets`

**Property name:** Number of distinct orthogonal cosets  
**Description:** Number of affine-normalizer cosets listed in the `orthogonal_affine_normalizer_cosets` list of the containing record.  
**Type:** integer  

The cosets are those of the affine normalizer of the space group G modulo G and the continuous normalizer translations that contain an element whose linear part is a signed permutation matrix in reference-setting axes; see `/defs/v0.1/properties/symmetry/basis_transform` (`coset_id`).

**Requirements/Conventions**:

- This value MUST equal the number of distinct `coset_id` values in `orthogonal_affine_normalizer_cosets`.
  The list uses the identifiers of the bounded unimodular-integer list and need not contain all of them, so the identifiers need not be 0 to this value minus one.
- It counts cosets, whereas `n_orthogonal_cosets` counts the listed records: a coset is listed once per metric witness (see `compatible_systems`), so `n_orthogonal_cosets` is at least this value and larger wherever a coset has several records.
- It is at most `n_distinct_cosets` of the same record.
- The trivial coset (G itself) is excluded, and the count is for the metric-filtered list.
- It is the same for every setting of a space-group type.

Examples: 7 for P4 (No. 75, 11 records); 47 for P1 (No. 1, 47 records).

**Examples:**

- `7`
- `47`

**Formats:** [[JSON](n_distinct_orthogonal_cosets.json)] [[MD](n_distinct_orthogonal_cosets.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/n_distinct_orthogonal_cosets",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Number of distinct orthogonal cosets",
    "x-optimade-type": "integer",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "n_distinct_orthogonal_cosets",
        "label": "n_distinct_orthogonal_cosets_transformations"
    },
    "type": [
        "integer",
        "null"
    ],
    "description": "Number of affine-normalizer cosets listed in the `orthogonal_affine_normalizer_cosets` list of the containing record.\n\nThe cosets are those of the affine normalizer of the space group G modulo G and the continuous normalizer translations that contain an element whose linear part is a signed permutation matrix in reference-setting axes; see `/defs/v0.1/properties/symmetry/basis_transform` (`coset_id`).\n\n**Requirements/Conventions**:\n\n- This value MUST equal the number of distinct `coset_id` values in `orthogonal_affine_normalizer_cosets`.\n  The list uses the identifiers of the bounded unimodular-integer list and need not contain all of them, so the identifiers need not be 0 to this value minus one.\n- It counts cosets, whereas `n_orthogonal_cosets` counts the listed records: a coset is listed once per metric witness (see `compatible_systems`), so `n_orthogonal_cosets` is at least this value and larger wherever a coset has several records.\n- It is at most `n_distinct_cosets` of the same record.\n- The trivial coset (G itself) is excluded, and the count is for the metric-filtered list.\n- It is the same for every setting of a space-group type.\n\nExamples: 7 for P4 (No. 75, 11 records); 47 for P1 (No. 1, 47 records).",
    "x-optimade-unit": "inapplicable",
    "examples": [
        7,
        47
    ]
}
```