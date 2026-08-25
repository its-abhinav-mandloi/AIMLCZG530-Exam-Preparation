# Study Progress

Last updated: August 26, 2026

## Status Definitions

- **Not started:** no assessed learning evidence
- **Learning:** guided explanation is in progress
- **Practiced:** at least one learner attempt has been checked
- **Mastered:** closed-book mastery check passed at 80% or higher, including
  correct method and notation
- **Needs review:** previously practiced/mastered but errors or weak recall
  were observed

## Current Lesson

- Current sprint focus: 2-day intensive on sessions 9-16 only (Parsing
  through Summarization/SOTA), per `AIMLCZG530_POST_MIDSEM_2DAY_PLAN.md`.
  Sessions 1-8 are deliberately out of scope for these two days -- they need
  a separate refresh slot timeshared with the other three exams (Sep 6, 12,
  13).
- Next action: Day 1 of the 2-day plan -- Session 9 Parsing (PCFG/CKY), then
  Session 10 Dependency Parsing, then Session 11 Encoder-Decoder/Attention/
  Transformers/BERT.
- Study format: one chat per manageable topic block, following the diagnostic
  -> overview -> intuition -> worked example -> learner attempt -> mastery
  check loop, now scheduled per `AIMLCZG530_POST_MIDSEM_2DAY_PLAN.md`.
- Overall confidence: 1/5 (self-reported beginner; early assessed progress)

## Topic Tracker

