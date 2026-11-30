# VasoGrow-CG-Retinal-Vessel-Segmentation

VasoGrow-CG — Counterfactual Bidirectional Anatomical Growth for Retinal Vessel Connectivity on CHASE_DB1, Swin-UNet-style backbone with PDE-refined fractal prior and topology-aware refinement.

## Overview

VasoGrow-CG is a framework for **retinal vessel segmentation** that aims to preserve vessel connectivity. It uses counterfactual bidirectional anatomical growth to model how vessels grow and connect, so thin and faint vessels are less likely to be broken or missed in the predicted mask.

## Dataset

- **CHASE_DB1 dataset (28 images)** — retinal fundus images with expert-annotated vessel ground-truth masks.
- The notebook demonstrates the method on CHASE_DB1 sample data, including preprocessing, segmentation and visual comparison against the ground truth.

## Model

- **Swin-UNet-style backbone** — a U-shaped segmentation network with Swin Transformer blocks for long-range context and fine vessel detail.
- **PDE-refined local fractal dimension prior** — a partial-differential-equation-refined prior based on the local fractal dimension of the vasculature, capturing the branching, self-similar structure of retinal vessels.
- **SPADE conditioning** — spatially adaptive normalisation (SPADE) conditioning, so the anatomical/growth prior modulates the segmentation features at each location.
- **NCA topology refinement** — Neural Cellular Automata (NCA) topology refinement, which iteratively repairs gaps and improves the connectivity of the predicted vessel network.

## Tech stack

- **PyTorch**
- Jupyter Notebook

## Notebook

The main notebook is [`VasoGrow_CG_CHASE_Sample_explained__1.ipynb`](VasoGrow_CG_CHASE_Sample_explained__1.ipynb). It explains and demonstrates VasoGrow-CG on a CHASE_DB1 sample: data loading and preprocessing, the PDE-refined fractal prior, SPADE conditioning, the Swin-UNet-style segmentation model, and NCA topology refinement, with visualisations of the predicted vessel masks.

## How to run it in Colab

1. Open the notebook in Google Colab: go to [colab.research.google.com](https://colab.research.google.com), choose **GitHub**, and enter this repository (`Rabbyislam728/VasoGrow-CG-Retinal-Vessel-Segmentation`), then select the notebook — or use **File > Open notebook > GitHub** from within Colab.
2. In Colab, select **Runtime > Change runtime type** and choose a **GPU** (T4 or better recommended).
3. Install the dependencies (if not already installed in the notebook):

   ```bash
   pip install torch torchvision
   ```

4. Upload or mount the CHASE_DB1 dataset (28 images) as described in the notebook, then run the cells in order: preprocessing, prior computation, segmentation, NCA topology refinement, and visualisation of the retinal vessel masks.
