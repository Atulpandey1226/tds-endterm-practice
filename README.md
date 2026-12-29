# TDS end-term practice

Practice papers for the IIT Madras BS **Tools in Data Science** end-term, in the
format the exam actually uses: mostly objective (MCQ with one correct answer,
MSQ with several), with a smaller subjective part.

One folder per term.

| Folder | Term | End-term | Contents |
| --- | --- | --- | --- |
| [`Sept26/`](Sept26/) | 2026-09 | Sun 10 Jan 2027 | 120 objective questions (96 MCQ + 24 MSQ) across syllabus weeks 1–8, plus 14 subjective questions with marking schemes |
| [`Jan27/`](Jan27/) | 2027-01 | around March 2027 | empty until the syllabus is out |

Live: deployed as a static site (see `vercel.json`). Open `Sept26/index.html`
locally and it works the same — no build step, no dependencies, one file.

## Adding questions

Objective questions live in `Sept26/index.html`, in the `<script id="bank-data">`
block near the end, as one `BANK` array. Each entry:

```js
{ w: 4,                 // syllabus week, 1-8
  t: "mcq",             // "mcq" (one correct) or "msq" (two or more)
  tag: "Hybrid search", // short topic label shown on the card
  q: `stem, HTML allowed`,
  o: ["option A", "option B", "option C", "option D"],
  a: [2],               // indices of the correct options
  e: `why — shown after Check` }
```

The page renders whatever is in the array, so adding a question needs no other
change. Subjective questions are plain HTML sections in the same file.

The bank is kept inline rather than in a separate `bank.js` on purpose: the site
serves pages without a trailing slash, so a relative script path would resolve
against the site root and 404.

## Not affiliated with IIT Madras

Question formats are inferred from course announcements and the published
syllabus; the questions and answers are my own and may be wrong. Nothing here
is exam material, and nothing here is submitted coursework.
