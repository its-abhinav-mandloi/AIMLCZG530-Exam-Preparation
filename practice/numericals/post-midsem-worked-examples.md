# Post-Mid-Sem Worked Examples (Sessions 9-15)

Every example below is pulled directly from the professor's slides and
companion notes for sessions 9-15 (not invented) -- extracted so the actual
class material, not a generic textbook example, is what gets studied.
Source files are under `course-assets/post-midsem/<session>/`.

Items marked **[EXAM-STYLE]** are phrased by the professor as a direct
exercise/question, not just a demonstration -- these are the highest-value
items to be fluent in.

---

## Session 9: Parsing (PCFG, CKY, Evaluation)

### Warm-up: toy grammar and derivation
```
S -> NP VP     VP -> V NP     NP -> N     NP -> Adj NP     NP -> Adj
N -> NLP       V -> is        Adj -> very  Adj -> interesting
```
Sentence: "NLP is very interesting" -- practice drawing the derivation tree
before moving to probabilities.

### Ambiguity explosion (PP-attachment)
- "I saw the man with the telescope." -> 2 parses
- "I saw the man on the hill with the telescope." -> 5 parses
- "I saw the man on the hill in Texas with the telescope." -> 14 parses
- "I saw the man on the hill in Texas with the telescope at noon on Monday."
  -> **132 parses**

This is the professor's own illustration of why raw CFGs need probabilities
to pick a preferred parse.

### PCFG lexical and rule probability tables (Allen's corpus)

Word/tag counts:

| word | N | V | ART | P | TOTAL |
|---|---|---|---|---|---|
| flies | 21 | 23 | 0 | 0 | 44 |
| fruit | 49 | 5 | 1 | 0 | 55 |
| like | 10 | 30 | 0 | 21 | 61 |
| a | 1 | 0 | 201 | 0 | 202 |
| the | 1 | 0 | 300 | 2 | 303 |
| flower | 53 | 15 | 0 | 0 | 68 |
| flowers | 42 | 16 | 0 | 0 | 58 |
| birds | 64 | 1 | 0 | 0 | 65 |

Derived: P(the|ART)=.54, P(a|ART)=.36, P(flies|N)=.025, P(flies|V)=.076,
P(like|V)=.1, P(like|P)=.068, P(like|N)=.012, P(a|N)=.001, P(flower|N)=.063,
P(flower|V)=.05, P(birds|N)=.076

Rule probabilities: S->NP VP (1.0); VP->V (.386); VP->V NP (.393);
VP->V NP PP (.22); NP->NP PP (.23); NP->N N (.09); NP->N (.14);
NP->ART N (.54); PP->P NP (1.0)

### "A flower wilted" -- summed sentence probability
Three derivations combine via:
```
P(a flower wilted|S) = P(R1|S)*P(a flower|NP)*P(wilted|VP)
                      + P(R1|S)*P(a|NP)*P(flower wilted|VP)
```
(Two different NP/VP rule splits produce the same string -- the sentence
probability sums over all trees that yield it, not just one.)

### [EXAM-STYLE] PCFG attachment-ambiguity comparison: "astronomers saw stars with ears"

Grammar:
```
S  -> NP VP        [1.0]      VP -> V NP    [.7]      VP -> VP PP   [.3]
PP -> P NP         [1.0]      P  -> "with"  [1.0]     V  -> "saw"   [1.0]
NP -> NP PP        [.4]       NP -> "astronomers" [.1]  NP -> "ears" [.18]
NP -> "stars" [.18]           NP -> "telescopes"  [.1]
```

- Tree 1 (PP inside NP -- "stars *with ears*", stars possessing ears):
  `1.0 x 0.1 x 0.7 x 1.0 x 0.4 x 0.18 x 1.0 x 1.0 x 0.18 = 0.0009072`
- Tree 2 (PP attaches to VP -- "saw ... *with ears*", ears as instrument):
  `1.0 x 0.1 x 0.3 x 0.7 x 1.0 x 0.18 x 1.0 x 1.0 x 0.18 = 0.0006804`
- `P(sentence) = 0.0009072 + 0.0006804 = 0.0015876`
- **NP-attachment (stars possess ears) wins.**

### CNF conversion fixes (the three problem patterns)
- Mixed terminal/nonterminal: `NP -> the Nominal` => add `Det -> the`,
  rewrite `NP -> Det Nominal`
- Unit production: `NP -> Nominal`, `Nominal -> Noun PP` => rewrite directly
  `NP -> Noun PP`
