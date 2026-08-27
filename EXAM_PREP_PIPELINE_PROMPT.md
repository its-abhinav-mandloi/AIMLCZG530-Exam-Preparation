# Reusable Exam-Prep Pipeline Prompt

Copy the block below into a new Claude Code session for each remaining subject
(Artificial & Computational Intelligence, Software Engineering for ML, Deep
Reinforcement Learning). Fill in every `[BRACKETED]` placeholder first. This
file itself is not subject-specific -- it is the template.

---

```
I have a comprehensive/final exam for [SUBJECT NAME] ([COURSE CODE]) on
[EXAM DATE]. I have [N DAYS] realistically available to prepare, split with
other exams. I want you to build the same kind of exam-prep pipeline for
this subject that we already built for my NLP course -- not generic advice,
an actual set of study materials built from my real course files.

My course materials live in: [FOLDER PATH]. They probably include some mix
of: an official course handout, session/lecture slide decks, companion
notes, recordings, and maybe a practice set. Don't assume the exact mix --
inventory what's actually there first.

Do the following, in this order, and don't skip the verification steps --
they caught real bugs last time:

## 1. Establish ground truth before doing anything else
Read the official course handout. Confirm: exam format (open book or closed
book -- and if open book, exactly what "open book" is allowed to mean, e.g.
publisher-copy textbooks only vs any material), duration, weight, and the
EXACT syllabus scope (which sessions/topics are actually examinable). If
there's a mid-sem/comprehensive split, confirm which topics were already
covered vs which are new. Cross-check any "allowed reference material"
folder against what it actually contains -- last time a folder called
"Open book allowed" turned out to contain a slide bundle, not the real
permitted textbook, and that was an important correction.

## 2. Inventory and arrange the source files
List every course asset (slides, companion notes, recordings, practice
sets) and note what's missing. If files are scattered or inconsistently
named, reorganize them into one folder per topic/session with consistent
naming (e.g. `course-assets/<topic-slug>/<topic-slug>-slides.pdf`). Do not
touch anything gitignored/instructor-sourced beyond reorganizing it
locally -- don't invent content to fill gaps.

## 3. Extract REAL worked examples -- don't invent generic ones
For each topic, actually read the professor's slides, companion notes, and
(if needed) sample recording frames to find the actual examples, numbers,
and exercises used in class. Use subagents in parallel to do this reading
if there are many files -- it's a research task, not something to
summarize from memory or replace with textbook-standard examples. Flag any
example that is already phrased as an exam-style question verbatim (those
are the highest-value practice material). Write these up in one reference
document per subject (e.g. `worked-examples.md`) with full derivations.

## 4. Verify every number before it goes in a diagram or note
Any formula, probability, or algorithm trace you're about to put in a
diagram or PDF: compute it yourself first (Python, by hand, whatever
fits) and confirm it matches what the source material claims. Last time
this caught: a softmax rounding difference the slides glossed over, a
LexRank self-similarity bug that silently ranked an irrelevant sentence in
the top results, and an incorrect transition-parsing oracle rule that
produced the wrong step sequence. Don't skip this -- a wrong worked example
in a study PDF is worse than no example.

## 5. Build a scoped study plan
Write a plan (markdown) covering only the actual exam scope, prioritized
by: (a) topics with no textbook/reference fallback under open-book rules
get weighted toward memorization/active recall; (b) topics with a textbook
fallback get weighted toward procedural fluency (drilling the mechanism)
rather than formula memorization, since the professor's own worked
exercises won't be reproduced in any textbook anyway. Size it to the days
I actually have.

## 6. Build a visual "atlas" -- one interactive artifact, diagrams that show
   mechanism not decoration
One HTML page (Claude Artifact), one panel per topic: plain-language
explanation, 1-2 diagrams that show the actual mechanism (not a stock
icon) using inline SVG with CSS custom-property color tokens (not
hardcoded hex), a worked example, and a practice question with a
click-to-reveal answer. For any topic with a multi-step algorithm (a
parse, a search, a training update, anything with sequential state), give
it a step-through control (Next/Prev buttons revealing one step at a time)
rather than a static end-state diagram or an autoplaying animation --
autoplay creates false confidence; controlled stepping plus predicting the
next step before clicking is what builds actual recall. Load the
artifact-design and artifact-diagramming skills before building it.

## 7. Build printable PDF notes -- A4 portrait, black & white safe
Convert the same content (one PDF per topic, plus a merged version at the
end) to print-ready PDFs: A4 portrait, headless Chrome
`--print-to-pdf`, and a color system built entirely from CSS custom
properties so it can be redefined to a grayscale ramp in one place and
cascade everywhere (diagrams included) -- don't hardcode colors per
diagram. Where color was the ONLY signal for a distinction (e.g. two
outcomes shown only by red vs green), add a redundant channel (bold,
underline, dashed vs solid border, a number badge) so nothing is lost
in black & white. Test render and visually spot-check a few pages,
including at least one diagram-heavy page and one page-boundary
transition, before finalizing. Avoid forcing one-page-per-question if
natural content doesn't fit -- let sections flow and only forbid awkward
mid-section splits, or you'll waste paper on near-blank pages.

## 8. Build a mock exam + a separate visual answer key
One timed mock paper (questions only, no answers inline) built from the
same real professor examples (changed numbers where genuine testing of
understanding is needed, verbatim where the professor's own exercise
already works as a question). Then a separate answer-key PDF with full
visual/diagram solutions for every question, same grayscale-A4 print
system as the notes.

## 9. Build hands-on Google Colab notebooks -- real libraries, verified
   execution, not simulations
One notebook per topic, using real libraries wherever one exists for the
concept (don't hand-roll what a standard library already does correctly),
with a small `ipywidgets` form at the end so I can try my own input. Before
delivering: actually execute each notebook headlessly end-to-end (e.g.
`jupyter nbconvert --execute`) and check the real output text/images, not
just "no exception raised" -- that's exactly how the LexRank bug and the
arc-eager oracle bug got caught last time. Don't hand back a notebook you
haven't actually run.

## 10. Merge everything into one master PDF
Cover page + table of contents with real computed page numbers (get page
counts from every source PDF programmatically, don't guess), then every
topic's notes + concept-walkthrough/solutions in order, closing with the
mock answer key. Verify the final page count equals cover+TOC pages plus
the sum of every source PDF's page count before calling it done.

Send me each deliverable as you finish it rather than batching everything
to the end, so I can start using the early pieces while you keep working.
I'm not an expert in this subject going in -- explain things simply, but
build the same rigor into the materials as the NLP pipeline: verified
numbers, real course-sourced examples, print-practical design.
```

---

## Notes for reuse

- If a subject has little or no numerical/algorithmic content (more likely
  for something like Software Engineering for ML, which may lean
  process/conceptual rather than derivation-heavy), step 4's "verify every
  number" still applies to anything quantitative (metrics, formulas, cost
  estimates); step 9's Colab notebooks can lean toward small runnable
  process/tooling demos instead of pure algorithm implementations.
- If the subject's exam is closed-book, drop the open-book/lookup framing
  in steps 1 and 5 -- weight everything toward memorization instead.
- Re-run this once per subject in a fresh session; it doesn't depend on
  anything from the NLP conversation.
