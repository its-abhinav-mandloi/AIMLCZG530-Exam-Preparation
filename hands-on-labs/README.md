# Hands-On Labs (Sessions 9-15)

Seven Google Colab notebooks, one per post-mid-sem session. Each runs **real
library code** (NLTK, spaCy, scikit-learn, rdflib, sentence-transformers,
transformers/BERT) rather than a simulation, so the output is the actual
mechanism working, not a scripted demo. Each ends with an `ipywidgets` form
so you can try your own input without touching code.

## How to open in Colab

1. Go to https://colab.research.google.com
2. File -> Upload notebook -> pick one of these `.ipynb` files
   (or drag-and-drop it onto the Colab file browser)
3. Run cells top to bottom (Shift+Enter). The first cell in each notebook
   installs whatever it needs -- some (11, 14) download a small pretrained
   model on first run, which takes a little longer.

## What each one demonstrates

| File | Demonstrates |
|---|---|
| `09-parsing.ipynb` | PCFG ambiguity resolution (NLTK) + a hand-built, steppable CKY chart |
| `10-dependency-parsing.ipynb` | Real spaCy dependency parses + arc-eager transition trace (works on any sentence) |
| `11-attention-bert.ipynb` | Self-attention recomputed exactly in NumPy + real BERT masked-word prediction and attention heatmap |
| `12-word-sense-disambiguation.ipynb` | Real WordNet senses + NLTK's actual Lesk algorithm |
| `13-semantic-web-knowledge-graphs.ipynb` | Real RDF triples (rdflib) serialized as Turtle and drawn as a graph |
| `14-retrieval-augmented-generation.ipynb` | Real semantic search (sentence-transformers) + the token-budget/latency calculators |
| `15-summarization.ipynb` | LexRank via TF-IDF + PageRank, and the exact multi-reference ROUGE-2 formula from the notes |

All 7 were executed headlessly end-to-end before delivery to confirm they
run without errors; one real bug (a LexRank self-similarity artifact in
Session 15) was caught and fixed during that process.

Every code file (unlike the `notes/post-midsem/*.pdf` files) is tracked
normally by git -- `.ipynb` isn't covered by the repo's course-material
gitignore rules.
