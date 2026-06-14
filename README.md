# Moss vs FAISS vs Chroma Benchmark

## Overview

This project benchmarks **Moss**, **FAISS**, and **Chroma** using the same dataset, embedding model, and query set.

The objective is to compare:

* Indexing Time
* P50 Latency (Median Query Latency)
* P99 Latency

---

## Dataset

Book: **Alice's Adventures in Wonderland**

Source:
https://www.gutenberg.org/cache/epub/11/pg11.txt

The book was downloaded from Project Gutenberg and split into 500-character chunks.

Total chunks generated: 337

---

## Embedding Model

Model used for all systems:

sentence-transformers/all-MiniLM-L6-v2

Using the same embedding model across all systems ensures a fair comparison.

---

## Benchmark Methodology

1. Download the book.
2. Split text into 500-character chunks.
3. Generate embeddings using MiniLM-L6-v2.
4. Index embeddings into:

   * FAISS
   * Chroma
   * Moss
5. Execute the same query set against all systems.
6. Measure:

   * Indexing Time
   * P50 Latency
   * P99 Latency

---

## Query Set

Example queries:

* Who is Alice?
* Who is the White Rabbit?
* What is Wonderland?
* Who is the Cheshire Cat?
* Who is the Queen of Hearts?
* What happened during the trial?
* Who stole the tarts?

15 queries were used in total.

---

## Results

| System | Indexing Time (s) | P50 Latency (ms) | P99 Latency (ms) |
| ------ | ----------------: | ---------------: | ---------------: |
| FAISS  |          0.001649 |           0.0591 |           1.6406 |
| Chroma |          0.183884 |           0.6280 |           9.8510 |
| Moss   |         10.739477 |           1.3808 |           5.0169 |

---

## Graphs

### P50 Latency

![P50 Latency](results/p50_latency.png)

### P99 Latency

![P99 Latency](results/p99_latency.png)

### Indexing Time

![Indexing Time](results/indexing_time.png)

---

## Observations

### FAISS

* Fastest indexing performance.
* Lowest query latency.
* Ideal for local, in-memory vector search.

### Chroma

* Higher latency than FAISS.
* Provides persistent vector database functionality.
* Suitable for production RAG applications.

### Moss

* Highest indexing time among the tested systems.
* Competitive P99 latency compared to Chroma.
* Supports semantic indexing and retrieval workflows.

---

## Environment

Python Version: 3.12

Libraries:

* faiss-cpu
* chromadb
* moss
* sentence-transformers
* numpy
* pandas
* matplotlib
* python-dotenv

---

## Repository Structure

```
.
├── benchmark.ipynb
├── requirements.txt
├── README.md
├── results
│   ├── results.csv
│   ├── p50_latency.png
│   ├── p99_latency.png
│   └── indexing_time.png
└── .gitignore
```
