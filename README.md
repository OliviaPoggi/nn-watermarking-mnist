# Black-box watermarking of neural networks on MNIST

**Course:** Security & Privacy in AI, MSc AI & Data Science, FH Technikum Wien (Winter 2026) · **Group project** — team: [add names]

## Goal
Reproduce and extend *Zhong et al. (2020), "Protecting IP of Deep Neural Networks with Watermarking: A New Label Helps"*: a CNN is trained with an extra output class so that the owner can later prove ownership by querying the model with secret key images (black-box verification).

## What the notebook does
- Fixed data partitions and evaluation sets from the official MNIST splits; multiple random seeds with different watermark owners.
- Two key families: **binary patch keys** and **Gaussian-noise keys**, plus decoy, calibration and nearby keys as negative controls.
- Measures **fidelity** (accuracy on normal data), **effectiveness** (watermark response), **specificity** (rejection of foreign keys) and robustness.
- Across-seed estimates with confidence intervals and paired effects; convergence figures.
- **Cross-owner verification** without retraining: tests whether one owner's key is wrongly accepted by another owner's model.

## Stack
Python · TensorFlow / Keras · NumPy · pandas · SciPy · scikit-learn · Matplotlib

## Note
A reproducibility exercise, not a production-grade watermarking system. Results vary slightly across TensorFlow versions and hardware.
