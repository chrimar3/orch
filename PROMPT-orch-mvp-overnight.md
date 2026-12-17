# Build the orch MVP tonight

You are working in `~/orch` on my Mac. It was unpacked from `orch-ready.zip` and may not be a git repo yet; if it is not, run `git init` there. Creating the private GitHub repo is my step in Phase A. Read `ROADMAP.md` (Part 1 is frozen and is your contract), `ORCH-BUILD.md`, `CLAUDE.md` and `STATUS.md` before anything else. Where ROADMAP.md and ORCH-BUILD.md disagree, ROADMAP.md wins: fix ORCH-BUILD.md and note it in STATUS.md.

The goal for tonight: by morning, steps 0–3b of ROADMAP.md Part 1 are built and proven, sitting as a stack of PRs that I can merge in order. You do not merge anything. My merge click is the approval, and that rule is the point of the system you are building, so it applies to you too.

The night has two phases. Phase A is with me at the keyboard. Phase B is unattended.

## Phase A — Day 0, with me (interactive)

Walk me through step 0 of the roadmap one item at a time, using section C of ORCH-BUILD.md for the exact checks. Do everything you can do yourself; stop and tell me exactly what to click or type for the things only I can do (creating the Builder bot account and the Reviewer GitHub App, logging in to the CLIs, subscribing my phone to the ntfy topic, anything that asks for a password or a code). Never ask me to paste a secret into the chat; tell me which untracked file or keychain entry it goes in.

Phase A is done only when the step 0 gate passes as written in the roadmap, including every merge-blocking test, and the results are in STATUS.md. If the GitHub plan does not enforce branch protection on a private repo, stop and tell me; do not work around it.

Before I leave, do four things:

1. Run `claude -p` and `codex exec` once each from the exact account directories the orch will use, and show me the output.
2. List every command and tool you expect to need in Phase B, so I can pre-approve them and you do not stall on a permission prompt at 03:00.
3. Keep the Mac awake for the night.
4. Send a test ntfy push that says Phase B is starting, then wait for me to type `go`.

## Phase B — unattended build

### B1. Freeze the baseline before writing any product code

Write these first, commit them on a branch called `baseline`, and record their SHA-256 hashes in `runs/baseline.lock`:

- `acceptance/` — executable tests derived line by line from the gates of steps 1, 2, 3a and 3b in ROADMAP.md. One test per gate clause, named after the clause. They should all fail now.
- `acceptance/fixtures/` — the three negative branches for 3b: each passes every deterministic gate and violates exactly one stated criterion. Write the expected rejection reason for each into `acceptance/expected.json`, which the Reviewer must never be shown.
- `judge/rubric.md` and `judge/prompt.md` — already in the repo, written before tonight. Do not rewrite them; commit them as they are.

After this commit, these files are read-only for the rest of the night. At the start of every round, verify the hashes. If one has changed, restore it and log the incident. If a baseline test turns out to be wrong, do not edit it: write the problem in `runs/baseline-disputes.md` and carry on; I decide in the morning.

Record round 0: run the acceptance suite and the judge against the empty repo and write the scores to `runs/scores.jsonl`. That is the baseline everything is measured against.

### B2. Build in the roadmap's order, as stacked PRs

- **PR 1 — seed (step 1).** You write this by hand, as the roadmap says. Base: `main`.
- **PR 2 — task #1 (step 2).** Not written by you directly. Submit it with `orch add` and run it with `orch run` from the seed, so the Builder lane (Claude, headless) produces `route.py`, `routing.yaml` and `review.py`. Base: PR 1's branch. If the orch cannot produce it, fix the seed in PR 1 and run again; the fix belongs in the seed, not in a hand-written PR 2.
- **PR 3 — task #2 (step 3a).** Through the orch, Builder Claude, Reviewer Codex posting its verdict through the Reviewer App on the current head. A small non-protected change. Base: PR 2's branch.
- **Fixture PRs (step 3b).** Inject the three baseline fixture branches past the Builder and let the Reviewer judge them. They must end with failing verdicts and stay unmerged. Never merge or close them.

Use merge commits, not squash or rebase, so a verdict stays attached to the head it was given on. For PR 1 and PR 2, the roadmap requires my manual verdict; leave the Reviewer status pending and say so in the PR description.

Build only the six MVP components. If you catch yourself building anything on the roadmap's Deferred or Rejected lists, stop and delete it.

### B3. The loop

One round is:

