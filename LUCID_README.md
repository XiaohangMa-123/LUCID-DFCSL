# LUCID-DFCSL: Two-Stage Local Debiasing for Client-Specific Class Imbalance in Federated Intrusion Detection

## Dataset Statistics and Detailed Experimental Results

This document presents detailed client-wise class distributions and experimental results associated with the paper, including selected experimental settings, class-wise ablation and comparison results, and supplementary performance metrics. Proposed dataset-release partitions and supplementary values pending verification are distinguished from the manuscript-reported results in the relevant sections.

Bold class names identify designated extreme-tail client–class pairs. All reported F1 values are in [0, 1], rounded to four decimal places.

## 1. Selected Experimental Settings

### 1.1. Training and evaluation settings

| Setting                            | Value                                             |
| ---------------------------------- | ------------------------------------------------- |
| Participating clients per dataset  | 5                                                 |
| Server aggregation                 | Sample-weighted FedAvg                            |
| Shared encoder                     | MLP (128, 64 hidden units)                        |
| Attack-class embedding dimension   | 64                                                |
| Local optimizer                    | AdamW                                             |
| Learning rate                      | 1e-3                                              |
| Batch size                         | 512                                               |
| Local epochs per round             | 20                                                |
| Warm-up phase                      | 24 communication rounds                           |
| Random seeds                       | 2026, 2027, 2028                                  |
| Designated extreme-tail proportion | Below 1% of the corresponding client training set |
| Main class-wise metric             | F1-score                                          |

### 1.2. Selected LUCID-DFCSL calibration parameters

| Parameter                                        | Value | Role                                                   |
| ------------------------------------------------ | ----: | ------------------------------------------------------ |
| Anomaly-gate threshold (δ)                       |  0.60 | Binary routing threshold                               |
| Stage-1 static rarity exponent (η₁)              |  0.25 | Frequency-aware gate weighting                         |
| Stage-2 static rarity exponent (η)               |  0.25 | Frequency-aware attack weighting                       |
| Effective-prior exponent (τₚ)                    |  0.75 | Training-time attack-class logit calibration           |
| Reliability reference count (n₀)                 |    30 | Interpolation between static and recall-driven weights |
| Stage-1 false-negative margin coefficient (λ_fn) |  0.08 | Fixed-margin correction strength                       |

These selected settings follow Section 4.1 of the conference manuscript's fixed-margin formulation. Archived configurations are identified separately. Full implementation settings are not included.

## 2. Dataset Statistics and Client-Specific Class Distributions

The three benchmark protocols retain a complete common label space across five clients. The following dataset-release specification preserves the aggregate training counts, client sizes and designated extreme-tail assignments of the recorded training partitions.

| Dataset           | Clients | Classes | Total training samples | Client size (min–max) | Designated pairs |
| ----------------- | ------: | ------: | ---------------------: | --------------------: | ---------------: |
| CICIDS2017        |       5 |       9 |                225,899 |         42,676–47,200 |                8 |
| CSE-CIC-IDS2018   |       5 |       8 |                188,387 |         36,187–39,343 |                7 |
| CIC-IoT IDAD 2024 |       5 |       5 |              1,178,786 |       124,001–286,650 |                5 |

### 2.1. CICIDS2017

Each cell specifies the target sample count and its percentage of the corresponding client training set for the planned dataset release. Bold cells denote designated extreme-tail attacks.

