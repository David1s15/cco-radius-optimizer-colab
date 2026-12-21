# CCO radius reoptimization

This repository contains the notebooks and data used to evaluate a minimum-radius constraint on CCO vascular networks. The model uses prescribed terminal flows, fixed segment lengths and a fixed channel volume.

| Goal | Notebook | Inputs | Outputs |
| --- | --- | --- | --- |
| Regenerate manuscript Figures 3–5 | [Data_analysis.ipynb](Data_analysis.ipynb) | The two archived sweep CSVs in [data](data) | PDF and PNG figures and supporting CSVs in `figures/` |
| Recompute the parameter sweeps and check the reported one-segment exclusion | [CCO_Research_Ivan_Dave_reviewed.ipynb](CCO_Research_Ivan_Dave_reviewed.ipynb) | Five 2D and five 3D XML trees in [data](data) | Sweep CSVs, input hashes and verification tables in `Results/` |

## Generate Figures 3–5

Start Jupyter from the repository root and run all cells in `Data_analysis.ipynb`.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab
```

For Colab, download the private repository as a ZIP, upload and extract it in the Colab runtime, then set the working directory to the extracted repository root. Install the requirements in the runtime and open the notebook from that copy. The notebook reads its inputs with relative paths.

| Figure | PDF stem |
| --- | --- |
| 3. Radius constraint and volumetric feasibility | `Fig3_feasibility` |
| 4. Hydraulic performance | `Fig4_hydraulics` |
| 5. Locality and optimality | `Fig5_tradeoff` |

## Recompute from the XML networks

Run `CCO_Research_Ivan_Dave_reviewed.ipynb` from the repository root. The default sweep covers ten networks, samples the normalized radius floor from 0 to 1 in steps of 0.001, and adds the infeasible reference at 1.01. At each floor the local sweep evaluates every neighborhood depth through full coverage. A prior run took about an hour for the five 3D networks alone, so allow additional time for the 2D runs.

To plot a fresh sweep, replace the figure notebook's `SWEEP_INPUTS` list with a single entry such as `[(Path("Results/<run>/cco_parameter_sweep.csv"), None)]`. The manuscript case uses `tree_3D_02.xml` at eta = 0.996 and k = 2. Its output is `review_revision/single_edge_anomalies.csv` within the run folder.

The [data manifest](data/input_manifest.json) records the SHA-256 of the source XML files and the uncompressed archived sweep exports. Both CSVs are stored as gzip files. The original 3D export was CSV text with an `.xls` extension.
