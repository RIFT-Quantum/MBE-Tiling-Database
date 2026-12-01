# SQD Graph-Tile Molecular and Crystal Database

## Overview

This repository contains an append-only database for reusable molecular graph fragments, molecular conformers, finite crystal-cell clusters, active-space electronic-structure problems, quantum circuits, IBM Quantum samples, raw bitstrings, SQD post-processing results, and many-body-expansion analyses.

The database is designed around one requirement: a stored quantum experiment should remain useful after QPU access is no longer available. For that reason, the database stores not only aggregated measurement counts but also the individual measured bitstrings for each IBM sample set.

The central scientific workflow is

```text
molecular family / crystal system
        |
        v
parent structure
        |
        v
conformer or finite crystal-cell cluster
        |
        v
graph tiling and overlap terms
        |
        v
deduplicated physical fragment geometries
        |
        v
active-space electronic problem
        |
        v
source and transpiled quantum circuits
        |
        v
IBM Quantum bitstrings + counts
        |
        v
SQD / classical post-processing
        |
        v
reusable energies, corrections, MBE analyses, and benchmarks
```

The database is **append-only by default**. Existing fragment identities, geometries, prepared electronic problems, IBM samples, and results are preserved when the catalog is expanded.

---

## Current scope

The current configured molecular catalog contains:

- **35 molecular families**
- **109 parent molecular definitions**
- **14 built-in finite crystal-cell systems**
- core, extended, high-qubit, and research-only tiers
- linear, branched, cyclic, aromatic, heteroaromatic, fused, functionalized, peptide-like, polymer-like, and nonlinear molecular topologies
- graph-based fragment tilings that support non-linear and cyclic systems
- active-space profiles from 16 to 60 qubits
- a routine production high-qubit tier of **44–52 qubits**
- shot-aware IBM experiments, including support for independent 8,192-shot and 32,768-shot data sets in the same database

A recent working database snapshot reported:

- **109 parent records**
- **11,532 stored physical tile geometries**

Other record counts depend on how many conformers, tilings, active-space problems, IBM runs, and post-processing jobs have been completed. The exact counts should be generated from the released `tile_bank.json` rather than hard-coded into downstream analyses.

---

## Scientific intent

The database is intended for research on:

- fragment-based quantum chemistry;
- graph and motif tiling of molecular systems;
- reusable quantum sampling;
- sample-based quantum diagonalization (SQD);
- active-space benchmarking;
- many-body and linked-cluster expansions;
- fragment transferability across related chemical families;
- shot-convergence and resampling studies;
- quantum/classical error analysis;
- large-fragment and high-qubit feasibility studies;
- finite-cluster solid-state test systems.

The database does **not** assume that a large parent molecule must be solved as one large quantum circuit. Parent size, fragment size, and active-space qubit count are treated as separate quantities.

---

## Database philosophy

### Append-only records

The normal workflow does not delete or silently regenerate historical scientific records.

Existing records are preserved even when they no longer satisfy the current production policy. For example, an older large tiling can remain in the database while being marked

```json
"production_eligible": false
```

This preserves provenance and prevents previous IBM experiments from becoming orphaned.

### Deduplicated physical geometries

A tile occurrence is not the same thing as a physical tile geometry.

A single physical fragment geometry can appear in several molecules, conformers, tilings, or overlap terms. The database therefore stores:

- a contextual `tile_occurrence` record; and
- a deduplicated `tile_geometry` record.

This permits one electronic problem or IBM sample set to be reused by every occurrence that maps to the same geometry.

### Shot-aware quantum experiment identity

IBM hardware work is identified by

```text
(problem_id, scale, shots)
```

rather than only by `(problem_id, scale)`.

Consequently, the following are distinct reusable experiments:

```text
(problem_A, 1.0, 8192)
(problem_A, 1.0, 32768)
(problem_A, 1.6, 32768)
```

Changing the shot count does not overwrite or satisfy a different shot-count experiment.

---

## Repository layout

A complete working release can use the following structure:

```text
repository/
├── README.md
├── LICENSE
├── CITATION.cff
├── environment.yml
├── requirements-lock.txt
├── notebooks/
│   ├── database_builder.ipynb
│   ├── mbe2_mbe3_example.ipynb
│   └── ...
├── sqd_graph_tile_bank/
│   ├── tile_bank.json
│   ├── conformers/
│   │   └── *.xyz
│   ├── tiles/
│   │   └── *.xyz
│   ├── problems/
│   │   └── <problem_id>/
│   │       ├── problem.npz
│   │       └── circuits/
│   │           ├── source_scale_*.qpy
│   │           └── isa_<backend>_scale_*.qpy
│   ├── samples/
│   │   └── sample_<id>/
│   │       ├── bitstrings.json.gz
│   │       └── counts.json.gz
│   ├── ibm_runs/
│   │   └── <campaign>__shots<shots>__<fingerprint>/
│   │       ├── preflight.json
│   │       ├── manifest.json
│   │       ├── jobs.json
│   │       └── compile_report.csv
│   └── ibm_active_run.json
└── checksums/
    └── SHA256SUMS
```

For a public archival release, `ibm_active_run.json` is optional and can be omitted because it is only a pointer to the most recently active local run.

---

## Central index: `tile_bank.json`

`tile_bank.json` is the authoritative index that connects every stored artifact.

The schema version used by the current working database is:

```text
3.0
```

The main top-level collections are:

```text
settings
families
parents
conformers
tilings
tile_occurrences
tile_geometries
campaigns
problems
samples
analyses
parent_results
tile_results
mbe_results
postprocessing
crystal_families
crystals
crystal_clusters
```

Older schema-3 databases can be enriched with newly introduced optional collections without changing existing scientific identifiers.

---

# Data model

## `settings`

Global settings describe the configuration used to build the database. Common entries include:

- basis set;
- default tile lengths;
- protected-bond rules;
- active-space profile definitions;
- LUCJ layers;
- sampling scales;
- current default shot count;
- append-only policy.

