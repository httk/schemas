# Number of coset representatives (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/transformations/n_coset_representatives`](https://schemas.httk.org/defs/v0.1/properties/transformations/n_coset_representatives.md)**  
**Definition name:** `n_coset_representatives`

**Property name:** Number of coset representatives  
**Description:** Number of nontrivial cosets, one representative each, found by the bounded candidate search before metric-compatibility filtering.  
**Type:** integer  

The cosets are those of the affine normalizer of the space group G modulo G and the continuous normalizer translations; the trivial coset (G itself) is excluded, and the pre-filter representative list itself is not stored.
The same number is carried under the explicit name `n_coset_representatives_before_metric_filter`.

It is at least the number of listed cosets (`n_distinct_cosets` of the containing record) and larger where the metric filter removed cosets, which happens only for triclinic and monoclinic groups.
It is not comparable with the length of the stored `symops` list, which counts listed records: a listed coset can have several records (metric witnesses), so that length can exceed this count.

**Examples:**

- `7`
- `27839`

**Formats:** [[JSON](n_coset_representatives.json)] [[MD](n_coset_representatives.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/n_coset_representatives",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Number of coset representatives",
    "x-optimade-type": "integer",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "n_coset_representatives",
        "label": "n_coset_representatives_transformations"
    },
    "type": [
        "integer",
        "null"
    ],
    "description": "Number of nontrivial cosets, one representative each, found by the bounded candidate search before metric-compatibility filtering.\n\nThe cosets are those of the affine normalizer of the space group G modulo G and the continuous normalizer translations; the trivial coset (G itself) is excluded, and the pre-filter representative list itself is not stored.\nThe same number is carried under the explicit name `n_coset_representatives_before_metric_filter`.\n\nIt is at least the number of listed cosets (`n_distinct_cosets` of the containing record) and larger where the metric filter removed cosets, which happens only for triclinic and monoclinic groups.\nIt is not comparable with the length of the stored `symops` list, which counts listed records: a listed coset can have several records (metric witnesses), so that length can exceed this count.",
    "x-optimade-unit": "inapplicable",
    "examples": [
        7,
        27839
    ]
}
```