| Topic | Status | Confidence (1-5) | Evidence of mastery | Next check |
|---|---|---:|---|---|
| NLU/NLG, applications, evaluation, analysis levels | Practiced | 1 | Diagnostic plus closed-book definitions of NLP/NLU/NLG, NLU slot extraction for "Remind me to call Rahul at 8 PM", one NLG example, and role ordering explanation checked on 2026-06-13; transfer example still pending | Changed example on language-analysis levels + Topic 1 recall |
| Preprocessing and basic metrics | Practiced | 2 | Practice-set preprocessing for "Ph.D. students aren't going to the AI-Conference!!" answered as ["ph.d.", "student", "go", "ai", "conference"]; Precision/Recall/Accuracy for TP=80, FP=20, FN=10, TN=90 answered correctly as 0.80, 0.89, 0.85 on 2026-06-18 | Closed-book changed preprocessing + metrics question |
| TF-IDF, vectors, cosine | Needs review | 1 | Practice-set TF-IDF for "neural" with N=100, df=10, count=5 answered correctly as tf=1.699, idf=1, tf-idf=1.699; sprint-mock TF-IDF for N=1000, df=25, count=9 answered correctly as tf=1.9542, idf=1.6020, tf-idf=3.1307 on 2026-06-20; centroid vector for Apple=[0.5,0.5] and Red=[0.1,0.9] answered correctly as [0.3,0.7]; Euclidean distance between [1,5] and [4,1] answered correctly as 5 on 2026-06-18; practice-set cosine for A=[1,2,0] and B=[0,3,4] answered with correct final value 0.5366 on 2026-06-19, but intermediate steps were not shown; changed cosine check for A=[2,1,2] and B=[1,2,0] answered incorrectly as 0.5773 instead of 0.5963 on 2026-06-19 | Repair dot product and magnitudes, then retry one changed cosine question with steps shown |
| Skip-gram, CBOW, GloVe, SGNS | Practiced | 2 | Skip-gram window-size-2 context question for "The quick brown fox jumps" with target "brown" answered correctly; SGNS update for v=[0.2,-0.1], u=[0.4,0.3], eta=0.1, t=1 completed after sign and scalar-vector correction, final v_new approximately [0.2195,-0.0854] on 2026-06-18; word analogy formula corrected to `v(King)=v(Queen)-v(Woman)+v(Man)` on retry on 2026-06-19; LSA vs Word2Vec sparsity and interpretability comparison answered correctly on 2026-06-19 | Closed-book changed Word Embeddings mastery check |
| N-grams, MLE, smoothing, backoff | Practiced | 2 | Bigram MLE for `P(like \| i)` from corpus `<s> i like nlp </s>`, `<s> i like ml </s>`, `<s> i study nlp </s>` answered correctly as `2/3 = 0.666...` on 2026-06-19; Add-1 smoothing for `P(nlp \| like)` attempted as `.2857`, but denominator should be `C(like)+V = 2+6 = 8`, not 7; changed Add-1 denominator retry for `P(fish \| cats)` correctly counted `C(cats)=3` and denominator `3+7=10`; interpolated trigram probability answered correctly as `0.31` | Closed-book mixed Language Models check |
| Perplexity and LM evaluation | Practiced | 2 | Practice-paper perplexity with `P(w1)=0.5`, `P(w2|w1)=0.2`, `P(w3|w1,w2)=0.1` answered correctly as `4.6415` on 2026-06-19; interpretation needed refinement because quality requires comparison | Closed-book changed perplexity check |
| Feed-forward NN and neural LM | Not started | 1 | None | Forward pass + parameter count |
| Softmax, cross-entropy, backprop | Not started | 1 | None | Numerical without notes |
| LLM and prompt engineering | Practiced | 2 | Prompting mini-check on 2026-06-20: learner correctly answered zero-shot has 0 examples, one-shot has 1 example, few-shot has 2 or more examples, and prompting does not update model weights; earlier corrected misconception that prompt examples change weights | Closed-book 4-mark comparison of pretraining, fine-tuning, prompting, and zero/one/few-shot examples |
| POS tags, Markov chain, HMM | Needs review | 1 | Practice-paper transition probability question answered correctly on 2026-06-19: with `DT` count 100, `DT -> NN` count 60, and `DT -> JJ` count 30, learner answered `P(NN|DT)=0.6` and `P(JJ|DT)=0.3`; HMM disambiguation for `"read book"` answered correctly on 2026-06-20 with `Score(NN)=0.02` and `Score(VB)=0.001`; mini check on 2026-06-20 showed recall gaps: observations were confused with tags, transition formula notation was unreliable, Viterbi name was missed, and RNN output dimension was omitted | Repair hidden states vs observations, Viterbi recall, and RNN output dimension; then retry a 5-item mini check |
| Forward, Viterbi, MEMM, neural POS | Not started | 1 | None | Full trellis and model comparison |
| Parsing: chart parser, PCFG, CKY | Not started | 1 | None | CKY table fill and rule-probability question |
| Dependency parsing: relations, transition/graph-based, neural | Not started | 1 | None | Transition-based parse trace |
| Encoder-decoder, attention, transformers, BERT | Not started | 1 | None | Attention score numerical and BERT pretraining conceptual check |
| Word sense disambiguation, WordNet | Not started | 1 | None | WSD algorithm walk-through |
| Semantic web, ontology, knowledge graphs | Not started | 1 | None | KG construction conceptual check |
| Retrieval augmented generation | Not started | 1 | None | RAG pipeline conceptual check |
| Text summarization, SOTA applications | Not started | 1 | None | Summarization approach comparison |

## Exam Deliverables

- [ ] One-page handwritten formula sheet produced from memory
- [ ] Topic-wise active-recall answers
- [ ] At least 12 checked numericals
- [ ] One timed two-hour mock
- [ ] Error-repair pass
- [ ] Exam-morning recall sheet

## Session Log

