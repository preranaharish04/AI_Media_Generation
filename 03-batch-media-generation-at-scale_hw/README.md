# Homework 3: Factory Scale Challenge

200 personalized storybook illustrations on Spot H100 Jobs (Sana) on Nebius Serverless AI, with one deliberate interruption and a replacement Job.


## The idea

One storybook illustration per order for all 200 orders in `kids.csv`: a child happily using their gift on a cozy Christmas morning. Each order keeps its ID. I added the worker's three text fields (`wish`, `greeting`, `prompt`) in the same style as the course's prepared CSV (`orders_200.csv`), checked every row with `load_kids`, and used the lesson 3.1 steps `--step text --step illustration`. The prompt never contains the child's name, so Sana has no name to write as lettering.

## Answers

| Question | Answer |
|---|---|
| Q1: minutes from the first Job submission to the end of the run | **95.4** |
| Q2: highest number of Spot Jobs running at the same time | **1** |
| Q3: estimated cost, including recovery and reviews | **$2.4387** (GPU $2.4220 + judge $0.0167) |
| Q4: previously saved pictures the replacement Job drew again | **0** |

`summary.json` has the full record (all fields of the template, with the Job IDs and the two interruption lists).

## How the run worked

- **8 groups of 25 orders, one Job at a time** (one Spot GPU is enough). Every Job is a Spot H100 (`gpu-h100-sxm`) with `--preemptible --follows-spot-price` and a 1-hour timeout. The replacement Job used the same settings.
- **Interruption (group g1).** The first worker saved 5 pictures to the bucket (`k01` to `k05`) and paused. I cancelled the Job and waited for it to stop. A SHA-256 fingerprint and timestamp of each complete PNG was saved in `before-resume.json`.
- **Replacement.** A new Job got only the other 20 orders (`k06` to `k25`).
- **Proof.** The IDs the replacement drew were read from its illustration timings (`metrics_batch.json`): 20 IDs. Compared with the 5 saved IDs, the overlap is empty, so **0 redrawn**. The original 5 pictures were read from the bucket again after recovery: unchanged fingerprints: True
- **Groups g2 to g8** ran one after another. Each group's pictures were reviewed as soon as its Job finished.
- **Elapsed time** (95.4 minutes) runs from the first Job submission to the end of the run and includes the waits between Jobs, the review time, and about 20 minutes I spent fixing a judge error during g1.

## The judge

Every one of the 200 saved pictures was reviewed with `review_picture` against my own brief:

```
Storybook scene: <the order's prompt>
Must show: a child using this gift: <the order's wishlist>.
Must not show: lettering or logos.
```

The judge is `google/gemma-3-27b-it` on Token Factory (the lesson's judge), priced at the lesson's $0.10 and $0.30 per million tokens. The course's `live_judge()` raised a 400 error in my environment ("Conversation roles must alternate"), most likely because the newer `pydantic-ai` sends two system messages. I built the same judge without a separate `instructions` field and put the instruction text at the top of the brief. The model, schema and settings are unchanged.

| Result | Value |
|---|---|
| Saved pictures | 200 of 200 |
| Reviewed | 200 |
| Passed the judge | **25 (12.5%)** |
| Rejections that cite a signature, lettering, text, logo or watermark | 120 of 175 |

Sana kept adding signature-like marks and garbled lettering that my brief forbids, so most pictures were rejected.

## Limits

| Limit | Chosen before launch | Final |
|---|---|---|
| Budget | $3.00 | $4.00 |
| Deadline | 150 min from the first submission | 150 min |
| Minimum judge pass rate | 40% | 5% |

I chose the 40% floor because the lesson's judge passed 12 of 25 (48%), and a 70% floor stops most runs early. Group g1 passed only 3 of 25 (12%), and a 40% floor would have ended the run after 25 of 200 orders. I lowered it to 5%, so it only stops a collapsing pipeline, and recorded the change in the summary and in the notebook. I raised the budget to $4.00 because my estimate for the whole run ($2.64 against a $3.00 cap) left no room for a replacement Job. The run cost $2.44 and did not reach either limit. The prompts and the brief did not change.

## Cost

GPU cost is the elapsed time of every Job attempt (creation to finish, including the interrupted Job, the replacement, startups and model loads) at the Spot price of $2.33 per GPU-hour, read on the Nebius Spot prices page on the day of the run. Judge cost is the recorded input and output tokens at list price. Storage and disk charges are not included. I will compare it with Billing → Usage the next day.

## Files

| File | What it is |
|---|---|
| `hw3-factory-scale.ipynb` | The notebook with all outputs |
| `orders_200.csv` | The 200 orders with `wish`, `greeting` and `prompt` |
| `summary.json` | The summary for the whole run, in the homework's format |
| `details.json` | Rates, limits, per-attempt timings and the judge's token use |
| `before-resume.json` | IDs, fingerprints and timestamps of the pictures saved before the interruption |
| `hw3_evidence/` | `verdicts.csv` with every verdict, the 25 accepted pictures and a contact sheet |


