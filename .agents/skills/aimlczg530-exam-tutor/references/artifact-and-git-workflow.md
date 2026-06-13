# Artifact And Git Workflow

## Artifacts

- Put completed lesson notes in `notes/`; do not create empty topic files.
- Maintain `notes/00-formula-sheet.md` as a compact correction reference.
- Put original quizzes, numericals, and mocks in their matching `practice/`
  subdirectories.
- Update `practice/error-log.md` after checked work.
- Keep source papers in ignored `sample-papers/source/`; derived original
  analysis belongs in `sample-papers/analysis/`.
- Keep visual tools dependency-free and offline where practical.

## Git Safety

Before staging:

1. Read `.gitignore`.
2. Run `git status --short`.
3. Confirm no recordings, instructor slides, books, source papers, notebooks,
   spreadsheets, credentials, personal data, or downloaded course assets are
   tracked.
4. Stage explicit intended original paths.
5. Run `git diff --cached --check`.
6. Validate this skill with the official `quick_validate.py`.
7. Run relevant artifact checks.

Do not use destructive Git commands. Do not overwrite unrelated learner
changes. Keep commits concise and explain validation in the final report.
