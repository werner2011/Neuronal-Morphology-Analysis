# Connectomics — Computational Neuroanatomy and Graph Analysis

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![NAVis](https://img.shields.io/badge/NAVis-1.11.0-6A5ACD)
![NetworkX](https://img.shields.io/badge/NetworkX-Graph%20Analysis-228B22)
![Status](https://img.shields.io/badge/Status-Exploratory%20Research-blue)

An independent, exploratory neuroinformatics project investigating neuronal morphology through computational geometry, graph theory and quantitative neuroanatomy.

Developed as a summer learning project, it combines real neuronal reconstructions, structural morphometrics, graph-theoretical algorithms, statistical analysis and scientific visualization. The primary focus is **single-neuron skeleton analysis as a foundation for structural connectomics**, rather than reconstruction of a complete inter-neuronal connectome.

## Research objectives

- Represent three-dimensional neuronal reconstructions as rooted trees and weighted graphs.
- Quantify the geometry, branching hierarchy and topology of neuronal arbors.
- Identify structural bottlenecks through shortest-path centrality and virtual node removal.
- Explore human pyramidal neuron morphology using publicly available SWC reconstructions.
- Investigate alternative neuroanatomical representations and synthetic small-world networks.

## Data

| Dataset | Contents | Current use |
| --- | --- | --- |
| NAVis example skeletons | Three Drosophila neurons labelled DA1_lPN_R | Morphometry, graph topology, Strahler, Sholl and bottleneck analysis |
| NeuroMorpho.Org — pyramidal | Five human pyramidal neuron reconstructions | Morphometry, descriptive statistics and Strahler visualization |
| NeuroMorpho.Org — whale folder | Three SWC files stored under `Humback_whale/` | Exploratory representation conversion; species provenance to be verified |
| Local SWC files | Three additional files in `data/` | Skeleton exploration; not assumed to be independent samples |
| Virtual Fly Brain | Remote NRRD volume | Maximum-intensity projection experiment |

The human files use FI and ACC labels associated with fronto-insular and anterior cingulate regions in the NeuroMorpho.Org Allman archive. Dataset-level metadata, original publications, reconstruction completeness and units should be verified before comparative research.

SWC files encode node identifier, compartment type, x/y/z coordinates, radius and parent identifier. Each parent-child pair defines an edge in the skeleton graph.

## Analysis workflow

```mermaid
flowchart TD
    A["NAVis examples / NeuroMorpho SWC"] --> B["TreeNeuron"]
    B --> C["Morphometry"]
    B --> D["Graph topology"]
    B --> E["Spatial and segment analysis"]
    B --> F["Branch hierarchy"]
    C --> G["CSV and descriptive statistics"]
    D --> G
    E --> G
    F --> G
    G --> H["2D figures and interactive 3D"]
```

## Methods

| Analysis | Computed descriptors |
| --- | --- |
| Basic morphometry | Node, branch and terminal counts; cable length; spatial extent |
| Derived features | Branch density, leaf-to-branch ratio; pre/post connector ratio where available |
| Graph theory | Node and edge counts, degree, tree validation, root-to-node hop distance |
| Centrality | Normalized shortest-path betweenness; central node removal and connected components |
| Branch hierarchy | Strahler order and its summary statistics |
| Spatial morphometry | Weighted geodesic distance to root; segment lengths and tortuosity |
| Sholl analysis | Arbor intersections with concentric spheres; peak intersection count and radius |
| Synthetic networks | Watts–Strogatz graph, degree distribution, clustering and mean shortest path |
| Representation experiments | Skeletons, meshes, voxels, dotprops and NRRD volumes |

For a skeleton graph $G=(V,E)$, geometric edge weights are Euclidean distances between adjacent reconstruction points. Cable length is the sum of those distances. Branch density is the branch count divided by cable length. Strahler order describes branching hierarchy: terminal branches have order 1; when at least two maximal incoming orders are equal, the parent order increases by one.

Betweenness in `Graph_analysis.py` is calculated on an undirected, unweighted skeleton. It measures shortest-path participation, not neural activity or synaptic communication. Geodesic distance in `Morphology_analysis.py` instead uses edge lengths.

## Selected archived results

### Drosophila example neurons

![Example neuronal skeletons](results/example_navis/examples_morphology_2d.png)

| Neuron ID | Nodes | Edges | Branches | Max Strahler | Max betweenness | Peak Sholl intersections |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1734350788 | 4,465 | 4,464 | 599 | 6 | 0.6522 | 17 |
| 1734350908 | 4,847 | 4,846 | 735 | 6 | 0.5857 | 39 |
| 722817260 | 4,332 | 4,331 | 633 | 6 | 0.6413 | 18 |

All three skeletons are connected trees (E = V - 1). Their mean degree is approximately 2, as expected mathematically for large trees. All reach a maximum Strahler order of 6, but differ in branching counts, spatial organization and centrality.

Removing the highest-betweenness node splits each of the three skeleton graphs into three connected components. This is a structural graph experiment, not a biological lesion or physiological simulation.

| Branch hierarchy | Betweenness centrality |
| --- | --- |
| ![Strahler order](results/example_navis/strahler_1734350788.png) | ![Betweenness](results/example_navis/graph_analysis/betweenness_1734350788.png) |
| **Local bottleneck region** | **Sholl profile** |
| ![Bottleneck](results/example_navis/graph_analysis/bottleneck_1734350788.png) | ![Sholl](results/example_navis/morphology_analysis/sholl_1734350788.png) |

Full results: [morphometry](results/example_navis/example_neurons_morphology.csv), [graph metrics](results/example_navis/graph_analysis/graph_metrics.csv), [graph report](results/example_navis/graph_analysis/graph_analysis.md), [spatial morphology](results/example_navis/morphology_analysis/morphology_summary.csv).

### Human pyramidal neurons

![Human pyramidal neuron reconstructions](results/neuromorpho/human_pyramidal/human_pyramidal_2d.png)

| Reconstruction | Nodes | Branch points | Max Strahler |
| --- | ---: | ---: | ---: |
| 02a_pyramidal2aFI | 1,514 | 14 | 3 |
| 02b_pyramidal1aACC | 611 | 9 | 2 |
| 02b_pyramidal1aFI | 925 | 6 | 3 |
| 03a_pyramidal9aFI | 816 | 7 | 2 |
| 03b_pyramidal2aACC | 255 | 49 | 4 |

The archived sample contains substantial variation in skeleton size and branching. In particular, 03b_pyramidal2aACC has the fewest reconstruction nodes but the highest branch count and Strahler order in this set. Reconstruction sampling and completeness may contribute to this pattern; it is not evidence of population-level anatomical differences.

[Human morphometry CSV](results/neuromorpho/human_pyramidal/human_pyramidal_morphology.csv) · [Descriptive statistics](results/neuromorpho/human_pyramidal/human_pyramidal_statistics.csv)

## Repository structure

```text
Connectomics_1/
├── data/
│   ├── Neuromorpho/raw_swc/
│   │   ├── pyramidal/
│   │   └── Humback_whale/
│   └── Neuron types/
├── notebooks/
├── src/
│   ├── Example_neurons.py
│   ├── Graph_analysis.py
│   ├── Morphology_analysis.py
│   ├── Human_neurons.py
│   ├── Fetch_data.py
│   ├── Neurons_navis.py
│   ├── Skeletons.py
│   ├── Grafy_statystyki.py
│   ├── Dotprops.py
│   ├── Mapy neuronalne.py
│   └── test_libraries.py
├── results/
│   ├── example_navis/
│   │   ├── graph_analysis/
│   │   └── morphology_analysis/
│   └── neuromorpho/
│       └── human_pyramidal/
├── environment.yml
└── README.md
```

| Script | Purpose |
| --- | --- |
| `Example_neurons.py` | Shared helpers, example neuron morphometry, connectors, ranking and plots |
| `Graph_analysis.py` | Tree topology, centrality and bottleneck experiments |
| `Morphology_analysis.py` | Segment analysis, geodesic distances, tortuosity and Sholl profiles |
| `Human_neurons.py` | Batch analysis of the five bundled pyramidal SWC files |
| `Fetch_data.py` | NeuroMorpho API queries and SWC downloads |
| `Neurons_navis.py` | Experimental custom weighted graph and distance matrix workflow |
| `Skeletons.py` | Exploratory conversions to mesh, voxel and dotprops representations |
| `Grafy_statystyki.py` | Synthetic Watts–Strogatz network experiment |
| `Dotprops.py` | Remote NRRD volume and maximum-intensity projection experiment |
| `Mapy neuronalne.py` | Introductory skeleton and mesh inspection |
| `test_libraries.py` | Environment import checks (not numerical unit tests) |

## Getting started

Run from the repository root. The archived Conda environment was exported on Windows, includes unrelated packages and contains a machine-specific prefix; it may not recreate directly on Linux/macOS. A proposed minimal environment for the main scripts is:

```bash
git clone https://github.com/werner2011/Connectomics_1.git
cd Connectomics_1
conda create -n connectomics-core python=3.10 pip -y
conda activate connectomics-core
python -m pip install "navis==1.11.0" "numpy==1.26.4" "networkx==3.4.2" "pandas==2.3.3" matplotlib plotly requests
```

These core dependencies are based on source imports and the archived environment; the installation and commands below have not been independently execution-tested during this documentation update.

```bash
python src/Example_neurons.py
python src/Graph_analysis.py
python src/Morphology_analysis.py
python src/Human_neurons.py
```

Outputs are written to `results/`. The example script may open an interactive Plotly window. HTML visualizations and the large geodesic matrix are excluded from Git by the existing ignore rules.

Optional experiments:

```bash
python src/Grafy_statystyki.py
python src/Fetch_data.py
```

The download script requires Internet access and writes new files directly to `data/Neuromorpho/raw_swc/`, whereas the human analysis reads the `pyramidal/` subdirectory. Existing bundled data are sufficient for the human analysis. The experimental `Neurons_navis.py` needs path and node-type handling fixes before reliable cross-platform execution.

## Scientific limitations and next steps

- Small exploratory samples; no statistical inference across species or brain regions.
- Graph vertices are reconstruction points within individual neurons, not individual neurons in a synaptic network. A true connectome requires inter-neuronal connectivity data.
- NAVis example skeletons use an 8 nm coordinate unit. Archived lengths are in source coordinate units; convert explicitly before physical or cross-dataset comparisons.
- Standardize root/leaf conventions, SWC metadata, physical units and sampling resolution.
- Add a portable dependency specification, automated tests, dataset manifests and reproducible configuration.
- Extend to morphology similarity (e.g. NBLAST), larger curated cohorts, and eventually synapse-resolved connectivity graphs. These are future directions, not implemented results.

## References and data attribution

- [NAVis documentation](https://navis-org.github.io/navis/) and [software DOI](https://doi.org/10.5281/zenodo.4699382).
- Ascoli GA, Donohue DE, Halavi M. (2007). [NeuroMorpho.Org: A Central Resource for Neuronal Morphologies](https://pmc.ncbi.nlm.nih.gov/articles/PMC6673130/). Journal of Neuroscience.
- Tecuatl C, Ljungquist B, Ascoli GA. (2024). [Accelerating the continuous community sharing of digital neuromorphology data](https://doi.org/10.1096/fba.2024-00048).
- [NeuroMorpho.Org Allman archive](https://neuromorpho.org/NeuroMorpho_ArchiveLinkout.jsp?ARCHIVE=Allman&DATE=2007-05-04) and [data use terms](https://www.neuromorpho.org/useterm.jsp). Cite the original contributing studies when using individual reconstructions; complete source-level attribution is still a task for this project.
- [NetworkX — betweenness centrality](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.betweenness_centrality.html).
- Watts DJ, Strogatz SH (1998). Collective dynamics of small-world networks. Nature, 393, 440–442. [DOI](https://doi.org/10.1038/30918).

## Author

**Maksymilian Korbik** — [werner2011](https://github.com/werner2011)

Independent educational and exploratory project in computational neuroscience, neuroinformatics and graph theory.
