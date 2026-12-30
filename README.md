# NLP Projects

Learning notebooks on Natural Language Processing by Raju Sharma: text preprocessing with NLTK, and sentence similarity / paraphrase detection with Sentence Transformers embeddings.

## Notebooks

| Notebook | What it covers | Main libraries | Data |
| --- | --- | --- | --- |
| [NLP_01.ipynb](NLP_01.ipynb) | Text preprocessing: tokenization, stopwords, stemming/lemmatization-style cleanup steps | `nltk` | Example sentences in the notebook |
| [Paraphrase Detection.ipynb](Paraphrase%20Detection.ipynb) | Sentence embeddings, cosine similarity, and finding paraphrased/similar sentence pairs | `sentence-transformers`, `torch`, `pandas` | Example sentences in the notebook; downloads a pretrained model on first run |

Supporting notes: [Paraphase Detection Readme.md](Paraphase%20Detection%20Readme.md) explains the paraphrase-detection notebook in more detail.

## Run

```bash
pip install -r requirements.txt
jupyter notebook
```

Notes:

- `NLP_01.ipynb` uses NLTK data (for example `punkt`, `punkt_tab` (nltk >= 3.8.2) / `stopwords`); if a lookup error appears, run the `nltk.download(...)` lines in the notebook first.
- `Paraphrase Detection.ipynb` downloads a pretrained Sentence Transformers model the first time it runs, so it needs internet access and some disk space. `torch` is a large install.

## Author

**Raju Sharma** — B.Tech CSE '27, Delhi, India

- LinkedIn: [linkedin.com/in/rajukumarlinkd](https://www.linkedin.com/in/rajukumarlinkd)
- Portfolio: [devraju.netlify.app](https://devraju.netlify.app)
- GitHub: [@rajusharmadata](https://github.com/rajusharmadata)