- Too long (>2 symbols on RHS): `NP -> Det Noun PP` => introduce dummy
  `NP -> Det X`, `X -> Noun PP`

### [EXAM-STYLE] Probabilistic CKY: "The flight includes a meal."

Grammar:
```
S -> NP VP [.80]      NP -> Det N [.30]     VP -> V NP [.20]
V -> "includes" [.05]  Det -> "the" [.4]     Det -> "a" [.4]
N -> "meal" [.01]      N -> "flight" [.02]
```

Lexical cells: Det[the]=.4, N[flight]=.02, V[includes]=.05, Det[a]=.4,
N[meal]=.01.

- `NP[0,2] = P(Det->the) x P(N->flight) x P(NP->Det N) = .4 x .02 x .3 = 0.0024`
- `NP[3,5] = P(Det->a) x P(N->meal) x P(NP->Det N) = .4 x .01 x .3 = 0.0012`
- `VP[2,5] = P(V->includes) x NP[3,5] x P(VP->V NP) = .05 x .0012 x .2 = 0.000012`
- `S[0,5] = NP[0,2] x VP[2,5] x P(S->NP VP) = .0024 x .000012 x .8 = 2.304e-8`

Practice: fill the full 5x5 CKY chart (not just the cells needed for the
final answer) and note the backpointers at each cell -- the real exam may
ask for the whole table, not just the top-probability parse.

### [EXAM-STYLE] Parser evaluation: precision/recall/F1

Sentence: "Sales executives were examining the figures with great care
yesterday."

- Gold brackets (8): S-(0:11), NP-(0:2), VP-(2:9), VP-(3:9), NP-(4:6),
  PP-(6:9), NP-(7:9), NP-(9:10)
- Candidate brackets (7): S-(0:11), NP-(0:2), VP-(2:10), VP-(3:10),
  NP-(4:6), PP-(6:10), NP-(7:10)
- Matching = 3 (S-(0:11), NP-(0:2), NP-(4:6))
- **Labeled Precision = 3/7 = 42.9%**, **Labeled Recall = 3/8 = 37.5%**,
  **F1 = 40.0%**, **Tagging accuracy = 11/11 = 100%**
- F1 formula as the professor writes it: `F1 = (P x R) / ((P+R)/2)`

Second case ("Low precision, high recall"): system predicts 10
constituents, gold has 6, all 6 gold ones are found -> **recall = 100%**,
**precision = 6/10 = 60%**.

---

## Session 10: Dependency Parsing

### Ambiguity via arrows
"I saw a girl with a telescope" -- shown twice with the `with`-attachment
arrow pointing to "saw" in one reading and to "girl" in the other (same
ambiguity as Session 9's PCFG example, now expressed as dependency arcs
instead of constituent trees).

### Full labeled dependency tree
"Bills on ports and immigration were submitted by Senator Brownback,
Republican of Kansas."

```
nsubjpass(submitted, Bills)   auxpass(submitted, were)   prep(submitted, by)
prep(Bills, on)   pobj(on, ports)   cc(ports, and)   conj(ports, immigration)
pobj(by, Brownback)   nn(Brownback, Senator)   appos(Brownback, Republican)
prep(Republican, of)   pobj(of, Kansas)
```

### Arc-eager transition trace: "He sent her a letter ."

Full action sequence: **SH-LA-SH-RA-SH-LA-RE-RA-RE-RA**

| Step | Stack | Buffer | New Arc |
|---|---|---|---|
| Init | [] | [He,sent,her,a,letter,.] | - |
| SH | [He] | [sent,her,a,letter,.] | - |
| LA | [] | [sent,her,a,letter,.] | He<-SBJ-sent |
| SH | [sent] | [her,a,letter,.] | - |
| RA | [sent,her] | [a,letter,.] | sent-IOBJ->her |
| SH | [sent,her,a] | [letter,.] | - |
| LA | [sent,her] | [letter,.] | a<-DET-letter |
| RE | [sent] | [letter,.] | (done with 'her') |
| RA | [sent,letter] | [.] | sent-DOBJ->letter |
| RE | [sent] | [.] | (done with 'letter') |
| RA | [sent,.] | [] | sent-PUNC->. |

Standard Oracle o(c,T) (memorize this -- it is the rule that generates the
table above):
- **Left-Arc** if `top(Stack) <- first(Buffer)` in the gold tree T
- **Right-Arc** if `top(Stack) -> first(Buffer)` in T
- **Reduce** if some word already below top(Stack) is linked to
  first(Buffer) in T
- **Shift** otherwise

