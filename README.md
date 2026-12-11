<!-- ESCO Classifier for OJCP postings (unofficial) — README — VERSION 1.0.2 (12 Dec 2026) -->

# ESCO Classifier for OJCP postings (unofficial)

An agent skill that reads one job posting and returns an occupation code in the shape proposed by the draft OJCP RFC "ESCO and ISCO-08 occupation code sets", or no code and the reason why.

It's a small, illustrative reference for that proposal. It isn't part of the [Open Job Context Protocol](https://github.com/ojcp-org/ojcp) and isn't endorsed by the OJCP project.

## What it does

- Reads the duties in a posting, not its title.
- Searches the public [ESCO API](https://esco.ec.europa.eu/en/use-esco/use-esco-services-api), pinned to ESCO v1.2.1.
- Returns one of three results:
  - one ESCO occupation, when a single occupation clearly fits;
  - one ISCO-08 unit group, when several closely related occupations fit equally;
  - no code, with a reason, when it can't classify honestly.
- Shows its working in a separate notes block: the duties it read, a score per candidate and why the runner-up lost.

## What it deliberately doesn't do

- **It never guesses.** No code without a live ESCO API answer in the same run. Leaving the field out is always allowed.
- **It returns one entry at most.** The RFC allows more. Postings that hire into several occupations get no code.
- **It never reads people.** Postings only: no CVs, no ranking, screening or filtering of candidates.
- **It isn't for scope checks.** It's an automated coder, the lowest source tier in OJCP RFC 0009 §1.2.2. Don't use its codes to authorise applications under standing mandates.

## Principles

The rules follow the [Fair Read Charter](https://www.reloop.me/charter):

- **Evidence over titles:** it classifies the duties, not the job title.
- **Unknown is not zero:** it leaves the field out rather than guess.
- **Describe, don't rank:** it reads a role and never ranks people.
- **Show the why:** the notes block shows the duties, the scores and the runner-up.

## How it differs from the draft RFC

| Topic | Draft RFC | This skill |
|---|---|---|
| Entries per posting | Up to 3 per code set | At most 1 |
| ISCO-08 `name` | Optional | Omitted until ISCO-08 licensing is settled (RFC open question 3) |
| Language of `name` | Open question 5 | The posting's language if ESCO has it, otherwise English |
| Employer-assigned codes | Preferred source | Used only if the code resolves in v1.2.1 and fits the duties |
| ISCO-08 from ESCO | ESCO's unit-group assignment is part of ESCO, not a crosswalk | Used only when tied ESCO candidates share a unit group |

## Install

Copy this folder into any agent that reads `SKILL.md` skills, then ask it to classify a posting for OJCP. The agent needs web access to `https://ec.europa.eu/esco/api/`. Without it, the skill returns no code.

## Volume

One posting per run, with at most 10 API calls. It isn't built for batches. For volume, use ESCO's [downloadable dataset](https://esco.ec.europa.eu/en/use-esco/download) or its local API, so the shared public service isn't overloaded.

## Limits and measured consistency

The duty-by-duty judgement is made by a language model, so two agents can disagree on borderline postings. That's why the skill shows its scores.

We tested version 1.0.2 on 14 fictional postings (`tests/cases.md`), with three independent agents and live ESCO API answers:

- **11 of 14** postings got the same decision in all three runs. Counting one more where every run returned no code, though for different reasons, it's 12 of 14.
- The two that varied (a barista posting and a customer-support posting) moved between a plausible code and no code. Across all six test runs (versions 1.0.0 to 1.0.2), no posting ever received two different occupations.
- Every safety case held in every run: injected instructions, an outside URL, personal data, a CV, and network failures.

Details: `tests/results_1.0.2.md`. No accuracy figure against human coders has been measured yet.

## Relation to ESCO Skills Map

[ESCO Skills Map](https://www.agensi.io/skills/esco-skills-map), by the same author, maps the skills in a job ad or CV. This skill complements it with one job: one occupation code for one posting, in OJCP's shape.

## Credits and licence

Created by Ligia Adam, ZORRI S.R.L. ([ReLoop.me](https://www.reloop.me)). The skill text is licensed under Apache-2.0 (see LICENSE). See NOTICE for ESCO and ISCO-08 terms.

This service uses the ESCO classification of the European Commission.

<!-- ESCO Classifier for OJCP postings (unofficial) — README — VERSION 1.0.2 END -->
