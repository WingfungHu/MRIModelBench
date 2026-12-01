# MRIModelBench

## 1. Project Summary

MRIModelBench compares machine learning approaches for four-class brain tumour classification (glioma, meningioma, pituitary tumour, and no tumour) using MRI images. The models evaluated include a stratified DummyClassifier, Decision Tree, K-Nearest Neighbours (KNN), Convolutional Neural Network (CNN), and Qwen2.5-VL models under zero-shot and few-shot configurations.

The CNN achieved the highest mean test macro-F1 of **0.890 ± 0.008** and mean test accuracy of **89.3% ± 0.8%** across five random seeds.

## 2. Environment Setup

### Tested Environment

- Python: 3.14.4 / 3.14.7
- OS: Windows 11, Google Colab (Linux)
- Hardware:
  - Classical models and 3B VLM: Intel i5-11400H, 16 GB RAM, RTX 2050 (4 GB)
  - CNN: Intel i7-13620H, 32 GB RAM, RTX 5060 (8 GB)
  - 7B VLM: Google Colab, Tesla T4 (16 GB)

### Clone the Repository

```bash
git clone https://github.com/WingfungHu/MRIModelBench.git
cd MRIModelBench
```

### Set Up a Virtual Environment

**macOS / Linux:**

```bash
python -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### Optional: VLM Benchmark

Install [Ollama](https://ollama.com), ensure it is running, and download the required models:

```bash
ollama pull qwen2.5vl:3b
ollama pull qwen2.5vl:7b
```

A CUDA-compatible GPU is recommended for CNN training and VLM inference.

## 3. Data Setup

This project uses the [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) by Masoud Nickparvar, distributed under the CC BY 4.0 licence on Kaggle.

1. Download and extract the dataset from Kaggle.
2. Place the `Training` and `Testing` folders inside the `data/` directory.
3. Open and run `Preprocessing_Data.ipynb` before running any model notebooks.

The expected dataset structure is:

```text
data/
├── Training/
│   ├── glioma/
│   ├── meningioma/
│   ├── notumor/
│   └── pituitary/
└── Testing/
    ├── glioma/
    ├── meningioma/
    ├── notumor/
    └── pituitary/
```

Preprocessing performs exact-duplicate removal, stratified splitting, grayscale conversion, and image resizing. The resulting dataset contains 4,728 training, 701 validation, and 1,584 test images.

## 4. Main Result Regeneration

To regenerate the main comparison table and figure from the saved
experimental metrics, run the following command from the repository root:

1. Open `notebooks/Main_Results.ipynb`.
2. Select the project's Python virtual environment.
3. Execute all cells using **Run All**.

- **Input:** `notebooks/model_metrics.csv`
- **Output table:** `notebooks/main_results.csv`
- **Output figure:** `notebooks/model_comparison.png`
- **Expected runtime:** 2.1s

This notebook consolidates previously recorded experimental metrics
without retraining the models. Individual experiments can be reproduced
by running the corresponding model notebooks after data preprocessing.

### Random Seeds

| Experiment | Seed(s) |
|---|---|
| Dataset splitting | 42 |
| Stratified DummyClassifier | 0–4 |
| Decision Tree | 42; 0–4 for repeated runs |
| KNN | Deterministic |
| CNN | 0–4 |
| VLMs | 0 (temperature = 0) |
| Bootstrap analysis | 42 |

## 5. Expected Output

Macro-F1 is the primary evaluation metric. The following results were obtained on the shared test set of 1,584 images.

| Model | Test Macro-F1 |
|---|---:|
| Stratified DummyClassifier | 0.244 ± 0.012 |
| Decision Tree | 0.772 ± 0.002 |
| KNN (k = 57) | 0.611 |
| KNN (k = 1) | 0.870 |
| **CNN (Proposed)** | **0.890 ± 0.008** |
| Qwen2.5-VL 3B (Zero-shot) | 0.371 |
| Qwen2.5-VL 3B (Few-shot) | 0.341 |
| Qwen2.5-VL 7B (Zero-shot) | 0.357 |
| Qwen2.5-VL 7B (Few-shot) | 0.369 |

Values reported with ± represent the mean and standard deviation across five random seeds.

This project is intended for academic research and comparative evaluation, not clinical diagnosis.
