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

Each notebook includes its original filename in the first cell. Existing cell outputs and execution counts were cleared; original experiment code was retained except for making notebook `pip` magics explicit. Some notebooks include exploratory or repeated cells and are not organized as independent production pipelines.

## Data and setup

The notebooks were written for Google Colab and expect two files that are **not included** in this repository:

- A CSV named `random foresthoneypot.csv`, loaded from `/content/`, containing user-level numerical features.
- A tab-separated `honeypot.txt` (one notebook refers to `honeypot (1).txt`), loaded from a path in Google Drive, containing text and labels.

They merge the files on `user_id` and refer to columns including `text`, `label`, `change_rate`, `NumerOfFollowings`, `num_mentions_user`, `min_following` and `max_following`. The GloVe notebook expects additional features. Inspect each notebook for its exact schema. Data provenance, license and availability have not been established here; obtain permission to use and share the data before doing so.

Open a notebook in Colab or Jupyter, provide the data, and update the paths and Drive-mount cell to match your environment. The notebooks import pandas, NumPy, scikit-learn, matplotlib, TensorFlow/Keras, PyTorch, Transformers and other packages such as ekphrasis, torchtext, gensim and tensorflow-hub depending on the experiment. They also download pretrained models or embeddings; some are large. The original notebooks do not specify a complete compatible environment, and their installation cells may need adjustment for current package versions. GPU, network access and substantial memory may be required.

## Research limitations

- **Data leakage:** several experiments fit scalers, tokenizers, TF-IDF or Word2Vec on the full dataset before the train/validation/test split. Reported evaluation metrics from those cells should not be treated as unbiased estimates. Fit preprocessing on training data only and rerun the experiments to obtain reliable metrics.
- The supplied notebooks contained saved errors in some runs, including `NameError`, `KeyError` and `NotImplementedError`. Clearing outputs does not resolve those errors. Cells may need correction or a compatible environment before execution.
- The original code uses local Colab/Drive paths, repeated exploratory cells and separate dataset splits. Validate row alignment and dataset provenance before reproducing results.
- No model training or end-to-end reproduction has been performed for this repository because the required datasets and original environment were not provided with these notebooks.

## Repository structure

```text
notebooks/    Five research notebooks
README.md     Experiment overview and reproduction limitations
```

The original article title, authors and citation were not included with the supplied code. Add the correct citation here once verified.