Important: the top-level shot setting is a **generation default**, not a statement that every historical sample used the same shot count. The authoritative shot count is stored in each sample record.

---

## `families`

A molecular family groups chemically or topologically related parent molecules.

Typical fields include:

```json
{
  "family_id": "polyethers",
  "label": "Linear polyethers",
  "tier": "core",
  "parent_ids": [
    "polyethers:DEG",
    "polyethers:TEG"
  ]
}
```

Tiers are used to separate routine and experimental database content.

| Tier | Families | Parent definitions |
| --- | --- | --- |
| core | 10 | 35 |
| extended | 20 | 60 |
| research_only | 1 | 3 |
| high_qubit | 4 | 11 |

### Tier meanings

- `core`: chemistry central to the original reusable fragment bank;
- `extended`: additional chemistry for transferability and generalization;
- `high_qubit`: larger parents used to produce practical 44–52-qubit fragment problems;
- `research_only`: scientifically interesting systems that are retained but excluded from routine production workflows when classical convergence or physical interpretation is uncertain.

---

## `parents`

A parent record describes one molecular system before conformer-specific fragmentation.

Typical fields include:

```text
parent_uid
family_id
parent_name
smiles
canonical_smiles
subfamily
generation_seed
formula
molecular_weight
exact_mass
heavy_atom_count
heteroatom_count
element_counts
formal_charge
ring_count
aromatic_ring_count
aliphatic_ring_count
rotatable_bonds
hbond_donors
hbond_acceptors
tpsa_A2
logP
fraction_csp3
chiral_centers
branching_centers
cycle_rank
topology_class
heavy_edges
protected_edges
configured_tile_lengths
conformer_uids
functional_group_counts
```

Parent IDs follow the convention

```text
<family_id>:<parent_name>
```

Example:

```text
polyethers:PEG8
```

---

## `conformers`

A conformer record links a parent molecule to a stored 3D geometry.

Typical fields include:

```text
conformer_uid
family_id
parent_uid
parent_name
conformer_id
energy_rank
mmff_kcal
mmff_relative_kcal
xyz_path
tiling_ids
heavy_radius_gyration_A
min_heavy_distance_A
max_heavy_distance_A
shape_eigenvalues_A2
```

Conformer IDs follow the convention

```text
<parent_uid>:cNNN
```

Example:

```text
polyethers:PEG8:c000
```

Conformer XYZ files are stored under:

```text
sqd_graph_tile_bank/conformers/
```

---

## `tilings`

A tiling describes one graph-fragment decomposition of one conformer at one requested tile length.

Typical fields include:

```text
tiling_id
family_id
parent_uid
parent_name
conformer_uid
conformer_id
energy_rank
tile_length
valid
production_eligible
reason
formula_parent
formula_reconstructed
term_occurrence_ids
main_count
overlap_count
term_count
coefficient_l1
coefficient_sum
max_abs_coefficient
unique_motif_count
unique_geometry_count
main_geometry_count
overlap_geometry_count
parent_baseline_method
tile_baseline_method
recommended_solver_by_kind
```

Tiling IDs follow the convention

```text
<conformer_uid>:graph:L<tile_length>
```

Example:

```text
linear_alkanes:hexane:c000:graph:L5
```

A tiling can remain in the database with `valid=false` or `production_eligible=false`. This is deliberate and preserves provenance.

---

## `tile_occurrences`

A tile occurrence is a fragment term in a particular tiling.

It stores contextual information such as:

```text
occurrence_id
geometry_id
tiling_id
family_id
family_tier
parent_uid
parent_name
conformer_uid
conformer_id
energy_rank
tile_length
kind
coefficient
heavy_atom_ids
heavy_atom_count
motif_smiles
graph_signature
torsion_signature
formula
functional_group_counts
heavy_element_counts
heteroatom_count
aromatic_atom_count
induced_edge_count
cut_bond_count
boundary_atom_count
graph_diameter
cycle_rank
max_induced_degree
branching_centers
cut_bond_types
heavy_radius_gyration_A
min_heavy_distance_A
max_heavy_distance_A
shape_eigenvalues_A2
```

`kind` is normally one of:

```text
main
overlap
```

The coefficient is an integer inclusion-exclusion / Möbius coefficient and is not restricted to ±1 for nonlinear graphs.

---

## `tile_geometries`

`tile_geometries` stores deduplicated physical fragment geometries.

Typical fields include:

```text
geometry_id
geometry_hash
xyz_path
formula
atom_count
heavy_atom_count
element_counts
heavy_radius_gyration_A
source_occurrence_ids
reuse_count
source_type
```

A geometry can be reused by many tile occurrences.

### Geometry identity

The current implementation hashes:

- atomic symbols;
- coordinates rounded to 6 decimal places;
- a deterministic JSON representation;

using SHA-256 and stores the first 20 hexadecimal characters.

The ID format is:

```text
geom:<geometry_hash>
```

The hash identifies the stored numerical geometry, not a constitutional isomer independent of conformation.

---

# Graph-fragment construction

## Main tiles

For a requested tile length `L`, main tiles are connected induced subgraphs of exactly `L` heavy atoms.

This construction is graph-based rather than chain-specific, so it supports:

- linear systems;
- branched molecules;
- rings;
- fused structures;
- heterocycles;
- functionalized molecules;
- nonlinear topologies.

## Protected bonds

By default:

```text
multiple bonds: protected
aromatic bonds: protected
non-aromatic ring single bonds: cuttable
```

The corresponding working defaults are conceptually:

```python
PROTECT_MULTIPLE_BONDS = True
PROTECT_AROMATIC_BONDS = True
PROTECT_RING_BONDS = False
```

A protected heavy-heavy bond may not be split across a fragment boundary.

## Hydrogen capping

Cuttable single-bond boundaries are capped to generate closed-shell finite fragments where possible.

The database therefore stores the actual capped fragment XYZ geometry used for the electronic-structure calculation, not only the original heavy-atom subgraph.

## Overlap terms