Note: this deck uses Stanford-style labels (nsubjpass/prep/pobj/...) in the
"Bills...Kansas" example but CoNLL-style labels (SBJ/IOBJ/DET/DOBJ/PUNC) in
the "He sent her a letter" trace -- both label sets appear in the course
material, so don't be thrown if a question mixes them.

### [EXAM-STYLE] Exercise 1 (verbatim from the slides): transition-based perceptron update

> Consider the sentence "John saw Mary." Draw a dependency graph for this
> sentence. Assume you are learning a classifier for data-driven
> deterministic parsing and the above sentence is a gold-standard parse in
> your training data. John and Mary are Nouns, saw is a Verb. Your features
> correspond to:
> - The stack is empty
> - Top of stack is Noun and top of buffer is Verb
> - Top of stack is Verb and top of buffer is Noun
>
> Initialize all feature weights to 5.0, except give Left-Arc a weight of
> 5.5 in all three conditions. Define your feature vector and initial
> weight vector, then use the gold parse during online learning and report
> the weights after one full Arc-Eager iteration.

Worked solution:
```
F(c,t) = [(c0,LA),(c1,LA),(c2,LA) | (c0,RA),(c1,RA),(c2,RA)
        | (c0,RE),(c1,RE),(c2,RE) | (c0,SH),(c1,SH),(c2,SH)]
W = [5.5,5.5,5.5 | 5.0,5.0,5.0 | 5.0,5.0,5.0 | 5.0,5.0,5.0]

At the first configuration: f(c,LA)=[1,0,0|0,...], f(c,RA)=[0,0,0|1,0,0|...]
t* = argmax(w . f(c,t)) = LA        (predicted, using current weights)
t0 = SH                              (the oracle/gold transition)
Update: W = W + f(c,t0) - f(c,t*)
New weight vector = [4.5,5.5,5.5 | 5.0,...,5.0 | ... | 6.0,5.0,5.0]
```
The mistake is on Left-Arc vs. Shift at the very first step; the perceptron
update lowers the Left-Arc weight that fired wrongly and raises the Shift
weight that should have fired.

### Chu-Liu-Edmonds worked example: "John saw Mary"

Weighted graph: root->John=9, root->saw=10, root->Mary=9, John->saw=20,
saw->John=30, saw->Mary=30, Mary->saw=0, John->Mary=3, Mary->John=11.

1. Greedy max incoming per node: John picks saw->John(30); saw picks
   John->saw(20); Mary picks saw->Mary(30) -> creates a 2-cycle
   {John, saw}.
2. Contract the cycle into mega-node `w_js`.
3. Recompute weights: outgoing weight from `w_js` to Mary = max(John->Mary=3,
   saw->Mary=30) = **30** (comes from saw). Incoming weight to `w_js` = best
   spanning score into the cycle = `root->saw->John = 10+30=40` (chosen)
   vs. `root->John->saw = 9+20=29`.
4. Contracted graph: `root->w_js(40)`, `w_js->Mary(30)` is already a tree.
5. Unpack: `w_js->Mary` came from **saw**; `root->w_js` represents
   `root->saw->John`.
6. **Final MST: root->saw(10), saw->John(30), saw->Mary(30).**

### [EXAM-STYLE] Exercise 2 (verbatim from the slides): MST / global perceptron update

> Suppose you are training an MST Parser for dependency parsing and the
> sentence "John saw Mary" occurs in the training set. Assume a single
> relation "rel", so features depend only on words wi, wj (not the label).
> Features:
> f1: pos(wi)=Noun and pos(wj)=Noun
> f2: pos(wi)=Verb and pos(wj)=Noun
> f3: wi=Root and pos(wj)=Verb
> f4: wi=Root and pos(wj)=Noun
> f5: wi=Root and wj occurs at the end of the sentence
> f6: wi occurs before wj in the sentence
> f7: pos(wi)=Noun and pos(wj)=Verb
>
> Feature weights before the iteration: {3, 20, 15, 12, 1, 10, 20}.
> Determine the weights after one iteration over this example.

Worked approach: build the full arc-scored graph using the 7 features (e.g.
`root->John` uses only f4, weight 12), run Chu-Liu-Edmonds on the resulting
graph to get the predicted tree G', and apply the **global/structured
perceptron update**:
```
W_new = W_old + f(G_true) - f(G')
```
This is the *global* counterpart to Exercise 1's *local* per-transition
update -- same style of question, different learning rule. Contrast the two
update rules explicitly if asked to compare transition-based vs. graph-based
learning.

