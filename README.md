# Geometry-Aware Protein Representations with GearNet and TorchDrug

This repo contains a small demo notebook showing how to:

- Load the EnzymeCommission dataset from TorchDrug
- Inspect protein graphs (nodes, edges, and EC labels)
- Build a Geometry-Aware Relational Graph Neural Network (GearNet)
- Run a forward pass to obtain protein-level and residue-level embeddings

## Environment

The notebook assumes you have:

- Python 3.10
- PyTorch 2.1 (CPU build is fine)
- TorchDrug 0.2.1
- torch-scatter and torch-cluster for CPU / PyTorch 2.1
- Jupyter Notebook

I run it from a conda environment called `gearnet_cpu` on Ubuntu.

## How to run

1. Clone or download this repository.
2. Create / activate a conda env, install the dependencies, and register the Jupyter kernel.
3. Make sure the EnzymeCommission dataset is available under:

   `/home/exx/Crucial_4TB/projects/datasets/torchdrug`

4. Open `gearnet_ec_demo.ipynb` in Jupyter and run the cells from top to bottom.

## What the notebook shows

- How TorchDrug represents proteins as graphs (`PackedProtein`)
- How GearNet consumes node and edge features
- The shapes of the resulting protein and residue embeddings
- How to attach a tiny classification head for EC prediction (optional)
