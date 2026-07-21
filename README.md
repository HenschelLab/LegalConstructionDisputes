## Overview

This repository contains the experimental code for a study evaluating methods for the query-based retrieval of legal articles relevant to construction disputes. The code compares lexical similarity methods, embedding-based approaches, and pre-trained semantic search models under different preprocessing, chunking, and indexing settings.

## Methods Included

The experiments cover:

- Jaccard similarity
- TF-IDF with cosine similarity
- Word Mover’s Distance
- Pre-trained Sentence Transformer models:
  - `all-mpnet-base-v2`
  - `msmarco-MiniLM-L6-v3`
  - `multi-qa-mpnet-base-dot-v1`
  - `multi-qa-mpnet-base-cos-v1`
- Text preprocessing and no-preprocessing settings
- Token-based chunking and no-chunking settings
- Direct similarity search and FAISS-based indexing

## Requirements

The code is designed to run in Google Colab. The required Python packages are installed within the notebooks.

## Input Files

Upload the following Excel files to the same working directory as the code.

### `corpus.xlsx`

| Column | Description |
|---|---|
| LawArticles | Full text of each legal article in the corpus |

### `queries.xlsx`

| Column | Description |
|---|---|
| Questions | Questions used as retrieval queries |
| GroundTruth | Target legal article associated with each question and used for evaluation |

## Usage

1. Prepare `corpus.xlsx` and `queries.xlsx`.
2. Open the relevant notebook in Google Colab.
3. Run the cells in order.

Each experiment can be run independently.

## Outputs

Depending on the experiment, the code reports:

- Ranked retrieval results and similarity scores
- Mean Reciprocal Rank
- Hit@K
- Average query time
- Search-only time for selected implementations
- Current and peak RAM usage
- Additional computational information for selected implementations

## Disclaimer

This code is provided for research purposes.
