# AIMLCZG530 Mid-Sem Exam Preparation Plan

## Exam Target

- Exam: June 20, 2026, 09:00 AM
- Format: closed book, 2 hours, 30 marks, 30% course weight
- Focused study budget: two days
- Strategy: prepare to earn marks from mixed numericals, applications, and
  concepts; prioritize the officially weighted topics first, then test under
  time pressure with justification-heavy answers

## Scope And Evidence

**Confirmed by the official handout:** contact sessions 1-8, where session 8
is review. This means Sessions 1-7 listed in `PROJECT_CONTEXT.md`.

**Confirmed by the professor-shared exam-pattern image (analyzed June 14,
2026):**

| Topic | Marks | Signal |
|---|---:|---|
| Introduction (Applications) | 4 | conceptual/application |
| Language Models | 4 | problem |
| Neural Language Models + introduction to LLM and prompt engineering | 4 | problem/application oriented |
| Vector semantics | 4 | problem |
| Word embedding | 5 | problem |
| POS Tagging | 4 | problem |
| Statistical, ML and Neural models of POS tagging | 4 | problem/application oriented |

**Important caveat:** the visible topic rows sum to 29 although the same slide
states the paper total is 30. Use the topic pattern for prioritization, but do
not pretend the 1-mark gap is resolved.

**Still inferred from practice material:** within each broad topic, the
supplied practice set and SGNS spreadsheet still guide which subskills are most
likely to need numerical fluency: TF-IDF/cosine, SGNS updates, n-gram
probabilities, smoothing, perplexity, neural calculations, HMM scoring, and
Viterbi.

**Confirmed by the June 14 recordings:** the final teaching session works
through Viterbi, MEMM, bidirectionality, CRF/Bi-LSTM-CRF, and pretrained-model
POS tagging. The separate review session revisits the published exam pattern
and demonstrates the same high-value numerical families already prioritized:
TF-IDF, SGNS updates, language-model probabilities, perplexity, and neural
network calculations.

## Prerequisite Map

```text
probability + logs + vectors
        |
        +--> TF-IDF --> cosine --> Word2Vec/GloVe --> SGNS updates
        |
        +--> chain rule --> n-grams --> smoothing --> perplexity
        |
        +--> weighted sums --> activations --> softmax/loss --> neural LM
        |
        +--> conditional probability --> Markov chain --> HMM
                                                   --> Forward/Viterbi

language levels --> ambiguity/preprocessing --> POS tags --> HMM POS tagging
neural LM basics --> LLM concepts and prompt engineering
```

## Priority

| Priority | Topics | Reason |
|---|---|---|
| A | Word embeddings; language models; vector semantics; POS tagging families | Officially weighted problem-heavy areas; most direct marks per study hour |
| B | Neural language models; LLM/prompt engineering; statistical/ML/neural POS comparisons | Officially weighted mixed problem/application areas |
| C | Session 1 applications, analysis levels, preprocessing, answer framing | Still officially worth 4 marks, but faster to revise once examples are stable |

## Marks-Driven Implications

- Use roughly 4 minutes per mark in any timed practice because the paper is 30
  marks in 120 minutes.
- Expect multi-part questions because the slide explicitly says subdivisions
  may appear.
- Do not stop at a final number in numericals; write the formula, define
  symbols, show substitutions, and justify the result.
- Prepare one reusable example per topic so conceptual and scenario questions
  can be answered quickly.

## One-Chat-Per-Topic Workflow

Use one chat for each manageable topic block. At the start of every new topic
chat, read `PROJECT_CONTEXT.md`, `STUDY_PROGRESS.md`, and the relevant topic
section below, then continue from the tracker instead of restarting.

Each topic chat should follow this loop:

1. Prerequisite diagnostic.
2. Topic overview: what it is, why it matters, where it fits in the course,
   and practical examples.
3. Intuition and visualization.
4. Notation, formulas, and derivation where needed.
5. Fully worked exam-style example.
6. Learner attempt on a changed example.
7. Error diagnosis and repair.
8. Exam-ready answer format.
9. Closed-book mastery check.

Do not mark a topic as mastered from explanation alone. Update
`STUDY_PROGRESS.md` only after checked learner evidence.

Next topic chat should start with: **Vector Semantics: TF-IDF and cosine
similarity**.

## Topic Checklist

### 1. NLU/NLG Foundations

- Concepts: NLP/NLU/NLG, applications, ambiguity, lexical/syntactic/semantic/
  pragmatic analysis, system organization, preprocessing.
- Formulas/numericals: precision, recall, accuracy where asked.
- Visualization: annotate one sentence in layers; draw a preprocessing pipe.
- Recall: Why can a sentence be syntactically valid but semantically odd?
- Mastery: classify 6 examples and produce a preprocessing pipeline unaided.

### 2. Vector Semantics

- Concepts: distributional hypothesis, count/co-occurrence vectors, sparse vs
  dense, similarity vs relatedness.