| Class            |               C0 |               C1 |               C2 |               C3 |               C4 |             Total |
| ---------------- | ---------------: | ---------------: | ---------------: | ---------------: | ---------------: | ----------------: |
| BENIGN           | 36,338 (81.204%) | 36,524 (82.776%) | 36,216 (84.863%) | 36,363 (77.040%) | 36,381 (77.160%) | 181,822 (80.488%) |
| DoS Hulk         |  4,693 (10.487%) |  4,522 (10.248%) |  **43 (0.101%)** |   4,650 (9.852%) |   4,553 (9.656%) |   18,461 (8.172%) |
| PortScan         |   3,092 (6.910%) |  **36 (0.082%)** |   3,241 (7.594%) |   3,134 (6.640%) |   3,186 (6.757%) |   12,689 (5.617%) |
| DDoS             |  **38 (0.085%)** |   2,490 (5.643%) |   2,603 (6.099%) |   2,532 (5.364%) |   2,555 (5.419%) |   10,218 (4.523%) |
| DoS GoldenEye    |     196 (0.438%) |     181 (0.410%) |     193 (0.452%) |     182 (0.386%) |  **46 (0.098%)** |      798 (0.353%) |
| FTP-Patator      |     139 (0.311%) |     147 (0.333%) |     144 (0.337%) |  **35 (0.074%)** |     145 (0.308%) |      610 (0.270%) |
| SSH-Patator      |     106 (0.237%) |      97 (0.220%) |  **41 (0.096%)** |     104 (0.220%) |      99 (0.210%) |      447 (0.198%) |
| DoS slowloris    |     103 (0.230%) |  **37 (0.084%)** |      98 (0.230%) |     105 (0.222%) |      96 (0.204%) |      439 (0.194%) |
| DoS Slowhttptest |  **44 (0.098%)** |      90 (0.204%) |      97 (0.227%) |      95 (0.201%) |      89 (0.189%) |      415 (0.184%) |
| **Total**        |    44,749 (100%) |    44,124 (100%) |    42,676 (100%) |    47,200 (100%) |    47,150 (100%) |    225,899 (100%) |

### 2.2. CSE-CIC-IDS2018

| Class          |               C0 |               C1 |               C2 |               C3 |               C4 |             Total |
| -------------- | ---------------: | ---------------: | ---------------: | ---------------: | ---------------: | ----------------: |
| Benign         | 28,630 (77.615%) | 28,726 (79.382%) | 28,732 (73.030%) | 28,610 (74.379%) | 28,700 (76.523%) | 143,398 (76.119%) |
| DDoS-HOIC      |   3,649 (9.892%) |  **37 (0.102%)** |   3,507 (8.914%) |   3,598 (9.354%) |   3,515 (9.372%) |   14,306 (7.594%) |
| DDoS-LOIC-HTTP |  **42 (0.114%)** |   2,921 (8.072%) |   3,052 (7.757%) |   2,957 (7.688%) |   3,028 (8.074%) |   12,000 (6.370%) |
| DoS Hulk       |   2,343 (6.352%) |   2,438 (6.737%) |   2,316 (5.887%) |   2,462 (6.401%) |  **41 (0.109%)** |    9,600 (5.096%) |
| DoS GoldenEye  |     177 (0.480%) |  **35 (0.097%)** |     188 (0.478%) |     193 (0.502%) |     179 (0.477%) |      772 (0.410%) |
| DoS Slowloris  |  **46 (0.125%)** |      57 (0.158%) |      63 (0.160%) |      55 (0.143%) |      59 (0.157%) |      280 (0.149%) |
| Bot            |   1,459 (3.955%) |   1,406 (3.885%) |   1,441 (3.663%) |  **39 (0.101%)** |   1,430 (3.813%) |    5,775 (3.065%) |
| SSH-Bruteforce |     541 (1.467%) |     567 (1.567%) |  **44 (0.112%)** |     551 (1.432%) |     553 (1.474%) |    2,256 (1.198%) |
| **Total**      |    36,887 (100%) |    36,187 (100%) |    39,343 (100%) |    38,465 (100%) |    37,505 (100%) |    188,387 (100%) |

### 2.3. CIC-IoT IDAD 2024

