# AGENTS.md

This branch is a data branch. It contains the analysed Paperfisher question bank
and nothing else. Do not add app code, build tooling or dependencies here unless
the person who tagged you asks for it.

## Start here

1. Read `data/summary.json`. It gives totals, subject files, topic counts and the
   full field list.
2. Read `README.md` for the record shape and field meanings.
3. Work from one subject file at a time: `data/by-subject/<subject>.jsonl`.

## Rules

- Each line in a `.jsonl` file is one complete question record. Parse line by line.
- Do not load `data/questions.jsonl` (39 MB) into a prompt or editor buffer. Use
  the subject files or stream and filter first.
- Use `id` as the primary key. It is unique.
- Treat `prompt` as extracted text: figures, tables and formulas are missing.
  `crop` and `markSchemeCrop` point at the rendered images in the Paperfisher app,
  not in this repo.
- `markScheme` is often `[]`. Use `markSchemeCrop` when you need the real mark
  scheme.
- `chapters` lists every section the question was tagged with; `topic` is the
  first one. Questions with `needsReview: true` (confidence below 0.15) may be
  tagged wrongly. Check those before you rely on them.
- When you write analysis back, add a new file under `analysis/` and leave the
  source records unchanged. Do not rewrite `data/`.

## Common tasks

- Find questions: filter with `jq` or Python on `subjectCode`, `year`, `marks`,
  `topic` or `needsReview`.
- Summarise a topic: group by `topic`, count records and marks.
- Check tagging: count `tagSource` and `tagConfidence` per subject.
- Compare papers: group by `year` and `series` for one syllabus code.

If a request needs the printed page or the mark scheme, say that the image files
are not on this branch and point to the matching app path in the record.
