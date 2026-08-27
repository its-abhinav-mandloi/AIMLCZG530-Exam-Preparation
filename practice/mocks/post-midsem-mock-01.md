# Post-Mid-Sem Mock 01: AIMLCZG530 NLP (Sessions 9-15)

Time: 2 hours 15 minutes (extended from 2h to cover the added Q8)

Marks: 46 (40 original + 6 for Q8, added because Q7 was labelled
"RAG And Summarization" but its four sub-parts were entirely RAG plus one
ROUGE-2 calculation -- the extractive taxonomy, LexRank centrality, and MMR
redundancy material from Session 15 had no question at all, even though
LexRank is one of the worked examples the professor posed as an exam-style
exercise)

Conditions: Open book, T1 (Jurafsky & Martin) and T2 (Manning & Schutze)
publisher copies only -- no personal notes, matching the real Comprehensive
Exam rule. Questions 6, 7, and 8 (Semantic Web, RAG, Summarization) have no
textbook coverage at all (per the course handout, those topics reference
R1/research papers, not T1/T2) -- treat those as closed-book in practice.
Show every intermediate value (probabilities, dot products, transition
steps, arithmetic) wherever a computed answer is required.

Status: Built from the professor's actual Session 9-15 slides and companion
notes (see `practice/numericals/post-midsem-worked-examples.md` for the
source material and full derivations), not an instructor-issued paper. Two
items below (Q3.1 and Q3.2) reproduce professor exercises verbatim, phrased
by the professor as exam-style questions -- everything else is a changed
variant built to test the same skill with different numbers. Q8.2's graph
uses a different topology from the professor's own LexRank example (not
just relabelled weights) so it is a genuine transfer check, not a replay.

## Question 1: Parsing -- PCFG Probability [5 marks]

Grammar:
```
S -> NP VP [1.0]      VP -> V NP [.7]      VP -> VP PP [.3]
PP -> P NP [1.0]       P -> "with" [1.0]    V -> "saw" [1.0]
NP -> NP PP [.4]       NP -> "hunters" [.12]
NP -> "wolves" [.15]   NP -> "guns" [.09]
```
Sentence: `hunters saw wolves with guns`

1. Draw or describe the two possible attachments of "with guns." [1]
2. Compute the probability of each parse, showing every intermediate
   constituent probability. [3]
3. State which attachment this grammar prefers. [1]

## Question 2: Parsing -- Probabilistic CKY [5 marks]

Grammar:
```
S -> NP VP [.80]      NP -> Det N [.30]     VP -> V NP [.20]
V -> "includes" [.05]  Det -> "the" [.4]     Det -> "a" [.4]
N -> "meal" [.01]      N -> "flight" [.02]
```
Sentence: `The flight includes a meal.`

1. Fill the full CKY chart for this sentence (all spans, not just the ones
   needed for the top parse). [3]
2. Give the final probability of the most likely parse for the whole
   sentence. [1]
3. State why backpointers are needed even though the chart stores only
   probabilities. [1]

## Question 3: Dependency Parsing [8 marks]

**3.1 (verbatim professor exercise)** Consider the sentence "John saw Mary"
(John, Mary = Noun; saw = Verb). Features: (a) stack is empty, (b) top of
stack is Noun and top of buffer is Verb, (c) top of stack is Verb and top
of buffer is Noun. Initialize all feature weights to 5.0, except give
Left-Arc a weight of 5.5 in all three conditions.
- Define the feature vector and initial weight vector. [1]
- Report the weights after one full Arc-Eager iteration using the gold
  parse. [2]

**3.2 (verbatim professor exercise)** Same sentence, MST/graph-based
version. Weighted arcs: root->John=9, root->saw=10, root->Mary=9,
John->saw=20, saw->John=30, saw->Mary=30, John->Mary=3.
- Run Chu-Liu-Edmonds and report the final MST. [3]

**3.3** For "He sent her a letter .", give the full Arc-Eager transition
sequence (Shift/Left-Arc/Right-Arc/Reduce), showing stack and buffer after
each step. [2]

## Question 4: Encoder-Decoder, Attention, BERT [6 marks]

Using `x1=[1,0,1,0]`, `x2=[0,2,0,2]`, `x3=[1,1,1,1]` and:
```
Wk = [[0,0,1],[1,1,0],[0,1,0],[1,1,0]]     Wq = [[1,0,1],[1,0,0],[0,0,1],[0,1,1]]
Wv = [[0,2,0],[0,3,0],[1,0,3],[1,1,0]]
```
Keys = [[0,1,1],[4,4,0],[2,3,1]], Values = [[1,2,3],[2,8,0],[2,6,3]].

1. Compute Query2 (from x2), the attention scores against all 3 keys, the
   softmax weights, and the resulting Output2. [3]
