# Intelligent Text Analysis

![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat) ![Tkinter](https://img.shields.io/badge/Tkinter-3776AB?style=flat) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat)

A desktop tool that classifies news-like text into four topics and counts words and characters from pasted text or imported documents.

[Workflow](#architecture-and-workflow) · [Run locally](#installation) · [Historical results](#historical-results)

## Problem

A user reviewing a document may need simple text statistics and a suggested topic without switching between tools.

## Objectives

- Train and evaluate a reproducible four-topic classification pipeline.
- Expose local document extraction, counting, and topic scoring through a Tkinter interface.

## Key features

- Accept pasted text or import TXT, text-based PDF, and DOCX files.
- Count whitespace-separated words and characters after trimming the input.
- Show class scores of at least 0.20, with a fallback to the highest-scoring class.

## Technology stack

pandas and scikit-learn for training, joblib for the local model artifact, Tkinter for the interface, and pdfplumber and python-docx for extraction.

## Methodology

The training cell filters missing and unmapped examples, uses article descriptions as input, and fits TF-IDF with up to 3,000 features followed by Multinomial Naive Bayes. It evaluates accuracy on the separate test CSV and saves the pipeline with joblib.

| Class ID | Topic |
|---|---|
| 1 | World |
| 2 | Sports |
| 3 | Business |
| 4 | Sci/Tech |

## Architecture and workflow

```mermaid
flowchart TD
    A["Training CSV descriptions and labels"] --> B["Fit TF-IDF and Multinomial Naive Bayes"]
    B --> C["Evaluate against the test CSV"]
    B --> D["Save topic classifier with joblib"]
    E["Pasted text or TXT, PDF, or DOCX"] --> F["Tkinter text area"]
    F --> G["Word and character counts"]
    F --> H["Topic scores"]
    D --> H
    G --> I["Display analysis"]
    H --> I
```

## Repository structure

| File | Purpose |
|---|---|
| [`Topicpredictionandwordcounter.ipynb`](Topicpredictionandwordcounter.ipynb) | Training cell and Tkinter application cell. |
| [`requirements.txt`](requirements.txt) | Direct Python dependencies and Jupyter tooling. |
| [`.gitignore`](.gitignore) | Excludes local data, credentials, and generated artifacts. |

## Installation

From the repository root in PowerShell, create a virtual environment and install the [listed dependencies](requirements.txt).

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Dependency versions are unpinned. Runtime compatibility has yet to be verified.

## Usage

```powershell
.\.venv\Scripts\python.exe -m jupyter notebook Topicpredictionandwordcounter.ipynb
```

Run the first cell to train and write `topic_classifier.pkl`. Run the second cell with a desktop session and a Python installation that includes Tkinter. Load only a joblib artifact that you generated or explicitly trust.

## Dataset and inputs

The expected format matches AG News. The original local CSVs’ provenance remains unverified. Use an authorized release and place its files at `data/train.csv` and `data/test.csv`. Each file must have a header and exactly three columns in class-ID, title, description order. Add a header to headerless releases before using the retained loader. [AG News dataset description](https://huggingface.co/datasets/sh0416/ag_news/blob/main/README.md) · [fastText benchmark acquisition reference](https://github.com/facebookresearch/fastText/blob/main/classification-results.sh)

## Historical results

| Metric | Saved result | Evaluation data |
|---|---:|---|
| Accuracy | 86.33% | Separate test CSV used by the original notebook |

The value comes from the original notebook’s saved output and has yet to be independently reproduced.

## Known limitations

- The classifier is limited to four topics. Its class probabilities are model estimates.
- PDF import requires an embedded text layer. Token counts use whitespace, and extraction quality depends on the document.

## Future improvements

- Separate training and the desktop entry point, and make data locations configurable.
- Report per-class metrics and validate file import on synthetic documents.

## Acknowledgements and attribution

The expected label scheme follows the AG News benchmark assembled by Xiang Zhang and used in work by Zhang, Junbo Zhao, and Yann LeCun. [Benchmark paper](https://papers.nips.cc/paper_files/paper/2015/hash/250cf8b51c773f3f8dc8b4be867a9a02-Abstract.html)
