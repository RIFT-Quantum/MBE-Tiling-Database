# SQD Graph-Tile Molecular and Crystal Database

**Version 1.0.0** · Schema 3.0 · Archived dataset

An append-only database of reusable molecular graph fragments, molecular conformers, finite
crystal-cell clusters, active-space electronic-structure problems, quantum circuits, IBM Quantum
samples, raw measured bitstrings, SQD post-processing results, and many-body-expansion analyses.

The database is built around one requirement: **a stored quantum experiment should remain useful
after QPU access is no longer available.** For that reason it stores not only aggregated
measurement counts but also the individual measured bitstrings for every IBM sample set, so that
resampling, shot thinning, particle-number filtering and SQD reconstruction can all be repeated
offline.

---

## Contents

- [Scientific workflow](#scientific-workflow)
- [What is in this archive](#what-is-in-this-archive)
- [Archive layout](#archive-layout)
- [Quick start](#quick-start)
- [Database philosophy](#database-philosophy)
- [Central index: `tile_bank.json`](#central-index-tile_bankjson)
- [Data model](#data-model)
- [Graph-fragment construction](#graph-fragment-construction)
- [Molecular catalog](#molecular-catalog)
- [Crystal catalog](#crystal-catalog)
- [Electronic-structure problems](#electronic-structure-problems)
- [Quantum circuits](#quantum-circuits)
- [IBM Quantum runs](#ibm-quantum-runs)
- [Quantum sample storage](#quantum-sample-storage)
- [SQD post-processing](#sqd-post-processing)
- [MBE and linked-cluster analyses](#mbe-and-linked-cluster-analyses)
- [Results collections](#results-collections)
- [Record identity and provenance](#record-identity-and-provenance)
- [Verifying the archive](#verifying-the-archive)
- [Reproducibility](#reproducibility)
- [Extending the database](#extending-the-database)
- [Known limitations](#known-limitations)
- [Versioning](#versioning)
- [License](#license)
- [Citation](#citation)
- [Contact](#contact)

---

## Scientific workflow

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

### A note on the word "tile"

Throughout this database a **tile is a real-space molecular fragment**: a connected induced
subgraph of the heavy-atom molecular graph, cut from the parent molecule and hydrogen-capped at
the cut boundaries. Tiles are *not* orbital-space objects, and the word carries no orbital meaning
anywhere in this schema. Where the distinction matters, the documentation says *graph tile* or
*fragment*.

---

## What is in this archive

### Catalog scope

- **35 molecular families**
- **109 parent molecular definitions**
- **14 built-in finite crystal-cell systems**
- core, extended, high-qubit and research-only tiers
- linear, branched, cyclic, aromatic, heteroaromatic, fused, functionalized, peptide-like,
  polymer-like and nonlinear molecular topologies
- graph-based fragment tilings supporting non-linear and cyclic systems
- active-space profiles from 16 to 60 qubits
- a routine production high-qubit tier of **44–52 qubits**
- shot-aware IBM experiments, including independent 8,192-shot and 32,768-shot data sets in the
  same database

### Record counts

This release contains **109 parent records** and **11,532 stored physical tile geometries**.

Counts for the remaining collections depend on how many conformers, tilings, active-space
problems, IBM runs and post-processing jobs had completed at the time of archiving. The archived
`tile_bank.json` is the authoritative source for every count; the snippet under
[Quick start](#quick-start) prints them all. Downstream analyses should read these numbers from
the index rather than hard-coding them.

### What is not included

- No credentials, API tokens or CRNs are present anywhere in this archive.
- `ibm_active_run.json` is omitted. It is only a pointer to the most recently active local run and
  carries no scientific content.

---

## Archive layout

```text
.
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
│   └── ibm_runs/
│       └── <campaign>__shots<shots>__<fingerprint>/
│           ├── preflight.json
│           ├── manifest.json
│           ├── jobs.json
│           └── compile_report.csv
└── checksums/
    └── SHA256SUMS
```

---

## Quick start

Load the index and print the size of every collection:

```python
import json
from pathlib import Path

ROOT = Path("sqd_graph_tile_bank")
bank = json.loads((ROOT / "tile_bank.json").read_text())

print("schema version:", bank.get("schema_version"))

collections = [
    "families", "parents", "conformers", "tilings",
    "tile_occurrences", "tile_geometries", "crystal_families",
    "crystals", "crystal_clusters", "campaigns", "problems",
    "samples", "parent_results", "tile_results", "mbe_results",
    "postprocessing", "analyses",
]

for name in collections:
    print(f"{name:20s} {len(bank.get(name, {})):8d}")
```

List the distinct IBM shot counts present:

```python
shot_counts = sorted({
    int(sample["shots"])
    for sample in bank["samples"].values()
    if sample.get("source") == "ibm" and sample.get("shots") is not None
})

print("IBM shot counts:", shot_counts)
```

Read a stored sample back:

```python
import gzip, json

sample_id = next(iter(bank["samples"]))
sample = bank["samples"][sample_id]

with gzip.open(ROOT / sample["bitstrings_json_gz"], "rt") as fh:
    bitstrings = json.load(fh)
with gzip.open(ROOT / sample["counts_json_gz"], "rt") as fh:
    counts = json.load(fh)

assert len(bitstrings) == sample["shots"]
assert sum(counts.values()) == sample["shots"]
```

All paths in the index are relative to `sqd_graph_tile_bank/`. Use repository-relative paths
rather than absolute ones so that analyses remain portable.

---

## Database philosophy

### Append-only records

The workflow does not delete or silently regenerate historical scientific records.

Existing records are preserved even when they no longer satisfy the current production policy. An
older large tiling, for example, remains in the database while being marked

```json
"production_eligible": false
```

This preserves provenance and prevents earlier IBM experiments from becoming orphaned.

### Deduplicated physical geometries

A tile occurrence is not the same thing as a physical tile geometry.

A single physical fragment geometry can appear in several molecules, conformers, tilings or
overlap terms. The database therefore stores both

- a contextual `tile_occurrence` record, and
- a deduplicated `tile_geometry` record.

This lets one electronic problem or IBM sample set be reused by every occurrence that maps to the
same geometry.

### Shot-aware quantum experiment identity

IBM hardware work is identified by

```text
(problem_id, scale, shots)
```

rather than only by `(problem_id, scale)`. The following are therefore distinct reusable
experiments:

```text
(problem_A, 1.0,  8192)
(problem_A, 1.0, 32768)
(problem_A, 1.6, 32768)
```

Changing the shot count does not overwrite or satisfy a different shot-count experiment.

---

## Central index: `tile_bank.json`

`tile_bank.json` is the authoritative index connecting every stored artifact. The schema version
is `3.0`.

Top-level collections:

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

Schema-3 databases can be enriched with newly introduced optional collections without changing
existing scientific identifiers.

---

# Data model

## `settings`

Global settings describe the configuration used to build the database:

- basis set;
- default tile lengths;
- protected-bond rules;
- active-space profile definitions;
- LUCJ layers;
- sampling scales;
- default shot count;
- append-only policy.

**Important:** the top-level shot setting is a *generation default*, not a statement that every
historical sample used the same shot count. The authoritative shot count is stored on each sample
record.

---

## `families`

A molecular family groups chemically or topologically related parent molecules.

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

Tiers separate routine from experimental content.

| Tier | Families | Parent definitions |
| --- | ---: | ---: |
| core | 10 | 35 |
| extended | 20 | 60 |
| high_qubit | 4 | 11 |
| research_only | 1 | 3 |
| **total** | **35** | **109** |

### Tier meanings

- `core` — chemistry central to the original reusable fragment bank;
- `extended` — additional chemistry for transferability and generalization;
- `high_qubit` — larger parents used to produce practical 44–52-qubit fragment problems;
- `research_only` — scientifically interesting systems retained but excluded from routine
  production workflows where classical convergence or physical interpretation is uncertain.

---

## `parents`

A parent record describes one molecular system before conformer-specific fragmentation.

```text
parent_uid                molecular_weight          rotatable_bonds
family_id                 exact_mass                hbond_donors
parent_name               heavy_atom_count          hbond_acceptors
smiles                    heteroatom_count          tpsa_A2
canonical_smiles          element_counts            logP
subfamily                 formal_charge             fraction_csp3
generation_seed           ring_count                chiral_centers
formula                   aromatic_ring_count       branching_centers
cycle_rank                aliphatic_ring_count      topology_class
heavy_edges               protected_edges           configured_tile_lengths
conformer_uids            functional_group_counts
```

Parent IDs follow `<family_id>:<parent_name>`, for example `polyethers:PEG8`.

---

## `conformers`

A conformer record links a parent molecule to a stored 3D geometry.

```text
conformer_uid             mmff_relative_kcal        max_heavy_distance_A
family_id                 xyz_path                  shape_eigenvalues_A2
parent_uid                tiling_ids
parent_name               heavy_radius_gyration_A
conformer_id              min_heavy_distance_A
energy_rank
mmff_kcal
```

Conformer IDs follow `<parent_uid>:cNNN`, for example `polyethers:PEG8:c000`. Geometries are
stored under `sqd_graph_tile_bank/conformers/`.

---

## `tilings`

A tiling describes one graph-fragment decomposition of one conformer at one requested tile length.

```text
tiling_id                 term_occurrence_ids       unique_motif_count
family_id                 main_count                unique_geometry_count
parent_uid                overlap_count             main_geometry_count
parent_name               term_count                overlap_geometry_count
conformer_uid             coefficient_l1            parent_baseline_method
conformer_id              coefficient_sum           tile_baseline_method
energy_rank               max_abs_coefficient       recommended_solver_by_kind
tile_length
valid
production_eligible
reason
formula_parent
formula_reconstructed
```

Tiling IDs follow `<conformer_uid>:graph:L<tile_length>`, for example
`linear_alkanes:hexane:c000:graph:L5`.

A tiling can remain in the database with `valid=false` or `production_eligible=false`. This is
deliberate and preserves provenance.

---

## `tile_occurrences`

A tile occurrence is a fragment term in a particular tiling, with its context.

```text
occurrence_id             motif_smiles              cut_bond_count
geometry_id               graph_signature           boundary_atom_count
tiling_id                 torsion_signature         graph_diameter
family_id                 formula                   cycle_rank
family_tier               functional_group_counts   max_induced_degree
parent_uid                heavy_element_counts      branching_centers
parent_name               heteroatom_count          cut_bond_types
conformer_uid             aromatic_atom_count       heavy_radius_gyration_A
conformer_id              induced_edge_count        min_heavy_distance_A
energy_rank                                         max_heavy_distance_A
tile_length                                         shape_eigenvalues_A2
kind
coefficient
heavy_atom_ids
heavy_atom_count
```

`kind` is normally `main` or `overlap`.

The coefficient is an integer inclusion-exclusion / Möbius coefficient and is **not** restricted
to ±1 for nonlinear graphs.

---

## `tile_geometries`

Deduplicated physical fragment geometries.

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

One geometry can be reused by many tile occurrences.

### Geometry identity

The implementation hashes atomic symbols, coordinates rounded to 6 decimal places, and a
deterministic JSON representation, using SHA-256, storing the first 20 hexadecimal characters. The
ID format is `geom:<geometry_hash>`.

The hash identifies the stored numerical geometry, not a constitutional isomer independent of
conformation.

---

# Graph-fragment construction

## Main tiles

For a requested tile length `L`, main tiles are connected induced subgraphs of exactly `L` heavy
atoms. The construction is graph-based rather than chain-specific, so it supports linear systems,
branched molecules, rings, fused structures, heterocycles, functionalized molecules and nonlinear
topologies.

## Protected bonds

```text
multiple bonds:                 protected
aromatic bonds:                 protected
non-aromatic ring single bonds: cuttable
```

Equivalently:

```python
PROTECT_MULTIPLE_BONDS = True
PROTECT_AROMATIC_BONDS = True
PROTECT_RING_BONDS = False
```

A protected heavy-heavy bond may not be split across a fragment boundary.

## Hydrogen capping

Cuttable single-bond boundaries are capped to generate closed-shell finite fragments where
possible. The database stores the actual capped fragment XYZ geometry used for the
electronic-structure calculation, not only the original heavy-atom subgraph.

## Overlap terms

Overlap terms are generated from intersections of main fragments and compressed using
inclusion-exclusion / Möbius coefficients. For a general nonlinear graph the coefficients can be

```text
-2, -1, +1, +2, ...
```

The construction does not assume the linear-chain special case.

## Large-fragment policy

Production fragment sizes are deliberately bounded. The routine high-qubit workflow uses practical
graph fragments rather than equating heavy-atom count with qubit count.

```text
maximum routine graph tile length: L = 12
routine high-qubit active-space range: 44–52 qubits
```

Larger historical or research-only records remain in the database without being selected for
production.

---

# Molecular catalog

| Family ID | Description | Tier | Parents | Configured tile lengths | Parent records |
| --- | --- | --- | ---: | --- | --- |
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

- Core families use the default tile-length policy unless a parent has an explicit override.
- `PEG8` has an explicit expanded set of tile lengths to support practical high-qubit fragments.
- Some aromatic families require larger tiles because aromatic bonds are protected.
- `fused_aromatics` contains catalog tilings larger than the routine production ceiling; such
  records exist but are not automatically production-eligible.
- Large acenes are retained as `research_only` because strong correlation and classical-reference
  convergence require separate treatment.

---

# Crystal catalog

These are **finite clusters**, not periodic electronic-structure calculations.

| Crystal ID | Family | Prototype | Species | a (Å) | Formula units | Feasibility | First QPU candidate |
| --- | --- | --- | --- | ---: | ---: | --- | --- |
| LiH_rocksalt | ionic_crystals | rocksalt | Li/H | 4.08 | 4 | recommended | yes |
| LiF_rocksalt | ionic_crystals | rocksalt | Li/F | 4.03 | 4 | recommended | yes |
| NaF_rocksalt | ionic_crystals | rocksalt | Na/F | 4.63 | 4 | recommended | yes |
| LiCl_rocksalt | ionic_crystals | rocksalt | Li/Cl | 5.14 | 4 | recommended | yes |
| NaCl_rocksalt | ionic_crystals | rocksalt | Na/Cl | 5.64 | 4 | recommended | yes |
| MgO_rocksalt | ionic_crystals | rocksalt | Mg/O | 4.21 | 4 | recommended | yes |
| MgS_rocksalt | ionic_crystals | rocksalt | Mg/S | 5.20 | 4 | moderate | yes |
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

Small ionic cells are the most appropriate first candidates for this workflow. Covalent systems
such as diamond, cubic BN and SiC are tagged screening-only because a bare conventional cell
breaks periodic covalent bonds at the boundary; embedded, capped or genuinely periodic treatments
are preferred before drawing solid-state conclusions.

## CIF import

User-supplied CIF files can be registered through ASE. On import the original cell matrix and PBC
flags can be stored, but the electronic calculation remains a finite-cluster calculation unless a
separate periodic workflow is implemented.

---

# Electronic-structure problems

## `problems`

Each prepared electronic problem is tied to one physical geometry and one active-space profile.

```text
problem_id                determinant_dimension     ccsd_attempted
geometry_id               E_MP2_active              ccsd_converged
basis                     MP2_correlation_energy    preparation_protocol
active_profile            t1_norm                   postprocess_feasible
active_occ                t2_norm                   problem_npz
active_vir                t1_diagnostic             source_circuits
norb                      orbital_gap               status
nalpha                    initializer               reason
nbeta                     rhf_method                created_utc
qubits
```

### Problem identity

A problem ID is derived from the geometry ID, basis, active profile, and the number of active
occupied and virtual orbitals, using a deterministic SHA-256-derived hash. The same geometry can
therefore carry several distinct electronic problems.

## Active-space profiles

| Profile | Active occ. | Active virt. | Active electrons | Spatial orbitals | Qubits | Production role |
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

The qubit count is twice the number of spatial active orbitals. It is **not** inferred from the
number of heavy atoms in a graph tile.

## Classical preparation policy

The workflow is designed to avoid sending QPU jobs that later become impossible to process
classically:

1. RHF;
2. a Newton-SCF retry if normal RHF does not converge;
3. active-space integral construction;
4. active-space MP2;
5. CCSD amplitudes through the routine 48-qubit range where convergence is practical;
6. MP2-amplitude fallback when CCSD does not converge;
7. MP2 initialization by default for the 52-qubit production tier;
8. persistent recording of failed or incompatible preparations.

A geometry is not considered QPU-ready merely because a circuit can be constructed.

---

# Quantum circuits

State preparation uses a spin-balanced LUCJ/UCJ-style circuit generated with `ffsim` and Qiskit.

```text
layers: 2
scales: 1.0, 1.6
```

Each prepared problem can therefore carry multiple source circuits, one per scale, stored as QPY:

```text
problems/<problem_id>/circuits/source_scale_1.000.qpy
problems/<problem_id>/circuits/source_scale_1.600.qpy
```

Transpiled ISA circuits are stored as `isa_<backend>_scale_<scale>.qpy`.

QPY compatibility depends on the Qiskit version. Use the environment lock files shipped with this
archive when reading circuit files.

---

# IBM Quantum runs

Hardware runs are organized in content-addressed folders, for example
`ibm_runs/representative_multifamily__shots32768__<fingerprint>/`.

### `preflight.json`

Backend and budget information:

```text
campaign_id               shots_avoided
backend                   shots_per_pub
desired_work_pairs        new_requested_shots
completed_ibm_pairs_reused  planned_jobs
new_work_pairs            estimated_qpu_seconds
                          estimated_qpu_minutes
```

### `manifest.json`

One entry per compiled PUB:

```text
manifest_index            shots
problem_id                isa_path
geometry_id               depth
active_profile            two_qubit_gates
scale                     circuit_duration_s
```

### `jobs.json`

IBM Runtime submission ledger with submitted job IDs and manifest-index mapping.

### `compile_report.csv`

Human-readable compilation summary.

## Campaigns

**`representative_multifamily`** selects representative physical tile geometries from core and
extended families, deduplicating geometries and preferring diversity across parents. Its normal
active-space policy is CAS(12e,12o) / 24 qubits, with CAS(8e,8o) / 16 qubits as a fallback for
fragments too small to support the 24-qubit profile.

**`high_qubit_references`** covers the 44-, 48- and 52-qubit production range. The goal is not to
maximize qubit count: a production entry should remain tractable through classical preparation and
SQD reconstruction. The 56- and 60-qubit profiles are defined for explicit future experiments but
are disabled by default.

---

# Quantum sample storage

## `samples`

A sample record describes one saved measurement data set.

```text
sample_id                 particle_number_valid_fraction   job_quantum_seconds
problem_id                unique_bitstrings                bitstrings_json_gz
source                    top_probability                  counts_json_gz
backend                   shannon_entropy_bits             isa_qpy
job_id                    effective_support_ipr            versions
manifest_index            circuit_metadata                 created_utc
scale
shots
requested_shots
```

## Raw bitstrings

Every measured bitstring is stored individually at `samples/sample_<id>/bitstrings.json.gz`. For a
32,768-shot experiment this file contains 32,768 entries, including repeated outcomes:

```json
[
  "001011001...",
  "001011001...",
  "101010110..."
]
```

## Aggregated counts

The same sample also stores the frequency histogram at `samples/sample_<id>/counts.json.gz`:

```json
{
  "001011001...": 153,
  "101010110...": 87
}
```

Both representations are retained, which enables SQD reconstruction, bootstrapping, shot thinning,
artificial lower-shot experiments, resampling, convergence analysis, distribution statistics and
particle-number filtering, all without returning to the QPU.

## Bitstring convention

A `2*norb` measured bitstring is treated as two spin blocks:

```text
left half  -> beta occupation
right half -> alpha occupation
```

**This convention matters.** Recomputing an energy from stored bitstrings under the opposite
convention gives a wrong answer with no error raised. Anyone transforming bitstrings independently
should preserve this convention or remap it explicitly.

## Sample diagnostics

Each IBM sample can include the particle-number-valid fraction, number of unique bitstrings,
highest observed outcome probability, Shannon entropy in bits, inverse-participation-style
effective support, circuit depth, two-qubit gate count, circuit duration, active-space profile and
IBM quantum usage estimate.

`job_quantum_seconds` is job-level metadata and must **not** be summed once per sample when
several sample records came from the same IBM job.

---

# SQD post-processing

Sample-Based Quantum Diagonalization is performed from stored IBM bitstrings. A post-processing
record stores:

```text
postprocess_id            protocol                  attempt_index
problem_id                status                    history_length
geometry_id               energy                    failed_attempts
shots                     tile_result_id            updated_utc
scales                    successful_config
qubits
```

Statuses include:

```text
complete
failed
excluded
no_samples_at_target_shots
no_prepared_problem
reused_postprocessing
previous_postprocess_failure
```

The adaptive workflow reduces selected-CI reconstruction size as the active-space qubit count
increases, so one difficult case does not terminate an entire processing run. A failed SQD
reconstruction is stored as a failed record and processing continues.

---

# MBE and linked-cluster analyses

The graph tilings provide integer inclusion-exclusion coefficients usable for fragment correction
schemes, linked-cluster expansions, MBE-like reconstructions, MBE2 / MBE3 comparisons and
SQD-refined fragment energies.

The database distinguishes main fragment terms, overlap terms, parent baseline energies,
active-space baseline energies and high-level fragment results.

One available reconstruction form is

```text
E_hybrid = E_parent_baseline + Σ_i c_i (E_i_high − E_i_baseline)
```

where `c_i` is the stored tiling coefficient.

Work using MBE nomenclature should state the exact expansion definition. A graph-based
hydrogen-capped MBE2/MBE3 is **not** identical to the radical-fragment MBE2 formulation used
elsewhere in the literature.

---

# Results collections

| Collection | Contents |
| --- | --- |
| `parent_results` | Whole-parent classical reference results, for example MP2 energies |
| `tile_results` | High-level results tied to one prepared electronic problem (FCI, SQD), with optional sample-source metadata |
| `mbe_results` | Reconstructed tiling or MBE results, including the parent reference and solver configuration |
| `postprocessing` | Persistent status and output of SQD reconstruction campaigns |
| `analyses` | Additional derived analyses associated with the database |

---

# Record identity and provenance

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
| Sample | deterministic hash for IBM job/manifest position, or source-specific identity |
| Post-processing | problem + shots + scales + protocol |

This structure makes data reuse explicit and auditable.

---

# Verifying the archive

## File integrity

```bash
cd <extracted archive>
sha256sum -c checksums/SHA256SUMS
```

## Formula reconstruction

For every valid tiling,

```text
Σ_i c_i * fragment_formula_i == parent_formula
```

holds. This is the primary scientific consistency check on a tiling.

## Referenced files

Every `xyz_path`, `problem_npz`, `isa_qpy`, `bitstrings_json_gz` and `counts_json_gz` referenced
by the index resolves to a file in this archive, except where a record explicitly documents a
missing historical cache.

## Sample integrity

For each ordinary complete sample,

```text
len(bitstrings) == shots
sum(counts.values()) == shots
```

## Shot-aware uniqueness

A 65,536-shot experiment is never the same record as a 32,768-shot experiment. Do not merge
different shot-count experiments unless that is explicitly intended.

---

# Reproducibility

The workflow depends on:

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

Exact versions are pinned in `environment.yml` and `requirements-lock.txt`. Sample records also
carry a `versions` field for several important packages, reflecting the environment in which that
specific sample was collected.

QPY circuit files are version-sensitive, so the Qiskit and Qiskit Runtime versions in the lock
files are the ones that wrote the circuits in this archive.

When reporting results derived from this database, state the release version, the JSON schema
version, the basis set, the active-space profile, the IBM shot count, the sampling scales, the
fragment/tiling definition and the solver or post-processing protocol. These are what make
comparisons across releases reproducible.

---

# Extending the database

The builder notebook is driven by an `ACTION` setting. With `RESET_BANK = False` the database is
only ever added to.

| Step | `ACTION` | Effect |
| --- | --- | --- |
| 1 | `"catalog"` | Adds missing records and enriches existing metadata |
| 2 | `"prepare"` | Builds electronic problems; only classically viable ones proceed |
| 3 | `"compile"` | Builds the QPU workload and reports estimated QPU time |
| 4 | `"run"` | Submits only missing `(problem_id, scale, shots)` experiments |
| 5 | `"collect"` | Saves raw bitstrings and counts |
| 6 | `"postprocess"` | Performs SQD reconstruction from saved samples |
| 7 | `"offline"` | MBE, benchmarking and resampling analyses, no QPU access required |

## Contribution principles

- do not change existing stable IDs without a schema migration;
- do not silently overwrite IBM samples;
- do not delete historical records merely because production criteria changed;
- record explicit failure states;
- save raw measurement information whenever possible;
- use deterministic geometry and problem identities;
- keep fragment-boundary and active-space definitions explicit;
- validate formula reconstruction for new tilings;
- preserve source provenance for imported structures;
- document any change that alters the interpretation of an existing field.

---

# Known limitations

1. **Finite basis.** The database primarily uses STO-3G for tractable benchmarking. Energies are
   not basis-set-limit values.
2. **Finite crystal clusters.** Built-in crystal systems are not periodic electronic-structure
   calculations.
3. **Fragment boundary model.** Molecular graph cuts are hydrogen capped, and results depend on
   this boundary model.
4. **Protected bonds.** Multiple and aromatic bonds are protected by default, which constrains the
   available fragment sizes.
5. **Active-space dependence.** SQD and active-space reference results depend on the active-space
   definition.
6. **High-qubit classical cost.** A circuit being executable on a QPU does not imply that classical
   preparation or SQD reconstruction will be inexpensive.
7. **Strong correlation.** Large acenes and other multireference systems require additional care
   and are retained as research-only rather than routine production entries.
8. **QPY portability.** Serialized Qiskit circuits are version-sensitive.
9. **Hardware evolution.** Backend names, calibrations, transpilation and hardware quality change
   over time; sample metadata is part of the experimental provenance.
10. **Job-level QPU usage.** `job_quantum_seconds` can repeat across several sample records from
    one job and must not be naively summed per sample.
11. **Shot pooling.** Different shot-count experiments should not be merged unless explicitly
    intended.
12. **MBE terminology.** Graph-based hydrogen-capped MBE/linked-cluster expansions and
    radical-fragment MBE formulations are distinct methods and should not be conflated.

---

# Versioning

This release is **1.0.0**, using `MAJOR.MINOR.PATCH`:

- `MAJOR` — schema or scientific-definition change that can alter record interpretation;
- `MINOR` — new families, crystals, samples, campaigns or analysis fields added append-only;
- `PATCH` — bug fixes, documentation or metadata corrections that do not alter scientific identity.

The JSON `schema_version` (`3.0`) is independent of this dataset release version.

---

# License

| Component | License |
| --- | --- |
| Source code and notebooks | MIT |
| Generated research data (geometries, problems, circuits, samples, results) | CC BY 4.0 |

Full terms are in `LICENSE`. Under CC BY 4.0 you may share and adapt the data for any purpose,
including commercially, provided you give appropriate credit using the citation below.

---

# Citation

If you use this database, please cite the archived release:

```text
Sierra-Sosa, D. (2026). SQD Graph-Tile Molecular and Crystal Database
(Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX
```

`CITATION.cff` in this archive carries the same metadata in machine-readable form:

```yaml
cff-version: 1.2.0
message: "If you use this database, please cite it."
title: "SQD Graph-Tile Molecular and Crystal Database"
type: dataset
authors:
  - family-names: "Sierra-Sosa"
    given-names: "Daniel"
    affiliation: "Catholic University of America, Washington, DC, USA"
    email: "sierrasosa@cua.edu"
version: "1.0.0"
license: "CC-BY-4.0"
doi: "10.5281/zenodo.XXXXXXX"
keywords:
  - quantum chemistry
  - fragment methods
  - sample-based quantum diagonalization
  - active space
  - many-body expansion
  - IBM Quantum
```

Cite the DOI of the archived release rather than a mutable source branch, so that the exact data
behind a result stays identifiable.

---

# Contact

```text
Maintainer:  Daniel Sierra-Sosa
Institution: Catholic University of America, Washington, DC, 20064, USA
Email:       sierrasosa@cua.edu
```

Questions about reuse, extension, or a specific record are welcome by email.