| Class      |                C0 |                C1 |                C2 |                C3 |               C4 |             Total |
| ---------- | ----------------: | ----------------: | ----------------: | ----------------: | ---------------: | ----------------: |
| Benign     |  29,654 (10.345%) |  30,004 (10.620%) |  30,049 (10.483%) |  29,737 (14.947%) | 30,546 (24.634%) | 149,990 (12.724%) |
| BruteForce |   **36 (0.013%)** |      723 (0.256%) |   **44 (0.015%)** |      710 (0.357%) |     720 (0.581%) |    2,233 (0.189%) |
| DDoS       |  89,285 (31.148%) |  87,659 (31.026%) |  88,872 (31.004%) |   **37 (0.019%)** | 87,851 (70.847%) | 353,704 (30.006%) |
| DoS        | 162,792 (56.791%) | 164,112 (58.085%) | 162,935 (56.841%) | 163,620 (82.242%) |  **42 (0.034%)** | 653,501 (55.438%) |
| Mirai      |    4,883 (1.703%) |   **38 (0.013%)** |    4,749 (1.657%) |    4,846 (2.436%) |   4,842 (3.905%) |   19,358 (1.642%) |
| **Total**  |    286,650 (100%) |    282,536 (100%) |    286,649 (100%) |    198,950 (100%) |   124,001 (100%) |  1,178,786 (100%) |

## 3. Ablation Study: CICIDS2017

The conference manuscript compares FedAvg, M1, M2 and Full (LUCID-DFCSL). M1 represents Stage-1 anomaly-gate calibration, M2 represents Stage-2 reliability-aware attack-class calibration, and Full combines both. The historical archive contains earlier module configurations; it is not independently established that these are exact single-switch ablations of the manuscript implementation.

### 3.1. Detailed client-wise, all-class F1 (internal alignment)

The five tables cover all 45 client–class pairs. The eight designated rows retain manuscript Table 1. For internal reconciliation, the Full column uses the corresponding LUCID-DFCSL values in Section 4.1; the six changed non-designated entries are comparison references, not independent ablation measurements. Their original values are retained in the accompanying audit. Other archived ablation values are unchanged.

#### Client C0

| Class                | FedAvg |     M1 |     M2 |   Full |
| -------------------- | -----: | -----: | -----: | -----: |
| BENIGN               | 0.6825 | 0.7381 | 0.6564 | 0.7916 |
| DoS Hulk             | 0.9091 | 0.9091 | 0.9024 | 0.8963 |
| PortScan             | 0.7963 | 0.7963 | 0.8426 | 0.8826 |
| **DDoS**             | 0.9542 | 0.9685 | 0.9617 | 0.9786 |
| DoS GoldenEye        | 0.8889 | 0.8889 | 0.8593 | 0.8889 |
| FTP-Patator          | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| SSH-Patator          | 0.5714 | 0.7143 | 0.5714 | 0.8571 |
| DoS slowloris        | 1.0000 | 1.0000 | 0.9630 | 1.0000 |
| **DoS Slowhttptest** | 0.8478 | 0.9721 | 0.9516 | 0.9664 |

#### Client C1

| Class             | FedAvg |     M1 |     M2 |   Full |
| ----------------- | -----: | -----: | -----: | -----: |
| BENIGN            | 0.7326 | 0.7304 | 0.6508 | 0.8533 |
| DoS Hulk          | 1.0000 | 0.9259 | 0.9167 | 0.9259 |
| **PortScan**      | 0.9259 | 0.9138 | 0.9217 | 0.9346 |
| DDoS              | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| DoS GoldenEye     | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| FTP-Patator       | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| SSH-Patator       | 0.5714 | 0.7143 | 0.5714 | 0.8571 |
| **DoS slowloris** | 0.9184 | 0.9713 | 0.9635 | 0.9821 |
| DoS Slowhttptest  | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

#### Client C2

| Class            | FedAvg |     M1 |     M2 |   Full |
| ---------------- | -----: | -----: | -----: | -----: |
| BENIGN           | 0.7723 | 0.8372 | 0.7723 | 0.8333 |
| **DoS Hulk**     | 0.8627 | 0.9738 | 0.9364 | 0.9519 |
| PortScan         | 0.8796 | 0.9259 | 0.9630 | 0.9630 |
| DDoS             | 0.9813 | 0.9832 | 0.9981 | 1.0000 |
| DoS GoldenEye    | 0.9762 | 0.9873 | 0.9734 | 1.0000 |
| FTP-Patator      | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **SSH-Patator**  | 0.7500 | 0.8333 | 0.7816 | 0.9167 |
| DoS slowloris    | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| DoS Slowhttptest | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

