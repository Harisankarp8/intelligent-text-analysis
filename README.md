# Intelligent Text Analysis

A scikit-learn news topic classifier and Tkinter desktop tool for classifying text and counting words and characters.

**GitHub topics:** `nlp`, `text-classification`, `scikit-learn`, `naive-bayes`, `tkinter`, `document-processing`

## Methodology

The training cell reads separate training and test CSVs, filters missing or unmapped examples, and fits a pipeline using up to 3,000 TF-IDF features and Multinomial Naive Bayes. The article description is the input feature. The code maps labels as follows.

| ID | Topic |
|---|---|
| 1 | World |
| 2 | Sports |
| 3 | Business |
| 4 | Sci/Tech |

The desktop interface accepts pasted text and imports TXT, text-based PDF, and DOCX files. It counts whitespace-separated words and characters after trimming the input. It shows ranked category scores at or above 0.20, falling back to the highest-scoring topic.

## Installation

From this repository folder, create a virtual environment and install the dependencies. The commands below use Windows PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

The requirements list direct imports and Jupyter tooling. Package versions and runtime compatibility have yet to be tested.

## Data, training, and execution

The expected format matches the [AG News dataset description](https://huggingface.co/datasets/sh0416/ag_news/blob/main/README.md). The provenance of the original local CSVs has yet to be confirmed. Use an authorized original-format CSV release, such as the AG News data referenced by the [fastText benchmark script](https://github.com/facebookresearch/fastText/blob/main/classification-results.sh), subject to the source terms. For the retained loader, both files must have a header and exactly three columns in class-ID, title, description order. If the release is headerless, prepend one header row to each local file before use.

1. Place the files at `data/train.csv` and `data/test.csv`. These relative paths replace the original machine-specific paths.
2. Run `.\.venv\Scripts\python.exe -m jupyter notebook Topicpredictionandwordcounter.ipynb` and run the first cell to train, calculate test accuracy, and write `topic_classifier.pkl` locally.
3. Run the second cell to launch the GUI with a Python installation that provides Tkinter and access to a desktop session. Load only the joblib artifact you generated or explicitly trust.

## Results and limitations

The notebook calculates test-set accuracy. The original notebook's saved output reports 86.33% accuracy. This historical result was transcribed from the source notebook and has yet to be reproduced. The class probabilities are model estimates, and the classifier is limited to the four training categories. PDF extraction relies on an embedded text layer. The datasets, model artifact, and saved outputs are excluded.

## Follow-up work

Separate the training and GUI entry points, make input paths configurable, and add per-class metrics and a confusion matrix. Validate document extraction and GUI behavior with synthetic files.
