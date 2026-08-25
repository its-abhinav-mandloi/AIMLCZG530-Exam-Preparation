# AIMLCZG530/AIMLCZG557 Post-Mid-Sem 2-Day Plan (Sessions 9-16)

## Exam Target

- Exam: September 5, 2026 (Saturday), 09:00 AM. Comprehensive exam (EC-3):
  open book, 2.5 hours, 40% weight, all topics (sessions 1-15).
- **This plan's scope is deliberately narrower than the exam:** sessions 1-8
  (mid-sem material) are assumed already covered from the June mid-sem push
  and are explicitly out of scope here so the two dedicated days go 100% to
  sessions 9-16, which were never studied. Sessions 1-8 need their own
  separate refresh slot, scheduled around the other three exams (Sep 6, 12,
  13) -- not part of this plan.
- Budget: 2 dedicated days, 4-5 hours/day (~8-10 hours total) before moving
  to the other subjects.
- Open book means **publisher-copy T1 (Jurafsky & Martin) / T2 (Manning &
  Schutze) only** -- no personal notes allowed in the exam room.
- **Correction (2026-08-26):** `Open book allowed/3_NLP_NaturalLanguageProcessing.pdf`
  is **not** the T1 textbook -- it is a 936-page merged bundle of the
  professor's own slide decks for all 16 sessions (generated 2026-08-17,
  confirmed by extracting its text and finding session-by-session slide
  headers throughout). It is a genuinely useful *study* reference but does
  **not** satisfy the exam's open-book rule. An actual physical/PDF copy of
  T1 (and T2 if available), tabbed by chapter in advance, is what's needed
  on exam day.

## Critical Strategic Finding: Textbook Coverage Gap

Cross-checking the course handout's "Reference" column against sessions 9-16
shows an uneven safety net for open-book lookup:

| Session | Topic | Textbook mapping | Exam-day lookup possible? |
|---|---|---|---|
| 9 | Parsing (chart parser, PCFG, CKY) | T2 Ch.3, T1 Ch.14 | Yes |
| 10 | Dependency Parsing | T1 Ch.19 | Yes |
| 11 | Encoder-Decoder, Attention, Transformers, BERT | T1 Ch.10 | Yes |
| 12 | Word Sense Disambiguation, WordNet | T1 Ch.15 | Yes |
| 13 | Semantic Web, Ontology, Knowledge Graphs | R1 Ch.24 (not T1/T2), research papers | **No** |
| 14 | Retrieval Augmented Generation | Online research papers only | **No** |
| 15 | Text Summarization, SOTA applications | Research papers only | **No** |

**Implication:** Sessions 13, 14, and 15 cannot be bailed out by flipping to
a textbook chapter during the exam -- R1 (Allen James, *Natural Language
Understanding*) and research papers are not permitted open-book material.
These three topics get treated as memorize-to-recall, not
familiarize-and-lookup, even though they are conceptually lighter than
Parsing/Dependency Parsing/Transformers.

**Second-order implication (sessions 9-12):** having a lookup chapter does
not remove the need for procedural practice. The professor's own numerical
exercises for these sessions -- notably the two verbatim "John saw Mary"
dependency-parsing exercises and the self-attention numeric example in
Session 11 -- are not reproduced in T1/T2 at all. The textbook can remind
you of a formula, but it cannot walk you through the mechanical steps of a
CKY fill, an Arc-Eager trace, or a perceptron weight update under time
pressure. Study time on sessions 9-12 should go toward *drilling the
procedure*, not memorizing formulas that can be looked up.

## Study Materials (Built 2026-08-26)

Three artifacts now exist alongside this plan, all built directly from the
professor's actual Session 9-15 slides and companion notes (not invented
examples):

- **`practice/numericals/post-midsem-worked-examples.md`** -- every
  worked example, exercise, and numerical problem extracted from the real
  slides/notes for all 7 topics, with full step-by-step solutions. Items
  marked `[EXAM-STYLE]` are the professor's own posed exercises (highest
  reuse probability) rather than generic illustrations.
- **Visual atlas (published artifact, "Post-Midsem Atlas")** -- a diagram-first
  study page covering all 7 topics: simple-language explanations, one or two
  mechanism diagrams per topic (PP-attachment comparison, CKY chart,
  dependency arcs, self-attention flow, BERT stack, Lesk overlap, WordNet
  chain, RDF merge graph, RAG pipeline, LexRank graph), a worked example, and
  a self-test practice question with a click-to-reveal answer.