### Arc-feature template example
Sentence: "John saw Mary McGuire yesterday with his telescope" (tags:
N V N N R P PR N), analyzing the arc saw -> with:
- word-identity: head=saw, dependent=with
- POS: head-pos=Verb, dependent-pos=Preposition
- context: inbetween-pos=Noun, inbetween-pos=Adverb,
  dependent-pos-right=Pronoun, head-pos-left=Noun
- distance/orientation: arc-distance=3, arc-direction=right

**Coverage gap:** the professor's own deck does not include UAS/LAS
evaluation metrics for dependency parsing (the syllabus lists "Evaluation"
but no slide covers it) -- if this is tested, it has to come from T1
(Jurafsky & Martin), which does cover it, so this is one spot where the
open-book textbook is the *only* source, not a backup.

---

## Session 11: Encoder-Decoder, Attention, Transformers, BERT

### Vanishing-gradient motivating example
"When she tried to print her tickets, she found that the printer was out
of toner. She went to the stationery store to buy more toner. It was very
overpriced. After installing the toner into the printer, she finally
printed her ___" (target: **tickets**, 7 tokens back). Rule of thumb given:
"a simple RNN will only condition ~7 tokens back."

### [EXAM-STYLE] Self-attention numeric example (from the actual slides)

Inputs: `x1=[1,0,1,0]`, `x2=[0,2,0,2]`, `x3=[1,1,1,1]`

```
Wk = [[0,0,1],[1,1,0],[0,1,0],[1,1,0]]
Wq = [[1,0,1],[1,0,0],[0,0,1],[0,1,1]]
Wv = [[0,2,0],[0,3,0],[1,0,3],[1,1,0]]

Keys   = [[0,1,1],[4,4,0],[2,3,1]]
Queries= [[1,0,2],[2,2,2],[2,1,3]]
Values = [[1,2,3],[2,8,0],[2,6,3]]
```

For input 1 (Query1 = [1,0,2]):
- Scores = Query1 . Keys^T = **[2, 4, 4]**
- Softmax([2,4,4]) = **[0.0, 0.5, 0.5]**
- Output1 = 0(x)[1,2,3] + 0.5(x)[2,8,0] + 0.5(x)[2,6,3] = **[2.0, 7.0, 1.5]**

Given (redo these two yourself before checking): **Output2 = [2.0, 8.0, 0.0]**,
**Output3 = [2.0, 7.8, 0.3]**.

### Multi-head attention example
Sentence: "I went to Stanford CS 224n and learned." Head 1 attends to
entity words ("Stanford," "CS," "224n"); Head 2, for query "learned",
attends to syntactically relevant words ("I," "went") -- different heads
capture different relation types for the same query token.

### Self-attention and cross-attention numeric diagrams
Sequence "let's, to, go, <EOS>" (one-hot vectors):
- Query sum for "let's" = [-1.0, 3.7]; Key sums = [-4.7,1.9], [1.9,-0.2]
- Scores 11.7 and -2.6 -> softmax -> [1.0, 0.0]
- **Self-attention output for "let's" = [2.5, -2.1]**

Cross-attention (decoder "let's go" attending over encoder "ir vamos y
<EOS>"): decoder Query sum=[-0.9,2.6]; encoder Key sums=[-4.5,2.1],[-0.5,1.4];
raw scores 9.5 and 4.1 -> softmax [1.0,0.0]; encoder Values=[6.0,3.1],[2.6,1.2]
-> **cross-attention output = [6.0, 3.1]**.

### Formulas to have cold (or know exactly where in T1 Ch.10 to find them)
```
Attention(Q,K,V) = softmax(QK^T / sqrt(dk)) . V
MultiHead(Q,K,V) = Concat(head_1,...,head_h) . W^O
Self-Attention:  Q = X.W^Q, K = X.W^K, V = X.W^V
Cross-Attention: Q = W^Q . H^dec[i-1], K = W^K . H^enc, V = W^V . H^enc
PE(pos,2i)   = sin(pos / 10000^(2i/d_model))
PE(pos,2i+1) = cos(pos / 10000^(2i/d_model))
LayerOutput  = LayerNorm(x + Sublayer(x))
```
The professor's specific framing of `sqrt(dk)`: "acts as regularization and
improves performance of larger models" (not just "prevents large dot
products," which is the usual textbook phrasing -- use the professor's
wording if asked to explain it).

### BERT: cloze (MLM) task, NSP, and architecture numbers
- Cloze examples: "Please turn your homework ______." (predict "in");
  "Please turn ______ homework in." (predict "your")
- Masking rule: 15% of tokens selected; of those, 80% -> [MASK],
  10% -> random token, 10% -> unchanged (but still predicted)
