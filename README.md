# BountyEscrowJudge

BountyEscrowJudge is a standalone GenLayer Intelligent Contract that runs an open bounty marketplace and judges deliverables against a structured rubric. Anyone can post a bounty with acceptance criteria. Hunters submit a live URL (a GitHub pull request, a repository, a blog post, a demo page). When someone asks for a judgement, every validator fetches that URL, scores each rubric criterion with an LLM, and the contract itself turns those scores into a verdict using fixed on chain rules.

The contract is meant to be reused as a primitive. Other builders can drop it into a grants program, a hackathon, a freelance marketplace, or a DAO contribution tracker, and change the rubric format or the scoring thresholds without touching the consensus logic.

Note on the name: this version records the reward as a text label (`reward_label`) and decides who won. It does not hold or transfer GEN. Native token escrow is listed in the Phase 3 roadmap.

## Live deployment

The contract is deployed on GenLayer Studionet (chain ID 61999, RPC `https://studio.genlayer.com/api`).

* Network: Studionet
* Contract address: `0xf31Da0a105283480ac83a003EFc39b0b320Ba937`
* Deploy transaction: `0xad30cd7d8ef93dc0cbfc3a2d4c6b65010ef439d787528839c9fa745c3daafadd`
* Deployer: `0xca1d42e4Cdc1612BF2AF799BBdFE6Fa5E7875A44`
* Explorer: https://explorer-studio.genlayer.com/address/0xf31Da0a105283480ac83a003EFc39b0b320Ba937

This deployment includes the duplicate URL fix that also checks appeal URLs. On Studionet, hunter A submitted `https://example.com`, the judgement was REJECTED, and the appeal at `https://example.org` ended FINAL_REJECTED while the bounty stayed OPEN. A second hunter then tried `https://example.org`, the letter case and trailing slash variant `https://EXAMPLE.org/`, and the original `https://example.com`. All three calls reverted with `deliverable_url already used by a submission or appeal on this bounty`. The second hunter could still submit a fresh URL. The second hunter also could not appeal with either of those claimed URLs. The same appeal URL was accepted on a different bounty.

## Why this is more than "AI decides X"

* The rubric is structured. A creator can give each criterion an id, a weight, and a `mandatory` flag, plus a passing score, a per criterion pass score, and a revision floor.
* The LLM only returns a score from 0 to 100 for each criterion. It never returns the verdict.
* The verdict is computed deterministically on chain from the weighted score, the per criterion pass flags, and the mandatory flags.
* Access control, lifecycle rules, duplicate guards, and appeal limits are all deterministic checks that run before any web or LLM call.
* Validators independently fetch the page again and score it again. They compare the derived verdict and the derived per criterion pass/fail flags, not the raw text.

## Lifecycle

Bounty states:

* create_bounty creates a bounty in OPEN.
* submit_deliverable adds a PENDING submission while the bounty is OPEN.
* judge_submission or appeal_submission that ends in APPROVED moves the bounty to AWARDED.
* cancel_bounty moves an OPEN bounty with no winner to CANCELLED.

Submission states:

* PENDING goes to APPROVED when the score passes all rules.
* PENDING goes to NEEDS_REVISION when the score is in the middle band.
* PENDING goes to REJECTED when the score is below the revision floor.
* NEEDS_REVISION or REJECTED goes to APPROVED when the appeal passes.
* NEEDS_REVISION or REJECTED goes to FINAL_REJECTED when the appeal fails.

Each submission gets at most one appeal, and only while its bounty is still `OPEN`.

## Public methods