Overlap terms are generated from intersections of main fragments and compressed using inclusion-exclusion / Möbius coefficients.

For a general nonlinear graph, coefficients can be:

```text
-2, -1, +1, +2, ...
```

The database does not assume the linear-chain special case.

## Large-fragment safeguard

Production fragment sizes are deliberately bounded.

The routine high-qubit workflow uses practical graph fragments rather than equating the number of heavy atoms with the number of qubits.

The current production policy is:

```text
maximum routine graph tile length: L = 12
routine high-qubit active-space range: 44–52 qubits
```

Larger historical or research-only records can remain in the database without being selected for production.

---

# Molecular catalog

The configured molecular catalog contains all of the following families and parent definitions.

| Family ID | Description | Tier | Parents | Configured tile lengths | Parent records |
| --- | --- | --- | --- | --- | --- |
| linear_alkanes | Linear alkanes | core | 3 | default / parent-specific | butane, hexane, octane |
| branched_alkanes | Branched alkanes | core | 3 | default / parent-specific | isobutane, isopentane, neopentane |
| cycloalkanes | Cycloalkanes | core | 4 | default / parent-specific | cyclobutane, cyclopentane, cyclohexane, methylcyclohexane |
| alcohols | Alcohols | core | 4 | default / parent-specific | butan_1_ol, butan_2_ol, isobutanol, tert_butanol |
| polyols | Polyols | core | 4 | default / parent-specific | ethylene_glycol, propane_1_2_diol, propane_1_3_diol, glycerol |
| ethers | Ethers | core | 4 | default / parent-specific | dimethyl_ether, diethyl_ether, methyl_tert_butyl_ether, tetrahydrofuran |
| polyethers | Linear polyethers | core | 4 | default / parent-specific | DEG, TEG, PEG4, PEG8 |
| carbonyls | Aldehydes and ketones | core | 3 | default / parent-specific | propanal, acetone, cyclohexanone |
| esters | Esters | core | 3 | default / parent-specific | methyl_acetate, ethyl_acetate, methyl_propionate |
| amines | Amines | core | 3 | default / parent-specific | propylamine, isopropylamine, triethylamine |
| alkenes | Alkenes | extended | 5 | 3, 4, 5 | propene, but_1_ene, trans_2_butene, cis_2_butene, isobutene |
| conjugated_dienes | Conjugated dienes | extended | 3 | 4, 5, 6 | butadiene, isoprene, pentadiene_1_3 |
| carboxylic_acids | Carboxylic acids | extended | 4 | 4, 5, 6, 7 | acetic_acid, propionic_acid, butyric_acid, lactic_acid |
| amides | Amides | extended | 4 | 3, 4, 5, 6 | acetamide, propionamide, n_methylacetamide, urea |
| nitriles | Nitriles | extended | 4 | 3, 4, 5, 6 | acetonitrile, propionitrile, butyronitrile, isobutyronitrile |
| substituted_aromatics | Aromatic and substituted aromatic molecules | extended | 6 | 6, 7, 8 | benzene, toluene, ethylbenzene, phenol, anisole, aniline |
| heteroaromatics | Heteroaromatics | extended | 4 | 5, 6, 7 | pyridine, pyrrole, furan, imidazole |
| saturated_heterocycles | Saturated heterocycles | extended | 3 | 5, 6, 7 | piperidine, morpholine, dioxane_1_4 |
| amino_alcohols | Amino alcohols | extended | 2 | 4, 5, 6, 7 | ethanolamine, aminopropanol_2 |
| fused_aromatics | Fused aromatic systems | extended | 2 | 10, 14 | naphthalene, anthracene |
| epoxides | Epoxides | extended | 2 | 3, 4, 5 | ethylene_oxide, propylene_oxide |
| diamines | Diamines | extended | 3 | 4, 5, 6, 7 | ethylenediamine, propane_1_3_diamine, n_n_dimethylethylenediamine |
| lactones | Lactones | extended | 2 | 5, 6, 7 | gamma_butyrolactone, delta_valerolactone |
| lactams | Lactams | extended | 2 | 5, 6, 7 | pyrrolidin_2_one, piperidin_2_one |
| neutral_amino_acids | Neutral amino-acid forms | extended | 3 | 4, 5, 6, 7 | glycine, alanine, serine |
| aromatic_carbonyls | Aromatic carbonyl compounds | extended | 2 | 6, 7, 8, 9 | benzaldehyde, acetophenone |
| bicyclic_hydrocarbons | Bicyclic hydrocarbons | extended | 2 | 5, 6, 7, 8 | norbornane, decalin |
| fused_heteroaromatics | Fused heteroaromatics | extended | 2 | 9, 10 | indole, quinoline |
| fluorinated_organics | Fluorinated organics | extended | 3 | 3, 4, 5, 6 | fluoroethane, difluoroethane_1_2, trifluoroethanol |
| cyclic_carbonates | Cyclic carbonates | extended | 2 | 5, 6, 7 | ethylene_carbonate, propylene_carbonate |
| large_acenes | Large linear acenes | research_only | 3 | default / parent-specific | pentacene, hexacene, heptacene |
| crown_ethers | Crown ethers | high_qubit | 3 | 8, 10, 12 | 12_crown_4, 15_crown_5, 18_crown_6 |
| large_flexible_chains | Large flexible hydrocarbon chains | high_qubit | 4 | 8, 10, 12 | decane, dodecane, tetradecane, hexadecane |
| peptide_oligomers | Small peptide-like oligomers | high_qubit | 2 | default / parent-specific | diglycine, triglycine |
| large_polyethers | Large linear polyethers | high_qubit | 2 | 8, 10, 12 | PEG6, PEG10 |

### Notes on the catalog

- Core families use the normal default tile-length policy unless a parent has an explicit override.
- `PEG8` has an explicit expanded set of tile lengths to support practical high-qubit fragments.
- Some aromatic families require larger tiles because aromatic bonds are protected.
- `fused_aromatics` contains catalog tilings larger than the routine production ceiling; such records can exist but are not automatically production-eligible.
- Large acenes are retained as `research_only` because strong correlation and classical-reference convergence require separate treatment.