- NSP: 50% of the time sentence B is a random sentence from elsewhere in
  the corpus (negative example); segment embedding has only 2 values
  (sentence 1 vs. sentence 2), added to word + positional embeddings
- MLM output: `y_i = softmax(W_V . h_i)`; NSP output:
  `y_i = softmax(W_NSP . h_i)` using the final-layer **[CLS]** vector
- **BERT-base**: 12 layers, 768 hidden dim, 12 heads, **110M params**
- **BERT-large**: 24 layers, 1024 hidden dim, 16 heads, **340M params**
- Trained on BooksCorpus (800M words) + English Wikipedia (2,500M words),
  on 64 TPU chips for 4 days; model input dimension 512
- Downstream task types with named benchmark datasets: sentence-pair
  classification (MNLI, QQP, QNLI, STS-B, MRPC, RTE, SWAG); single-sentence
  classification (SST-2, CoLA); QA span prediction (SQuAD v1.1);
  single-sentence tagging (CoNLL-2003 NER)

### Contextual vs. static embeddings
"open a **bank** account" vs. "on the river **bank**" -- a static embedding
(Word2Vec/GloVe) gives the *same* vector both times; a contextual embedding
(BERT) gives two different vectors, e.g. `[0.9,-0.2,1.6,...]` for the
account sense vs. `[-1.9,-0.4,0.1,...]` for the river sense.

---

## Session 12: Word Sense Disambiguation and WordNet

### Core sense-relation examples
- Homonymy: bat (stick) vs. bat (mammal); bank (finance) vs. bank
  (riverside). Homophones: write/right, piece/peace.
- Polysemy check (posed by the slide): "The bank is constructed from red
  brick" vs. "I withdrew the money from the bank" -- same word, is this the
  riverbank sense, a third "building" sense, or the savings-bank sense?
- Synonymy is a relation between *senses*, not words: "big" and "large" are
  interchangeable in "How big/large is that plane?" but NOT in "Miss
  Nelson... became a kind of big sister" (large sister is ungrammatical) --
  "big" has a sense meaning grown-up that "large" lacks.
- Hyponymy: car is a hyponym of vehicle; mango of fruit; chair of furniture;
  dog of mammal (and vehicle/fruit/furniture/mammal are the hypernyms).

### WordNet structure and stats
| Category | Entries |
|---|---|
| Noun | 117,097 |
| Verb | 11,488 |
| Adjective | 22,141 |
| Adverb | 4,601 |

Average noun has 1.23 senses; average verb has 2.16 senses.

WordNet noun relations table:

| Relation | Also called | Definition | Example |
|---|---|---|---|
| Hypernym | Superordinate | concept -> superordinate | breakfast->meal |
| Hyponym | Subordinate | concept -> subtype | meal->lunch |
| Member Meronym | Has-Member | group -> member | faculty->professor |
| Has-Instance | | concept -> instance | composer->Bach |
| Instance | | instance -> concept | Austen->author |
| Member Holonym | Member-Of | member -> group | copilot->crew |
| Part Meronym | Has-Part | whole -> part | table->leg |
| Part Holonym | Part-Of | part -> whole | course->meal |
| Antonym | | opposites | leader->follower |

WordNet verb relations: Hypernym (fly->travel), Troponym (walk->stroll),
Entails (snore->sleep), Antonym (increase<->decrease).