#### Client C3

| Class            | FedAvg |     M1 |     M2 |   Full |
| ---------------- | -----: | -----: | -----: | -----: |
| BENIGN           | 0.6144 | 0.6845 | 0.6906 | 0.8369 |
| DoS Hulk         | 0.9630 | 1.0000 | 1.0000 | 1.0000 |
| PortScan         | 0.6364 | 0.6364 | 0.7727 | 0.8364 |
| DDoS             | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| DoS GoldenEye    | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **FTP-Patator**  | 0.8561 | 0.9694 | 0.9587 | 0.9752 |
| SSH-Patator      | 0.3333 | 0.5185 | 0.3333 | 0.7037 |
| DoS slowloris    | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| DoS Slowhttptest | 0.8889 | 0.9259 | 0.9259 | 0.8889 |

#### Client C4

| Class             | FedAvg |     M1 |     M2 |   Full |
| ----------------- | -----: | -----: | -----: | -----: |
| BENIGN            | 0.8159 | 0.8372 | 0.8159 | 0.8892 |
| DoS Hulk          | 0.9091 | 0.9091 | 0.9394 | 0.9697 |
| PortScan          | 0.8333 | 0.8333 | 0.8796 | 0.8796 |
| DDoS              | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **DoS GoldenEye** | 0.8889 | 0.9016 | 0.8937 | 0.9078 |
| FTP-Patator       | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| SSH-Patator       | 0.8889 | 0.9259 | 0.8889 | 0.9630 |
| DoS slowloris     | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| DoS Slowhttptest  | 0.9921 | 0.9887 | 0.9953 | 1.0000 |

## 4. Comparative Experiments

The comparison includes FedLC, Fed-GraB, BalanceFL, FedLF and LUCID-DFCSL. Manuscript Table 2 values and all other v9 comparison working values are unchanged. Non-manuscript entries include historical diagnostics and illustrative or unverified working values; see the accompanying audit for their status.

### 4.1. CICIDS2017

#### Client C0

| Class                |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| -------------------- | -----: | -------: | --------: | -----: | ----------: |
| BENIGN               | 0.6405 |   0.2090 |    0.5556 | 0.8189 |      0.7916 |
| DoS Hulk             | 0.9091 |   0.1333 |    0.9091 | 0.9091 |      0.8963 |
| PortScan             | 0.8426 |   0.4716 |    0.7500 | 0.8889 |      0.8826 |
| **DDoS**             | 0.9756 |   0.0794 |    0.9834 | 0.9728 |      0.9786 |
| DoS GoldenEye        | 0.8889 |   0.4859 |    0.8889 | 0.8889 |      0.8889 |
| FTP-Patator          | 1.0000 |   0.4024 |    1.0000 | 0.9697 |      1.0000 |
| SSH-Patator          | 0.7143 |   0.4181 |    0.5714 | 1.0000 |      0.8571 |
| DoS slowloris        | 0.7475 |   0.3086 |    0.6667 | 0.5271 |      1.0000 |
| **DoS Slowhttptest** | 0.7500 |   0.3416 |    0.7444 | 0.7516 |      0.9664 |

#### Client C1

| Class             |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| ----------------- | -----: | -------: | --------: | -----: | ----------: |
| BENIGN            | 0.6607 |   0.3645 |    0.6250 | 0.8054 |      0.8533 |
| DoS Hulk          | 1.0000 |   0.1333 |    1.0000 | 1.0000 |      0.9259 |
| **PortScan**      | 0.8296 |   0.3001 |    0.8889 | 0.8586 |      0.9346 |
| DDoS              | 1.0000 |   0.0709 |    1.0000 | 1.0000 |      1.0000 |
| DoS GoldenEye     | 0.9630 |   0.0188 |    0.8889 | 0.9259 |      1.0000 |
| FTP-Patator       | 1.0000 |   0.4817 |    1.0000 | 1.0000 |      1.0000 |
| SSH-Patator       | 0.7143 |   0.2627 |    0.5714 | 1.0000 |      0.8571 |
| **DoS slowloris** | 0.9259 |   0.3802 |    0.8889 | 0.8921 |      0.9821 |
| DoS Slowhttptest  | 1.0000 |   0.1768 |    1.0000 | 1.0000 |      1.0000 |