2. Name BERT's two pretraining objectives and describe each in one line.
   [1.5]
3. Explain, with an example, the difference between a static embedding and
   a contextual embedding. [1.5]

## Question 5: Word Sense Disambiguation [6 marks]

**5.1** Using this training set, classify the test document with Naive
Bayes (add-1 smoothing):

| Doc | Words | Class |
|---|---|---|
| 1 | fish smoked fish | f |
| 2 | fish line | f |
| 3 | fish haul smoked | f |
| 4 | guitar jazz line | g |
| 5 (test) | fish guitar smoked | ? |

Show P(f), P(g), every smoothed conditional probability used, and the
final class. [3]

**5.2** Apply the simplified Lesk algorithm to disambiguate "bank" in:
`"He cashed a check and left the bank in a hurry."` using:
```
bank1: "a financial institution that accepts deposits and channels the
        money into lending activities"; examples: "he cashed a check at
        the bank"; "that bank holds the mortgage on my home"
bank2: "sloping land (especially the slope beside a body of water)";
        examples: "they pulled the canoe up on the bank"; "he sat on the
        bank of the river and watched the currents"
```
Show the overlap count for each sense and state the winner. [2]

**5.3** Name one WordNet relation other than hyponymy/hypernymy, with an
example unrelated to "bank." [1]

## Question 6: Semantic Web, Ontology, Knowledge Graphs [5 marks]

*(No textbook lookup available -- answer from memory.)*

1. Write RDF triples for: "Isaac Newton formulated the laws of motion in
   1687." [1.5]
2. The bookstore example from class merges an English and a French
   bookstore dataset using a shared ISBN, then adds an explicit "same
   person" statement linking the two authors. Explain in 2-3 sentences why
   the shared identifier alone is not enough, and what the added statement
   makes possible. [2]
3. Interpret this OWL snippet in one sentence: [1.5]
   ```
   <rdfs:Class rdf:ID="Female">
     <rdfs:subClassOf rdf:resource="#Animal"/>
     <owl:disjointWith rdf:resource="#Male"/>
   </rdfs:Class>
   ```

## Question 7: RAG And Summarization [5 marks]

*(No textbook lookup available -- answer from memory.)*

**7.1** Max context length = 4096 tokens, system prompt = 250 tokens, user
query = 180 tokens, chunk size = 400 tokens. How many chunks fit? [1]

**7.2** Total document length = 12,000 tokens, chunk size = 500 tokens,
overlap = 100 tokens. How many chunks result? [1]

**7.3** Total allowed latency = 3000ms; embedding = 180ms, retrieval =
500ms, generation = 1900ms. Is there enough budget left for a 380ms
re-ranking step? Show the arithmetic. [1]

**7.4** Query: "What is a wind turbine?" Human 1: "A wind turbine converts
wind energy into electricity." Human 2: "Wind turbines generate
electricity from wind." Human 3: "Turbines convert wind into electric
power." System: "Wind turbines convert wind energy into electricity." Compute
ROUGE-2. [2]

## Question 8: Text Summarization -- Extractive Methods [6 marks]
*(No textbook lookup available -- answer from memory.)*

**8.1** In one line each: distinguish extractive from abstractive
summarization, and name the three stages of the extractive summarization
pipeline in order. **[1.5]**

**8.2** A sentence-similarity graph for LexRank-style centrality has these
edge weights (undirected):
```
S1-S2 = 0.3   S1-S4 = 0.6   S2-S3 = 0.4
S2-S4 = 0.7   S3-S4 = 0.2   S3-S5 = 0.5   S4-S5 = 0.4
```
Compute each sentence's total edge weight and state which sentence is most
central and would be extracted. **[3]**

**8.3** Sentence A (relevance to query Sim(A,Q) = 0.85) has already been
selected for the summary. Two candidates remain: Sentence B (Sim(B,Q) =
0.80, Sim(B,A) = 0.75 -- nearly a duplicate of A) and Sentence C (Sim(C,Q) =
0.78, Sim(C,A) = 0.30 -- covers different content). Using MMR with lambda =
0.6, compute the MMR score for B and for C, and state which one gets
selected next and why B's higher raw relevance does not win. **[1.5]**

## Marking Discipline

After the timer ends:

- Mark method/formula use separately from arithmetic.
- Check every numerical answer against
  `practice/numericals/post-midsem-worked-examples.md` before assuming a
  mistake is a slip rather than a misunderstood mechanism.
- For Questions 6-7, be honest about whether the answer came from genuine
  recall or a guess -- there is no textbook fallback for these on the real
  exam.
- Log every lost mark in `../error-log.md`.
- For each lost mark, solve one fresh changed variant before considering
  the topic repaired.