The classic "bass" example: 8 noun senses of "bass" in WordNet (musical
range, bass part, male singer, sea fish, freshwater fish, bass voice,
instrument, generic edible fish) plus 1 adjective sense ("a bass voice is
lower than a baritone voice"). Used to illustrate how many distinct senses
one common word can have.

### [EXAM-STYLE] Naive Bayes WSD (worked in full on the slides)

| Doc | Words | Class |
|---|---|---|
| 1 | fish smoked fish | f |
| 2 | fish line | f |
| 3 | fish haul smoked | f |
| 4 | guitar jazz line | g |
| 5 (test) | line guitar jazz jazz | ? |

`V = {fish, smoked, line, haul, guitar, jazz}`, `|V|=6`.
Priors: `P(f)=3/4`, `P(g)=1/4`.
Add-1 smoothing: `P(w|c) = (count(w,c)+1) / (count(c)+|V|)`

```
P(line|f)=2/14   P(guitar|f)=1/14   P(jazz|f)=1/14
P(line|g)=2/9    P(guitar|g)=2/9    P(jazz|g)=2/9

P(f|d5) prop.to  3/4 x 2/14 x (1/14)^2 x 1/14 ~= 0.00003
P(g|d5) prop.to  1/4 x 2/9  x (2/9)^2  x 2/9  ~= 0.0006
=> class g wins.
```

### [EXAM-STYLE] Simplified Lesk algorithm

Context: "The bank can guarantee deposits will eventually cover future
tuition costs because it invests in adjustable-rate mortgage securities."

| Sense | Gloss | Examples |
|---|---|---|
| bank1 | a financial institution that accepts deposits and channels the money into lending activities | "he cashed a check at the bank"; "that bank holds the mortgage on my home" |
| bank2 | sloping land (especially the slope beside a body of water) | "they pulled the canoe up on the bank"; "he sat on the bank of the river and watched the currents" |

Overlap: bank1 shares "deposits" and "mortgage" with the context (2
overlaps); bank2 shares nothing (0 overlaps). **-> bank1 chosen.**

Pseudocode (Simplified Lesk):
```
function SIMPLIFIED LESK(word, sentence) returns best sense of word
  best-sense <- most frequent sense for word
  max-overlap <- 0
  context <- set of words in sentence
  for each sense in senses of word do
    signature <- set of words in the gloss and examples of sense
    overlap <- COMPUTEOVERLAP(signature, context)
    if overlap > max-overlap then
      max-overlap <- overlap
      best-sense <- sense
  return best-sense
```

Corpus Lesk extends the signature with real sense-labeled example
sentences, e.g. "These short, 'streamlined' meetings usually are sponsored
by local banks(1), Chambers of Commerce..." is added to bank1's signature.

### Feature vectors for supervised WSD
For "guitar and bass player stand" with target "bass," collocational
feature vector: `[guitar, NN, and, CC, player, NN, stand, VB]`
(`[w(i-2),POS(i-2),w(i-1),POS(i-1),w(i+1),POS(i+1),w(i+2),POS(i+2)]`).

Bag-of-words vector over vocabulary `[fishing, big, sound, player, fly,
rod, pound, double, runs, playing, guitar, band]` for the same sentence:
`[0,0,0,1,0,0,0,0,0,0,1,0]` (1s at "player" and "guitar").

---

## Session 13: Semantic Web, Ontology, Knowledge Graphs

**No textbook coverage (T1/T2) -- treat everything below as memorize, not
lookup.**

### Motivating examples
- "My mouse is broken. I need a new one" -- illustrates that keyword search
  can't resolve "mouse" (device vs. animal) the way a human does.
- Query only answerable with semantic/linked data, not keyword search:
  "Find information about animals that use sonar but are not either bats
  or dolphins" (answer: e.g., Barn Owl).
- Berners-Lee's "Web of Data" example: "What were the most popular songs
  when Obama was elected?" with pseudo-SPARQL:
  `SELECT ?song, COUNT(?vote) AS ?likes FROM WorldWideWeb WHERE (?vote
  inFavourOf ?song) AND (?vote madeAt ?date) AND (Obama electedAt ?date)
  ORDER BY ?likes DESC`

### [EXAM-STYLE] The running "bookstore" merging example
- English bookstore data (Dataset A): Book ISBN 0-00-6511409-X, Title="The
  Glass Palace", Author id_xyz ("Ghosh, Amitav", homepage), Publisher
  id_qpr ("Harper Collins", London).
- French bookstore data (Dataset F): same ISBN under "Titre"="Le Palais des
  Miroirs", "Traducteur"="Besse, Christianne", "Original"=same ISBN,
  "Auteur"="Ghosh, Amitav".
- **Merge step:** the identical URI for the ISBN lets the two RDF graphs
  merge automatically.
- **Semantic glue step:** explicit added statements "a:author same as
  f:auteur" and "both identify a Person" (`rdf:type -> foaf:Person`).
- Query enabled only after merging: "donnes-moi le titre de l'original"
  ("give me the title of the original").
- Query enabled only after adding the Person glue: "donnes-moi la page
  d'accueil de l'auteur de l'original" (needs both datasets *and* the
  cross-dataset "same person" statement).
- Further merge with DBpedia adds `w:author_of`, `w:born_in`,
  coordinates, etc. for Amitav Ghosh.

This example is the professor's central teaching vehicle for "why merging
alone isn't enough -- you need explicit ontological glue statements."

