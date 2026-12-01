# Affine normalizer coset data (property)

This page documents an [OPTIMADE](https://www.optimade.org/) [Property Definition](https://schemas.optimade.org/#definitions). See [https://schemas.optimade.org/](https://schemas.optimade.org/) for more information.

**ID: [`https://schemas.httk.org/defs/v0.1/properties/transformations/affine_normalizer_coset_data`](https://schemas.httk.org/defs/v0.1/properties/transformations/affine_normalizer_coset_data.md)**  
**Definition name:** `affine_normalizer_coset_data`

**Property name:** Affine normalizer coset data  
**Description:** Ordered table of bounded affine normalizer coset-representative data for crystallographic space groups, with one item for each Hall setting.  
**Type:** list  

The affine normalizer of a space group describes affine mappings that send the space group to itself.
In practical algorithms this information is useful after a candidate space-group setting has been identified, because additional normalizer representatives can be applied to explore equivalent descriptions, equivalent origin choices, or equivalent embeddings without changing the underlying space group.
The representatives are listed modulo the space group G and the continuous normalizer translations, so each listed operation represents an equivalence class of normalizer operations rather than every operation in that class.

The `orthogonal_affine_normalizer_cosets` list holds the cosets containing an element whose linear part is a signed permutation matrix in reference-setting axes, with representatives chosen among those elements.
The `affine_normalizer_cosets` list is generated from a bounded set of unimodular integer linear parts (entries in {-1, 0, 1}, in reference-setting axes) and may include non-orthogonal representatives.
Both lists are finite bounded tables and MUST NOT be interpreted as complete infinite affine normalizers.
Each listed representative carries `compatible_systems`, which states exactly the reference-setting metric families whose every tensor is preserved by its own linear part after transport to the actual Hall basis, and `coset_id`, which identifies its coset.
A coset is listed with as many records as are needed for every family preserved by some element of the coset to appear in the `compatible_systems` of a record that preserves it, so a list can hold several records with the same `coset_id`; the first record of a coset preserves the most families.
To use one operation per coset, take the first record of each `coset_id`; to filter on a target family, take per `coset_id` the first record that lists it.

The search is done once per space-group type, in the reference (IT-standard) setting named by `search_hall_entry` in `candidate_sets`.
Every other setting lists, record by record and in the same order, the conjugates of the reference-setting records through the published setting transform (`spacegroup_setting_transforms`), so all settings of a type have the same cosets, counts, `coset_id` values and annotations, and "reference-setting axes" means the axes reached through that transform.
A Hall entry with two setting labels (the three origin-choice-1 entries of space group 68) is transported with the transform of its primary label.

**Requirements/Conventions**:

- It MUST be a list of dictionaries.
- The list order MUST match the generator's Hall-setting order.
- The companion top-level `indicies.hall_symbol_to_affine_normalizer_coset_data` lookup maps normalized Hall entries to zero-based positions in this list; it is not an entry property (see `/defs/v0.1/datasets/indicies`).
- Each dictionary MUST contain a `hall_entry` value equal to the Hall-entry key used by the companion index.
- `n_cosets` MUST equal the length of `affine_normalizer_cosets`, and `n_orthogonal_cosets` MUST equal the length of `orthogonal_affine_normalizer_cosets`; both count listed records.
- `n_distinct_cosets` and `n_distinct_orthogonal_cosets` MUST equal the numbers of distinct `coset_id` values in the two lists; they count cosets.
- The `coset_id` values of `affine_normalizer_cosets` are 0 to `n_distinct_cosets` - 1; `orthogonal_affine_normalizer_cosets` uses the same identifiers for the same cosets and need not contain all of them; both lists are ordered by `coset_id`.
- The counts inside `candidate_sets` describe earlier search stages, whose full candidate lists are not stored, rather than the lengths of the final representative lists.
- Matrix and vector entries inside representatives MUST be exact strings, using integer strings or fraction strings as appropriate.
- The `candidate_sets` dictionary records generation bookkeeping for the finite candidate searches and is not itself a crystallographic normalizer object.

For the infinite space group G, an affine map A normalizes G when `A*G*A^-1 = G`, including its full translation lattice.
Representatives differing by multiplication by an element of G, combined with a continuous normalizer translation, describe the same coset; a pure rotation is therefore not listed for a polar group whose own screw or glide operation has the same linear part (P2₁ lists the same cosets as P2).
The identity coset G itself is omitted, but a nonzero pure translation can represent a nontrivial coset and MUST NOT be discarded just because its matrix is identity.
Continuous origin shifts are represented separately by `continuous_normalizer`; this finite list is not all of `N_A(G)/G`.
Only cosets containing an operation that preserves at least one of the seven reference metric families (triclinic to cubic, in reference-setting axes) are listed, which is exactly the cosets with a linear part in the cubic or hexagonal holohedry of the reference axes.
For orthorhombic and higher symmetry this is the complete affine normalizer modulo G and the continuous translations; for triclinic and monoclinic groups the affine normalizer is infinite and the other cosets are omitted.
Special-metric symmetries of a monoclinic or triclinic lattice that are not a reference family in reference axes (for example a = c) are absent, or listed only with a higher family they happen to preserve.
A nonempty `compatible_systems` list means the linear part preserves every metric in at least one listed reference-setting family after transport to the recorded Hall basis.
It need not preserve the actual setting's general metric; that distinction is recorded by `affine_transformation.is_orthogonal`, which means that the operation preserves the general metric of the group's own crystal system and is the same for every record of a coset.
The cosets flagged `is_orthogonal`, together with G, are the generic-metric Euclidean normalizer modulo the continuous translations (`euclidean_normalizer`).
The signed-permutation candidate set is contained in the bounded integer candidate set, but independently chosen coset representatives need not appear as identical affine matrices and vectors in both lists.

**Examples:**

- `[{"hall_entry": "-p_4_2_3", "it_number": 221, "crystal_system": "cubic", "orthogonal_affine_normalizer_cosets": [{"coset_id": 0, "compatible_systems": ["triclinic", "monoclinic", "orthorhombic", "tetragonal", "trigonal", "hexagonal", "cubic"], "affine_transformation": {"matrix": [["-1", "0", "0"], ["0", "-1", "0"], ["0", "0", "-1"]], "vector": ["1/2", "1/2", "1/2"], "xyz": "-x+1/2,-y+1/2,-z+1/2", "det": -1, "is_orthogonal": true}}], "affine_normalizer_cosets": [{"coset_id": 0, "compatible_systems": ["triclinic", "monoclinic", "orthorhombic", "tetragonal", "trigonal", "hexagonal", "cubic"], "affine_transformation": {"matrix": [["-1", "0", "0"], ["0", "-1", "0"], ["0", "0", "-1"]], "vector": ["1/2", "1/2", "1/2"], "xyz": "-x+1/2,-y+1/2,-z+1/2", "det": -1, "is_orthogonal": true}}], "n_orthogonal_cosets": 1, "n_cosets": 1, "n_distinct_orthogonal_cosets": 1, "n_distinct_cosets": 1, "candidate_sets": {"orthogonal_affine_normalizer_cosets": {"candidate_set": "signed_permutation_matrices", "search_hall_entry": "-p_4_2_3", "n_linear_candidates": 48, "n_raw_candidates": 96, "n_coset_representatives_before_metric_filter": 1, "metric_filter": "Listed representatives preserve at least one of the seven reference metric families in reference-setting axes (see compatible_systems); cosets without such an operation are omitted. A coset is listed once for each representative needed to advertise every family that one of its elements preserves (records sharing a coset_id)."}, "affine_normalizer_cosets": {"candidate_set": "bounded_unimodular_integer_matrices", "search_hall_entry": "-p_4_2_3", "n_linear_candidates": 6960, "n_raw_candidates": 96, "n_coset_representatives_before_metric_filter": 1, "metric_filter": "Listed representatives preserve at least one of the seven reference metric families in reference-setting axes (see compatible_systems); cosets without such an operation are omitted. A coset is listed once for each representative needed to advertise every family that one of its elements preserves (records sharing a coset_id).", "bounds": {"det_abs": 1, "max_abs_linear_entry": 1, "basis": "reference_setting"}}}}]`

**Formats:** [[JSON](affine_normalizer_coset_data.json)] [[MD](affine_normalizer_coset_data.md)]

**JSON definition:**

``` json
{
    "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/affine_normalizer_coset_data",
    "$schema": "https://schemas.optimade.org/meta/v1.3/optimade/property_definition.json",
    "title": "Affine normalizer coset data",
    "x-optimade-type": "list",
    "x-optimade-definition": {
        "kind": "property",
        "version": "0.1.0",
        "format": "1.3",
        "name": "affine_normalizer_coset_data",
        "label": "affine_normalizer_coset_data_transformations"
    },
    "x-optimade-unit": "inapplicable",
    "type": [
        "array",
        "null"
    ],
    "description": "Ordered table of bounded affine normalizer coset-representative data for crystallographic space groups, with one item for each Hall setting.\n\nThe affine normalizer of a space group describes affine mappings that send the space group to itself.\nIn practical algorithms this information is useful after a candidate space-group setting has been identified, because additional normalizer representatives can be applied to explore equivalent descriptions, equivalent origin choices, or equivalent embeddings without changing the underlying space group.\nThe representatives are listed modulo the space group G and the continuous normalizer translations, so each listed operation represents an equivalence class of normalizer operations rather than every operation in that class.\n\nThe `orthogonal_affine_normalizer_cosets` list holds the cosets containing an element whose linear part is a signed permutation matrix in reference-setting axes, with representatives chosen among those elements.\nThe `affine_normalizer_cosets` list is generated from a bounded set of unimodular integer linear parts (entries in {-1, 0, 1}, in reference-setting axes) and may include non-orthogonal representatives.\nBoth lists are finite bounded tables and MUST NOT be interpreted as complete infinite affine normalizers.\nEach listed representative carries `compatible_systems`, which states exactly the reference-setting metric families whose every tensor is preserved by its own linear part after transport to the actual Hall basis, and `coset_id`, which identifies its coset.\nA coset is listed with as many records as are needed for every family preserved by some element of the coset to appear in the `compatible_systems` of a record that preserves it, so a list can hold several records with the same `coset_id`; the first record of a coset preserves the most families.\nTo use one operation per coset, take the first record of each `coset_id`; to filter on a target family, take per `coset_id` the first record that lists it.\n\nThe search is done once per space-group type, in the reference (IT-standard) setting named by `search_hall_entry` in `candidate_sets`.\nEvery other setting lists, record by record and in the same order, the conjugates of the reference-setting records through the published setting transform (`spacegroup_setting_transforms`), so all settings of a type have the same cosets, counts, `coset_id` values and annotations, and \"reference-setting axes\" means the axes reached through that transform.\nA Hall entry with two setting labels (the three origin-choice-1 entries of space group 68) is transported with the transform of its primary label.\n\n**Requirements/Conventions**:\n\n- It MUST be a list of dictionaries.\n- The list order MUST match the generator's Hall-setting order.\n- The companion top-level `indicies.hall_symbol_to_affine_normalizer_coset_data` lookup maps normalized Hall entries to zero-based positions in this list; it is not an entry property (see `/defs/v0.1/datasets/indicies`).\n- Each dictionary MUST contain a `hall_entry` value equal to the Hall-entry key used by the companion index.\n- `n_cosets` MUST equal the length of `affine_normalizer_cosets`, and `n_orthogonal_cosets` MUST equal the length of `orthogonal_affine_normalizer_cosets`; both count listed records.\n- `n_distinct_cosets` and `n_distinct_orthogonal_cosets` MUST equal the numbers of distinct `coset_id` values in the two lists; they count cosets.\n- The `coset_id` values of `affine_normalizer_cosets` are 0 to `n_distinct_cosets` - 1; `orthogonal_affine_normalizer_cosets` uses the same identifiers for the same cosets and need not contain all of them; both lists are ordered by `coset_id`.\n- The counts inside `candidate_sets` describe earlier search stages, whose full candidate lists are not stored, rather than the lengths of the final representative lists.\n- Matrix and vector entries inside representatives MUST be exact strings, using integer strings or fraction strings as appropriate.\n- The `candidate_sets` dictionary records generation bookkeeping for the finite candidate searches and is not itself a crystallographic normalizer object.\n\nFor the infinite space group G, an affine map A normalizes G when `A*G*A^-1 = G`, including its full translation lattice.\nRepresentatives differing by multiplication by an element of G, combined with a continuous normalizer translation, describe the same coset; a pure rotation is therefore not listed for a polar group whose own screw or glide operation has the same linear part (P2\u2081 lists the same cosets as P2).\nThe identity coset G itself is omitted, but a nonzero pure translation can represent a nontrivial coset and MUST NOT be discarded just because its matrix is identity.\nContinuous origin shifts are represented separately by `continuous_normalizer`; this finite list is not all of `N_A(G)/G`.\nOnly cosets containing an operation that preserves at least one of the seven reference metric families (triclinic to cubic, in reference-setting axes) are listed, which is exactly the cosets with a linear part in the cubic or hexagonal holohedry of the reference axes.\nFor orthorhombic and higher symmetry this is the complete affine normalizer modulo G and the continuous translations; for triclinic and monoclinic groups the affine normalizer is infinite and the other cosets are omitted.\nSpecial-metric symmetries of a monoclinic or triclinic lattice that are not a reference family in reference axes (for example a = c) are absent, or listed only with a higher family they happen to preserve.\nA nonempty `compatible_systems` list means the linear part preserves every metric in at least one listed reference-setting family after transport to the recorded Hall basis.\nIt need not preserve the actual setting's general metric; that distinction is recorded by `affine_transformation.is_orthogonal`, which means that the operation preserves the general metric of the group's own crystal system and is the same for every record of a coset.\nThe cosets flagged `is_orthogonal`, together with G, are the generic-metric Euclidean normalizer modulo the continuous translations (`euclidean_normalizer`).\nThe signed-permutation candidate set is contained in the bounded integer candidate set, but independently chosen coset representatives need not appear as identical affine matrices and vectors in both lists.",
    "items": {
        "x-optimade-type": "dictionary",
        "x-optimade-unit": "inapplicable",
        "type": [
            "object",
            "null"
        ],
        "description": "One affine-normalizer coset-data row for a single Hall setting.\n\n**Requirements/Conventions**:\n\n- It MUST be a dictionary with the following keys:\n\n    - **hall\\_entry**: REQUIRED; String.\n      Normalized Hall entry identifying the Hall setting represented by this row.\n\n    - **it\\_number**: REQUIRED; Integer.\n      International Tables space-group number of the represented Hall setting.\n\n    - **crystal\\_system**: REQUIRED; String.\n      Crystal system of the represented Hall setting.\n\n    - **orthogonal\\_affine\\_normalizer\\_cosets**: REQUIRED; List of dictionaries.\n      Signed-permutation affine normalizer coset representatives modulo the space group.\n      Each item follows `/defs/v0.1/properties/symmetry/basis_transform`.\n\n    - **affine\\_normalizer\\_cosets**: REQUIRED; List of dictionaries.\n      Bounded affine normalizer coset representatives modulo the space group.\n      Each item follows `/defs/v0.1/properties/symmetry/basis_transform`.\n\n    - **n\\_orthogonal\\_cosets**: REQUIRED; Integer.\n      Number of records in `orthogonal_affine_normalizer_cosets`.\n\n    - **n\\_cosets**: REQUIRED; Integer.\n      Number of records in `affine_normalizer_cosets`.\n\n    - **n\\_distinct\\_orthogonal\\_cosets**: REQUIRED; Integer.\n      Number of cosets in `orthogonal_affine_normalizer_cosets` (distinct `coset_id` values).\n\n    - **n\\_distinct\\_cosets**: REQUIRED; Integer.\n      Number of cosets in `affine_normalizer_cosets` (distinct `coset_id` values).\n\n    - **candidate\\_sets**: REQUIRED; Dictionary.\n      Generator bookkeeping for the finite candidate sets used to produce the two representative lists.",
        "properties": {
            "hall_entry": {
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
            "crystal_system": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/pointgroups/crystal_system",
                "title": "Crystal system",
                "x-optimade-type": "string",
                "x-compatibility": [
                    "https://www.iucr.org/__data/iucr/cifdic_html/2/cif_sym.dic/Ispace_group.crystal_system.html"
                ],
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "crystal_system",
                    "label": "crystal_system_pointgroups"
                },
                "type": [
                    "string",
                    "null"
                ],
                "description": "The crystal system of the space group or point group.\n\nValues use the conventional crystallographic system names.\n\nThis classifies the crystallographic point symmetry, not a measured set of lattice lengths and angles.\nTrigonal groups remain trigonal whether described in hexagonal or rhombohedral axes; use `bravais_type` on a space-group record for the translational lattice type.\nNull denotes unavailable classification, not an additional crystal system.",
                "x-optimade-unit": "inapplicable",
                "enum": [
                    "triclinic",
                    "monoclinic",
                    "orthorhombic",
                    "tetragonal",
                    "trigonal",
                    "hexagonal",
                    "cubic",
                    null
                ],
                "examples": [
                    "triclinic",
                    "monoclinic"
                ]
            },
            "orthogonal_affine_normalizer_cosets": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/orthogonal_affine_normalizer_cosets",
                "title": "Orthogonal affine normalizer cosets",
                "x-optimade-type": "list",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "orthogonal_affine_normalizer_cosets",
                    "label": "orthogonal_affine_normalizer_cosets_transformations"
                },
                "x-optimade-unit": "inapplicable",
                "type": [
                    "array",
                    "null"
                ],
                "description": "Runtime list of orthogonal signed-permutation affine normalizer coset representatives modulo the space group and the continuous normalizer translations.\n\nEach item is one finite listed representative and follows `/defs/v0.1/properties/symmetry/basis_transform`.\nEach item carries `coset_id`, the identifier of its coset; a coset can be listed with several records (metric witnesses, see `compatible_systems`), which share the identifier, and the list is ordered by `coset_id`.\nSelect or group records by the value of `coset_id`, not by list position.\nThe list is a bounded representative table, not a complete infinite affine normalizer.\n\nThe identity coset is excluded; discrete origin-shift cosets with identity linear part can still occur.\nThe exact coordinate action is `x_out = matrix*x_in + vector` in the recorded Hall setting.\nFor the normalization condition, metric annotations, and search scope, see `/defs/v0.1/properties/transformations/affine_normalizer_coset_data`.\nThe example is a record of P3 (No. 143, Hall entry `p_3`).",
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
                },
                "examples": [
                    [
                        {
                            "coset_id": 5,
                            "compatible_systems": [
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
                        }
                    ]
                ]
            },
            "affine_normalizer_cosets": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/affine_normalizer_cosets",
                "title": "Affine normalizer cosets",
                "x-optimade-type": "list",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "affine_normalizer_cosets",
                    "label": "affine_normalizer_cosets_transformations"
                },
                "x-optimade-unit": "inapplicable",
                "type": [
                    "array",
                    "null"
                ],
                "description": "Runtime list of bounded affine normalizer coset representatives modulo the space group and the continuous normalizer translations.\n\nEach item is one finite listed representative and follows `/defs/v0.1/properties/symmetry/basis_transform`.\nEach item carries `coset_id`, the identifier of its coset; a coset can be listed with several records (metric witnesses, see `compatible_systems`), which share the identifier, and the list is ordered by `coset_id`.\nSelect or group records by the value of `coset_id`, not by list position.\nThe list is a bounded representative table, not a complete infinite affine normalizer.\n\nThe identity coset is excluded; discrete origin-shift cosets with identity linear part can still occur.\nThe exact coordinate action is `x_out = matrix*x_in + vector` in the recorded Hall setting.\nFor the normalization condition, metric annotations, and search scope, see `/defs/v0.1/properties/transformations/affine_normalizer_coset_data`.\nThe example is a record of P3 (No. 143, Hall entry `p_3`).",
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
                },
                "examples": [
                    [
                        {
                            "coset_id": 5,
                            "compatible_systems": [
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
                        }
                    ]
                ]
            },
            "n_orthogonal_cosets": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/n_orthogonal_cosets",
                "title": "Number of orthogonal cosets",
                "x-optimade-type": "integer",
                "x-optimade-definition": {
                    "kind": "property",
                    "version": "0.1.0",
                    "format": "1.3",
                    "name": "n_orthogonal_cosets",
                    "label": "n_orthogonal_cosets_transformations"
                },
                "type": [
                    "integer",
                    "null"
                ],
                "description": "Number of orthogonal affine normalizer coset representatives stored for the setting.\n\nThis value MUST equal the length of the `orthogonal_affine_normalizer_cosets` list of the containing record.\nIt counts listed records, not cosets: a coset is listed once for each representative (metric witness) needed to list every metric family preserved by one of its elements, and its records share one `coset_id`.\nThe number of cosets is `n_distinct_orthogonal_cosets`, which is at most this value.\n\nThe trivial space-group coset is excluded; the count is for the bounded, metric-filtered list and is not the cardinality of the full affine-normalizer quotient.",
                "x-optimade-unit": "inapplicable",
                "examples": [
                    47,
                    23
                ]
            },
            "n_cosets": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/n_cosets",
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
            },
            "n_distinct_orthogonal_cosets": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/n_distinct_orthogonal_cosets",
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
            },
            "n_distinct_cosets": {
                "$id": "https://schemas.httk.org/defs/v0.1/properties/transformations/n_distinct_cosets",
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
            },
            "candidate_sets": {
                "x-optimade-type": "dictionary",
                "x-optimade-unit": "inapplicable",
                "type": [
                    "object",
                    "null"
                ],
                "description": "Generator bookkeeping for the finite candidate sets used to produce the stored affine-normalizer coset representatives.\nThis dictionary records how many candidate affine operations were considered before and after quotienting modulo the space group and the continuous normalizer translations and before applying metric-compatibility filters, in which setting the search was done, and which filter was applied.\nEvery setting of a space-group type carries the `candidate_sets` of the search in its reference setting unchanged.",
                "properties": {
                    "orthogonal_affine_normalizer_cosets": {
                        "x-optimade-type": "dictionary",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "object",
                            "null"
                        ],
                        "description": "Candidate-set metadata for the orthogonal signed-permutation representative list.",
                        "properties": {
                            "candidate_set": {
                                "x-optimade-type": "string",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "string",
                                    "null"
                                ],
                                "description": "Name of the linear candidate set used by the generator."
                            },
                            "n_linear_candidates": {
                                "x-optimade-type": "integer",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "integer",
                                    "null"
                                ],
                                "description": "Number of linear matrices in the raw candidate set."
                            },
                            "n_raw_candidates": {
                                "x-optimade-type": "integer",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "integer",
                                    "null"
                                ],
                                "description": "Number of affine candidates generated before deduplication modulo the space group."
                            },
                            "n_coset_representatives_before_metric_filter": {
                                "x-optimade-type": "integer",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "integer",
                                    "null"
                                ],
                                "description": "Number of non-trivial cosets (modulo the space group and the continuous normalizer translations) found by this search before filtering by crystal metric compatibility, one representative each.\nIt is at least the number of cosets listed after the filter (`n_distinct_cosets` or `n_distinct_orthogonal_cosets`), and larger only for triclinic and monoclinic groups."
                            },
                            "search_hall_entry": {
                                "x-optimade-type": "string",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "string",
                                    "null"
                                ],
                                "description": "Hall entry of the reference setting of the space-group type in which this search was done: the IT-standard Hall setting, `to_hall_entry` of the setting transform of the record's `hall_entry`.\nIt is the same for every setting of the type and equals the record's own `hall_entry` only in the reference setting; the lists of other settings are conjugates of the reference-setting lists, not independent searches."
                            },
                            "metric_filter": {
                                "x-optimade-type": "string",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "string",
                                    "null"
                                ],
                                "description": "Human-readable statement of the metric-compatibility filter applied to the list and of how many records a coset gets.\nIt is informational: the filter is the one specified in the description of this property and of `compatible_systems`.\nThe current generator writes one fixed text: \"Listed representatives preserve at least one of the seven reference metric families in reference-setting axes (see compatible_systems); cosets without such an operation are omitted. A coset is listed once for each representative needed to advertise every family that one of its elements preserves (records sharing a coset_id).\""
                            }
                        }
                    },
                    "affine_normalizer_cosets": {
                        "x-optimade-type": "dictionary",
                        "x-optimade-unit": "inapplicable",
                        "type": [
                            "object",
                            "null"
                        ],
                        "description": "Candidate-set metadata for the bounded unimodular-integer representative list.",
                        "properties": {
                            "candidate_set": {
                                "x-optimade-type": "string",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "string",
                                    "null"
                                ],
                                "description": "Name of the linear candidate set used by the generator."
                            },
                            "n_linear_candidates": {
                                "x-optimade-type": "integer",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "integer",
                                    "null"
                                ],
                                "description": "Number of linear matrices in the raw candidate set."
                            },
                            "n_raw_candidates": {
                                "x-optimade-type": "integer",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "integer",
                                    "null"
                                ],
                                "description": "Number of affine candidates generated before deduplication modulo the space group."
                            },
                            "n_coset_representatives_before_metric_filter": {
                                "x-optimade-type": "integer",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "integer",
                                    "null"
                                ],
                                "description": "Number of non-trivial cosets (modulo the space group and the continuous normalizer translations) found by this search before filtering by crystal metric compatibility, one representative each.\nIt is at least the number of cosets listed after the filter (`n_distinct_cosets` or `n_distinct_orthogonal_cosets`), and larger only for triclinic and monoclinic groups."
                            },
                            "search_hall_entry": {
                                "x-optimade-type": "string",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "string",
                                    "null"
                                ],
                                "description": "Hall entry of the reference setting of the space-group type in which this search was done: the IT-standard Hall setting, `to_hall_entry` of the setting transform of the record's `hall_entry`.\nIt is the same for every setting of the type and equals the record's own `hall_entry` only in the reference setting; the lists of other settings are conjugates of the reference-setting lists, not independent searches."
                            },
                            "metric_filter": {
                                "x-optimade-type": "string",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "string",
                                    "null"
                                ],
                                "description": "Human-readable statement of the metric-compatibility filter applied to the list and of how many records a coset gets.\nIt is informational: the filter is the one specified in the description of this property and of `compatible_systems`.\nThe current generator writes one fixed text: \"Listed representatives preserve at least one of the seven reference metric families in reference-setting axes (see compatible_systems); cosets without such an operation are omitted. A coset is listed once for each representative needed to advertise every family that one of its elements preserves (records sharing a coset_id).\""
                            },
                            "bounds": {
                                "x-optimade-type": "dictionary",
                                "x-optimade-unit": "inapplicable",
                                "type": [
                                    "object",
                                    "null"
                                ],
                                "description": "Bounds that define the finite bounded unimodular-integer linear candidate set.",
                                "properties": {
                                    "det_abs": {
                                        "x-optimade-type": "integer",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "integer",
                                            "null"
                                        ],
                                        "description": "Required absolute determinant of every bounded linear candidate."
                                    },
                                    "max_abs_linear_entry": {
                                        "x-optimade-type": "integer",
                                        "x-optimade-unit": "inapplicable",
                                        "type": [
                                            "integer",
                                            "null"
                                        ],
                                        "description": "Maximum absolute value allowed for entries of the bounded integer linear candidates."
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
                "hall_entry": "-p_4_2_3",
                "it_number": 221,
                "crystal_system": "cubic",
                "orthogonal_affine_normalizer_cosets": [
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
                        }
                    }
                ],
                "affine_normalizer_cosets": [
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
                        }
                    }
                ],
                "n_orthogonal_cosets": 1,
                "n_cosets": 1,
                "n_distinct_orthogonal_cosets": 1,
                "n_distinct_cosets": 1,
                "candidate_sets": {
                    "orthogonal_affine_normalizer_cosets": {
                        "candidate_set": "signed_permutation_matrices",
                        "search_hall_entry": "-p_4_2_3",
                        "n_linear_candidates": 48,
                        "n_raw_candidates": 96,
                        "n_coset_representatives_before_metric_filter": 1,
                        "metric_filter": "Listed representatives preserve at least one of the seven reference metric families in reference-setting axes (see compatible_systems); cosets without such an operation are omitted. A coset is listed once for each representative needed to advertise every family that one of its elements preserves (records sharing a coset_id)."
                    },
                    "affine_normalizer_cosets": {
                        "candidate_set": "bounded_unimodular_integer_matrices",
                        "search_hall_entry": "-p_4_2_3",
                        "n_linear_candidates": 6960,
                        "n_raw_candidates": 96,
                        "n_coset_representatives_before_metric_filter": 1,
                        "metric_filter": "Listed representatives preserve at least one of the seven reference metric families in reference-setting axes (see compatible_systems); cosets without such an operation are omitted. A coset is listed once for each representative needed to advertise every family that one of its elements preserves (records sharing a coset_id).",
                        "bounds": {
                            "det_abs": 1,
                            "max_abs_linear_entry": 1,
                            "basis": "reference_setting"
                        }
                    }
                }
            }
        ]
    ]
}
```