---

# Crystal catalog

The database also contains finite crystal-cell test systems.

These are **finite clusters**, not periodic electronic-structure calculations.

| Crystal ID | Family | Prototype | Species | a (Å) | Formula units | Feasibility | Recommended first QPU candidate |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LiH_rocksalt | ionic_crystals | rocksalt | Li/H | 4.08 | 4 | recommended | yes |
| LiF_rocksalt | ionic_crystals | rocksalt | Li/F | 4.03 | 4 | recommended | yes |
| NaF_rocksalt | ionic_crystals | rocksalt | Na/F | 4.63 | 4 | recommended | yes |
| LiCl_rocksalt | ionic_crystals | rocksalt | Li/Cl | 5.14 | 4 | recommended | yes |
| NaCl_rocksalt | ionic_crystals | rocksalt | Na/Cl | 5.64 | 4 | recommended | yes |
| MgO_rocksalt | ionic_crystals | rocksalt | Mg/O | 4.21 | 4 | recommended | yes |
| MgS_rocksalt | ionic_crystals | rocksalt | Mg/S | 5.2 | 4 | moderate | yes |
| CaO_rocksalt | ionic_crystals | rocksalt | Ca/O | 4.81 | 4 | moderate | yes |
| CaF2_fluorite | ionic_crystals | fluorite | Ca/F | 5.46 | 4 | moderate | yes |
| Li2O_antifluorite | ionic_crystals | antifluorite | Li/O | 4.62 | 4 | moderate | yes |
| BN_zincblende | covalent_crystals | zincblende | B/N | 3.62 | 4 | screening_only | no |
| SiC_zincblende | covalent_crystals | zincblende | Si/C | 4.36 | 4 | screening_only | no |
| C_diamond | covalent_crystals | diamond | C | 3.57 | 8 | screening_only | no |
| Si_diamond | covalent_crystals | diamond | Si | 5.43 | 8 | screening_only | no |

## Crystal interpretation

For built-in crystal entries:

- the conventional cell is converted to a finite atomic cluster;
- the geometry is stored in the same `tile_geometries` infrastructure as molecular fragments;
- the electronic Hamiltonian is finite-cluster, not PBC;
- `periodic_energy_claim` is explicitly false.

Small ionic cells are the most appropriate first candidates for the current workflow.

Covalent systems such as diamond, cubic BN, and SiC are tagged as screening-only because a bare conventional cell breaks periodic covalent bonds at the boundary. Embedded, capped, or genuinely periodic treatments are preferred before drawing solid-state conclusions.

## CIF import

User-supplied CIF files can also be registered through ASE.

When a CIF is imported:

- the original cell matrix can be stored;
- PBC flags can be stored;
- the electronic calculation remains a finite-cluster calculation unless a separate periodic workflow is implemented.

---

# Electronic-structure problems

## `problems`

Each prepared electronic problem is tied to one physical geometry and one active-space profile.

Typical fields include:

```text
problem_id
geometry_id
basis
active_profile
active_occ
active_vir
norb
nalpha
nbeta
qubits
determinant_dimension
E_MP2_active
MP2_correlation_energy
t1_norm
t2_norm
t1_diagnostic
orbital_gap
initializer
rhf_method
ccsd_attempted
ccsd_converged
preparation_protocol
postprocess_feasible
problem_npz
source_circuits
status
reason
created_utc
```

### Problem identity

A problem ID is generated from:

```text
geometry_id
basis
active profile
active occupied orbitals
active virtual orbitals
```

using a deterministic SHA-256-derived hash.

This means the same geometry can have several different electronic problems.

---

## Active-space profiles

The configured active-space profiles are:

| Profile | Active occupied | Active virtual | Active electrons | Spatial orbitals | Qubits | Production role |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| `cas8e8o` | 4 | 4 | 8 | 8 | 16 | small-tile fallback |
| `cas12e12o` | 6 | 6 | 12 | 12 | 24 | normal representative bank |
| `cas16e16o` | 8 | 8 | 16 | 16 | 32 | available |
| `cas18e18o` | 9 | 9 | 18 | 18 | 36 | available |
| `cas22e22o` | 11 | 11 | 22 | 22 | 44 | production high-qubit |
| `cas24e24o` | 12 | 12 | 24 | 24 | 48 | production high-qubit |
| `cas26e26o` | 13 | 13 | 26 | 26 | 52 | production high-qubit |
| `cas28e28o` | 14 | 14 | 28 | 28 | 56 | experimental, disabled by default |
| `cas30e30o` | 15 | 15 | 30 | 30 | 60 | experimental, disabled by default |

The number of qubits is twice the number of spatial active orbitals.

It is **not** inferred from the number of heavy atoms in a graph tile.

---

## Classical preparation policy

The production workflow is designed to avoid sending QPU jobs that later become impossible to process classically.

The preparation logic includes:

1. RHF;
2. a Newton-SCF retry if normal RHF does not converge;
3. active-space integral construction;
4. active-space MP2;
5. CCSD amplitudes through the routine 48-qubit range when convergence is practical;
6. MP2-amplitude fallback when CCSD does not converge;
7. MP2 initialization by default for the 52-qubit production tier;
8. persistent recording of failed or incompatible preparations.

A geometry is not considered QPU-ready merely because a circuit can be constructed.

---

# Quantum circuits

The current quantum state-preparation circuit is a spin-balanced LUCJ/UCJ-style circuit generated with `ffsim` and Qiskit.

The working configuration includes:

```text
layers: 2
scales: 1.0, 1.6
```

Each prepared problem can therefore have multiple source circuits, one per scale.

Source circuits are stored as QPY:

```text
problems/<problem_id>/circuits/source_scale_1.000.qpy
problems/<problem_id>/circuits/source_scale_1.600.qpy
```

Transpiled ISA circuits can also be stored:

