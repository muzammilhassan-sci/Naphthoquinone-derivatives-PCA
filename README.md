# Naphthoquinone Derivatives – Chemical Space Analysis

Reproducible molecular chemical space analysis using RDKit, Morgan fingerprints, Principal Component Analysis (PCA), and K-means clustering.

## Project Overview

This project demonstrates a computational workflow for exploring the chemical space of a molecular dataset.

The workflow converts molecular SMILES strings into molecular fingerprints, reduces their dimensionality using PCA, and applies K-means clustering to explore structural groupings and identify representative compounds.

## Methodology

1. **Data preparation:** Import molecular structures from a CSV dataset and perform basic data quality checks.
2. **Molecular representation:** Generate Morgan fingerprints using RDKit.
3. **Dimensionality reduction:** Apply PCA to represent molecules in two-dimensional chemical space.
4. **Clustering:** Perform exploratory K-means clustering on the two-dimensional PCA coordinates.
5. **Cluster analysis:** Summarize cluster properties and identify representative molecules.
6. **Visualization:** Generate PCA plots, cluster visualizations, and representative molecular structures.

## Tools and Technologies

- Python
- Google Colab
- RDKit
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Repository Structure

- `Naphthoquinone_derivatives_PCA.ipynb` – Main analysis notebook.
- `data/input/` – Input molecular dataset.
- `results/figures/` – Generated visualizations.
- `results/tables/` – Generated CSV analysis results.
- `requirements.txt` – Python package dependencies.

## How to Run

1. Open the notebook in Google Colab.
2. Upload a CSV file containing molecular SMILES strings.
3. Set the appropriate SMILES column name in the notebook.
4. Run the notebook cells in sequence.
5. Review the generated visualizations and CSV results.

## Important Methodological Notes

- Molecular structures are represented using Morgan fingerprints.
- PCA is applied to the fingerprint matrix.
- K-means clustering is performed on the two-dimensional PCA representation.
- Representative compounds are selected from the actual molecular dataset based on their proximity to cluster centroids in PCA space.
- Cluster labels are arbitrary and should not be interpreted as predefined chemical classes.

## Reproducibility

The notebook provides a step-by-step workflow intended to be run in Google Colab. Package dependencies are listed in `requirements.txt`.

## License

The source code is distributed under the MIT License. The licensing and redistribution status of the input dataset should be considered separately.