| Date | Work completed | Assessment result | Tracker changes |
|---|---|---|---|
| 2026-06-13 | Project initialized and source assets inspected | No learner assessment | All topics remain Not started |
| 2026-06-13 | Topic 1 start: prerequisite diagnostic plus first Session 1 concept on NLP vs NLU vs NLG | Definitions and role distinction mostly correct; precision needed correction; transfer example not attempted, so evidence supports Practiced not Mastered | NLU/NLG, applications, evaluation, analysis levels -> Practiced |
| 2026-06-16 | Four-subject rescue sprint implemented | Planning only; no new learner assessment | Current focus changed to NLP official-pattern numerical sprint; no mastery statuses changed |
| 2026-06-17 | Roadmap clarified for one-chat-per-topic study flow | Planning only; no new learner assessment | Next dedicated topic chat set to Vector Semantics: TF-IDF and cosine similarity; no mastery statuses changed |
| 2026-06-18 | Solved Lecture 1 practice-set questions: ambiguity in "I made her duck", preprocessing pipeline, linguistic analysis levels, and Precision/Recall/Accuracy | Ambiguity interpretation corrected after feedback; preprocessing final output correct; syntactic/semantic/pragmatic levels correct; metrics correct as Precision=0.80, Recall=0.89, Accuracy=0.85 | Preprocessing and basic metrics -> Practiced; NLU/NLG remains Practiced pending closed-book mastery check |
| 2026-06-18 | Started Vector Semantics practice from `practice/sample_questions_topic_wise.md`: TF-IDF for "neural" with N=100, df=10, count=5 | Learner selected the correct TF-IDF formula values and answered tf=1.699, idf=1, tf-idf=1.699 | TF-IDF, vectors, cosine -> Practiced; next check is cosine similarity numerical |
| 2026-06-18 | Continued Vector Semantics practice: centroid document vector for Apple=[0.5,0.5] and Red=[0.1,0.9] | Learner answered [0.3,0.7], correctly averaging each dimension | TF-IDF, vectors, cosine remains Practiced; next check is Euclidean distance numerical |
| 2026-06-18 | Completed Vector Semantics practice-set distance question: Euclidean distance between [1,5] and [4,1] | Learner answered 5, correctly applying squared coordinate differences | TF-IDF, vectors, cosine remains Practiced; next check is closed-book two-vector check with cosine |
| 2026-06-19 | Completed remaining Vector Semantics practice-set cosine question: cosine similarity between A=[1,2,0] and B=[0,3,4] | Learner answered 0.5366, which matches 6/(sqrt(5)*5) = 0.5366; intermediate dot product and magnitude steps were not shown | TF-IDF, vectors, cosine remains Practiced with confidence 2; next check is a closed-book changed cosine question with steps shown |
| 2026-06-19 | Tried changed cosine check: cosine similarity between A=[2,1,2] and B=[1,2,0] | Learner answered 0.5773; correct value is 4/(3*sqrt(5)) = 0.5963, so dot product/magnitude steps need repair and must be shown | TF-IDF, vectors, cosine -> Needs review with confidence 1; next check is one changed cosine problem after repair |
| 2026-06-20 | Solved sprint-mock TF-IDF sub-question with N=1000, df=25, count=9 | Learner answered tf=1.9542, idf=1.6020, and tf-idf=3.1307, matching `1 + log10(9)`, `log10(40)`, and their product | TF-IDF calculation evidence strengthened; topic remains Needs review until a changed cosine question is solved with steps |
| 2026-06-18 | Started Lecture 3 Word Embeddings practice: Skip-gram input/context words for "The quick brown fox jumps" with target "brown" and window size 2 | Learner correctly answered input word "brown" and context words "The", "quick", "fox", "jumps" | Skip-gram, CBOW, GloVe, SGNS -> Practiced; next check is SGNS input-vector update |
| 2026-06-18 | Continued Lecture 3 Word Embeddings practice: SGNS input-vector update for v=[0.2,-0.1], u=[0.4,0.3], eta=0.1, t=1 | Learner initially made decimal/sign/component errors but corrected to v_new approximately [0.2195,-0.085]; needs revisit on dot-product decimals, negative gradient factor, and scalar-vector multiplication | Skip-gram, CBOW, GloVe, SGNS remains Practiced; next check is word analogy formula |
| 2026-06-19 | Tried Word Embeddings practice-set analogy formula: calculate "King" from vectors for "Queen", "Man", and "Woman" | Learner answered `King = Queen + Woman - Man`; this reverses the relationship direction. Correct target is `v(King) = v(Queen) - v(Woman) + v(Man)`. Needs one immediate retry before marking the item complete | Skip-gram, CBOW, GloVe, SGNS remains Practiced; next check is retry word analogy formula |
| 2026-06-19 | Retried Word Embeddings practice-set analogy formula: calculate "King" from vectors for "Queen", "Man", and "Woman" | Learner answered `v(King) = v(Queen) - v(Woman) + v(Man)`, correctly subtracting the source role and adding the target role | Skip-gram, CBOW, GloVe, SGNS remains Practiced; next check is LSA vs Word2Vec comparison |
| 2026-06-19 | Completed Word Embeddings practice-set comparison: compare LSA and Word2Vec on sparsity and interpretability | Learner correctly answered that LSA vectors are sparse initially and become dense after SVD reduction, Word2Vec vectors are dense, LSA dimensions are somewhat more explainable but imperfect, and Word2Vec dimensions are usually not interpretable; minor typo `Work2Vec` noted | Skip-gram, CBOW, GloVe, SGNS remains Practiced with confidence 2; all remaining Word Embeddings practice-paper questions completed, next check is closed-book changed Word Embeddings mastery check |
| 2026-06-19 | Started Language Models practice: bigram MLE for `P(like \| i)` using corpus `<s> i like nlp </s>`, `<s> i like ml </s>`, `<s> i study nlp </s>` | Learner answered `.666`, matching `C(i, like) / C(i) = 2/3 = 0.666...` | N-grams, MLE, smoothing, backoff -> Practiced with confidence 2; next check is Add-1 smoothing |
| 2026-06-19 | Continued Language Models practice: Add-1 smoothing for `P(nlp \| like)` using vocabulary `{i, like, study, nlp, ml, </s>}` | Learner answered `.2857`; first issue is denominator size. Correct setup is `(C(like, nlp)+1)/(C(like)+V) = (1+1)/(2+6) = 2/8 = 0.25` | N-grams, MLE, smoothing, backoff remains Practiced; next check is retry Add-1 smoothing with denominator shown |
| 2026-06-19 | Retried Add-1 smoothing on changed corpus for `P(fish \| cats)` with vocabulary `{cats, dogs, chase, mice, eat, fish, </s>}` | Learner answered `.2`; correct setup is `(C(cats, fish)+1)/(C(cats)+V) = (0+1)/(3+7) = 0.1` because `cats -> </s>` also counts | N-grams, MLE, smoothing, backoff remains Practiced; next check is boundary-aware Add-1 retry |
| 2026-06-19 | Repaired changed Add-1 smoothing denominator for `P(fish \| cats)` | Learner correctly answered that `C(cats)=3` and denominator is `3+7=10`, including the `cats -> </s>` context occurrence | N-grams, MLE, smoothing, backoff remains Practiced; next check is perplexity numerical |
| 2026-06-19 | Completed Language Models practice-paper perplexity question with `P(w1)=0.5`, `P(w2|w1)=0.2`, and `P(w3|w1,w2)=0.1` | Learner answered `4.6415`, correctly computing `(1/0.01)^(1/3)`; interpretation should say average uncertainty is about 4.64 equally likely choices per word, not "model is average" without comparison | Perplexity and LM evaluation -> Practiced with confidence 2; next check is interpolated trigram probability |
| 2026-06-19 | Completed Language Models interpolated trigram probability with lambdas `0.5, 0.3, 0.2` and probabilities `0.4, 0.3, 0.1` | Learner answered `0.31`, correctly computing `0.5*0.4 + 0.3*0.3 + 0.2*0.1` | N-grams, MLE, smoothing, backoff remains Practiced; Language Models practice-paper questions are complete, next check is a closed-book mixed Language Models check |
| 2026-06-19 | Started POS Tagging With HMM practice-paper questions: transition probabilities after `DT` | Learner correctly answered `P(NN|DT)=0.6` and `P(JJ|DT)=0.3` from counts 60/100 and 30/100 | POS tags, Markov chain, HMM -> Practiced with confidence 2; next check is HMM disambiguation for `"read book"` |
| 2026-06-20 | Continued POS Tagging With HMM practice-paper questions: disambiguated `"book"` in `"read book"` using transition x emission scores | Learner correctly answered `Score(NN)=0.02` and `Score(VB)=0.001`, so the chosen tag is `NN` | POS tags, Markov chain, HMM remains Practiced; next check is hidden states and observations |
| 2026-06-20 | Tried POS/HMM and neural POS mini check covering hidden/observed variables, transition notation, HMM score, decoding algorithm, and RNN output layer | Learner correctly answered HMM score `.02` and softmax activation, but said observations are tags, wrote unreliable transition notation `C(DT | NN) / C(DT)`, missed Viterbi algorithm name, and omitted output dimension as tagset size | POS tags, Markov chain, HMM -> Needs review with confidence 1; next check is repaired 5-item mini check |
| 2026-06-20 | Started LLM and prompt engineering from zero: pretraining vs fine-tuning, prompting, and zero/one/few-shot prompting | Learner first answered that prompt examples change weights and confused a zero-shot prompt as one-shot, then correctly answered the mini-check: zero-shot = 0 examples, one-shot = 1, few-shot = 2 or more, and prompting weights are not updated | LLM and prompt engineering -> Practiced with confidence 2; next check is a closed-book 4-mark comparison answer |