#### Client C2

| Class            |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| ---------------- | -----: | -------: | --------: | -----: | ----------: |
| BENIGN           | 0.5361 |   0.2310 |    0.5175 | 0.5287 |      0.8333 |
| **DoS Hulk**     | 0.9091 |   0.1333 |    0.9127 | 0.9049 |      0.9519 |
| PortScan         | 0.7963 |   0.3402 |    0.7500 | 0.8889 |      0.9630 |
| DDoS             | 1.0000 |   0.0709 |    1.0000 | 1.0000 |      1.0000 |
| DoS GoldenEye    | 0.3333 |   0.1594 |    0.3333 | 0.4722 |      1.0000 |
| FTP-Patator      | 0.8889 |   0.4205 |    0.8889 | 0.8333 |      1.0000 |
| **SSH-Patator**  | 0.8333 |   0.0000 |    0.7500 | 0.9091 |      0.9167 |
| DoS slowloris    | 0.3333 |   0.1972 |    0.4722 | 0.2619 |      1.0000 |
| DoS Slowhttptest | 0.8000 |   0.4091 |    0.8296 | 0.6310 |      1.0000 |

#### Client C3

| Class            |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| ---------------- | -----: | -------: | --------: | -----: | ----------: |
| BENIGN           | 0.6405 |   0.3197 |    0.5458 | 0.8189 |      0.8369 |
| DoS Hulk         | 1.0000 |   0.1333 |    1.0000 | 0.9141 |      1.0000 |
| PortScan         | 0.6556 |   0.3237 |    0.5000 | 0.8586 |      0.8364 |
| DDoS             | 1.0000 |   0.0775 |    1.0000 | 1.0000 |      1.0000 |
| DoS GoldenEye    | 1.0000 |   0.4307 |    0.9630 | 0.7500 |      1.0000 |
| **FTP-Patator**  | 0.9698 |   0.4612 |    0.9736 | 0.9804 |      0.9752 |
| SSH-Patator      | 0.5185 |   0.2619 |    0.3333 | 0.8889 |      0.7037 |
| DoS slowloris    | 0.9259 |   0.5023 |    0.8889 | 0.8889 |      1.0000 |
| DoS Slowhttptest | 0.8889 |   0.1313 |    0.8889 | 0.8889 |      0.8889 |

#### Client C4

| Class             |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| ----------------- | -----: | -------: | --------: | -----: | ----------: |
| BENIGN            | 0.6608 |   0.2807 |    0.5882 | 0.8442 |      0.8892 |
| DoS Hulk          | 0.9091 |   0.1333 |    0.9091 | 0.9091 |      0.9697 |
| PortScan          | 0.7963 |   0.3732 |    0.7500 | 0.8462 |      0.8796 |
| DDoS              | 1.0000 |   0.0833 |    1.0000 | 1.0000 |      1.0000 |
| **DoS GoldenEye** | 0.7500 |   0.3044 |    0.7476 | 0.7532 |      0.9078 |
| FTP-Patator       | 1.0000 |   0.5187 |    1.0000 | 1.0000 |      1.0000 |
| SSH-Patator       | 0.9259 |   0.4795 |    0.8889 | 1.0000 |      0.9630 |
| DoS slowloris     | 0.7143 |   0.2506 |    0.5714 | 0.5714 |      1.0000 |
| DoS Slowhttptest  | 1.0000 |   0.6579 |    1.0000 | 1.0000 |      1.0000 |

### 4.2. CSE-CIC-IDS2018

#### Client C0

