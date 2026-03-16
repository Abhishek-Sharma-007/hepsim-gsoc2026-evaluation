# HEPSIM Evaluation – GSoC 2026

This repository contains my solution to the HEPSIM evaluation task for the
ML4SCI Google Summer of Code (GSoC) 2026 program.

## Author

Abhishek Sharma  
Email: [abhisheksharma14077@gmail.com](mailto:abhisheksharma14077@gmail.com)

## Project Overview

This notebook implements a full analysis workflow using the **Pythia8 Quark–Gluon Jets dataset** to study jet structure and perform machine learning classification of quark and gluon jets.

The analysis demonstrates how physics-motivated observables combined with machine learning can distinguish different jet types and provide insights into QCD jet formation.

## Implemented Components

The notebook includes the following steps:

- Structured loading of jet constituent data
- Masking of zero-padded variable-length jet constituents
- Reconstruction of jet four-momenta
- Computation of jet observables:
  - Jet multiplicity
  - Jet mass
  - Jet width
  - Transverse momentum dispersion
- Lorentz boost of jet constituents to the jet center-of-mass frame
- Visualization of jet observable distributions
- Machine learning classification of **quark vs gluon jets**
- Performance evaluation using:
  - ROC curve
  - AUC score
  - Confusion matrix
  - Feature coefficient analysis

## Repository Structure

hepsim-gsoc2026-evaluation
│
├── notebooks
│ └── hepsim_qg_jet_analysis.ipynb
│
├── figures
│ ├── observables_panel.png
│ └── roc_curve.png
│
├── proposal
│ └── Abhishek_Sharma_GSoC2026_HEPSIM_Proposal.pdf
│
├── requirements.txt
└── README.md

---

# Results

Classifier: **Logistic Regression**

Lab-frame AUC: **~0.8537**  
Rest-frame AUC: **~0.8539**

Most discriminating observable: **Jet multiplicity**

---

# Physics Interpretation

The results are consistent with well-known **QCD expectations**:

- Gluon jets have **higher particle multiplicity**
- Gluon jets are **wider**
- Gluon jets typically have **larger jet mass**
- Quark jets are **more collimated**

Because gluons carry a larger color charge, they radiate more strongly, producing more particles in the jet. This explains why **jet multiplicity is the strongest discriminating observable**.

---

# Dataset

The analysis uses the **Pythia8 Quark–Gluon Jets dataset**.

Dataset source:

[https://zenodo.org/records/3164691](https://zenodo.org/records/3164691)

The dataset (~4GB) is **not included in this repository**.

After downloading, place the dataset in a `data/` directory:
data/QG_jets.npz

If the notebook is inside the `notebooks/` directory, the dataset can be loaded using:

```python
np.load("../data/QG_jets.npz")
```

# Requirements

Tested with:

```
Python 3.13.12
```

Install dependencies with:

```
pip install -r requirements.txt
```

---

# Reproducibility

To reproduce the results:

1. Download the dataset from Zenodo
2. Place it inside the `data/` directory
3. Install the dependencies
4. Run the notebook from start to finish

---

# Contact

**Abhishek Sharma**  
  
Email: [abhisheksharma14077@gmail.com](mailto:abhisheksharma14077@gmail.com)

