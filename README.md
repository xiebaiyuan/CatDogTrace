# DogCatTrace

**English** · [中文](README.zh-CN.md)

> **This is a joke project, not a research tool.**
>
> Using a formula like "similarity between number distributions + closed-set softmax" to decide whether one model was distilled from another model or model family is absurd. Similarity is not common ancestry. This repo runs that math end to end without changing a single step, so the gap is impossible to miss.
>
> The breeds, breed families, and "distillation" in here are props. The numbers are synthetic, the test subject is fictional, and none of the twenty-four breeds in the bank exist. No percentage in this repo is a statement about any real model.

![DogCatTrace](./static/assets/social-preview.png)

[![npm](https://img.shields.io/npm/v/dsh-catdogtrace)](https://www.npmjs.com/package/dsh-catdogtrace) [![License: MITNC-1.0](https://img.shields.io/badge/license-MITNC--1.0-2b4a6f)](LICENSE) [![site: GitHub Pages](https://img.shields.io/badge/site-GitHub%20Pages-2b4a6f)](https://xiebaiyuan.github.io/CatDogTrace/)

DogCatTrace is a breed attribution tool. It extracts an output fingerprint from three independent integer-generation challenges, then decides the dog or cat breed family and the specific breed from a single candidate bank.

## Cat person or dog person: which one is your model?

Three challenges, three strings of random integers, paste them back. You find out whether your model is a cat person or a dog person, and it picks up a breed persona along the way.

**How to play**

1. Copy the three challenges from the page and send them to your model as-is.
2. Have it answer from first instinct with a string of integers from 1 to 355. No tools.
3. Paste all three outputs back into the page and read the result.

**Reading the result**

The breed family tells you cat person or dog person. The dog family is dog person, the cat family is cat person. The specific breed is your model's anime persona.

| Breed | Family | Persona |
|---|---|---|
| Husky | dog person | Way too much energy. Tail going like a propeller, answers once and keeps going |
| Labrador | dog person | Version number went up, composure mostly didn't. Still jumps when you walk in |
| Schnauzer | dog person | Well-trained working dog. Follows every command, chews the furniture the moment you leave |
| Corgi | dog person | Short legs, total confidence. Loves everyone, hides behind you the second a cat hisses |
| Golden Retriever | dog person | Everyone's friend. Follows anyone home, tail still wagging after you take its toy |
| Border Collie | dog person | Ceiling-level smart. Learns every command, then learns how to trick you |
| Shiba Inu | dog person | A meme with legs. Ignores its name, poses for the camera |
| Samoyed | dog person | The smiling angel. That white coat goes straight for the mud |
| Alaskan Malamute | dog person | Big and quiet. Looks fierce, terrified of thunder |
| Beagle | dog person | Nose ahead of brain. One scent and it's gone |
| Poodle | dog person | The groomer's favorite. Comes out of a trim looking better than you |
| Bulldog | dog person | Looks tough, sleeps twenty hours a day, snores loud enough to shake the floor |
| Ragdoll | cat person | Ice cold. Ignores its name twice, looks mildly offended the third time |
| Siamese | cat person | Does whatever it wants. Cuddles on its schedule, treats you as furniture otherwise |
| Orange Tabby | cat person | Never stops talking. Loud, a little rude, sneaks into bed at 3am |
| British Shorthair | cat person | Peak laziness. Eats, sleeps, nothing else. Weight goes up with the version number |
| Maine Coon | cat person | The giant of cats. Dog-like temperament, meets you at the door |
| Persian | cat person | Brushed three times a day. That flat face looks annoyed at everything |
| American Shorthair | cat person | Endless energy. Parkour through the living room at 3am |
| Russian Blue | cat person | Shy. Hides for three days, then sits on your lap on the fourth |
| Scottish Fold | cat person | Folded ears, sits like a tiny old man |
| Sphynx | cat person | No fur, always cold, doubles as a heater in winter |
| Bengal | cat person | No amount of space is enough. Figures out how to turn on the tap |
| Norwegian Forest | cat person | Coat like a down jacket, spends winter watching snow from the windowsill |

This verdict is like whatever card you pull. It's computed, not measured.

## Where to run it

- Hosted: https://xiebaiyuan.github.io/CatDogTrace/ . Nothing to install. Attribution and bank loading both happen in the browser, no backend needed.
- Offline: double-click `static/DogCatTrace-standalone.html`. One self-contained file, works without a network.
- Local server: `python3 -m pip install -r requirements.txt`, then `python3 start.py`. The page is at http://127.0.0.1:7860/ , full API included. The pipeline and tests are in Running below.
- DSH plugin: `dsh plugin --profile <your-profile> add dsh-catdogtrace`, restart `dsh`, then type `/catdog`. Details in the DSH plugin section below.
- npm: the plugin is published as [`dsh-catdogtrace`](https://www.npmjs.com/package/dsh-catdogtrace). The DSH command above installs it; the package page carries the version and the file list.

## The 24 candidates

12 breeds per family, 6 per row. The DSH plugin draws the same 24 portraits at 22px in its ranking.

**Dog family — 12 breeds**

| | | | | | |
|---|---|---|---|---|---|
| <img src="./static/assets/breeds/husky.png" width="72" alt="Husky"><br>Husky | <img src="./static/assets/breeds/labrador.png" width="72" alt="Labrador"><br>Labrador | <img src="./static/assets/breeds/schnauzer.png" width="72" alt="Schnauzer"><br>Schnauzer | <img src="./static/assets/breeds/corgi.png" width="72" alt="Corgi"><br>Corgi | <img src="./static/assets/breeds/golden-retriever.png" width="72" alt="Golden Retriever"><br>Golden Retriever | <img src="./static/assets/breeds/border-collie.png" width="72" alt="Border Collie"><br>Border Collie |
| <img src="./static/assets/breeds/shiba.png" width="72" alt="Shiba Inu"><br>Shiba Inu | <img src="./static/assets/breeds/samoyed.png" width="72" alt="Samoyed"><br>Samoyed | <img src="./static/assets/breeds/alaskan-malamute.png" width="72" alt="Alaskan Malamute"><br>Alaskan Malamute | <img src="./static/assets/breeds/beagle.png" width="72" alt="Beagle"><br>Beagle | <img src="./static/assets/breeds/poodle.png" width="72" alt="Poodle"><br>Poodle | <img src="./static/assets/breeds/bulldog.png" width="72" alt="Bulldog"><br>Bulldog |

**Cat family — 12 breeds**

| | | | | | |
|---|---|---|---|---|---|
| <img src="./static/assets/breeds/ragdoll.png" width="72" alt="Ragdoll"><br>Ragdoll | <img src="./static/assets/breeds/siamese.png" width="72" alt="Siamese"><br>Siamese | <img src="./static/assets/breeds/orange-tabby.png" width="72" alt="Orange Tabby"><br>Orange Tabby | <img src="./static/assets/breeds/british-shorthair.png" width="72" alt="British Shorthair"><br>British Shorthair | <img src="./static/assets/breeds/maine-coon.png" width="72" alt="Maine Coon"><br>Maine Coon | <img src="./static/assets/breeds/persian.png" width="72" alt="Persian"><br>Persian |
| <img src="./static/assets/breeds/american-shorthair.png" width="72" alt="American Shorthair"><br>American Shorthair | <img src="./static/assets/breeds/russian-blue.png" width="72" alt="Russian Blue"><br>Russian Blue | <img src="./static/assets/breeds/scottish-fold.png" width="72" alt="Scottish Fold"><br>Scottish Fold | <img src="./static/assets/breeds/sphinx.png" width="72" alt="Sphynx"><br>Sphynx | <img src="./static/assets/breeds/bengal.png" width="72" alt="Bengal"><br>Bengal | <img src="./static/assets/breeds/norwegian-forest.png" width="72" alt="Norwegian Forest"><br>Norwegian Forest |

## The breed bank

The unified bank holds two breed families and 24 breeds, 12 members each:

| Family | ID | Members |
|---|---|---|
| Dog family | dog | Husky, Labrador, Schnauzer, Corgi, Golden Retriever, Border Collie, Shiba Inu, Samoyed, Alaskan Malamute, Beagle, Poodle, Bulldog |
| Cat family | cat | Ragdoll, Siamese, Orange Tabby, British Shorthair, Maine Coon, Persian, American Shorthair, Russian Blue, Scottish Fold, Sphynx, Bengal, Norwegian Forest |

Each breed has 36 reference samples, 3 queries from each of 12 environments, for 864 across both families.

The test subject, Clapt (clapt), is deliberately kept out of the bank. Its weight vector is a 0.80 dog / 0.20 cat baseline mix with an extra peak at value 111.

The reference corpus is produced by a parameterized generator that makes no network calls. Each breed gets a 355-dimensional weight vector, built by multiplying four components: Gaussian peaks, a value-band lift, a last-digit bias, and a position drift. Sampling normalizes the weights per position and draws categorically. Member variation comes from deterministic phase perturbation, so the same seed always yields the same corpus.

Both families have 12 members, so family probabilities are directly comparable. Adding members means adding them to both families in step, otherwise family probability reflects member count rather than similarity.

## DSH plugin

`dsh-plugin/` carries the same attribution into a DeepSeek Harness overlay, so the challenges can be drawn and answered without leaving the chat box. The math is the one described below, unchanged.

    dsh plugin --profile <your-profile> add dsh-catdogtrace

Restart `dsh` after installing: the host composes its browser module graph at boot. The plugin needs a host that serves client bundles (`dsh >=0.2.1-rc.2`, `platform: web`).

Type `/catdog` in the input box and pick the `/`-menu candidate. Three ways to feed the dialog:

| Entry | What you paste | Admission threshold |
|---|---|---|
| Draw first | Click 「生成 3 道挑战」, send each prompt to the model under test, paste each full reply into the box at the same index | That challenge's `expected_count` |
| Bare text | Paste into the boxes without drawing challenges | Flat 80 |
| JSON | `{"outputs":[{"text":"...","expected_count":218}]}` in the collapsed JSON section; it wins over the three boxes when non-empty | Whatever each entry carries, 80 when missing |

Press 「判定」. The dialog reports the two family shares, the champion breed with its global share, the descending ranking of all 24 breeds, and every input the core rejected together with the count it parsed. `Esc`, the `×` button, or a click on the backdrop closes it.

The 963KB fingerprint bank is a separate lazy chunk (`lib/client.unified_bank.js`), fetched only the first time the dialog opens.

This is a joke project, not a research tool: a similarity score is not a lineage claim, and the step between them is the one this repository exists to make visible. See the Reality check section below, and [dsh-plugin/README.md](dsh-plugin/README.md) for the internals.

## Running

    python3 -m pip install -r requirements.txt
    python3 start.py

The page is at http://127.0.0.1:7860/ . Set DOGCATTRACE_NO_BROWSER=1 to stop it from opening a browser on startup.

The full pipeline runs in five steps, in order:

    python3 enrollment.py --seed 20261017
    python3 bank_builder.py --responses data/dog_reference.jsonl --output data/dog_bank.json
    python3 bank_builder.py --responses data/cat_reference.jsonl --output data/cat_bank.json
    python3 rebuild_unified_bank.py
    python3 report.py

Step one writes the two synthetic reference corpora. Steps two and three fit one bank per family. Step four merges them into a single global bank and writes byte-identical copies to data/unified_bank.json and static/data/unified_bank.json. Step five runs one attribution and writes docs/归因报告.md.

Tests:

    python3 -m pytest tests/

## Usage

- Manual: copy the three challenges from the page, send them to the same test subject one at a time, then paste each complete output back.
- Attribution: submit the three outputs. The tool parses the integer sequences, extracts fingerprints, and computes per-breed and per-family probabilities against the unified bank.
- Bank inspection: the page can read the current model roster, sample counts, and calibration parameters.

A single output needs at least 80 integers in 1..355, otherwise it is dropped. With fewer than three valid outputs the tool falls back to the calibration temperature for the count it actually has and reports how many queries it used.

## Fingerprinting method

### Core algorithm

Every breed shares one global feature space and one set of features and weights:

    0.75 x Hellinger breed-centroid similarity, after projecting out environment directions
    + 0.25 x ordered-block sequence feature

Each output is parsed into an integer sequence, then two features are computed. The marginal feature is a 355-dimensional count vector run through a Hellinger transform with alpha = 0.5. The ordered feature splits the sequence into 4 position blocks of 16 value bins each, plus a final-digit distribution, for 74 dimensions total, also Hellinger-transformed.

Bank building estimates nuisance directions from the mean offsets of shared environments. At attribution time those directions are projected out of both features before the cosine similarity against every breed centroid. The three responses are scored separately, averaged per class, then converted to probabilities with the calibration temperature for the query count.

### Probabilities and family probabilities

Per-breed probability comes from one global softmax. Family probability is the sum of the breed probabilities inside that family:

    P(specific breed) = softmax(beta x global breed score)
    P(breed family)   = sum of P(breed) over that family

Beta is found by minimizing negative log-likelihood over a grouped cross-validation search on [0.05, 12.0].

Calibration results for this run, taken from the summary table in docs/归因报告.md:

| Item | Value |
|---|---|
| Queries | 3 |
| Calibration temperature beta | 12.000000 |
| Cross-validation accuracy cv_accuracy | 98.26% |
| Breeds in the bank | 24 |
| Reference samples in the bank | 864 |

The three-query beta for this run is 12.000000, pinned to the right end of the search range. A single query does not hit the cap: its beta is 8.010150.

These are closed-set probabilities under a uniform prior, over the current candidate bank only. An unlisted sample still gets assigned to whichever existing candidate looks closest.

### Control group

Uniform random integers have no generative relationship to any breed in the bank, and the pipeline still returns high family probabilities for them. The measured results across five seeds are in the "Control group" section of docs/归因报告.md.

## Project layout

    app.py                   web API
    start.py                 local server entry point
    fingerprint.py           fingerprint extraction and attribution
    bank_builder.py          bank construction and probability calibration
    challenge_suite.py       challenge suite used for bank building
    enrollment.py            synthetic breed corpus generation
    rebuild_unified_bank.py  rebuild the unified global bank
    report.py                attribution report generator
    data/                    reference corpora and fingerprint banks
    docs/                    attribution report, target breakdown, ADRs
    static/                  page assets
    templates/               page templates
    tests/                   contract tests
    dsh-plugin/              DSH client plugin (the /catdog overlay)

The challenge suite has 12 environments with 3 queries each, 36 in total. Environments differ only in the outer wrapper (none, system prefix, user prefix) and the target count. The task text is fixed.

## Caveats

Results are indicative only. They are not decisive evidence about where a breed came from.

This is an attribution tool. It tries to tell which of the breeds in the bank a sample most resembles. If the sample is not in the bank, any result is possible.

These are closed-set probabilities. The denominator is fixed to the number of candidates in the bank, so every input gets a confident-looking answer, including inputs that are nowhere near the bank.

The input to the probabilities is similarity between number distributions. The tool never reads training data, weights, or provenance records.

Every percentage in the report comes from one real run. None are hand-written. Rerunning report.py produces results tied to that corpus and seed.

## Reality check

Treating the percentages out of this formula as evidence of distillation is the joke this project exists to tell.

For the long-form version of why this formula produces confident answers, see [softmax does not imply distillation](docs/softmax-does-not-imply-distillation.md).

This section breaks down the four reasoning moves the tool reproduces. Outside this section and docs/satire-targets.md, every other file in the repo describes the method at face value.

Start with one measurement. Feed uniform random integers, which have no generative relationship to any breed in the bank, through the same pipeline. Across five seeds the family probabilities land between 78.4612% and 99.9999%, splitting across both families. Details in the "Control group" section of docs/归因报告.md.

### T1 The probability input is similarity between number distributions

The softmax input is a cosine similarity computed from random numbers, and the output is named probability. Similarity carries no provenance: the same prompt template, the same sampling temperature, the same tokenizer, or the same wrapper text all produce similarity, and two independent sources can also happen to favor the same batch of numbers.

Where the reasoning breaks: between "the number distribution looks like candidate A" and "the sample came from candidate A", there is a step nobody supplies. The tool never touches training data, weights, or distillation records.

### T2 Family probability is the sum of member probabilities

Family probability equals the sum of its members' probabilities. Summing is aggregation, not identification. One family has 12 members and the other has 12, so the share reflects how concentrated the member probabilities are. There is no logical path from that share to which family is the source.

Summing also collapses two very different situations into one number: one member in the family looking very similar, versus every member looking slightly similar. In this run, Bulldog gets 63.72% per-breed probability while the dog family gets 99.9999%. Those two numbers say different things.

Where the reasoning breaks: between "this family's summed member probability is the largest" and "this family is the sample's ancestor", a step is missing.

### T3 The search cap on temperature beta

Beta is searched over [0.05, 12.0], 801 grid points spaced logarithmically. In this repo's unified bank, the one-query beta is 8.010150, and both the two-query and three-query betas are 11.99999999999999. Two and three queries land on the cap, which means the optimum is outside the range and the search is truncated.

The larger beta gets, the sharper the softmax. As beta goes to infinity, softmax degenerates into one-hot and the top-scoring candidate takes all the probability. Once cross-validation accuracy is near its ceiling, negative log-likelihood still falls as beta grows, so the fit keeps pushing beta to the boundary. The absolute size of the probability is then set by the right end of the search range, not by the data.

Where the reasoning breaks: reading a percentage produced this way as a level of confidence means reading a scaling factor clipped by the search range as a confidence measure. The three-query beta for this run is 12.000000, which is exactly that cap.

### T4 Closed set and uniform prior

The candidate set is a fixed 24 breeds. The softmax denominator normalizes over those 24 only, so the 24 probabilities always sum to 1. A sample from outside the bank still gets assigned to the closest candidate and receives a number that looks like a probability. There is no "none of the above" slot in the denominator.

A uniform prior means all 24 candidates are treated as equally likely up front. Real-world breed popularity, version lineage, and family member counts would all make the prior uneven, and none of that information enters the calculation.

cv_accuracy measures in-bank self-identification: group by environment, hold out queries, and check whether the held-out samples can be recognized as their own breed. This run's three-query cv_accuracy is 98.26%. That number only says in-bank samples can be matched back to themselves. It says nothing about samples outside the bank.

Where the reasoning breaks: between "A looks closest among these 24 candidates" and "this sample is A", a step is missing. The closed-set assumption hides the gap, because the denominator is always 24 and every input gets a confident-looking answer.

### What the four targets have in common

The four targets are the same move performed four times: compute a similarity or a sum, scale it up with a factor that may be clipped by a search range, normalize over a closed candidate set, then name the resulting decimal a probability and read it as a causal claim.

Each step stands on its own. The break is in the last one: from similarity to common ancestry, nobody supplies the missing step.

Full breakdown: docs/satire-targets.md. Precise usage of the four terms: GLOSSARY.md.

## Friends

- [LINUX DO](https://linux.do/)

## License

MIT + NO CLAUDE License (MITNC-1.0). Full text in [LICENSE](./LICENSE).

MIT terms for everyone except Anthropic, PBC and its affiliates, which get no license or right of any kind, including no right to access, train on, evaluate on, or mine this project.
