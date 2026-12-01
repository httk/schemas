# Number of cosets (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/transformations/n_cosets`](https://schemas.httk.org/defs/v0.1/properties/transformations/n_cosets.md)**  
**Definition name:** `n_cosets`

**Property name:** Number of cosets  
**Description:** Number of affine normalizer coset representatives stored for the setting.  
**Type:** integer  

This value MUST equal the length of the `affine_normalizer_cosets` list of the containing record.
It counts listed records, not cosets: a coset is listed once for each representative (metric witness) needed to list every metric family preserved by one of its elements, and its records share one `coset_id`.
The number of cosets is `n_distinct_cosets`, which is at most this value.

The trivial space-group coset is excluded; the count is for the bounded, metric-filtered list and is not the cardinality of the full affine-normalizer quotient.

**Examples:**

- `63`
- `31`

**Formats:** [[JSON](n_cosets.json)] [[MD](n_cosets.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/n_cosets",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Number of cosets",
    "x-optimade-type": "integer",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "n_cosets",
        "label": "n_cosets_transformations"
    },
    "type": [
        "integer",
        "null"
    ],
    "description": "Number of affine normalizer coset representatives stored for the setting.\n\nThis value MUST equal the length of the `affine_normalizer_cosets` list of the containing record.\nIt counts listed records, not cosets: a coset is listed once for each representative (metric witness) needed to list every metric family preserved by one of its elements, and its records share one `coset_id`.\nThe number of cosets is `n_distinct_cosets`, which is at most this value.\n\nThe trivial space-group coset is excluded; the count is for the bounded, metric-filtered list and is not the cardinality of the full affine-normalizer quotient.",
    "x-optimade-unit": "inapplicable",
    "examples": [
        63,
        31
    ]
}
```