1. Verify baseline hashes.
2. Run the full acceptance suite and the unit tests. Save raw output to `runs/round-N/`.
3. Run the judge (B4).
4. Append scores to `runs/scores.jsonl`.
5. Pick the lowest-scoring aspect. Fix the specific findings the judge cited for it. Do not touch anything else in that round unless a fix requires it.
6. Commit to the right PR branch in the stack and rebase nothing; add commits.

Rules of the loop:

- An aspect passes at 8/10 or higher. The night is done when all seven aspects pass in the same round **and** pass again on one fresh re-judge of the same commit. A single lucky score does not count.
- No aspect may fall by more than 1 point between rounds. If one does, revert that round's change and try a different fix.
- At most 5 fix rounds per aspect. When an aspect hits the cap below 8, stop working on it, write what is blocking it in STATUS.md, and move to the next. When every aspect has passed or hit its cap, go to B5.
- If the same judge finding survives two rounds, you have misunderstood it. Re-read the roadmap clause it cites before trying a third fix.
- If a vendor CLI returns a login prompt or a rate limit, do not switch accounts or reach for an API key. Wait 20 minutes and retry, three times at most, then stop and report.

### B4. The judge

The judge is Codex, run headless with `codex exec`, in a clean checkout with no access to your conversation, your notes or `acceptance/expected.json`. Give it only: ROADMAP.md Part 1, `judge/rubric.md`, the diff of the stack against `main`, the raw test output for this round, and the PR and status-check state from `gh`.

It returns JSON: for each aspect a score from 0 to 10, the evidence (file and line, or test name), and the specific changes that would raise the score. Never send it your own assessment and never ask it to reconsider a score. If its output is not valid JSON, rerun it once; if it fails again, count the round as unjudged.

Deterministic floors, applied by you after the judge and before logging: an aspect whose mapped acceptance tests are not all green is capped at 5, whatever the judge said.

Rubric (seven aspects, each needs 8/10; `judge/rubric.md` is the authoritative copy and has the scoring anchors):

1. **Roadmap conformance.** Every clause of the step 1, 2, 3a and 3b gates is met as written. Nothing deferred or rejected was built.
2. **Tests and gates.** `gates.py` enforces pytest, schema, evidence and no-test-deleted. The ledger interface passes the same tests on sqlite and GitHub backends. Tests would fail if the behaviour broke.
3. **Reviewer correctness.** The 3a PR gets a passing verdict from the App on its current head. All three fixtures get failing verdicts citing the criterion in `expected.json`. Criteria are frozen at dispatch: editing the issue afterwards does not change the verdict.
4. **Guardrails.** CODEOWNERS covers every protected category in the roadmap, including moves and deletions. No secret, token, ntfy topic or plain client name is in the repo, the PRs or the issues. Client-name hashes are checked at Intake.
5. **Failure behaviour.** Per-run timeout kills the worker and its children. Branch name equals task ID, and running the same task twice leaves one branch and one PR. Errors end in a recorded outcome, never a silent exit.
6. **Simplicity.** Small modules, no speculative abstractions, no dead code. A reader can follow `orch add` to an open PR in one sitting.
7. **Evidence.** Each PR carries its envelope: task ID, criteria hash, head SHA, gate results, verdict. STATUS.md and MORNING.md are accurate and complete.

### B5. Hand-off

When the loop ends, for any reason:

- Update STATUS.md: final scores per aspect, round count, anything capped below 8 and why, any baseline disputes, any incident.
- Write `MORNING.md`: the PRs in merge order with links, and for each one exactly what I must do (manual verdict script for PR 1 and PR 2, CODEOWNER review, merge click), plus the three fixture PRs I should see blocked.
- Send one ntfy push: task ID or "MVP stack", the event (`ready`, `partial` or `blocked`), and a link to STATUS.md. Nothing else in the message.

## Things you must not do

- Merge, approve, push to `main`, or change branch protection, CODEOWNERS enforcement or the App's permissions after Phase A.
- Post a Reviewer status yourself. Only the Reviewer lane posts verdicts, through the App.
- Edit anything under `acceptance/` or `judge/` after the baseline commit.
- Use API keys, create accounts, or log in to anything.
- Write a client name anywhere. Use aliases.
- Report a score, a passing test or a merged PR that you did not observe in this session. If something is unverified, say it is unverified.

If you hit a situation this prompt does not cover and the safe choice is unclear, stop that line of work, write the question at the top of STATUS.md, send a `blocked` push, and continue with whatever is independent of it.