### RDF/RDFS/OWL syntax to reproduce cold
```
<Ian, hasColleague, Uli>          (a bare RDF triple)

<rdf:RDF>
  <rdf:Description about="http://www.w3.org/Home/Lassila">
    <s:Creator>Ora Lassila</s:Creator>
  </rdf:Description>
</rdf:RDF>

<Person, type, Class>             <hasColleague, type, Property>
<Professor, subClassOf, Person>   <Carole, type, Professor>
<hasColleague, range, Person>     <hasColleague, domain, Person>

<rdfs:Class rdf:ID="Male">
  <rdfs:subClassOf rdf:resource="#Animal"/>
</rdfs:Class>
<rdfs:Class rdf:ID="Female">
  <rdfs:subClassOf rdf:resource="#Animal"/>
  <owl:disjointWith rdf:resource="#Male"/>
</rdfs:Class>
```

### Description logics (TBox/ABox)
- TBox (concept inclusion): `Pericardium ⊑ Tissue ⊓ ∃part-of.Heart`
- TBox (role inclusion): `Part-of ⊑ has-location`
- ABox (assertions): `HappyMan(Bob)`, `HasChild(Bob, Mary)`

### Ontology examples
- Person -> Student/Professor isA hierarchy; Student—attends—>Lecture;
  Professor—holds—>Lecture; axiom:
  `holds(Professor, Lecture) => Lecture.topic in Professor.researchField`
- Elephant ontology: "Elephant is a concept whose members are a kind of
  animal"; "Adult_Elephant is a concept whose members are exactly those
  elephants whose age is greater than 20 years"; constraint "No individual
  can be both a Herbivore and a Carnivore."
- Protege Man/Woman example: `isWifeOf` (range=Man), `isHusbandOf`
  (domain=Man, range=Woman, inverse of isWifeOf), Woman disjoint with Man.

### Knowledge graph construction (the simplest exam-ready example)
Text: "London is the capital of England. Westminster is located in
London." -> Triples: **(London, be capital, England)**,
**(Westminster, locate, London)**.

DBpedia-style extraction (Amsterdam): officialName, leaderName, areaTotalKm
extracted as RDF properties from a Wikipedia infobox; `owl:sameAs` used to
link the DBpedia URI to the GeoNames URI for the same real-world city.