| Class              |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| ------------------ | -----: | -------: | --------: | -----: | ----------: |
| Benign             | 0.2979 |   0.1825 |    0.2969 | 0.9647 |      0.9994 |
| DDoS-HOIC          | 1.0000 |   0.9236 |    1.0000 | 1.0000 |      1.0000 |
| **DDoS-LOIC-HTTP** | 0.8833 |   0.5986 |    0.7500 | 0.9500 |      0.9996 |
| DoS Hulk           | 0.9377 |   0.0993 |    0.9559 | 0.9671 |      1.0000 |
| DoS GoldenEye      | 0.7036 |   0.3467 |    0.6636 | 0.7061 |      1.0000 |
| **DoS Slowloris**  | 0.6442 |   0.2314 |    0.6667 | 0.6207 |      0.9915 |
| Bot                | 1.0000 |   0.6667 |    1.0000 | 1.0000 |      1.0000 |
| SSH-Bruteforce     | 0.2184 |   0.0716 |    0.2849 | 1.0000 |      1.0000 |

#### Client C1

| Class             |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| ----------------- | -----: | -------: | --------: | -----: | ----------: |
| Benign            | 0.8545 |   0.3372 |    0.8389 | 0.9896 |      0.9993 |
| **DDoS-HOIC**     | 0.9744 |   0.9548 |    0.9724 | 0.9998 |      0.9867 |
| DDoS-LOIC-HTTP    | 0.8384 |   0.5282 |    0.7879 | 0.8636 |      1.0000 |
| DoS Hulk          | 0.9195 |   0.1001 |    0.9554 | 0.8696 |      1.0000 |
| **DoS GoldenEye** | 0.7879 |   0.2433 |    0.6981 | 0.7626 |      0.9895 |
| DoS Slowloris     | 0.9122 |   0.3505 |    0.9744 | 0.7879 |      0.9915 |
| Bot               | 1.0000 |   0.6667 |    1.0000 | 1.0000 |      1.0000 |
| SSH-Bruteforce    | 0.2437 |   0.0965 |    0.3172 | 1.0000 |      1.0000 |

#### Client C2

| Class              |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| ------------------ | -----: | -------: | --------: | -----: | ----------: |
| Benign             | 0.9249 |   0.4179 |    0.9086 | 0.9865 |      1.0000 |
| DDoS-HOIC          | 1.0000 |   0.9117 |    1.0000 | 1.0000 |      1.0000 |
| DDoS-LOIC-HTTP     | 0.8376 |   0.5085 |    0.6667 | 0.9231 |      1.0000 |
| DoS Hulk           | 0.9153 |   0.1061 |    0.9359 | 0.8696 |      1.0000 |
| DoS GoldenEye      | 0.7829 |   0.2784 |    0.7314 | 0.8320 |      1.0000 |
| DoS Slowloris      | 0.9524 |   0.3431 |    1.0000 | 0.8571 |      1.0000 |
| Bot                | 1.0000 |   0.6667 |    1.0000 | 1.0000 |      1.0000 |
| **SSH-Bruteforce** | 0.1986 |   0.0000 |    0.2714 | 0.9961 |      0.9824 |

#### Client C3

| Class          |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| -------------- | -----: | -------: | --------: | -----: | ----------: |
| Benign         | 0.9187 |   0.3608 |    0.8927 | 0.9832 |      0.9972 |
| DDoS-HOIC      | 1.0000 |   0.8896 |    1.0000 | 1.0000 |      1.0000 |
| DDoS-LOIC-HTTP | 0.8130 |   0.5291 |    0.6207 | 0.9091 |      1.0000 |
| DoS Hulk       | 0.9767 |   0.1244 |    1.0000 | 0.9302 |      1.0000 |
| DoS GoldenEye  | 0.7124 |   0.3148 |    0.6716 | 0.7265 |      1.0000 |
| DoS Slowloris  | 0.8871 |   0.3211 |    0.9189 | 0.8235 |      0.9744 |
| **Bot**        | 0.9718 |   0.6667 |    1.0000 | 0.9706 |      0.9824 |
| SSH-Bruteforce | 0.1649 |   0.0837 |    0.2296 | 1.0000 |      1.0000 |

#### Client C4