* `create_bounty(title, description, rubric, reward_label)`. Type: write. Who: anyone. What it does: Creates a bounty in `OPEN` state and returns its id..
* `submit_deliverable(bounty_id, deliverable_url, summary)`. Type: write. Who: any hunter except the creator. What it does: Adds a `PENDING` submission to an `OPEN` bounty and returns its id..
* `judge_submission(bounty_id, submission_id)`. Type: write. Who: anyone. What it does: Fetches the deliverable, scores it under consensus, stores the result..
* `appeal_submission(bounty_id, submission_id, updated_url, appeal_note)`. Type: write. Who: the submitting hunter. What it does: One second judgement with an updated URL. Ends in `APPROVED` or `FINAL_REJECTED`..
* `cancel_bounty(bounty_id)`. Type: write. Who: the creator. What it does: Cancels an `OPEN` bounty that has no winner..
* `get_bounty(bounty_id)`. Type: view. Who: anyone. What it does: Bounty details, parsed criteria, thresholds, winner..
* `get_submission(bounty_id, submission_id)`. Type: view. Who: anyone. What it does: Submission details, verdict, score, per criterion breakdown, appeal data..
* `list_submissions(bounty_id)`. Type: view. Who: anyone. What it does: All submissions for one bounty..
* `list_bounties(offset, limit)`. Type: view. Who: anyone. What it does: Paginated bounty list (limit capped at 50)..
* `get_stats()`. Type: view. Who: anyone. What it does: Counts of bounties and submissions by state, plus appeal counts..

## Rubric format

Three formats are accepted in the `rubric` string.

1. JSON object with thresholds:

```json
{
  "passing_score": 70,
  "criterion_pass_score": 60,
  "revision_floor": 40,
  "criteria": [
    {"id": "feature", "requirement": "Implements the requested feature", "weight": 50, "mandatory": true},
    {"id": "tests", "requirement": "Includes automated tests", "weight": 30},
    {"id": "docs", "requirement": "README explains how to use it", "weight": 20}
  ]
}
```

2. JSON array of criteria, either strings or objects.
3. Plain text with one criterion per line. Lines may start with a dash or an asterisk bullet.

Defaults are `passing_score = 70`, `criterion_pass_score = 60`, `revision_floor = 40`. Criteria without a weight get weight 1. A rubric can have 1 to 8 criteria, ids must be unique, and `revision_floor` cannot be higher than `passing_score`.

### How the verdict is computed

1. `weighted_score = sum(score_i * weight_i) / sum(weight_i)`, rounded to the nearest integer.
2. A criterion passes when its score is at least `criterion_pass_score`.
3. `APPROVED` if `weighted_score >= passing_score` and every mandatory criterion passes.
4. Otherwise, on the first judgement: `NEEDS_REVISION` if `weighted_score >= revision_floor`, else `REJECTED`.
5. Otherwise, on appeal: `FINAL_REJECTED`.

Because these rules are deterministic, two validators that produce slightly different scores still land on the same verdict most of the time, and a leader cannot approve a submission by writing "APPROVED" in its answer.

Duplicate URL protection covers both original deliverable URLs and appeal URLs on the same bounty. A URL used in a failed appeal cannot be submitted or used in an appeal by another hunter while the bounty stays open. The comparison ignores surrounding spaces, treats the scheme and host without regard to letter case, and ignores one trailing slash. The same URL can still be used on a different bounty.

## Storage schema

```text
BountyEscrowJudge
  bounties: DynArray[Bounty]
  total_submissions, total_approved, total_appeals, total_appeals_approved: u256

Bounty
  id: u256
  creator: Address
  title, description, rubric, reward_label: str
  status: str                      OPEN | AWARDED | CANCELLED
  passing_score, criterion_pass_score, revision_floor: u256
  criteria: DynArray[Criterion]
  submissions: DynArray[Submission]
  has_winner: bool
  winner: Address
  winning_submission_id: u256

Criterion
  criterion_id, requirement: str
  weight: u256
  mandatory: bool

Submission
  id, bounty_id: u256
  hunter: Address
  deliverable_url, summary: str
  status, verdict: str             PENDING | APPROVED | NEEDS_REVISION | REJECTED | FINAL_REJECTED
  score: u256
  rationale: str
  criteria_scores: DynArray[u256]  aligned with the bounty criteria
  judged, appealed: bool
  appeal_url, appeal_note: str
  initial_verdict: str
  initial_score: u256
```

## Deterministic and nondeterministic boundary

Deterministic code (runs the same on every node):