```text
isa_<backend>_scale_<scale>.qpy
```

Because QPY compatibility can depend on Qiskit version, public releases should include an exact environment lock file.

---

# IBM Quantum runs

Hardware runs are organized in content-addressed folders.

Example:

```text
ibm_runs/
└── representative_multifamily__shots32768__<fingerprint>/
```

Each run folder can contain:

### `preflight.json`

Backend and budget information, including:

```text
campaign_id
backend
desired_work_pairs
completed_ibm_pairs_reused
new_work_pairs
shots_avoided
shots_per_pub
new_requested_shots
planned_jobs
estimated_qpu_seconds
estimated_qpu_minutes
```

### `manifest.json`

One entry per compiled PUB, including:

```text
manifest_index
problem_id
geometry_id
active_profile
scale
shots
isa_path
depth
two_qubit_gates
circuit_duration_s
```

### `jobs.json`

IBM Runtime submission ledger containing the submitted job IDs and manifest-index mapping.

### `compile_report.csv`

Human-readable compilation summary.

---

# Quantum sample storage

## `samples`

A sample record describes one saved measurement data set.

Typical fields include:

```text
sample_id
problem_id
source
backend
job_id
manifest_index
scale
shots
requested_shots
particle_number_valid_fraction
unique_bitstrings
top_probability
shannon_entropy_bits
effective_support_ipr
circuit_metadata
job_quantum_seconds
bitstrings_json_gz
counts_json_gz
isa_qpy
versions
created_utc
```

## Raw bitstrings

The database stores every measured bitstring individually:

```text
samples/sample_<id>/bitstrings.json.gz
```

For a 32,768-shot experiment this file contains 32,768 entries, including repeated outcomes.

Conceptually:

```json
[
  "001011001...",
  "001011001...",
  "101010110..."
]
```

## Aggregated counts

The same sample also stores the frequency histogram:

```text
samples/sample_<id>/counts.json.gz
```

Conceptually:

```json
{
  "001011001...": 153,
  "101010110...": 87
}
```

Both representations are retained.

This enables:

- SQD reconstruction;
- bootstrapping;
- shot thinning;
- artificial lower-shot experiments;
- resampling;
- convergence analysis;
- distribution statistics;
- particle-number filtering;

without returning to the QPU.

## Bitstring convention

The database validation logic treats a `2*norb` measured bitstring as two spin blocks.

For particle-number validation, the current convention interprets:

```text
left half  -> beta occupation
right half -> alpha occupation
```

Users who transform bitstrings independently should preserve or explicitly remap this convention.

---

# Sample statistics

Each IBM sample can include derived diagnostics such as:

- particle-number-valid fraction;
- number of unique bitstrings;
- highest observed outcome probability;
- Shannon entropy in bits;
- inverse-participation-style effective support;
- circuit depth;
- two-qubit gate count;
- circuit duration;
- active-space profile;
- IBM quantum usage estimate.

`job_quantum_seconds` is job-level metadata and should **not** be summed once per sample if several sample records came from the same IBM job.

---

# Campaigns

## Representative multifamily campaign

The normal campaign is:

```text
representative_multifamily
```

It selects representative physical tile geometries from core and extended families while deduplicating geometries and preferring diversity across parents.

The normal active-space policy is:

```text
CAS(12e,12o) / 24 qubits
```

with

```text
CAS(8e,8o) / 16 qubits
```

as a fallback for fragments that are too small to support the 24-qubit profile.

## Production high-qubit campaign

The high-qubit campaign is:

```text
high_qubit_references
```

The production range is:

```text
44 qubits
48 qubits
52 qubits
```

The goal is not simply to maximize qubit count. A production entry should remain tractable through classical preparation and SQD reconstruction.

56- and 60-qubit profiles remain defined for explicit future experiments but are disabled by default.

---

# SQD post-processing

The database supports Sample-Based Quantum Diagonalization using stored IBM bitstrings.

A post-processing record can store:

```text
postprocess_id
problem_id
geometry_id
shots
scales
qubits
protocol
status
energy
tile_result_id
successful_config
attempt_index
history_length
failed_attempts
updated_utc
```

Typical statuses include:

```text
complete
failed
excluded
no_samples_at_target_shots
no_prepared_problem
reused_postprocessing
previous_postprocess_failure
```

The adaptive production workflow reduces selected-CI reconstruction size as the active-space qubit count increases so that one difficult case does not terminate the entire database-processing run.

A failed SQD reconstruction is stored as a failed record and processing continues.

---

# MBE and linked-cluster analyses

The graph tilings provide integer inclusion-exclusion coefficients that can be used for:

- fragment correction schemes;
- linked-cluster expansions;
- MBE-like reconstructions;
- MBE2 / MBE3 comparisons;
- SQD-refined fragment energies.

The database distinguishes:

- main fragment terms;
- overlap terms;
- parent baseline energies;
- active-space baseline energies;
- high-level fragment results.

One available reconstruction form is conceptually:

```text
E_hybrid
=
E_parent_baseline
+
Σ_i c_i (E_i_high - E_i_baseline)
```

where `c_i` is the stored tiling coefficient.

For research using MBE nomenclature, the exact expansion definition should always be reported. A graph-based hydrogen-capped MBE2/MBE3 is not identical to the radical-fragment MBE2 formulation used in other work.

---

# Results collections

## `parent_results`

Stores whole-parent classical reference results, for example MP2 energies.

## `tile_results`

Stores high-level results tied to one prepared electronic problem, such as:

```text
FCI
SQD
```

with optional sample-source metadata.

## `mbe_results`

Stores reconstructed tiling or MBE results, including the parent reference and solver configuration.

## `postprocessing`

Stores the persistent status and output of SQD reconstruction campaigns.

## `analyses`

Reserved for additional derived analyses that should remain associated with the database.

---

# Record identity and provenance

The database uses deterministic or content-derived identifiers wherever possible.

