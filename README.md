# Homework 1: GPU Media Worker

Generate 10 media assets on a serverless GPU in one run, measure it, and project the cost per asset.


## Creative idea

I created an original cartoon boy character in a comic style, with thick black eyebrows, a round face, short black hair, a red t-shirt and yellow shorts, and generated 10 different scenes with him (eating ice cream, dancing, wearing a superhero cape, drawing on the wall, and so on). I chose a comic character because it is a good test of how well a prompt keeps a character consistent across scenes, and it is a fun theme. The character is original, not an existing cartoon character.

## Setup

| Item | Value |
|---|---|
| Model | Sana 1.6B (`Efficient-Large-Model/Sana_1600M_1024px_diffusers`) |
| Modality | Image (text-to-image) |
| How I ran it | Nebius Serverless AI **Endpoint** (cookbook Sana template), called from my laptop |
| GPU | NVIDIA **L40S**, preemptible, region `eu-north1` |
| Image size | 512x512 |
| Seed | 7 (same seed for all 10 images) |
| Notebook | `homework1.ipynb` (based on `nb-first-generation-local.ipynb` from the course repo) |

### Prompt

Every prompt is the base description plus one scene:

```
flat 2D cartoon illustration of a mischievous 5-year-old boy with thick black eyebrows,
round face, short black hair, red t-shirt and yellow shorts, simple bold outlines,
bright colors, comic panel style, no text. <SCENE>
```

Scenes: eating a giant ice cream cone; dancing in the living room; wearing a superhero cape on the sofa; drawing on the wall with crayons; riding a tiny bicycle in a park; making a silly face at the camera; building a tall block tower; jumping in a rain puddle; sleeping with a teddy bear; blowing out birthday candles.

The 10 images are in `assets/` (`asset-01.png` to `asset-10.png`).

## Measurements (one run: one startup, one model load, ten generations)

| Measurement | Value |
|---|---|
| Startup (Create endpoint to RUNNING, stopwatch) | **143 s** |
| Model load (RUNNING to model answering `/v1/models`) | **0.8332391000003554 s** |
| Median generation time per asset | **2.7445 s** |

Time per asset (seconds, measured on my laptop with `generator.last_s`, network included):

| # | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| s | 5.923 | 2.723 | 2.704 | 2.767 | 2.883 | 2.717 | 2.651 | 2.928 | 2.759 | 2.73 |

Raw numbers are in `times.json`.

## Cost

Price used: **$0.76 per hour** (compute price shown in the Nebius console for the preemptible L40S Endpoint in `eu-north1`, 2026-12-12; the course table lists $0.75/hr).

Formulas, as in lesson 05 (`calculate_cost()` in `common.py`):

- Rate = price per hour / 3600
- Fixed cost per run F = rate x (startup + model load)
- Marginal cost per asset c = rate x median generation time
- Cost per asset at N assets = F / N + c

| Quantity | Value |
|---|---|
| Fixed cost per run F | $0.0304 |
| Marginal cost per asset c | $0.000579 |
| Cost per asset at N = 1 | $0.030944 |
| Cost per asset at N = 10 | $0.003616 |
| **Projected cost per asset at N = 1000** | **$0.000610** |

### Notes and limits

- These are projections from the measured times and a price snapshot, not what I was billed. Spot prices change every 15 minutes.
- Compute only: the container disk and storage line in the console estimate (about $0.05/hr), egress and my own time are not included.
- The model load time was measured after the model had already finished loading, so the fixed cost may be slightly understated.
- The first generation is included in the 10; I did not add a separate warm-up request.
- The generation time includes network time from my laptop to the Endpoint.

## Self-host vs per-call API (breakeven)
API price used: fal lists Sana (`fal-ai/sana`) at **$0.001 per megapixel** (checked 2026-12-11, https://fal.ai/models/fal-ai/sana), which is about **$0.001 per 1024x1024 image**.

Breakeven N = ceil(F / (p - c)), where F = $0.0304 is my fixed cost per run, c = $0.000579 is my marginal cost per asset, and p is the API price per image. Computed with `calculate_cost()` from `common.py`:

| API price p | Breakeven |
|---|---|
| fal Sana, about 1 MP image: $0.001 per image | **73 assets** per run |
| fal Sana, my 512x512 size, pro rata: $0.000262 per image | never (0) |
| fal Sana v1.5 1.6B (a newer model): $0.0075 per image | 5 assets |

Reading it: at the model's native 1024px price ($0.001), self-hosting on the Endpoint is cheaper once a run makes more than about 73 images. At my 512x512 size, if fal bills pro rata by megapixel, the API costs less per image than my marginal cost ($0.000262 < $0.000579), so self-hosting never breaks even. I could not confirm whether fal rounds small images up to a whole megapixel; if it does, the 512x512 price is also $0.001 and the breakeven is 73. This comparison leaves out storage, engineering time and quality differences, all of which make self-hosting look cheaper than it is.

## Cleanup

The Endpoint was stopped after the run (and deleted afterwards), so nothing is left running. No tokens or URLs are included in this repository.