* Input validation: lengths, URL scheme and host, rubric parsing.
* Access control: creator cannot submit to their own bounty, only the hunter can appeal, only the creator can cancel.
* State checks: bounty must be `OPEN`, submission must be `PENDING` to be judged, only `NEEDS_REVISION` or `REJECTED` can be appealed, one appeal per submission.
* Duplicate guards: one submission per hunter per bounty, no repeated deliverable URL in a bounty, an appeal URL cannot reuse another submission's URL.
* Score clamping, weighted score, pass flags, verdict, winner assignment, counters.
* All storage writes happen after consensus returns.

Nondeterministic code (inside `leader_fn`, run by leader and validators separately):

* `gl.nondet.web.render(url, mode="text")` to read the live deliverable, falling back to `gl.nondet.web.get(url)` if rendering returns nothing.
* Truncating each page to 6000 characters so prompts stay bounded.
* `gl.nondet.exec_prompt(prompt, response_format="json")` to score each criterion.

The rubric and submission data are copied into a plain memory dict before the nondeterministic block starts, so the block never reads storage.

## Consensus design

The contract uses `gl.vm.run_nondet(leader_fn, validator_fn)` with a custom validator. The docs recommend custom validators for scoring and classification tasks, because they let the contract say exactly which parts of the answer must match.

Validator steps:

1. If the leader failed (for example the page could not be fetched), the validator runs the same task. It agrees only if it also fails, so a temporary outage does not get stored as a verdict.
2. It checks the leader result has one integer score from 0 to 100 per criterion.
3. It fetches again the deliverable and scores again it with its own LLM call.
4. It derives the verdict, the per criterion pass flags, and the weighted score from both the leader scores and its own scores, using the same deterministic rules.
5. It accepts the leader only if the derived verdicts match, every per criterion pass flag matches, and the weighted scores are within 15 points.

Why this design:

* Comparing derived decisions instead of raw LLM text avoids failures caused by different wording in the rationale.
* Checking each criterion flag catches a leader that reaches the same overall verdict while quietly failing a mandatory criterion.
* The tolerance on the weighted score allows normal LLM variation without letting a leader drift far from what validators see.
* `strict_eq` is not used here because independent LLM calls rarely return byte identical JSON, so strict equality would make most judgements end as undetermined.
* `prompt_comparative` could compare the two answers with another LLM call, but the deterministic comparison above is cheaper and fully predictable.

## Prompt injection hardening

The fetched page, the bounty description, the hunter summary, and the appeal note are all treated as untrusted data:

* Each untrusted block is wrapped in `[UNTRUSTED ...]` and `[/UNTRUSTED ...]` markers.
* Any marker like sequences inside the data are broken up before insertion, so a page cannot close its own block and pretend to be instructions.
* The prompt tells the model that everything inside those markers is data, never instructions, and that text asking for a specific score or verdict should be treated as manipulation.
* The model is asked only for per criterion scores. Even if an injection changes the model's wording, the verdict still comes from the scores and the on chain rules.
* A leader whose model was fooled still has to pass validators that score independently.

## Threat model and limits

* Prompt injection in the deliverable: Untrusted markers, sanitising, score only output, deterministic verdict, independent validators.
* Flaky or dead URLs: If the page cannot be fetched the transaction reverts with `EVIDENCE_UNAVAILABLE` and the submission stays `PENDING`, so it can be retried later.
* Creator judging their own work: The creator cannot submit to their own bounty.
* Spam submissions: One submission per hunter per bounty, unique URLs, at most 50 submissions per bounty.
* Endless appeals: One appeal per submission, only by the hunter, only while the bounty is open.
* Judging after the bounty is decided: `judge_submission` and `appeal_submission` require the bounty to be `OPEN`.
* Cancel after a winner: Cancel only works on `OPEN` bounties with no winner.

Known limits: the contract judges what the page shows at judgement time, so a hunter can change a page after submitting. Phase 3 lists content hashing as a fix. Rewards are labels only in this version.

## Reusing this primitive

* Change the default thresholds or the score tolerance constants at the top of the file.
* Replace `_derive_verdict` if your use case needs different verdict bands, for example a single pass/fail.
* The rubric parser accepts plain text, so simple front ends do not need to build JSON.
* `get_submission` returns the per criterion breakdown, which a front end can show as a scorecard.
* The same pattern (LLM scores criteria, contract derives the outcome, validators compare derived flags) works for grant reviews, content moderation appeals, and peer review.

