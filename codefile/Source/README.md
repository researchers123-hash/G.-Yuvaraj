# PrivEnc_MPAOA-CKG

A Hybrid Optimization Based Distributed Privacy Preserving Encryption Framework for Collaborative Medical Big Data Sharing in Cloud Environments.

## Folder Structure
```text
source/
├── 01_Data_Acquisition_and_Preprocessing.ipynb   # MIMIC-IV & PhysioNet loading/preprocessing
├── 02_DNN_Classification.ipynb                   # 5-layer DNN clinical classification
├── 03_Privacy_Preservation_Layer.ipynb           # k-anonymity, l-diversity & Laplace DP
├── 04_MPAOA_Key_Generation.ipynb                 # Hybrid MPA-AOA optimizer + CSPRNG AES-256 key
├── 05_AES_ECC_CPABE_Encryption.ipynb             # AES-256-GCM, ECC secp256r1 & CP-ABE
├── 06_Evaluation_and_Visualization.ipynb         # Scalability (10K-80K) & system benchmarks
├── main.ipynb                                    # Master notebook connecting all 6 steps
├── requirements.txt                              # Python dependencies
└── README.md                                     # Project documentation
```

## Setup & Installation
1. Create a virtual environment (Python 3.11 recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```
2. Install required libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

## How to Run
- **Option A (Full Pipeline):** Open `main.ipynb` and click **Run All**. It connects and executes steps `01` through `06` in order.
- **Option B (Step-by-Step):** Open and run each notebook sequentially from `01_Data_Acquisition_and_Preprocessing.ipynb` to `06_Evaluation_and_Visualization.ipynb`.

## Datasets
- By default, if `./data/mimic_iv.csv` and `./data/physionet_hs.csv` are not found locally, Step 1 automatically generates realistic synthetic datasets matching the paper's record counts (50,000 MIMIC-IV & 30,000 PhysioNet) and class structures so all code executes cleanly.
- To use the real credentialed datasets, place your preprocessed CSV files at `./data/mimic_iv.csv` and `./data/physionet_hs.csv` following PhysioNet Data Use Agreements.