| Object | Identity strategy |
| --- | --- |
| Family | stable human-readable `family_id` |
| Parent | `<family_id>:<parent_name>` |
| Conformer | `<parent_uid>:cNNN` |
| Tiling | `<conformer_uid>:graph:L<length>` |
| Tile occurrence | tiling ID + term index + geometry hash prefix |
| Physical geometry | SHA-256-derived hash of atom symbols and rounded coordinates |
| Electronic problem | geometry + basis + active profile + active occupied/virtual orbitals |
| IBM work | `(problem_id, scale, shots)` |
| IBM run | campaign + shot count + content fingerprint |
| Sample | deterministic hash for IBM job/manifest position or source-specific identity |
| Post-processing | problem + shots + scales + protocol |

This structure is intended to make data reuse explicit and auditable.

---

# Data integrity and audit rules

A public release should verify at least the following.

## Formula reconstruction

For every valid tiling:

```text
Σ_i c_i * fragment_formula_i == parent_formula
```

must hold.

## Geometry files

Every `xyz_path` referenced by the JSON index should exist.

## Problem files

Every prepared problem should have:

```text
problem.npz
source circuit(s)
```

unless the record explicitly documents a missing historical cache.

## Sample integrity

For each sample:

```text
len(bitstrings) == shots
sum(counts.values()) == shots
```

should hold for ordinary complete samples.

## Shot-aware uniqueness

A 65,536-shot experiment must never be interpreted as the same record as a 32,768-shot experiment.

## Reuse checks

Existing completed IBM work should be subtracted before a new manifest is constructed.

---

# Quick database audit

The following Python snippet reports the current database size:

```python
import json
from pathlib import Path

bank_path = Path("sqd_graph_tile_bank/tile_bank.json")
bank = json.loads(bank_path.read_text())

collections = [
    "families",
    "parents",
    "conformers",
    "tilings",
    "tile_occurrences",
    "tile_geometries",
    "crystals",
    "campaigns",
    "problems",
    "samples",
    "parent_results",
    "tile_results",
    "mbe_results",
    "postprocessing",
]

for name in collections:
    print(f"{name:20s} {len(bank.get(name, {})):8d}")
```

IBM shot counts can be audited with:

```python
shot_counts = sorted({
    int(sample["shots"])
    for sample in bank["samples"].values()
    if sample.get("source") == "ibm"
    and sample.get("shots") is not None
})

print("IBM shot counts:", shot_counts)
```

---

# Reproducibility

A public release should include exact package versions.

The workflow depends on software including:

```text
Python
NumPy
pandas
RDKit
PySCF
Qiskit
qiskit-ibm-runtime
ffsim
qiskit-addon-sqd
python-dotenv
matplotlib
ASE                # optional, for CIF import
```

Sample records already contain a `versions` field for several important packages.

For archival reproducibility, also include an environment lock file, for example:

```bash
conda env export > environment.yml
python -m pip freeze > requirements-lock.txt
```

QPY circuit files are version-sensitive. The release should therefore preserve the exact Qiskit/Qiskit Runtime versions used to write them.

---

# Recommended public-release contents

## Full reproducibility release

Include:

```text
tile_bank.json
conformer XYZ files
tile XYZ files
problem NPZ files
source QPY circuits
ISA QPY circuits
raw bitstrings
aggregated counts
IBM manifests
compile reports
job ledgers
analysis notebooks
environment lock
checksums
README
license
citation metadata
```

## Lightweight data release

If file size is a concern, a smaller release can include:

```text
tile_bank.json
conformer XYZ files
tile XYZ files
problem NPZ files
raw bitstrings
aggregated counts
analysis notebooks
environment lock
```

ISA circuits and historical run folders can be archived separately.

Raw bitstrings are scientifically valuable and should be retained whenever feasible because they permit future resampling and SQD reconstruction without QPU access.

---

# Security and information that must not be published

**Never publish the local `.env` file.**

The working environment can contain:

```text
IBM_QUANTUM_TOKEN
IBM_QUANTUM_CRN
```

These are credentials and must remain private.

Before public release, search the repository for secrets:

```bash
grep -R "IBM_QUANTUM_TOKEN" .
grep -R "IBM_QUANTUM_CRN" .
grep -R "token=" .
```

Also inspect:

- notebook outputs;
- shell history copied into documentation;
- hidden files;
- local absolute paths;
- private repository URLs;
- unpublished dataset URLs;
- service credentials.

IBM job IDs and backend names are useful provenance metadata but should be reviewed against the applicable provider and project-sharing policies before publication.

---

# Local paths

Generated notebooks may print absolute local paths such as:

```text
/media/.../sqd_graph_tile_bank/tile_bank.json
```

These paths are not part of the scientific data model.

Public notebooks should preferably use repository-relative paths:

```python
ROOT = Path("sqd_graph_tile_bank")
```

Notebook outputs containing private or machine-specific paths should be cleared or sanitized before release.

---

# Checksums and archival integrity

For a public data archive, generate SHA-256 checksums:

```bash
find sqd_graph_tile_bank -type f -print0 \
  | sort -z \
  | xargs -0 sha256sum > SHA256SUMS
```

Publish the checksum file alongside the archive.

For large releases, consider versioned archives:

```text
sqd-graph-tile-database-v1.0.0.tar.zst
SHA256SUMS
```

---

# Versioning

Recommended semantic versioning:

```text
MAJOR.MINOR.PATCH
```

Suggested interpretation:

- `MAJOR`: schema or scientific-definition change that can alter record interpretation;
- `MINOR`: new families, crystals, samples, campaigns, or analysis fields added append-only;
- `PATCH`: bug fixes, documentation, or metadata corrections that do not alter scientific identity.

The JSON `schema_version` is separate from the public dataset release version.

---

# Public-release metadata

Before publication, add:

## `CITATION.cff`

At minimum:

```yaml
cff-version: 1.2.0
message: "If you use this database, please cite it."
title: "SQD Graph-Tile Molecular and Crystal Database"
authors:
  - family-names: "<family name>"
    given-names: "<given name>"
version: "1.0.0"
date-released: "YYYY-MM-DD"
repository-code: "<repository URL>"
doi: "<dataset DOI, if assigned>"
```