- Formulas: `tf = 1 + log10(count)`, `idf = log10(N/df)`,
  `tf-idf = tf * idf`, cosine `a·b/(||a||||b||)`.
- Numerical: compute TF-IDF and cosine with every intermediate value.
- Visualization: rotate two vectors and predict cosine before calculation.
- Mastery: solve a fresh TF-IDF and cosine problem closed book.

### 3. Word Embeddings

- Concepts: Skip-gram predicts context; CBOW predicts center; two embedding
  matrices; negative sampling; GloVe global co-occurrence; analogies/bias.
- Formulas: dot product, sigmoid, binary log loss, gradient factor
  `sigma(v·u)-t`, update `theta_new = theta_old - eta*gradient`.
- Numerical: recreate one positive plus negative SGNS input-vector update.
- Visualization: window-to-training-pairs and gradient direction.
- Mastery: form training pairs, compare models, complete one update.

### 4. N-Gram Language Models

- Concepts: chain rule, Markov assumption, unigram/bigram/trigram, zeros,
  generalization, interpolation, backoff, stupid backoff.
- Formulas: MLE `C(h,w)/C(h)`; add-k `(C(h,w)+k)/(C(h)+kV)`;
  interpolation `sum lambda_i P_i`; log probability.
- Numerical: count n-grams from a tiny corpus and score a sentence.
- Visualization: probability tree and context-window slider.
- Mastery: build counts without denominator mistakes and explain smoothing.

### 5. LM Evaluation

- Concepts: train/held-out/test, intrinsic vs extrinsic evaluation.
- Formula: `PP(W)=P(W)^(-1/N)` or geometric mean of inverse conditionals.
- Numerical: sentence perplexity; explain why lower is better.
- Mastery: compute perplexity and state comparability conditions.

### 6. Neural Networks And Neural LMs

- Concepts: perceptron, XOR, hidden representation, feed-forward architecture,
  embeddings as inputs, sliding context window, forward/backward pass.
- Formulas: `z=Wx+b`; sigmoid, tanh, ReLU; softmax; cross-entropy;
  gradient descent; parameter counts.
- Numerical: logits-to-softmax, loss for true class, architecture dimensions,
  parameter count.
- Visualization: forward-pass flow and decision-boundary intuition.
- Mastery: calculate a fresh forward pass and explain non-linearity.

### 7. LLM And Prompt Engineering

- Concepts: pretraining vs fine-tuning, causal vs masked LM, zero/one/few-shot,
  CoT, generated knowledge, capabilities and limitations.
- Numerical: none confirmed; focus on comparisons and examples.
- Visualization: prompt -> tokens -> model -> probability -> completion.
- Mastery: choose and justify a prompt method for four scenarios.

### 8. POS, Markov Chains, HMM

- Concepts: open/closed classes, Penn tags, ambiguity, hidden tags/observed
  words, transition/emission/initial probabilities, independence assumptions.
- Formulas: sequence probability and joint HMM score.
- Numerical: compare candidate tags using transition x emission.
- Visualization: state graph and trellis.
- Mastery: define HMM components and score a short tag sequence.

### 9. Forward, Viterbi, MEMM, CRF, And Neural POS

- Concepts: Forward sums paths; Viterbi maximizes path; backpointers; MEMM as
  discriminative model with arbitrary features; label bias; bidirectional
  context; CRF and Bi-LSTM-CRF intuition; transformer/pretrained-model POS
  tagging; neural sequence tagging.
- Formula: `delta_t(j)=max_i delta_(t-1)(i)a_ij b_j(o_t)`;
  Forward replaces max with sum.
- Numerical: fill and backtrace a 2-state trellis.
- Mastery: complete a fresh trellis and compare HMM, MEMM, CRF, and
  neural/pretrained taggers.

## Targeted Recording Use

Do not spend the two-day budget passively replaying both full recordings.

- Use `L07` for the worked Viterbi backtrace, MEMM features, bidirectionality,
  CRF/Bi-LSTM-CRF, and pretrained POS-tagging comparisons.
- Use `L08` only to replay a failed worked method after attempting it:
  TF-IDF, SGNS gradient/update, n-gram probability, perplexity, or neural
  calculation.
- After each clip, solve a changed example closed book. Watching alone does
  not replace the mastery checks.

## Day 1: Continue From Current Progress To Embeddings And Language Models

| Time | Block |
|---|---|
| 07:00-07:30 | Wake, breakfast, materials, no phone |
| 07:30-08:00 | Retrieval: Topic 1 changed example, probability, logs, vectors |
| 08:00-09:00 | Session 1 applications + preprocessing + answer justification |
| 09:00-09:30 | Break |
| 09:30-11:15 | TF-IDF, vectors, cosine; 3 numericals |
| 11:15-11:30 | Break |
| 11:30-13:15 | Skip-gram, CBOW, GloVe; build training pairs |
| 13:15-14:00 | Lunch and short walk |
| 14:00-15:45 | SGNS derivation and worked spreadsheet-style update |
| 15:45-16:00 | Break |
| 16:00-17:35 | N-gram chain rule, Markov assumption, MLE counts |
| 17:35-18:00 | Snack/rest |
| 18:00-19:20 | Smoothing, interpolation, backoff, perplexity |
| 19:20-20:00 | Dinner |
| 20:00-21:00 | Closed-book mixed quiz and error diagnosis |
| 21:00-21:40 | Build formula sheet from memory; then correct it |
| 21:40-22:00 | Active recall aloud: 10 questions |
| 22:00-22:30 | Wind down |
| 22:30-06:30 | Sleep (8 hours) |

