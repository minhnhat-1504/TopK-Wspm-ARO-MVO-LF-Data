# Datasets and Item Weights for Top-K Weighted Sequential Pattern Mining (ARO-MVO-LF)

This repository provides the preprocessed sequential datasets and static item weight files used in the experiments for **ARO-MVO-LF** on Top-K Weighted Sequential Pattern Mining (WSPM).

## Repository Structure

```text
.
├── data/
│   ├── BMS2.txt                   # BMS2 sequential transactions (SPMF format)
│   ├── BMS2_weight.txt            # Static simulated item weights for BMS2 [1.01, 9.99]
│   ├── online_retail.txt          # Online Retail sequential transactions (SPMF format)
│   └── online_retail_weight.txt   # Normalized unit-price item weights for Online Retail [0.01, 1.00]
└── README.md
```

## Dataset Summary

| Dataset | Source | Sequences | Avg. Length (itemsets) | Raw Items | Filtered Items ($\theta_{sup}=0.005$) | Weight Range `[Min, Max]` (Mean) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **BMS2** | KDD Cup 2000 / SPMF | 77,512 | 4.62 | 3,340 | 170 | `[1.01, 9.99]` (5.53) |
| **Online Retail** | UCI ML Repository | 4,334 | 4.25 | 3,660 | 2,316 | `[0.01, 1.00]` (0.031) |

## File Formats

1. **Sequential Database (`*.txt`, SPMF format):**
   - Each line represents one customer/user sequence ordered by time.
   - `-1` separates consecutive itemsets (events) within a sequence.
   - `-2` marks the end of a sequence.
2. **Item Weights (`*_weight.txt`):**
   - Each line contains `<item_id> <weight>`.
   - **Online Retail:** Normalized unit prices mapped linearly to `[0.01, 1.00]`.
   - **BMS2:** Static simulated weights drawn from a uniform distribution over `[1.00, 10.00]`, preserved identically here to ensure exact reproducibility across runs.
