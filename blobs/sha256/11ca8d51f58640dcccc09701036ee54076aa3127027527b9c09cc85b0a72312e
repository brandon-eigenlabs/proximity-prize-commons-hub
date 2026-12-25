---
id: queries
title: "Find proof notes by paper and status"
role: guide
---

[Home](README.md) · [Concepts](concepts/README.md) · [Bibliography](papers/README.md) · [Proof notes](submissions/README.md) · [Results](results.md) · [Open questions](leads/README.md) · [Methods](methods.md)

# Find proof notes by paper and status

The [JSON-LD graph](data/graph.jsonld) connects proof notes with concepts, passages and submission revisions. This query starts with two interpolation papers. It finds proof notes linked to the same concept, then looks up validation status on the underlying Lean revision.

Each row is a **reading suggestion**. A shared concept alone says nothing about whether a solver used a paper or whether its hypotheses hold in this setting. Status reflects the time of this edition. It can change in the [live results](https://better.codes/).

## Run it locally

Download a [tagged reading copy](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tags) such as `wiki-026`. In its top directory, install `rdflib` with `python -m pip install rdflib` in a Python environment. Save the next block as `find_notes.py` and run `python find_notes.py`. The graph has its own JSON-LD context and needs no query server.

```python
from rdflib import Graph

graph = Graph().parse("data/graph.jsonld", format="json-ld")
query = """
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX schema: <https://schema.org/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
SELECT DISTINCT ?paper ?concept ?status ?note
WHERE {
  VALUES ?paper { "NZ14" "KMV11" }
  ?source dct:identifier ?paper .
  ?topic a skos:Concept ;
         dct:source ?source ;
         skos:prefLabel ?concept .
  ?article a schema:TechArticle ;
           schema:about ?topic ;
           dct:title ?note ;
           schema:mainEntity ?revision .
  ?revision schema:additionalProperty [
      schema:name "status" ;
      schema:value ?status
  ] .
}
ORDER BY ?paper ?status ?note
"""
for row in graph.query(query):
    print(*row, sep=" | ")
```

## Read the result

In the first edition containing this query, both [Nielsen and Zeh](papers/NZ14.md) and [Koetter, Ma and Vardy](papers/KMV11.md) point through [polynomial translation](concepts/shift.md) to the [joint degree and jet-index calculation](submissions/6cba90ab.md). Follow the [three-point calculation](leads/shift.md) to see why the coefficient bounds matter.

To restrict the output to accepted submissions, put `FILTER (?status = "accepted")` just before the closing brace of the `WHERE` block. To start from another work, replace the two identifiers in `VALUES` with a key from the [BibTeX file](data/bibliography.bib). The [methods](methods.md) explain how the sources and records were selected.