Day 1 exit check: at least 70% on a 12-question quiz and correct method on
Topic 1 applications, TF-IDF, cosine, n-gram MLE, smoothing, perplexity, and
one SGNS update.

## Day 2: Neural Models To Mock

| Time | Block |
|---|---|
| 06:30-07:00 | Wake, breakfast |
| 07:00-07:35 | Day 1 retrieval without notes |
| 07:35-09:20 | Neural units, XOR, activations, forward pass |
| 09:20-09:35 | Break |
| 09:35-11:00 | Softmax, cross-entropy, parameter counting, backprop |
| 11:00-11:15 | Break |
| 11:15-12:05 | Neural LM and n-gram comparison |
| 12:05-12:45 | LLMs and prompt engineering answer frames |
| 12:45-13:30 | Lunch |
| 13:30-15:00 | POS tags, Markov chains, HMM assumptions/numericals |
| 15:00-15:15 | Break |
| 15:15-17:15 | Forward/Viterbi trellis; MEMM, CRF, and neural/pretrained POS |
| 17:15-17:40 | Snack and walk |
| 17:40-18:20 | Formula-sheet finalization from memory |
| 18:20-20:20 | Timed 2-hour mock, closed book |
| 20:20-20:50 | Dinner/reset |
| 20:50-22:00 | Mark mock and run error-repair session |
| 22:00-22:30 | Final active recall and next-review list |
| 22:30 onward | Sleep; do not trade sleep for passive rereading |

Day 2 exit check: 80% overall mock target, no blank numerical, and every wrong
answer entered in `practice/error-log.md` with a repaired example.

## Active-Recall Bank

1. Distinguish lexical, syntactic, semantic, and pragmatic ambiguity.
2. Why does IDF reduce the influence of common words?
3. What does cosine remove that dot product retains?
4. Generate Skip-gram and CBOW pairs for a five-word sentence.
5. Why do negative samples make Word2Vec practical?
6. Derive bigram MLE from conditional probability.
7. Why can one unseen bigram make sentence probability zero?
8. Explain interpolation versus backoff.
9. Derive perplexity from average negative log probability.
10. Why can a hidden nonlinear layer solve XOR?
11. Convert logits to softmax and explain cross-entropy.
12. Contrast n-gram and neural language models.
13. Compare pretraining, fine-tuning, and few-shot prompting.
14. Name HMM states, observations, and its two independence assumptions.
15. Explain Forward versus Viterbi in one sentence and one equation.
16. Why is MEMM more feature-flexible than HMM?

## Timed Mock Blueprint

- 16 min: Introduction/applications (4 marks)
- 16 min: Language models problem (4 marks)
- 16 min: Neural language model plus LLM/prompting (4 marks)
- 16 min: Vector semantics problem (4 marks)
- 20 min: Word embedding problem (5 marks)
- 16 min: POS tagging problem (4 marks)
- 16 min: Statistical/ML/neural POS application/problem (4 marks)
- 4 min: scan all answers, symbols, and unanswered subparts

## Error-Repair Method

For every error, record: question type, wrong step, cause, correct rule, a new
near-transfer problem, and the result after retry. Re-solve without seeing the
original solution. A corrected copied solution is not evidence of repair.

## Exam-Morning Revision

Use 60-75 minutes only:

1. Recreate formulas for TF-IDF, cosine, MLE/add-k, interpolation, perplexity,
   sigmoid/softmax/loss, gradient update, HMM, Forward, and Viterbi.
2. Recall one diagram each for Word2Vec, neural LM, and HMM trellis.
3. Read only the error log and high-risk distinctions.
4. Solve one tiny n-gram and one tiny Viterbi calculation.
5. Stop 30 minutes before reporting time; hydrate and settle.

## Answer-Writing Strategy

- Spend the first 3 minutes scanning and assigning time by marks.
- Use approximately 4 minutes per mark unless a subpart clearly needs less.
- For theory: definition -> mechanism -> small example -> limitation/use.
- For algorithms: goal -> inputs -> recurrence/steps -> output -> complexity
  where known.
- For numericals: write formula, define symbols, substitute, show intermediate
  values, box the answer, and add one interpretation sentence.
- Draw labelled diagrams for architectures and trellises.
- State assumptions such as vocabulary size, log base, sentence boundaries,
  smoothing constant, and whether probabilities are normalized.
- If stuck, write the governing formula and partial method, then move on.
- Reserve the final 8-10 minutes to verify denominators, signs, logs,
  backpointers, and unanswered subparts.
