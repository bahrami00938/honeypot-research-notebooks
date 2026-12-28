# Honeypot Detection: Text and User Features

Research notebooks for binary classification using text and numerical user features. The experiments combine representations such as BERT, GloVe, FastText, TF-IDF and Word2Vec with user-level features. These notebooks are a cleaned presentation of the supplied research code, not a verified reproduction of a paper.

## Experiments

| Notebook | Main experiment |
| --- | --- |
| `notebooks/pytorch_bert_film.ipynb` | PyTorch, BERT, FiLM and five numerical features |
| `notebooks/pytorch_glove.ipynb` | PyTorch, GloVe and twelve numerical features |
| `notebooks/tensorflow_fasttext.ipynb` | TensorFlow, FastText and numerical features |
| `notebooks/tensorflow_tfidf.ipynb` | TensorFlow, TF-IDF and numerical features |
| `notebooks/tensorflow_word2vec.ipynb` | TensorFlow, Word2Vec and numerical features; also contains exploratory FastText cells |

Each notebook includes its original filename in the first cell. Existing cell outputs and execution counts were cleared; notebook `pip` magics were made explicit and preprocessing and data splits were updated to reduce leakage. Some notebooks include exploratory or repeated cells and are not organized as independent production pipelines.

## Data and setup

The notebooks were written for Google Colab and expect two files that are **not included** in this repository:

- A CSV named `random foresthoneypot.csv`, loaded from `/content/`, containing user-level numerical features.
- A tab-separated `honeypot.txt` (one notebook refers to `honeypot (1).txt`), loaded from a path in Google Drive, containing text and labels.

They merge the files on `user_id` and refer to columns including `text`, `label`, `change_rate`, `NumerOfFollowings`, `num_mentions_user`, `min_following` and `max_following`. The GloVe notebook expects additional features. Inspect each notebook for its exact schema. Data provenance, license and availability have not been established here; obtain permission to use and share the data before doing so.

Open a notebook in Colab or Jupyter, provide the data, and update the paths and Drive-mount cell to match your environment. The notebooks import pandas, NumPy, scikit-learn, matplotlib, TensorFlow/Keras, PyTorch, Transformers and other packages such as ekphrasis, torchtext, gensim and tensorflow-hub depending on the experiment. They also download pretrained models or embeddings; some are large. The original notebooks do not specify a complete compatible environment, and their installation cells may need adjustment for current package versions. GPU, network access and substantial memory may be required.

## Research limitations

- **Leakage safeguards:** the notebooks split rows by `user_id` before fitting scalers, vocabularies, TF-IDF, tokenizers or Word2Vec on the training partition. Group splits are deterministic but are not stratified; execution stops if a partition lacks a class. Test rows and users must remain untouched until final evaluation.
- **Further audit required:** the source and construction of the externally supplied random-forest features are unknown. They may already contain target or test information; their provenance must be verified. Some notebooks explore multiple models on the same test split, so selecting a model based on test results can still bias evaluation. Use validation data for model selection and a fresh held-out test set for the final report.
- The supplied notebooks contained saved errors in some runs, including `NameError`, `KeyError` and `NotImplementedError`. Clearing outputs does not resolve those errors. Cells may need correction or a compatible environment before execution.
- The original code uses local Colab/Drive paths, repeated exploratory cells. Validate row alignment and dataset provenance before reproducing results. Split proportions are approximate because the split is by user rather than row.
- No model training or end-to-end reproduction has been performed for this repository because the required datasets and original environment were not provided with these notebooks.

## Repository structure

```text
notebooks/    Five research notebooks
README.md     Experiment overview and reproduction limitations
```

The original article title, authors and citation were not included with the supplied code. Add the correct citation here once verified.