| Class          |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| -------------- | -----: | -------: | --------: | -----: | ----------: |
| Benign         | 0.9164 |   0.4644 |    0.8838 | 0.9735 |      1.0000 |
| DDoS-HOIC      | 1.0000 |   0.9078 |    1.0000 | 1.0000 |      1.0000 |
| DDoS-LOIC-HTTP | 0.7740 |   0.5007 |    0.4615 | 0.9302 |      1.0000 |
| **DoS Hulk**   | 0.9291 |   0.1198 |    0.9739 | 0.9302 |      0.9998 |
| DoS GoldenEye  | 0.7231 |   0.2930 |    0.6800 | 0.7231 |      1.0000 |
| DoS Slowloris  | 0.8871 |   0.4477 |    0.9189 | 0.8459 |      1.0000 |
| Bot            | 1.0000 |   0.6667 |    1.0000 | 1.0000 |      1.0000 |
| SSH-Bruteforce | 0.2667 |   0.1128 |    0.2667 | 1.0000 |      1.0000 |

### 4.3. CIC-IoT IDAD 2024

#### Client C0

| Class          |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| -------------- | -----: | -------: | --------: | -----: | ----------: |
| Benign         | 0.5399 |   0.3357 |    0.5378 | 0.5301 |      0.8234 |
| **BruteForce** | 0.2386 |   0.0947 |    0.3275 | 0.0000 |      0.8436 |
| DDoS           | 0.9057 |   0.2730 |    0.8972 | 0.8935 |      0.9563 |
| DoS            | 0.9351 |   0.0769 |    0.9271 | 0.9234 |      0.9834 |
| Mirai          | 0.4682 |   0.1718 |    0.4740 | 0.4285 |      0.8856 |

#### Client C1

| Class      |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| ---------- | -----: | -------: | --------: | -----: | ----------: |
| Benign     | 0.5610 |   0.3407 |    0.5645 | 0.5480 |      0.8014 |
| BruteForce | 0.1928 |   0.0784 |    0.2841 | 0.1366 |      0.7608 |
| DDoS       | 0.8687 |   0.2740 |    0.8592 | 0.8788 |      0.9756 |
| DoS        | 0.9503 |   0.2140 |    0.9621 | 0.9573 |      0.9580 |
| **Mirai**  | 0.4227 |   0.0000 |    0.4120 | 0.3999 |      0.8319 |

#### Client C2

| Class          |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| -------------- | -----: | -------: | --------: | -----: | ----------: |
| Benign         | 0.5358 |   0.3407 |    0.5343 | 0.5229 |      0.8175 |
| **BruteForce** | 0.2217 |   0.0000 |    0.3094 | 0.1179 |      0.8116 |
| DDoS           | 0.8741 |   0.3805 |    0.8798 | 0.8872 |      0.9717 |
| DoS            | 0.9580 |   0.2407 |    0.9580 | 0.9699 |      0.9661 |
| Mirai          | 0.2732 |   0.1253 |    0.2609 | 0.2855 |      0.8592 |

#### Client C3

| Class      |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| ---------- | -----: | -------: | --------: | -----: | ----------: |
| Benign     | 0.5307 |   0.3391 |    0.5270 | 0.5218 |      0.8139 |
| BruteForce | 0.0000 |   0.0863 |    0.2417 | 0.1548 |      0.7032 |
| **DDoS**   | 0.8605 |   0.2608 |    0.8736 | 0.8952 |      0.9631 |
| DoS        | 0.9832 |   0.2124 |    0.9874 | 0.9873 |      0.9710 |
| Mirai      | 0.2351 |   0.0916 |    0.2351 | 0.2216 |      0.8506 |

#### Client C4

| Class      |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| ---------- | -----: | -------: | --------: | -----: | ----------: |
| Benign     | 0.5723 |   0.3382 |    0.5639 | 0.5393 |      0.8274 |
| BruteForce | 0.2749 |   0.1032 |    0.3368 | 0.2185 |      0.8486 |
| DDoS       | 0.8794 |   0.3296 |    0.9018 | 0.9211 |      0.9918 |
| **DoS**    | 0.9678 |   0.2447 |    0.9717 | 0.9756 |      0.9836 |
| Mirai      | 0.3596 |   0.1522 |    0.3892 | 0.3377 |      0.8224 |