### Semantic search example
"Which Sport-utility vehicle from France provides enough space for my
family with 3 kids?" -- pipeline: intent recognition -> entity linking ->
background-knowledge lookup (a small table of car loadspace/seats) ->
recommend the best match (Peugeot 5008 in the professor's table).

---

## Session 14: Retrieval Augmented Generation

**No textbook coverage (T1/T2) -- memorize, and note this session is the
most numerically dense of the three "no lookup" topics.**

### Why RAG (the "isolated genius" framing)
An LLM is like a brilliant scholar locked in a room since a fixed cutoff
date: doesn't know anything after that date (knowledge cutoff), doesn't
know your company's internal policies (lack of specificity), and will
confidently make things up rather than admit not knowing (hallucination).

### [EXAM-STYLE] Token budget
```
Available Tokens = Max Context Length - (System Prompt + User Query)
Given: Max context = 8192, System prompt = 300, User query = 220
Available = 8192 - 520 = 7672
Chunk size = 512  =>  max chunks = floor(7672 / 512) = 14
```
(Floor is used because exceeding the context limit is not allowed.)

### [EXAM-STYLE] Chunking / stride
```
Stride = Chunk Size - Overlap
Given: Document length = 18,200 tokens, Chunk size = 600, Overlap = 120
Stride = 600 - 120 = 480
Number of chunks = ceil(18200 / 480) = 38
```
(Ceiling is used because a partial trailing chunk still counts as a full
chunk in the vector database.)

### [EXAM-STYLE] Precision / Recall for retrieval
```
Precision = relevant retrieved / total retrieved   (controls noise)
Recall    = relevant retrieved / total relevant     (controls coverage)
Given: 20 relevant documents exist, 13 retrieved  =>  Recall = 13/20 = 0.65
```

### [EXAM-STYLE] Latency budget
```
Total Latency = Embedding + Retrieval + (Re-ranking) + Generation
Given: Total allowed = 2500ms, Embedding=150ms, Retrieval=420ms, Generation=1600ms
Used = 150+420+1600 = 2170ms;  Remaining = 2500-2170 = 330ms
Question: can we afford a 300ms re-ranking step? Yes, 300 <= 330.
```

### Thresholding vs. ranking (explicitly distinguished -- "not the same
thing!")
Similarity scores 0.94, 0.88, 0.81, 0.74, 0.69 with threshold 0.80 -> only
the first three chunks pass through to the LLM.

### Graph RAG vs. vector RAG

| Feature | Traditional RAG (Vector) | Graph RAG (KG) |
|---|---|---|
| Data format | Unstructured text | Structured graph |
| Retrieval | Dense vector search | Traversal/querying (e.g. Cypher) |
| Reasoning | Limited (single-hop) | Enhanced (multi-hop) |
| Explainability | Low (black box) | High (clear pathways) |
| Use cases | General Q&A | Domain-specific, complex logic |

Example failure of vector RAG: "Which board meetings in the last twelve
months had at least two members abstain from a vote?" needs graph
traversal (Member -> Abstains -> Meeting -> Date), not a similarity search.

Three synergy patterns to name: **KG-Enhanced LLMs** (retrieval, e.g.
Obama->BornIn->Honolulu->LocatedIn->USA), **LLM-Augmented KGs** (extraction,
e.g. GPT-3 reading "EGF up-regulates miR-31" into the triple
`(EGF, upregulate, miR-31)`), and **Synergized LLMs+KGs**. Named SOTA
models: DRAGON, KG-RAG, GFM-RAG, GNN-RAG.

### Agentic and multimodal RAG
Agentic example: "Compare nuclear vs. solar output globally in 2024" gets
decomposed into sub-queries, uses web search + KG query + a calculator,
and iterates via a "scratchpad" memory before producing a cited answer.
Multimodal example: "What were the Q3 revenue trends based on this chart?"
needs an embedding space that aligns images and text together, which
plain text-only RAG cannot do.

---

## Session 15: Text Summarization

**No textbook coverage (T1/T2) -- memorize.**

### Taxonomy and the three-act pipeline
Extractive ("the highlighter") vs. abstractive ("the pen"); single- vs.
multi-document; generic vs. query-focused. Three-act extractive pipeline:
**Act 1** Content Selection -> **Act 2** Information Ordering -> **Act 3**
Sentence Realization.

A surprisingly strong baseline for single-document news summarization:
just extract the first sentence.

### [EXAM-STYLE] LexRank (graph centrality) worked example
Sentence graph with edge weights: S1-S2=0.5, S1-S3=0.4, S2-S3=0.5,
S2-S4=0.6, S2-S5=0.5, S3-S5=0.8, S4-S5=0.3.
Summing each node's edges: S2 has the heaviest combined weight -> **S2 is
the most central sentence and gets extracted** (represents the core
theme).

### MMR (redundancy control)
Two top-scoring sentences about the same J.K. Rowling lawsuit (scores 0.90
and 0.88) are near-duplicates -- naively taking the top 2 by score gives a
redundant summary. Formula:
```
S_MMR = argmax_{s in D} [ lambda * Sim(s,Q) - (1-lambda) * max_{sj in S} Sim(s,sj) ]
```
(relevance to the query, minus a novelty penalty against sentences already
selected).

### Information ordering templates

| Question type | Information flow |
|---|---|
| Biography | Dates -> Nationality -> Education -> Fame |
| Definition | Genus -> Species -> Synonym -> Subtype |
| Medical/Drug | Population -> Problem -> Intervention -> Outcome |

### Sentence realization
- Pruning: "Rebels agreed to talks with government officials, international
  observers said Tuesday." -> "Rebels agreed to talks with government
  officials." (attribution clause dropped)
- Anaphora resolution: "He has immunity from prosecution..." -> "Gen.
  Augusto Pinochet has immunity from prosecution..."

### Neural abstractive summarization
Seq2seq training format: `ARTICLE TEXT <EOS> SUMMARY <EOS> <pad>`, with
loss computed only on the summary portion.

### [EXAM-STYLE] ROUGE-2 worked example (query: "What is water spinach?")

| Summary | Text | Bigrams |
|---|---|---|
| Human 1 | "Water spinach is a green leafy vegetable grown in the tropics." | 10 |
| Human 2 | "Water spinach is a semi-aquatic tropical plant grown as a vegetable." | 9 |
| Human 3 | "Water spinach is a commonly eaten leaf vegetable of Asia." | 9 |

Total reference bigrams = 10+9+9 = **28**.
System: "Water spinach is a leaf vegetable commonly eaten in tropical areas
of Asia." Matches with Human 1 = 3, Human 2 = 3, Human 3 = 6.
```
ROUGE-2 = (3+3+6) / 28 = 12/28 = 0.43 (43%)
```
ROUGE = "Recall-Oriented Understudy for Gisting Evaluation." Known
limitation: it struggles to reward valid synonyms in abstractive output.

---

## Reading This Before The Exam

Items marked **[EXAM-STYLE]** across all seven sessions above are the
highest-probability reuse candidates -- if time runs short before Sep 5,
re-derive these from a blank page rather than re-reading the rest.
