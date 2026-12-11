# Analysed questions

This branch holds only the analysed question data from Paperfisher. It has no app
code, no build step and no dependencies. Every question that the import pipeline
has analysed is here, unfiltered.

- **28,723 questions**, 1,968 papers, 6 subjects, 12 syllabuses
- **197 topics** (syllabus chapters)
- Years 2020 to 2026, all series and paper variants
- One JSON object per line (JSONL), so you can stream it and read one question
  at a time without loading a 39 MB array

## Files

| File | What it is |
| --- | --- |
| `data/questions.jsonl` | All 28,723 questions, one per line |
| `data/by-subject/<subject>.jsonl` | The same records, split by subject (smaller files) |
| `data/summary.json` | Counts per subject, topic counts, field list, generation time |
| `AGENTS.md` | Instructions for an AI agent that works on this branch |

| Subject | Syllabuses | Qualifications | Questions | Papers |
| --- | --- | --- | --- | --- |
| biology | 0610, 9700 | IGCSE, A-Level | 6,879 | 501 |
| chemistry | 0620, 9701 | IGCSE, A-Level | 6,910 | 499 |
| computer-science | 0478, 9618 | IGCSE, A-Level | 1,432 | 179 |
| economics | 0455, 9708 | IGCSE, A-Level | 4,666 | 265 |
| it | 0417, 9626 | IGCSE, A-Level | 1,435 | 121 |
| physics | 0625, 9702 | IGCSE, A-Level | 7,401 | 502 |

## Record shape

```json
{
  "id": "9700-m26-12-q1",
  "subjectId": "biology",
  "subjectCode": "9700",
  "qualification": "A-Level",
  "year": 2026,
  "series": "m",
  "paper": "12",
  "questionNumber": 1,
  "marks": 1,
  "prompt": "Full extracted question text, including the printed options.",
  "chapters": ["Cell structure"],
  "topic": "Cell structure",
  "markScheme": [],
  "sourceUrl": "/papers/9700/2026/m26/12/qp.pdf",
  "markSchemeUrl": "/papers/9700/2026/m26/12/ms.pdf",
  "sourcePage": 1,
  "sourcePageEnd": 1,
  "crop": "question-crops/9700-m26-12-q1.png",
  "markSchemeCrop": "question-crops/9700-m26-12-q1-ms.png",
  "recordType": "question",
  "tagSource": "keywords+semantic",
  "tagConfidence": 0.675,
  "needsReview": false,
  "syllabusCode": "9700"
}
```

| Field | Meaning |
| --- | --- |
| `id` | `<syllabus>-<series><yy>-<paper>-q<n>`. Unique. Use it as the key. |
| `subjectId`, `subjectCode` | Subject folder name and Cambridge syllabus code |
| `qualification` | `IGCSE` or `A-Level` |
| `year`, `series`, `paper` | `series` is `m` (Feb/March), `s` (May/June) or `w` (Oct/Nov) |
| `questionNumber`, `marks` | Printed question number and its mark total |
| `prompt` | Extracted question text. Figures and tables are missing, so use `crop` for the printed layout. |
| `chapters`, `topic` | All syllabus sections the question was tagged with; `topic` is the first |
| `markScheme` | Extracted mark-scheme rows. Often empty; `markSchemeCrop` is the reliable source. |
| `crop`, `markSchemeCrop` | Paths to the rendered PNG snippets in the Paperfisher app. Not stored on this branch. |
| `tagSource` | Which tagging method decided the topic |
| `tagConfidence` | 0 to 1. Below 0.15 the record has `needsReview: true`. |

## Use it

Count questions by topic:

```bash
jq -r '.topic' data/by-subject/physics.jsonl | sort | uniq -c | sort -rn
```

Find a question by id:

```bash
jq -c 'select(.id == "0625-s24-11-q1")' data/by-subject/physics.jsonl
```

Filter by marks and year:

```bash
jq -c 'select(.marks >= 5 and .year >= 2023)' data/by-subject/chemistry.jsonl
```

Python:

```python
import json

with open("data/by-subject/biology.jsonl", encoding="utf-8") as f:
    questions = [json.loads(line) for line in f]

large = [q for q in questions if q["marks"] >= 6]
```

## Notes

- Questions are grouped by subject, not by syllabus code: `biology` contains 0610
  (IGCSE) and 9700 (A-Level) records. Filter on `subjectCode` or `qualification`
  to separate them.
- Prompts are extracted text. Math, tables, diagrams and chemical structures do
  not survive extraction. Do not edit a prompt to "fix" this; use it for search
  and analysis only.
- Cambridge owns the paper text. Use this data only where Paperfisher is licensed
  or otherwise authorised to use it, and keep the source links with every record.
