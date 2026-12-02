# Hiding a signature in a neural network: black-box watermarking on MNIST

**Course:** Security & Privacy in AI, MSc AI & Data Science, FH Technikum Wien (Winter 2026) · **Group 9:** Olivia Poggi Soqueff, Juan Ignacio Ripoll, Ayman Ghanem

## Goal
Reproduce and extend *Zhong et al. (2020), "Protecting IP of Deep Neural Networks with Watermarking: A New Label Helps"*. A CNN classifies MNIST digits as usual, but inputs carrying a secret key should be assigned a new label (class 10), so the owner can later prove ownership by querying the model (black-box verification).

## The question we ended up asking
Early experiments showed that a network could answer "10" both for the owner's key and for keys it had never seen, which made the textbook success rate look better than the ownership evidence really was. We therefore tested whether the model recognises *our* key rather than any unfamiliar mark.

## Design
- **6 watermark variants:** 3 key types (3×3 corner patch, 5×5 corner patch, full-image Gaussian noise with σ = 0.25) × 2 training conditions (with or without decoy examples that teach the model what not to accept).
- **80 CNN trainings over 10 paired seeds:** two convolutional layers (32/64), max-pooling, dropout, dense 128; Adam (1e−3), batch 128, 20 epochs.
- **Fixed exposure:** 55,600 training inputs per model (55,000 digits + 200 genuine keys + 400 decoys or matched placebo examples); owner-key evaluation on 300 unseen carriers.
- **Cross-owner verification without retraining:** each model is challenged with other owners' keys.

## Results
| Measure | Result |
|---|---|
| Normal digit accuracy (all variants, 10 seeds) | ≈ 99.2% (clean baseline 99.21%) |
| Owner-key response, patch keys | 100% |
| Owner-key response, Gaussian key with decoys | 99.93% (2,998 / 3,000) |
| Response to foreign Gaussian keys | 0.059% per image |

The watermark did not cost digit accuracy, and the owner's key was recognised almost perfectly. A convincing black-box ownership test also needs **negative challenges**, not only a strong response to the genuine key. These rates are per-image responses, not formal probabilities of a false ownership claim.

## Stack
Python · TensorFlow / Keras · NumPy · pandas · SciPy · scikit-learn · Matplotlib

## Note
A reproducibility exercise, not a production-grade watermarking system. Results vary slightly across TensorFlow versions and hardware.