- **`practice/mocks/post-midsem-mock-01.md`** -- a closed-away-from-answers
  40-mark, 2-hour timed paper built from the same real examples (changed
  numbers where a genuine test of understanding was needed, verbatim where
  the professor's own exercise already works as one).

Study order per topic: read the atlas panel for intuition and the diagram,
work the worked-examples doc entry for full derivation detail, then attempt
the matching mock-01 question closed-book before checking.

## Materials Inventory And Arrangement (Sessions 9-16)

All sessions 9-15 material has been moved and renamed into one folder per
session under `course-assets/post-midsem/`, each holding a consistently
named slides file (where one exists), companion notes, and recording:

| Session | Folder | Slides | Companion notes | Recording (date, high-confidence inferred order) |
|---|---|---|---|---|
| 9 Parsing | `course-assets/post-midsem/09-parsing/` | `09-parsing-slides.pdf` | `09-parsing-companion-notes.pdf` | `09-parsing-recording.mp4` (2026-07-05) |
| 10 Dependency Parsing | `course-assets/post-midsem/10-dependency-parsing/` | `10-dependency-parsing-slides.pdf` | `10-dependency-parsing-companion-notes.pdf` | `10-dependency-parsing-recording.mp4` (2026-07-12) |
| 11 Encoder-Decoder/Attention/BERT | `course-assets/post-midsem/11-encoder-decoder-attention-bert/` | `11-encoder-decoder-attention-bert-slides.pdf` | `11-encoder-decoder-attention-bert-companion-notes.pdf` | `11-encoder-decoder-attention-bert-recording.mp4` (2026-07-19) |
| 12 WSD/WordNet | `course-assets/post-midsem/12-word-sense-disambiguation/` | `12-word-sense-disambiguation-slides.pdf` | `12-word-sense-disambiguation-companion-notes.pdf` | `12-word-sense-disambiguation-recording.mp4` (2026-07-26) |
| 13 Semantic Web/Ontology/KG | `course-assets/post-midsem/13-semantic-web-knowledge-graphs/` | none found | `13-semantic-web-knowledge-graphs-companion-notes.pdf` | `13-semantic-web-knowledge-graphs-recording.mp4` (2026-08-02) |
| 14 RAG | `course-assets/post-midsem/14-retrieval-augmented-generation/` | none found | `14-retrieval-augmented-generation-companion-notes.pdf` | `14-retrieval-augmented-generation-recording.mp4` (2026-08-09) |
| 15 Summarization/SOTA | `course-assets/post-midsem/15-summarization/` | none found | `15-summarization-companion-notes.pdf` | `15-summarization-recording.mp4` (2026-08-16) |
| 16 Review (9-15) | none (review session) | none | none | none |

The 7-recordings-to-7-sessions date match is inferred from chronological
order and weekly cadence (all Sundays), not confirmed by filename content --
treat it as likely correct but verify the topic at the start of a clip
before relying on it for a specific fact. Sessions 1-8 material was left in
its original location, since this plan does not cover it.

No official previous comprehensive-exam paper or marks-by-topic blueprint
was found for sessions 9-16 (unlike the mid-sem, which had a shared pattern
image). Treat all 7 topics as roughly equal priority, adjusted only by the
textbook-lookup gap above.

## 2-Day Schedule

### Day 1 (2026-08-26) -- Parsing, Dependency Parsing, Transformers/BERT

| Time block | Topic | Focus |
|---|---|---|
| ~75 min | Session 9: Parsing | Bottom-up chart parsing intuition, PCFG probability rules, CKY table-fill numerical, problems with PCFGs, lexicalized CFGs |
| ~75 min | Session 10: Dependency Parsing | Dependency relations/formalisms, transition-based parse trace (shift-reduce), graph-based parsing, neural dependency parsers |
| ~90-120 min | Session 11: Encoder-Decoder, Attention, Transformers, BERT | Seq2seq generation, encoder-decoder + attention mechanism (attention-score numerical), self-attention/transformer architecture, BERT pretraining objectives (MLM/NSP), contextual vs static embeddings |

### Day 2 (2026-08-27) -- WSD, Semantic Web/KG, RAG, Summarization, consolidation

| Time block | Topic | Focus |
|---|---|---|
| ~60 min | Session 12: WSD/WordNet | Word senses, sense relations, WordNet structure, Lesk-style WSD algorithms, word sense induction |
| ~60-75 min | Session 13: Semantic Web/Ontology/KG | Semantic web layers, ontology languages, ontology engineering/learning, KG construction -- **memorize, no textbook lookup available** |
| ~60-75 min | Session 14: RAG | LLM enhancement via retrieval, accessing external knowledge bases, semantic search/chatbot/KB-enrichment applications -- **memorize, no textbook lookup available** |
| ~45-60 min | Session 15: Summarization/SOTA | Extractive vs abstractive summarization, evaluation approaches, other SOTA applications -- **memorize, no textbook lookup available** |
| ~45-60 min | Session 16: Consolidation | Mixed active-recall pass across all 7 topics; build the textbook navigation map (chapter/section per lookup-able topic) from the table above |

## Exam Deliverables (Sessions 9-16 Only)

- [ ] Active-recall answer for each of the 7 topics
- [ ] One checked numerical for Parsing (CKY/PCFG probability) and one for
      Dependency Parsing (transition-based parse trace)
- [ ] One checked numerical or worked example for attention/self-attention
      scoring in Session 11
- [ ] Solid unaided recall (not lookup-dependent) for Sessions 13, 14, 15
- [ ] Textbook navigation map entries for Sessions 9, 10, 11, 12 (chapter and
      section, so exam-day lookup is fast rather than a cold search)
- [ ] Errors logged in `practice/error-log.md` as they come up

## Rules Carried Over

- Do not mark a topic Mastered from explanation alone; require a checked
  learner attempt (see `STUDY_PROGRESS.md` status definitions).
- Diagnose the first incorrect step, not just the final answer.
- One consistent worked example per topic through intuition -> derivation ->
  numerical -> learner attempt, per the existing tutor skill's teaching loop.
