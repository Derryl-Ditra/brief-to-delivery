# Brief to Delivery: checklists and templates

Companion reference for the brief-to-delivery skill.

## Decision-question format

Ask only what the brief leaves unresolved. Skip anything the brief or a recorded answer already settles. One question per batch item:

```
Decision N: [short name]
Options:
A. [option]: [one-line tradeoff]
B. [option]: [one-line tradeoff]
C. [option]: [one-line tradeoff] (optional)
Recommendation: [letter] because [one sentence].
```

After answers, recap every question and chosen answer into a decisions file before building. That file is the record to check when wording in a deliverable is attributed to the decision-maker.

## Pre-delivery QC checklist

Run on the final saved artifact, in this order. Record what was inspected.

1. Freshness: the artifact checked is the one that will be delivered (final saved file, or live deployed bytes if published).
2. Source check: every figure and named fact traces to a source, or carries a visible TBD / UNVERIFIED tag. A consequential unknown still blocks external delivery (Phase 1, rule 4).
3. Enumeration: every visible string, slide, or screen listed and read. No spot-checking.
4. Visual check: rendered and inspected at every target size (for screens: 320, 390, 768 and 1440 CSS pixels unless the brief names others). Look for overflow, overlap, clipping, orphaned text.
5. Mechanical pass: page or slide numbers unique and sequential, headers and footers not duplicated, no duplicated or repeated slides or sections, cross-references and links still correct after any renumbering.
6. Editorial pass: no internal notes, draft commentary, placeholder tone, or process narration. Honest labels stay; commentary goes.
7. Content-rules pass: the deliverable leads with the decision (the choice, the argument, why it fits the brief, then the plan); it does not recap the brief to its author; each slide, screen, or section has one clear goal.
8. Voice pass: anything written as the decision-maker's view, doubt, or position matches their recorded words.
9. Scope pass: nothing in the deliverable that was not asked for; every explicit ask in the brief is covered. Check every obligation, exclusion, timing anchor and approval-status word against its source or recorded approval. A labeled assumption is not an approved term.
10. Design evidence: for visual builds, apply reference/design-bar.md and record the idea, inspected reference URLs or blocked loads, supplied teardowns, per-criterion scores and first-screen/full-page renders. Separate self-check from independent review. Check contrast, collisions, density and full-page pacing, not only overflow.
11. Functional proof: when a clickable journey is required, record the actual primary journey, success/applicable error response, keyboard and narrow-screen results. Static controls are not proof. Check every requested file, including a brand note if the brief asks for one.
12. Report: state exactly what was inspected and what was not.

## Build and deploy failures

When a build or deploy fails during the workflow:

1. Read the failing run's own output before any re-run and record the failing step in the QC record.
2. Classify the failure: pipeline-caused (runner, cache, credentials, flaky service) or candidate-caused (the deliverable). Fix the class you actually have.
3. A rerun that passes without a diagnosed cause stays unverified; say so.
4. A proposed fix goes through the same review as the candidate itself.

Tooling note (November 2026): agents that automate this loop exist, for example OpenSRE, a self-hosted CLI that reads a failed CI run and proposes a fix, currently in public alpha. Treat any such tool's output as a proposed candidate, not a verified fix, and expect real setup work. This package does not bundle or require one.

## Scope boundary example

Source: four drafts in two weeks, one revision per draft. Supported: four drafts, two-week delivery, one revision each. Unsupported: feedback must be consolidated; work proceeds one draft at a time; the window begins at kickoff; these conditions are approved. Put any needed new term in a separate proposal for approval, not the client-facing draft.

## Candidate QC record

Fill this before claiming SELF-CHECKED or CHECKED. A blank template is not evidence.

```text
Brief and approved decisions (same original brief supplied to reviewers):
Agreed time budget, exclusions, static/clickable scope and primary action:
Actual elapsed time, build passes and completed journeys:
Skill version or commit:
Saved candidate checksum or revision:
Status: DRAFT / SELF-CHECKED / CHECKED / RELEASED
Required capabilities and unavailable checks:
Requirement | Observable pass condition | Actual evidence | PASS / FAIL / NOT RUN / N/A
Target sizes, interactions and applicable states inspected:
Timing: FCP, defined readiness milestone, browser, viewport, cache,
network and CPU settings, samples and range; or NOT RUN with reason:
Functional journey, success/applicable error response, keyboard and narrow-screen result:
Design idea, inspected references, blocked loads and supplied teardown sources:
Self-score with candidate-matched first-screen/full-page phone and desktop renders:
Independent reviewer identity/count, rubric, findings, fixes and corrected candidate recheck:
Requested deliverables, including brief-requested brand note, present:
Open failures and limits:
Release authority, destination and audience:
Delivered version inspection, if authorized and released:
```

N/A needs a scope reason. Missing a required check the builder can run keeps status DRAFT. Self review is not independent critique: without an independent reviewer the highest status is SELF-CHECKED. An edit reopens affected checks. RELEASED records delivery, not a blanket quality certificate.

## Cost hygiene for long runs

Source: a published field report of one non-developer's week in a multi-thread agent project (claude-code issue 112846, November 2026). 69 threads used about 2.0 billion tokens in 7 days; about 96 percent of that was history re-read on every step and checking cost more than writing. The analysis was co-written with the model and several figures are marked as estimates in the issue itself: one user's week, not a benchmark. Rules this workflow keeps from it:

1. One task, one owner, source to done. Roles handing drafts to each other was the expensive pattern; a single thread holding the whole picture finished more per token.
2. Keep state in files, not in the thread. The checkpoint, decisions file and QC record already do this; a thread that carries its own history pays for that history again on every step.
3. A fresh thread moves cost, it does not remove it. When work must continue in a new thread, resume from the checkpoint and decisions file instead of replaying history.
4. State the budget up front. Where the host exposes token or session usage, record it next to elapsed time in the trial scope contract, so the agent can economize before the limit instead of after.

## Lessons-file template

```
# [Project]: mistakes and lessons for future sessions

Written [date]. Each item is a mistake made in this project and the rule that prevents it next time. Read before starting similar work.

## [Category, for example: Scope and numbers]
1. **[What happened.]** [One or two sentences.] Rule: [the rule].
```

Group by category (claims about the decision-maker, scope and numbers, quality checks, process, writing and files). Keep each item to one mistake and one rule.

