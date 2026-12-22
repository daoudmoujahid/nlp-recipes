# NLP recipes on Moroccan open data

The 26 recipes of chapters 1 to 3 of *Natural Language Processing Recipes* (Akshay Kulkarni and
Adarsha Shivananda) implemented as three executed Jupyter notebooks, on a real dataset from
[data.gov.ma](https://data.gov.ma/data/fr/) instead of the book's toy examples.

| Notebook | Chapter | Recipes |
| --- | --- | --- |
| [`01_data_extraction.ipynb`](01_data_extraction.ipynb) | Extracting the Data | 8 |
| [`02_exploring_and_processing.ipynb`](02_exploring_and_processing.ipynb) | Exploring and Processing Text Data | 10 |
| [`03_converting_to_features.ipynb`](03_converting_to_features.ipynb) | Converting Text to Features | 8 |

Each notebook opens with a short intro, gives every recipe its own heading, runs working code and
closes each recipe with a line explaining what the output shows. The output cells are kept, so the
notebooks read like a worked session.

## The data

**Corpus:** "Textes juridiques et réglementaires relatifs aux archives" (legal and regulatory texts on
archives), published by **Archives du Maroc** on the Moroccan open data portal.

- Dataset page: <https://data.gov.ma/data/fr/dataset/textes-juridiques-et-reglementaires-relatifs-aux-archives>
- File used: `Textes-juridiques-FR.docx` (4.4 MB, French, 973 paragraphs), downloaded directly by the
  notebooks from
  <https://data.gov.ma/data/fr/dataset/9cdc9d6d-12b4-42b1-b388-3f111903b740/resource/a52b1b75-de84-4ad8-aec4-883977aa3036/download/textes-juridiques-fr.docx>
- **Licence:** Open Data Commons Open Database License (ODbL),
  <http://www.opendefinition.org/licenses/odc-odbl>
- Metadata dates on the portal: created 17 January 2022, last modified 17 January 2022.

The DOCX holds law 69-99 on archives (30 November 2007) and its implementing decrees: the decree on
the board of Archives du Maroc (2-08-543), the decree on the management, sorting and disposal of
current and intermediate archives (2-14-267) and the decree creating the national archives council
(2-17-384). The notebooks split it into **66 documents, one per article**, with the law and article
number kept as metadata. That split is what gives TF-IDF, n-grams and co-occurrence a real corpus of
several documents instead of a handful of sentences.

**Second source (chapter 1, PDF recipe):** "Rapport annuel du secteur de la prévoyance sociale 2023"
from ACAPS, also on data.gov.ma:
<https://data.gov.ma/data/fr/dataset/rapport-annuel-du-secteur-de-la-prevoyance-sociale>
(53 pages, French, text layer, ODbL).

Everything else comes from the portal itself: the CKAN API at
<https://data.gov.ma/data/api/3/action/package_search> for the API recipe, and the dataset and search
pages on data.gov.ma for the HTML and scraping recipes.

**No recipe falls back to a bundled sample file.** Every download checks the HTTP status and raises an
error naming the URL and the status code if the portal does not answer, so a failure is visible instead
of being papered over with other text.

## Recipes

**Chapter 1 — Extracting the Data**

1. Collecting text through APIs (CKAN `package_search` on data.gov.ma)
2. Reading a PDF (ACAPS annual report, `pdfplumber`)
3. Reading a Word document (the archives corpus, `python-docx`)
4. Reading a JSON object (the saved CKAN response)
5. Reading and parsing HTML (the dataset page, BeautifulSoup)
6. Regular expressions (article headings, law and decree citations, dates, Bulletin Officiel numbers)
7. String handling (whitespace, typographic characters, prefixes, slugs)
8. Web scraping (the portal's search results page into a DataFrame and CSV)

**Chapter 2 — Exploring and Processing Text Data**

1. Lowercasing
2. Punctuation removal
3. Stop word removal (NLTK French list)
4. Text standardization (ligatures, accents, elisions, digits)
5. Spelling correction (`pyspellchecker`, French dictionary)
6. Tokenization (NLTK, regex, `split`)
7. Stemming (Snowball French)
8. Lemmatization (spaCy `fr_core_news_sm`)
9. Exploratory data analysis (document lengths, vocabulary, hapax, plots)
10. End-to-end processing pipeline

**Chapter 3 — Converting Text to Features**

1. One hot encoding
2. Count vectorizer
3. N-grams
4. Co-occurrence matrix
5. Hash vectorizer
6. TF-IDF
7. Word embedding (Word2Vec)
8. fastText

## Running the notebooks

```bash
pip install -r requirements.txt
jupyter lab
```

Each notebook downloads what it needs into `data/` (git-ignored) and runs top to bottom in a few
minutes; nothing outside `data/` is written. NLTK corpora (`punkt`, `punkt_tab`, `stopwords`) are
fetched by the notebooks themselves.

`fr-core-news-sm` is pinned to a wheel URL in `requirements.txt`; if you install spaCy some other way,
run `python -m spacy download fr_core_news_sm`, which the notebooks also do on their own when the model
is missing.

## What the numbers mean

The corpus is small: 66 documents, 3906 tokens after cleaning, a vocabulary of 953 terms. That is enough
to show every recipe working on real text, and it is not enough to train embeddings you would put in
production. The notebooks say so where it matters: the Word2Vec neighbourhoods are suggestive rather
than reliable, the small spaCy model gets a few lemmas wrong, and the French spell checker proposes
"chair" for "dahir". Those limits are part of what the recipes teach.

## Verification

All three notebooks were executed top to bottom with
`jupyter nbconvert --execute` on Python 3.10 in a clean environment (see `requirements.txt`), with zero
errors, and the executed versions are what this repository contains.
