# Breast MRI Based Cancer Subtype Classification and Treatment Response Analysis

Academic project for analyzing breast MRI metadata, clinical features, historical radiomics, and exploratory neoadjuvant chemotherapy response. The workflow audits cohort labels and MRI annotations, prepares features, evaluates subtype classifiers, and demonstrates patient selection and prediction in a Colab interface.

## Repository Structure

| Path | Description |
| --- | --- |
| `Breast_MRI_Combined_Classification_Treatment_Response.ipynb` | Main Google Colab notebook containing data reconciliation, MRI and annotation audits, feature preparation, cross-validation, exploratory response analysis, and the patient-selection demonstrator. |
| `requirements.txt` | Main Python dependencies used by the notebook. |
| `.gitignore` | Excludes local environments and patient data or generated artifacts. |

## Quick Start

### 1. Set up Python

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Prepare authorized project files

The notebook was developed in Google Colab and expects project data in Google Drive at `MyDrive/treatment resp/`. It reads clinical workbooks, cohort CSV files, MRI DICOM series, annotation data, and some previously generated outputs from that location. These files are not included in this repository.

Open the notebook in Google Colab, make the authorized project files available at the expected location, and run the cells in sequence. Later cells depend on files created or inspected by earlier cells. For local Jupyter use, edit the Colab Drive mount and project root paths to match your local data location.

## Reported Results

The project poster reports:

- Subtype cohort: 86 patients (61 IDC and 25 ILC).
- Neoadjuvant response cohort: 22 patients (3 pCR and 19 non-pCR).
- Clinical-only logistic regression: ROC-AUC 0.588, accuracy 61.1%.
- Clinical plus historical radiomics: ROC-AUC 0.501, accuracy 54.1%.
- The poster attributes weaker radiomics performance to constant/duplicate features and invalid annotation bounds in the audited source cohort.

The response cohort is very small, so its results are descriptive and exploratory. They do not support reliable predictive claims.

## Scope and Data

No patient-level clinical data, MRI images, trained models, or generated result files are committed. The notebook includes cohort-level figures and workflow logic. This project is an academic research demonstrator and is not a clinically validated diagnostic or treatment tool.

## Reproducibility Notes

The notebook contains iterative audit and analysis cells, including repeated versions of the final prediction interface. Follow the notebook sequence and use the final corrected interface cell where applicable. Results can vary if source files or package versions differ from the original project environment.