## Dataset DOI

A DOI can be assigned through services such as Zenodo or another institutional/data repository.

Use the DOI of the archived database release rather than only a mutable Git branch when citing results.

---

# License

A license must be selected explicitly before public release.

A common arrangement is:

- source code and notebooks: MIT, BSD-3-Clause, or Apache-2.0;
- generated research data: CC BY 4.0 or another institutionally approved data license.

Do not add a license retroactively without confirming that all contributors and upstream-data terms permit it.

---

# Suggested citation text

Until a DOI is assigned, use a temporary citation of the form:

```text
Author(s), "SQD Graph-Tile Molecular and Crystal Database,"
version X.Y.Z, repository/archive, year.
```

Replace this with the final DOI-backed citation before publication.

---

# Known limitations

1. **Finite basis.** The current database primarily uses STO-3G for tractable benchmarking. Energies should not be interpreted as basis-set-limit values.

2. **Finite crystal clusters.** Built-in crystal systems are not periodic electronic-structure calculations.

3. **Fragment boundary model.** Molecular graph cuts are hydrogen capped. Results depend on this boundary model.

4. **Protected bonds.** Multiple and aromatic bonds are protected by default, which affects available fragment sizes.

5. **Active-space dependence.** SQD and active-space reference results depend on the active-space definition.

6. **High-qubit classical cost.** A circuit being executable on a QPU does not imply that classical preparation or SQD reconstruction will be inexpensive.

7. **Strong correlation.** Large acenes and other multireference systems require additional care and are retained as research-only rather than routine production entries.

8. **QPY portability.** Serialized Qiskit circuits can be version-sensitive.

9. **Hardware evolution.** Backend names, calibrations, transpilation, and hardware quality change over time. Sample metadata should therefore be treated as part of the experimental provenance.

10. **Job-level QPU usage.** `job_quantum_seconds` can be repeated on several sample records associated with one job and must not be naively summed per sample.

11. **Shot pooling.** Different shot-count experiments should not be merged unless explicitly intended.

12. **MBE terminology.** Graph-based hydrogen-capped MBE/linked-cluster expansions and radical-fragment MBE formulations are distinct methods and should not be conflated.

---

# Molecular family inventory

| Family ID | Description | Tier | Parents | Configured tile lengths | Parent records |
| --- | --- | --- | --- | --- | --- |
| linear_alkanes | Linear alkanes | core | 3 | default / parent-specific | butane, hexane, octane |
| branched_alkanes | Branched alkanes | core | 3 | default / parent-specific | isobutane, isopentane, neopentane |
| cycloalkanes | Cycloalkanes | core | 4 | default / parent-specific | cyclobutane, cyclopentane, cyclohexane, methylcyclohexane |
| alcohols | Alcohols | core | 4 | default / parent-specific | butan_1_ol, butan_2_ol, isobutanol, tert_butanol |
| polyols | Polyols | core | 4 | default / parent-specific | ethylene_glycol, propane_1_2_diol, propane_1_3_diol, glycerol |
| ethers | Ethers | core | 4 | default / parent-specific | dimethyl_ether, diethyl_ether, methyl_tert_butyl_ether, tetrahydrofuran |
| polyethers | Linear polyethers | core | 4 | default / parent-specific | DEG, TEG, PEG4, PEG8 |
| carbonyls | Aldehydes and ketones | core | 3 | default / parent-specific | propanal, acetone, cyclohexanone |
| esters | Esters | core | 3 | default / parent-specific | methyl_acetate, ethyl_acetate, methyl_propionate |
| amines | Amines | core | 3 | default / parent-specific | propylamine, isopropylamine, triethylamine |
| alkenes | Alkenes | extended | 5 | 3, 4, 5 | propene, but_1_ene, trans_2_butene, cis_2_butene, isobutene |
| conjugated_dienes | Conjugated dienes | extended | 3 | 4, 5, 6 | butadiene, isoprene, pentadiene_1_3 |
| carboxylic_acids | Carboxylic acids | extended | 4 | 4, 5, 6, 7 | acetic_acid, propionic_acid, butyric_acid, lactic_acid |
| amides | Amides | extended | 4 | 3, 4, 5, 6 | acetamide, propionamide, n_methylacetamide, urea |
| nitriles | Nitriles | extended | 4 | 3, 4, 5, 6 | acetonitrile, propionitrile, butyronitrile, isobutyronitrile |
| substituted_aromatics | Aromatic and substituted aromatic molecules | extended | 6 | 6, 7, 8 | benzene, toluene, ethylbenzene, phenol, anisole, aniline |
| heteroaromatics | Heteroaromatics | extended | 4 | 5, 6, 7 | pyridine, pyrrole, furan, imidazole |
| saturated_heterocycles | Saturated heterocycles | extended | 3 | 5, 6, 7 | piperidine, morpholine, dioxane_1_4 |
| amino_alcohols | Amino alcohols | extended | 2 | 4, 5, 6, 7 | ethanolamine, aminopropanol_2 |
| fused_aromatics | Fused aromatic systems | extended | 2 | 10, 14 | naphthalene, anthracene |
| epoxides | Epoxides | extended | 2 | 3, 4, 5 | ethylene_oxide, propylene_oxide |
| diamines | Diamines | extended | 3 | 4, 5, 6, 7 | ethylenediamine, propane_1_3_diamine, n_n_dimethylethylenediamine |
| lactones | Lactones | extended | 2 | 5, 6, 7 | gamma_butyrolactone, delta_valerolactone |
| lactams | Lactams | extended | 2 | 5, 6, 7 | pyrrolidin_2_one, piperidin_2_one |
| neutral_amino_acids | Neutral amino-acid forms | extended | 3 | 4, 5, 6, 7 | glycine, alanine, serine |
| aromatic_carbonyls | Aromatic carbonyl compounds | extended | 2 | 6, 7, 8, 9 | benzaldehyde, acetophenone |
| bicyclic_hydrocarbons | Bicyclic hydrocarbons | extended | 2 | 5, 6, 7, 8 | norbornane, decalin |
| fused_heteroaromatics | Fused heteroaromatics | extended | 2 | 9, 10 | indole, quinoline |
| fluorinated_organics | Fluorinated organics | extended | 3 | 3, 4, 5, 6 | fluoroethane, difluoroethane_1_2, trifluoroethanol |
| cyclic_carbonates | Cyclic carbonates | extended | 2 | 5, 6, 7 | ethylene_carbonate, propylene_carbonate |
| large_acenes | Large linear acenes | research_only | 3 | default / parent-specific | pentacene, hexacene, heptacene |
| crown_ethers | Crown ethers | high_qubit | 3 | 8, 10, 12 | 12_crown_4, 15_crown_5, 18_crown_6 |
| large_flexible_chains | Large flexible hydrocarbon chains | high_qubit | 4 | 8, 10, 12 | decane, dodecane, tetradecane, hexadecane |
| peptide_oligomers | Small peptide-like oligomers | high_qubit | 2 | default / parent-specific | diglycine, triglycine |
| large_polyethers | Large linear polyethers | high_qubit | 2 | 8, 10, 12 | PEG6, PEG10 |