## Mistakes To Revisit

- Precision is not accuracy; for retrieved relevant items use precision =
  relevant returned / total returned.
- Distinguish user input understanding from system response generation.
- For cosine similarity, compute the dot product first by multiplying matching
  vector positions and adding them, e.g. `[1,2,0] · [0,3,4] = 6`.
- For changed cosine questions, show the denominator explicitly:
  `||A|| * ||B||`; a close-looking decimal can still be wrong.
- In SGNS updates, keep the sign of `sigma(v·u)-t`; for positive pairs it can
  be negative, which changes subtraction into movement toward the context
  vector.
- Scalar-vector multiplication updates every component separately, e.g.
  `-0.04875 * [0.4,0.3] = [-0.0195,-0.014625]`.
- For analogy formulas, subtract the source role being replaced and add the
  target role being inserted, e.g. `King = Queen - Woman + Man`.
- In Add-1 smoothing, use the full vocabulary size in the denominator:
  `C(context)+V`. For `P(nlp|like)`, `V=6`, so the denominator is `2+6=8`.
- In n-gram counts with boundary tokens, `</s>` can be the next word. For
  `dogs chase cats </s>`, `cats -> </s>` counts toward `C(cats)`.
- For perplexity interpretation, lower is better only when comparing models on
  the same test data; a single score alone is not enough to call a model good,
  bad, or average.
- In HMM POS tagging, tags are hidden states and words are observations; do not
  say observations are tags.
- Transition probability uses the count of the ordered transition divided by
  the previous-tag count, e.g. `P(NN|DT)=C(DT,NN)/C(DT)`.
- The HMM best hidden-state sequence algorithm is Viterbi; RNN POS output
  dimension equals the number of tags, then softmax gives probabilities.
- In prompting, examples are context only; they do not update model weights.
  Count examples to identify zero-shot, one-shot, and few-shot prompting.

## Rules For Future Updates

1. Record the exact question or task used as evidence.
2. Do not mark Mastered after explanation alone.
3. Use Practiced only after checking a learner attempt.
4. Use Mastered only after a closed-book score of at least 80%.
5. Set Needs review when the method, notation, or final answer is unreliable.
6. Log recurring mistakes and schedule them in the next revision block.
7. Analyze new papers before reprioritizing; label official evidence and
   inference separately.
