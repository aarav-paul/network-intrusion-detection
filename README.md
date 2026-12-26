# Network Intrusion Detection: MLP vs. Random Forest

Classifying network flows from the CIC-IDS2017 dataset as benign or one of five attack types (PortScan, DDoS, FTP-Patator, SSH-Patator, Bot). The project compares a PyTorch multilayer perceptron with a scikit-learn Random Forest, and also evaluates TabPFN, a pre-trained transformer for tabular data.

This was a three-person group project.

- [`network_intrusion_detection.ipynb`](network_intrusion_detection.ipynb): preprocessing, tuning, training and evaluation
- [`Network Intrusion Detection Report.pdf`](Network%20Intrusion%20Detection%20Report.pdf): full write-up

## Results

On the held-out test set of 154,414 flows:

| Model | Accuracy | Macro-F1 | Bot recall |
|---|---|---|---|
| MLP | 0.9970 | 0.9162 | 0.6438 |
| Random Forest | 0.9984 | 0.9201 | 0.4315 |

- The Random Forest is significantly more accurate (McNemar p ≈ 1.0e-32), but the macro-F1 difference is not significant (95% bootstrap CI for MLP minus Random Forest: -0.0117 to 0.0042).
- The MLP detects more of the rare Bot flows, at the cost of more false alarms.

On a separate class-balanced subset of 1,792 test flows, the report gives TabPFN a macro-F1 of 0.9871, against 0.9210 for the MLP and 0.8853 for the Random Forest. These numbers are not comparable with the table above, because the subset does not reflect real traffic proportions. The TabPFN cells in the notebook are saved without outputs; run them to reproduce the results.

## Approach

- Removed missing, infinite and duplicate rows, leaving 1,029,424 flows
- Reduced 78 features to 59 by dropping constant and duplicate columns, plus three "shortcut" features (destination port and initial TCP window sizes) that can identify the testbed machines rather than the attacks
- Used a stratified 70/15/15 train/validation/test split, with tuning done on validation data only

Flows were split randomly, so flows from the same attack session can appear in both the training and test sets. See the report for the other limitations.

## Running it

Requires Python 3.12+. No GPU is needed.

```bash
pip install -r requirements.txt
jupyter notebook network_intrusion_detection.ipynb
```

Choose **Restart & Run All**. The first run downloads the dataset into `data/` and the TabPFN weights into `models/`; figures and result tables are saved to `figures/`. Tuning and the learning curve are the slowest steps.

## Data

[CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) from the Canadian Institute for Cybersecurity, downloaded through a [Hugging Face mirror](https://huggingface.co/datasets/c01dsnap/CIC-IDS2017).