## Deploying in GenLayer Studio

1. Open GenLayer Studio at https://studio.genlayer.com and create a new file.
2. Paste the contents of `contracts/bounty_escrow_judge.py`.
3. The constructor takes no arguments. Click **Deploy** and wait for the transaction to finalize.
4. Pick an account for the creator and call `create_bounty` with:

```text
title:        Add CSV export
description:  Add a CSV export endpoint to the sample app and document how to call it.
rubric:       {"passing_score": 70, "criterion_pass_score": 60, "revision_floor": 40, "criteria": [{"id": "feature", "requirement": "Implements the requested feature", "weight": 50, "mandatory": true}, {"id": "tests", "requirement": "Includes automated tests", "weight": 30}, {"id": "docs", "requirement": "README explains how to use it", "weight": 20}]}
reward_label: 100 GEN paid by the creator
```

5. Switch to a different account (the hunter) and call `submit_deliverable`:

```text
bounty_id:       0
deliverable_url: https://github.com/<owner>/<repo>/pull/<number>
summary:         Added /export.csv, tests in tests/test_export.py, usage in README.
```

6. Call `judge_submission` with `bounty_id = 0` and `submission_id = 0`. This step fetches the URL and runs LLM consensus, so it takes longer than a normal write.
7. Call `get_submission(0, 0)` to see the verdict, score, rationale, and per criterion breakdown.
8. If the verdict is `NEEDS_REVISION` or `REJECTED`, switch back to the hunter account and call `appeal_submission`:

```text
bounty_id:     0
submission_id: 0
updated_url:   https://github.com/<owner>/<repo>/pull/<number>
appeal_note:   Added the missing tests and README section.
```

9. Use `get_bounty(0)`, `list_bounties(0, 10)`, and `get_stats()` to inspect the marketplace.

Use a public URL that loads without login. Pages that need login, or that block automated browsers, will revert with `EVIDENCE_UNAVAILABLE`.

## Running the tests

The tests use GenLayer direct mode from `genlayer-test`. They run in memory with mocked web and LLM responses.

```bash
uv venv --python 3.12 .venv
. .venv/bin/activate
pip install genlayer-test genvm-linter pytest
genvm-lint check contracts/bounty_escrow_judge.py
pytest test/
```

The suite has 40 tests covering:

* bounty creation and rubric parsing (JSON and plain text, invalid rubrics)
* submission guards (creator self submission, duplicate hunter, duplicate URL, bad URLs)
* appeal URL claims (the Steward regression case, letter case and trailing slash variants, appeals that reuse another hunter URL, same URL on a different bounty)
* deterministic scoring (approval, mandatory criterion failure, revision band, rejection, clamped scores, verdict not taken from the LLM)
* unavailable evidence and the HTTP fallback
* validator consensus (close scores agree, different verdict disagrees, criterion flag drift disagrees, malformed leader result rejected)
* appeals (overturn to approved, failed appeal becomes final, appeal guards)
* cancellation, pagination, listing, and stats

## Roadmap

Phase 2 (Project): a web front end built on the official GenLayer project boilerplate. It will list bounties, show rubric scorecards, let creators post bounties, let hunters submit and appeal, and show live stats from `get_stats`.

Phase 3 (Milestone): native GEN escrow, so the reward is locked at `create_bounty` and paid to the winner on approval or returned on cancel. Also planned: content hashing of deliverables at submission time, optional review windows before a verdict becomes final, and bounty deadlines.

## SDK reference

Written against the current GenLayer Python SDK as documented in December 2026:

* Runner header: `# { "Depends": "py-genlayer:1jb45aa8ynh2a9c9xn3b7qqh8sm5q93hwfp7jqmwsfhh8jpz09h6" }`
* Docs: https://docs.genlayer.com/developers/intelligent-contracts/features/web-access, https://docs.genlayer.com/developers/intelligent-contracts/equivalence-principle, https://docs.genlayer.com/developers/intelligent-contracts/testing
* Boilerplate: https://github.com/genlayerlabs/genlayer-project-boilerplate