---

# Crystal inventory

| Crystal ID | Family | Prototype | Species | a (Å) | Formula units | Feasibility | Recommended first QPU candidate |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LiH_rocksalt | ionic_crystals | rocksalt | Li/H | 4.08 | 4 | recommended | yes |
| LiF_rocksalt | ionic_crystals | rocksalt | Li/F | 4.03 | 4 | recommended | yes |
| NaF_rocksalt | ionic_crystals | rocksalt | Na/F | 4.63 | 4 | recommended | yes |
| LiCl_rocksalt | ionic_crystals | rocksalt | Li/Cl | 5.14 | 4 | recommended | yes |
| NaCl_rocksalt | ionic_crystals | rocksalt | Na/Cl | 5.64 | 4 | recommended | yes |
| MgO_rocksalt | ionic_crystals | rocksalt | Mg/O | 4.21 | 4 | recommended | yes |
| MgS_rocksalt | ionic_crystals | rocksalt | Mg/S | 5.2 | 4 | moderate | yes |
| CaO_rocksalt | ionic_crystals | rocksalt | Ca/O | 4.81 | 4 | moderate | yes |
| CaF2_fluorite | ionic_crystals | fluorite | Ca/F | 5.46 | 4 | moderate | yes |
| Li2O_antifluorite | ionic_crystals | antifluorite | Li/O | 4.62 | 4 | moderate | yes |
| BN_zincblende | covalent_crystals | zincblende | B/N | 3.62 | 4 | screening_only | no |
| SiC_zincblende | covalent_crystals | zincblende | Si/C | 4.36 | 4 | screening_only | no |
| C_diamond | covalent_crystals | diamond | C | 3.57 | 8 | screening_only | no |
| Si_diamond | covalent_crystals | diamond | Si | 5.43 | 8 | screening_only | no |

---

# Recommended workflow for extending the public database

## 1. Catalog

```python
RESET_BANK = False
ACTION = "catalog"
```

This adds only missing records and enriches existing metadata.

## 2. Prepare

```python
ACTION = "prepare"
```

Only classically viable problems proceed.

## 3. Compile

```python
ACTION = "compile"
```

Inspect the new QPU workload and estimated QPU time.

## 4. Run

```python
ACTION = "run"
```

Only missing `(problem_id, scale, shots)` experiments are submitted.

## 5. Collect

```python
ACTION = "collect"
```

Raw bitstrings and counts are saved.

## 6. Post-process

```python
ACTION = "postprocess"
```

SQD reconstruction is performed from saved samples.

## 7. Offline analyses

```python
ACTION = "offline"
```

MBE, benchmarking, resampling, and other analyses can be performed without QPU access.

---

# Contribution guidelines

New contributions should preserve the following principles:

- do not change existing stable IDs without a schema migration;
- do not silently overwrite IBM samples;
- do not delete historical records merely because production criteria changed;
- record explicit failure states;
- save raw measurement information whenever possible;
- use deterministic geometry and problem identities;
- keep scientific definitions of fragment boundaries and active spaces explicit;
- validate formula reconstruction for new tilings;
- preserve source provenance for imported structures;
- document any method that changes the interpretation of an existing field.

---

# Before making the repository public

Use this checklist:

- [ ] Remove `.env`.
- [ ] Confirm no IBM token or CRN appears in any file or notebook output.
- [ ] Review IBM job IDs and provider metadata for release suitability.
- [ ] Clear private local file paths from notebook outputs.
- [ ] Verify every referenced XYZ/NPZ/QPY/JSON.GZ path exists.
- [ ] Verify raw bitstring count equals recorded shot count.
- [ ] Verify aggregated counts sum to recorded shot count.
- [ ] Verify valid tilings pass formula reconstruction.
- [ ] Run a fresh database summary.
- [ ] Generate SHA-256 checksums.
- [ ] Freeze the software environment.
- [ ] Add a license.
- [ ] Add `CITATION.cff`.
- [ ] Assign a release version.
- [ ] Create a DOI-backed archival release if possible.
- [ ] Record the Git commit corresponding to the archive.
- [ ] Test at least one analysis notebook from a clean environment.
- [ ] Confirm that no proprietary or restricted structures/data are included unintentionally.

---

# Contact and maintenance

Add the public maintainer information before release:

```text
Maintainer: <name / research group>
Institution: <institution>
Repository: <public repository URL>
Issues: <issue tracker URL>
Dataset DOI: <DOI>
```

For scientific reuse, please report:

- database release version;
- JSON schema version;
- basis set;
- active-space profile;
- IBM shot count;
- sampling scale(s);
- fragment/tiling definition;
- solver/post-processing protocol.

This information is necessary to make comparisons across releases reproducible.