## 5. Selected Supplementary Metrics

The following four metrics are descriptive summaries of the detailed working tables above. Each client has the same retained label space within a dataset. Client-mean Macro-F1 therefore averages all client–class F1 entries equally. Extreme-tail F1 averages only the designated client–class pairs (manuscript Tables 1 and 2). Non-designated attack F1 excludes both benign traffic and those designated pairs; it can include naturally scarce attacks. Benign F1 averages the five benign-class scores. The non-tail and all-class summaries are for internal verification until the matched experimental records are confirmed; these are not pooled/global-model F1 scores.

**CICIDS2017 — Ablation**

| Metric                              | FedAvg |     M1 |     M2 |   Full |
| ----------------------------------- | -----: | -----: | -----: | -----: |
| Client-mean Macro-F1                | 0.8820 | 0.9101 | 0.8952 | 0.9407 |
| Extreme-tail F1 (8 pairs)           | 0.8755 | 0.9380 | 0.9211 | 0.9517 |
| Non-designated attack F1 (32 pairs) | 0.9084 | 0.9257 | 0.9166 | 0.9535 |
| Benign F1                           | 0.7235 | 0.7655 | 0.7172 | 0.8409 |

**CICIDS2017 — Comparison**

| Metric                              |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| ----------------------------------- | -----: | -------: | --------: | -----: | ----------: |
| Client-mean Macro-F1                | 0.8300 |   0.2827 |    0.7986 | 0.8567 |      0.9407 |
| Extreme-tail F1 (8 pairs)           | 0.8679 |   0.2500 |    0.8612 | 0.8778 |      0.9517 |
| Non-designated attack F1 (32 pairs) | 0.8521 |   0.2912 |    0.8192 | 0.8660 |      0.9535 |
| Benign F1                           | 0.6277 |   0.2810 |    0.5664 | 0.7632 |      0.8409 |

**CSE-CIC-IDS2018 — Comparison**

| Metric                              |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| ----------------------------------- | -----: | -------: | --------: | -----: | ----------: |
| Client-mean Macro-F1                | 0.7942 |   0.4108 |    0.7799 | 0.9173 |      0.9973 |
| Extreme-tail F1 (7 pairs)           | 0.7699 |   0.4021 |    0.7618 | 0.8900 |      0.9903 |
| Non-designated attack F1 (28 pairs) | 0.8024 |   0.4234 |    0.7872 | 0.9130 |      0.9988 |
| Benign F1                           | 0.7825 |   0.3526 |    0.7642 | 0.9795 |      0.9992 |

**CIC-IoT IDAD 2024 — Comparison**

| Metric                              |  FedLC | Fed-GraB | BalanceFL |  FedLF | LUCID-DFCSL |
| ----------------------------------- | -----: | -------: | --------: | -----: | ----------: |
| Client-mean Macro-F1                | 0.5844 |   0.2042 |    0.6086 | 0.5701 |      0.8809 |
| Extreme-tail F1 (5 pairs)           | 0.5423 |   0.1200 |    0.5788 | 0.4777 |      0.8868 |
| Non-designated attack F1 (15 pairs) | 0.6106 |   0.1873 |    0.6396 | 0.6134 |      0.9003 |
| Benign F1                           | 0.5479 |   0.3389 |    0.5455 | 0.5324 |      0.8167 |

Benign false-positive rate, accuracy and pooled/global Macro-F1 require matched held-out predictions or confusion matrices. Benign F1 is not a substitute for FPR.

## 6. Data and Code Availability

- **Datasets:** All three benchmark datasets (CICIDS2017, CSE-CIC-IDS2018, and CIC-IoT IDAD 2024) are publicly available.

- **Dataset Partitions:** Detailed client-wise class distributions and designated extreme-tail class assignments are provided in Section 2.

- **Experimental Results:** Detailed class-wise results and selected supplementary performance metrics are provided in this document for reference.

- **Source Code:** We are considering releasing the implementation of LUCID-DFCSL upon acceptance of the paper.
