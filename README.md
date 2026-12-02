# Phishing URLs Detection

> **College 3rd Year Project** — A machine learning-based system for detecting malicious and phishing URLs using character-level TF-IDF feature extraction and supervised classification models.

---

## Overview

Phishing attacks use deceptive URLs to trick users into revealing sensitive information such as credentials, banking details, or personal data. This project implements an end-to-end machine learning pipeline in Python to classify URLs as **legitimate** or **phishing** based on their lexical and character n-gram patterns, complete with model evaluation, visual comparisons, and an interactive URL prediction widget.

---

## Architecture

```mermaid
flowchart TD
    A["Dataset: phishing_site_urls.csv"] --> B["Data Preprocessing\n(Drop nulls, map labels)"]
    B --> C["Feature Extraction\nTF-IDF Vectorizer\n(analyzer='char', ngram_range=(3,5), max_features=800)"]
    C --> D["Train / Test Split\n(80% Train / 20% Test, random_state=42)"]
    D --> E["Random Forest Classifier\n(n_estimators=100)"]
    D --> F["Logistic Regression"]
    E --> G["Model Evaluation\n(Accuracy, Classification Report, Confusion Matrix)"]
    F --> G
    G --> H["Interactive Predictor\n(ipywidgets URL input & model selector)"]
```

---

## Model Performance

| Model | Accuracy |
| :--- | :---: |
| **Random Forest Classifier** (`n_estimators=100`) | **95.48%** |
| **Logistic Regression** | **89.59%** |

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `phishing URL detection.ipynb` | Main Jupyter / Google Colab notebook containing preprocessing, TF-IDF vectorization, model training, evaluation plots, and interactive `ipywidgets` predictor |
| `phishing_site_urls.csv` | Labeled dataset of URLs used for training and testing |
| `final_RP.pdf` | Research paper / project documentation |
| `final_report (4).pdf` | Final college project report |
| `ppt (1).pdf` | Project presentation slides |

---

## Setup & Installation

You can run this project either in **Google Colab** (recommended, as the notebook is pre-configured for Google Drive) or **locally** using Jupyter Notebook.

### Option 1: Run on Google Colab

1. Upload `phishing_site_urls.csv` to your Google Drive (e.g., `MyDrive/phishing_site_urls.csv`).
2. Open `phishing URL detection.ipynb` in [Google Colab](https://colab.research.google.com/).
3. Run the cells sequentially:
   - Mount Google Drive when prompted.
   - Verify `file_path` in the data loading cell matches the location of `phishing_site_urls.csv` in your Drive.
4. Use the interactive widget at the bottom of the notebook to test any URL with either Random Forest or Logistic Regression.

### Option 2: Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/MrAKM123/Phishing-URLs-Detection.git
   cd Phishing-URLs-Detection
   ```

2. **Create a virtual environment (optional but recommended)**
   ```bash
   python3 -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn ipywidgets jupyter
   ```

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook "phishing URL detection.ipynb"
   ```

5. **Update the dataset path**
   - Skip or comment out the `google.colab` Drive mount cells.
   - Update `file_path` to point to the local file:
     ```python
     file_path = 'phishing_site_urls.csv'
     ```
   - Run all cells to train the models, view evaluation metrics, and use the interactive URL predictor.

---

## Author

**Akash Kumar Maurya**  
*College 3rd Year Project*

- **LinkedIn:** [www.linkedin.com/in/akash-maurya-ba13362a7](https://www.linkedin.com/in/akash-maurya-ba13362a7)
- **Email:** [akashmaurya2905@gmail.com](mailto:akashmaurya2905@gmail.com)
- **GitHub:** [github.com/MrAKM123](https://github.com/MrAKM123)
