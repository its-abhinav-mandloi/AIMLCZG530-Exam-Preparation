# Project Context

## Learner Profile

- Level: beginner
- Goal: prepare as strongly as possible for full marks; no score guarantee
- Preference: slow explanations, visualizations, practical examples,
  mathematical derivations, and step-by-step numericals
- Available focused preparation time: two days

## Course And Exam

- Subject: Natural Language Processing
- Course code: AIMLCZG530
- Exam: regular mid-semester test
- Date: June 20, 2026, 09:00 AM
- Pattern: closed book, two hours, 30 marks, 30% course weight

The date is confirmed by the Session 1 administration slide. Duration, weight,
exam mode, and scope are confirmed by the official course handout.

An instructor-provided exam-pattern image analyzed on June 14, 2026 confirms
that the paper totals 30 marks and mixes numerical problems, scenario-based
case studies, and conceptual questions. It also says students should justify
answers and expect subdivisions.

## Confirmed Syllabus

The official handout states that the mid-semester test covers contact sessions
1 through 8; session 8 is review. Therefore the confirmed teaching scope is:

1. Natural Language Understanding and Generation: applications, evaluation,
   levels of language analysis, organization of NLU systems.
2. Vector semantics and embeddings: lexical/vector semantics, word vectors,
   TF-IDF, Word2Vec, Skip-gram, CBOW, GloVe, embedding visualization.
3. N-gram language modelling: n-grams, zeros/generalization, smoothing,
   interpolation/backoff, stupid backoff, model evaluation and perplexity.
4. Neural networks and neural language modelling: feed-forward networks,
   training, neural language models.
5. Introduction to LLMs and prompt engineering: zero/one/few-shot,
   chain-of-thought, generated-knowledge prompting.
6. POS tagging: word classes, Penn Treebank tags, Markov chains, HMM and HMM
   POS tagging.
7. Statistical, ML, and neural POS tagging: Forward algorithm, Viterbi,
   MEMM, bidirectionality, neural POS models.

## Scope Inferences

- A professor-shared `EC2- Midsem Examination Question Paper Pattern` image
  provides stronger evidence than the earlier practice-set inference. It shows
  this topic-wise blueprint:
  - Introduction (Applications): 4
  - Language Models (Problem): 4
  - Neural Language Models and Introduction to LLM and prompt engineering
    (Problem/application oriented): 4
  - Vector semantics (Problem): 4
  - Word embedding (Problem): 5
  - POS Tagging (Problem): 4
  - Statistical, ML and Neural models of POS tagging
    (Problem/application oriented): 4
- The visible topic-wise marks in that image sum to 29 although the same slide
  states the total paper is 30 marks. Keep this 1-mark mismatch visible until
  clarified rather than forcing a false exact split.
- Preprocessing and classification metrics appear in the practice set and
  Session 1 slides; treat them as supporting Session 1 material.
- The supplied Class Materials distribute topics differently across files
  (for example, actual Session 7 includes LLMs and introductory HMM content).
  The handout's explicit mid-sem scope remains the authority.
- The June 14 `L07` recording directly confirms worked Viterbi, MEMM,
  bidirectionality, CRF/Bi-LSTM-CRF, and pretrained-model POS tagging.
- The June 14 `L08` review recording directly reinforces TF-IDF, SGNS,
  language-model probability, perplexity, neural calculations, and the
  professor-shared exam pattern. It should be used for targeted repair, not
  passive full-session review.
- No official previous full mid-sem paper was found. The PDF named
  `NLP_Practice_Set (1).pdf` is still a practice set, not confirmed as an
  instructor-issued previous paper.

## Teaching Method

Each lesson uses: diagnostic, intuition, practical example, diagram, notation
table, derivation, fully worked numerical, learner problem, error diagnosis,
exam-ready answer, and closed-book mastery check.

## Recommended Topic Order

1. Session 1 foundations and preprocessing
2. Vector semantics, TF-IDF, cosine
3. Skip-gram/CBOW/GloVe and SGNS update
4. N-gram probabilities, smoothing, interpolation, perplexity
5. Neural units, softmax, loss, parameter counting, neural LM
6. LLM and prompt-engineering concepts
7. POS tags, Markov chains, HMM
8. Forward/Viterbi, MEMM, CRF, bidirectional and neural/pretrained taggers
9. Mixed revision and timed mock

Because Session 1 foundations are already in `Practiced` status, continue from
that assessed point rather than restarting the entire sequence.

## Existing Assets

- Official handout: 1 PDF
- Instructor/class session decks: 7 PDFs
- Additional slide decks: 4 PDFs
- Worked SGNS numerical: 1 XLSX
- Code notebooks: NLTK, spaCy, count vectorization, n-grams, TF-IDF
- Lecture recordings: 8 MP4 files (about 3.4 GB total), including the June 14
  POS/Viterbi session and mid-sem numerical revision
- Companion guides: lectures 2-6 and 9-15, plus CBOW guide
- Practice: one 12-page comprehensive practice set
- Download-error logs: 2 unrelated operational text files

The two June 14 recordings were sampled across their timelines to identify
topic coverage. Use recordings only for a specific worked example, ambiguity,
or error-repair need.

## Current Project State

The reusable structure, plan, tracker, tutor skill, formula sheet, visual lab,
and Git safety rules have been created. No topic is mastered yet. Session 1
foundations have already reached `Practiced`; the next study action is the
changed-example check before advancing further.

## GitHub

- Intended owner: `its-abhinav-mandloi`
- Repository: `AIMLCZG530-Exam-Preparation`
- Visibility: public
- Source course assets must never be committed.
