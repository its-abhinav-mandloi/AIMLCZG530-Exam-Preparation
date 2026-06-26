# Sprint Mock 01: AIMLCZG530 NLP

Time: 120 minutes

Marks: 30

Conditions: Closed book. Show formulas, substitutions, intermediate values,
and one-line interpretation wherever a numerical answer is required.

Status: Original sprint mock based on the local professor pattern analysis,
not an instructor paper.

## Question 1: Introduction And Applications [4 marks]

A voice assistant receives the command:

```text
Book the cheapest morning flight from Delhi to Mumbai tomorrow.
```

1. Identify the NLP, NLU, and NLG parts of this system. [1.5]
2. Give two possible ambiguity or preprocessing issues in the sentence. [1]
3. Name two linguistic analysis levels involved and explain what each checks. [1]
4. State one evaluation metric suitable for intent detection and justify it. [0.5]

## Question 2: Language Models [4 marks]

Use this corpus:

```text
<s> i like nlp </s>
<s> i like ml </s>
<s> i study nlp </s>
```

1. Calculate `P(like | i)` using MLE. [1]
2. Calculate `P(nlp | like)` using add-1 smoothing. Use vocabulary
   `{i, like, study, nlp, ml, </s>}`. [1]
3. Calculate the probability of `<s> i like nlp </s>` using bigram MLE. [1]
4. Explain why smoothing is needed in one unseen bigram example from this
   corpus. [1]

## Question 3: Neural Language Models And LLMs [4 marks]

1. A neural LM has vocabulary size `8000`, embedding dimension `100`, context
   window `3`, hidden size `64`, and output vocabulary size `8000`. Calculate
   the embedding-matrix parameter count and input vector dimension. [1]
2. For logits `[2.0, 1.0, 0.0]`, calculate the softmax probability of the
   first class. [1]
3. If the true next word is the first class, calculate cross-entropy loss using
   your probability from part 2. [1]
4. Choose zero-shot, one-shot, or few-shot prompting for extracting invoice
   fields from varied vendor formats and justify. [1]

## Question 4: Vector Semantics [4 marks]

In a corpus of `N = 1000` documents, the word `transformer` appears in `df=25`
documents. In document `D1`, it appears `9` times.

1. Using `tf = 1 + log10(count)`, `idf = log10(N/df)`, calculate the TF-IDF
   weight. [1.5]
2. Calculate cosine similarity between `A = [2, 1, 2]` and `B = [1, 2, 0]`.
   [1.5]
3. Explain sparse versus dense vectors using TF-IDF and Word2Vec. [1]

## Question 5: Word Embeddings [5 marks]

Use the sentence:

```text
the small cat chased the mouse
```

1. For Skip-gram with window size `2`, list the training pairs when the center
   word is `cat`. [1]
2. Explain CBOW versus Skip-gram using this sentence. [1]
3. For SGNS, let input vector `v = [0.2, -0.1]`, context vector
   `u = [0.4, 0.3]`, learning rate `eta = 0.1`, and target label `t = 1`.
   Compute `v dot u`, `sigma(v dot u)`, the gradient factor
   `sigma(v dot u)-t`, and the updated input vector direction using
   `v_new = v - eta * factor * u`. [2]
4. Give one limitation or bias risk of word embeddings. [1]

## Question 6: POS Tagging With HMM [4 marks]

For the sentence:

```text
time flies
```

Assume tags `N` and `V`.

Initial probabilities:

```text
P(N)=0.6, P(V)=0.4
```

Emissions:

```text
P(time|N)=0.5, P(time|V)=0.1
P(flies|N)=0.2, P(flies|V)=0.6
```

Transitions:

```text
P(N|N)=0.3, P(V|N)=0.7
P(N|V)=0.4, P(V|V)=0.6
```

1. Define hidden states and observations for this problem. [1]
2. Score the candidate tag sequence `N V`. [1]
3. Score the candidate tag sequence `V N`. [1]
4. Choose the better sequence among these two and justify. [1]

## Question 7: Statistical, ML, And Neural POS Models [5 marks]

1. Write the Viterbi recurrence and explain the role of backpointers. [1.5]
2. Compare HMM and MEMM on generative/discriminative nature and feature use.
   [1]
3. Explain the label-bias problem at a high level. [0.75]
4. Compare CRF and Bi-LSTM-CRF for sequence tagging. [1]
5. State one advantage of pretrained transformer-based POS tagging. [0.75]

## Marking Discipline

After the timer ends:

- Mark formula use separately from arithmetic.
- Log every lost mark in `../error-log.md`.
- For each lost numerical mark, solve one fresh changed variant before
  considering the topic repaired.
