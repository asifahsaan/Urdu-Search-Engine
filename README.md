# Urdu Search Engine (Tokenizer + Inverted Index + Query Tool)

This project is a **mini search engine backend** built from scratch in Python and tested on **Google Colab**.  
It processes a collection of Urdu text documents, applies stopword removal and stemming, builds an inverted index with delta encoding, and provides query utilities to inspect documents and terms.

---

## 🚀 Features
- **Tokenizer**:
  - Reads documents from a folder
  - Removes Urdu stopwords
  - Applies light Urdu stemming
  - Generates:
    - `docids.txt` → document ID mapping  
    - `termids.txt` → term ID mapping  
    - `doc_index.txt` → forward index with positions
- **Inverted Index Builder**:
  - Reads forward index
  - Builds inverted index with **delta encoding**
  - Generates:
    - `term_index.txt`  
    - `term_info.txt`
- **Query Tool**:
  - Inspect document statistics (DOCID, distinct terms, total terms)
  - Inspect term statistics (TERMID, document frequency, corpus frequency, inverted list offset)
  - Inspect positions of a term inside a specific document

---

## 📂 Repository Structure
~~~
.
├── tokenizer/        # Colab / Python code for forward index
├── build_inverted/   # Colab / Python code for inverted index
├── read_index/       # Colab / Python code for querying
├── Urdu stopwords.txt
├── Documents/        # sample text documents
└── out/              # generated indexes: docids.txt, termids.txt, doc_index.txt, term_index.txt, term_info.txt
~~~

---

## ⚡ Quick Start (Colab)

1) Upload your `Documents.zip` and `Urdu stopwords.txt` to Colab.

2) Extract:
~~~python
import zipfile
with zipfile.ZipFile("Documents.zip", "r") as z:
    z.extractall(".")
~~~

3) Run the tokenizer:
~~~python
run_tokenizer("Documents", outdir="out", stopwords_file="Urdu stopwords.txt")
~~~

4) Build inverted index:
~~~python
run_inverter("out/doc_index.txt", "out")
~~~

5) Query examples:
~~~python
query_doc("1002.txt")
query_term("قانون")
query_term_in_doc("قانون", "1002.txt")
~~~

---

## 🔍 Use Case
This project can be used as the backend of a search engine for Urdu digital libraries, news archives, or research corpora.

- Researchers can tokenize and index Urdu texts.  
- Developers can extend it to support TF-IDF ranking, BM25, or even neural ranking.  
- As a proof-of-concept, it shows how to handle non-English languages in information retrieval.

---

## 🛠️ Next Steps
- Add ranking models (TF-IDF, BM25).  
- Build a simple Flask or Streamlit interface for search.  
- Extend support to multiple languages (Urdu, English, Arabic).

---

## 👨‍💻 Authors
Developed in Colab as part of an Information Retrieval assignment.  
Implements a fully working Urdu search engine backend from scratch.
"""
