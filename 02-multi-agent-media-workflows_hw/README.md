# Homework 2: Media Agent

Notebooks and runs for Module 2 (Multi-Agent Media Workflows) of *Production AI Agents for Generative Media*.


## Files

| File | What it is |
|---|---|
| `03-gpu-tools.ipynb` | Lesson 2.3 notebook: Q1 (Endpoint agent with Leo's bicycle idea), Q2 and Q3 (keyframe options in one Job) |
| `04-judge-loop.ipynb` | Lesson 2.4 notebook: Q4, Q5 and Q6 (the image judge and the review loop) |
| `05-my-idea.ipynb` | My own idea from Homework 1 (the cartoon boy): my brief, a judge test on assets I labelled myself, and a generate, judge, retry run |
| `my-assets/` | The images used in the judge test (my 10 Homework 1 images and 2 images that are not my character, from the lesson 2.4 fixtures) |
| `out/` | Images and metrics written by the Jobs |

## Answers

| Question | Answer | How I got it |
|---|---|---|
| Q1: tool calls with an Endpoint | **3** | `start_endpoint`, `generate_image`, `stop_endpoint` |
| Q2: images from a Job | **4** | The tool refused the first call with 6 prompts (over `MAX_OPTIONS = 4`); the Job then made 4 images (`len(options) == 4`) |
| Q3: cost per image with a Job | **$0.03** | 211 s on a spot H100 at $2.07/h = $0.121 for the Job, / 4 images = $0.0303 |
| Q4: PASS with the shorter brief | **2** | "Must not show: people or faces" |
| Q5: judge consistency | **15 of 15** | Full brief, 5 runs on each of the 3 test images |
| Q6: reviews with one batch | **2** | `Card(max_batches=1)`: both images in the first batch were RETRY, the second batch was refused, `card.clips` is `None` (no video) |

## My own idea: the cartoon boy

Idea from Homework 1: an original comic-style cartoon boy (thick black eyebrows, round face, short black hair, red t-shirt, yellow shorts). Model: Sana, as the GPU tool, on a spot H100 Job. The judge gets my own brief (one boy with these features, flat 2D comic style; no text or letters, signatures, logos, second person or photo-realism).

### The judge on assets I labelled myself

I labelled 12 images myself (10 from Homework 1 and 2 images that are not my character). **The judge matched my labels on 7 of 12.**

- Right on: both off-character images, `asset-05` (it found garbled text on the wheel hub and in a corner) and `asset-06`, `07`, `09`, `10`.
- **Missed (false acceptance): `asset-08`.** I labelled it RETRY because the drawing quality is poor: the foot on the right is a smooth rounded stump with no toes, the legs look short, and the nose is drawn as an odd ring. The judge said PASS: its brief checks only what it lists (one boy, thick eyebrows, clothes, flat comic style, no text or logos), and says nothing about anatomy or drawing quality. A fix would be to add "natural hands and feet" to the "Must show" line.
- **Disagreed (false rejections): `asset-01` to `asset-04`.** The judge's reasons: thin eyebrows (01); a framed picture on the wall read as a "second person" (02); an "S" shield emblem on the t-shirt, a logo with a letter (03); a skin-coloured shape behind the paper read as a second face (04). After reading them I think the judge was right about `asset-03`, which I overlooked, so some of my labels were too lenient. The 7 of 12 uses my original labels.

### Generating 5 assets with at most 2 retries each

The loop generates, asks the judge, and on RETRY adds the judge's fix to the prompt and generates again. This is a plain Python loop (generate, judge, retry) with an LLM judge, not an LLM agent choosing its own tools.

| Result | Value |
|---|---|
| Assets asked for | 5 |
| Generations (all tries) | 9 |
| Accepted by the judge | 3 (ice cream, bicycle, block tower) |
| Asset pass rate | 3 / 5 = 60% |
| Generation pass rate | 3 / 9 = 33% |
| Jobs run | 5 (one failed with a CUDA error), 1071 s in total |
| Total Job cost | $0.616 at $2.07/h |
| **Cost per accepted asset** | **$0.205** (about $0.16 without the failed Job) |

The rain puddle and the birthday candles failed all 3 tries: Sana kept drawing garbled pseudo-text or signature-like marks in the corners, and the judge caught it each time. The judge's fix, added to the prompt, did not remove it. Each retry round ran as a 1 or 2 image Job, and every Job pays about 140 s of startup before the first image, so retrying in small batches cost far more per image than the $0.03 in Q3.

## Notes

- One Job failed with a CUDA error ("illegal memory access") on the GPU; I ran again and it worked. Its cost is included above.
- No Endpoint or Job was left running at the end of the session.
- To run the notebooks you need `NEBIUS_API_KEY` (Token Factory) and `BUCKET` (an Object Storage bucket) in a `.env` next to them.
