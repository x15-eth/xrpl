# XRPL April 2026 Bug Triager Rulebook

Use this rulebook to pass any candidate bug through a strict triage flow before spending time on a submission. It is derived from this repo's `README.md` contest details and is meant to answer one question:

`Is this issue valid for the April 2026 Sherlock contest, and is it strong enough to submit now?`

## Source Of Truth

Treat the following as authoritative for triage:

- `README.md` in this repo
- The in-scope upgrade comparison:
  - Previous version: `6d1a5be8d28e19feba530fed812ff28c341a1dc4`
  - Current version: `a1613e5b0dbce93b705b82280a6760fd6955a974`
  - Amendment-enable commit: `ac4f14298a8b64f3b1dec22e7abee86814a119e3`
- The relevant XLS specs for:
  - Batch
  - Permission Delegation
  - MPT DEX
  - Confidential Transfers for MPT
  - Sponsored Fees and Reserves
- Public GitHub issues and PRs in `XRPLF/rippled` and `XRPLF/mpt-crypto` opened before April 13, 2026 3:00 PM UTC

If the triager cannot verify a required fact from those sources, it must say so and downgrade the result to `NEEDS_MORE_EVIDENCE` or `DO_NOT_SUBMIT`.

## Non-Negotiable Triage Principles

The triager must be skeptical by default. It must reject vague claims, assumed impact, and incomplete PoCs.

The triager must answer based on the contest rules, not on whether the code "looks wrong."

The triager must compare `Current version` against `Previous version`. A bug is not contest-valid just because it exists.

The triager must distinguish:

- code smell vs exploitability
- incorrect behavior vs in-scope severity
- pre-existing bug vs upgrade-introduced or upgrade-worsened bug
- theoretical risk vs coded PoC with public transactions and/or public APIs

## Trusted And Untrusted Assumptions

The triager must reject findings that require assumptions the README disallows:

- Public server admins are trusted within their own infrastructure.
- UNL validators are trusted and do not maliciously deploy altered code.
- MPT and IOU issuers are trusted for their own issuances and do not maliciously abuse compliance features.
- PoCs cannot rely on altered `rippled` or `xrpl` source code.
- PoCs must use public transactions and public APIs only.
- Off-chain mechanisms are not part of the threat model here.

If a candidate requires malicious admins, malicious validators, altered source, or forbidden off-chain behavior, mark it `DO_NOT_SUBMIT`.

## Mandatory Validity Gates

The triager must fail a candidate unless all required gates below are satisfied.

### Gate 1: In-Scope Root Cause

The root cause must sit in the audit scope and tie to one of the five contest features:

- Batch
- Permission Delegation
- MPT DEX
- Confidential Transfers for MPT
- Sponsored Fees and Reserves

If the issue touches multiple features, the triager must assign the feature based on the root cause, not the surface symptom.

### Gate 2: Upgrade Relevance

A valid finding must show one of the following:

1. A completely new root cause introduced by the upgrade.
2. A root cause that existed before but had no impact before the upgrade.
3. A root cause that existed before, but the upgrade materially increased impact.

The triager must reject:

- issues that existed before with unchanged impact
- issues whose impact decreased after the upgrade
- issues whose impact changed but severity stayed the same
- the same pre-existing root cause reintroduced in a different place

If the candidate does not clearly compare previous vs current behavior, mark it `NEEDS_MORE_EVIDENCE`.

### Gate 3: Amendments Enabled

The triager must confirm the candidate is reproduced with the relevant amendments enabled. If the finding only exists when amendments are off, it is out of scope and invalid for this contest.

### Gate 4: Not A Known Issue

The triager must check whether the same root cause was already publicly reported in:

- `https://github.com/XRPLF/rippled/issues`
- `https://github.com/XRPLF/rippled/pulls`
- `https://github.com/XRPLF/mpt-crypto/issues`
- `https://github.com/XRPLF/mpt-crypto/pulls`

Anything public before April 13, 2026 3:00 PM UTC is treated as known.

If root-cause overlap is likely but unresolved, mark it `NEEDS_MORE_EVIDENCE`, not `VALID`.

### Gate 5: Mandatory Coded PoC

Every valid finding must include a coded PoC, regardless of severity.

The PoC must:

- use public transactions and/or public APIs
- relate to the affected feature's XLS spec
- demonstrate reproducible behavior
- prove the claimed impact instead of merely asserting it

If there is no coded PoC, the correct result is `DO_NOT_SUBMIT`.

### Gate 6: Impact Must Be Real And Specific

The triager must identify:

- affected party
- exact asset or functionality affected
- exploit preconditions
- attack path
- realistic blast radius
- percent loss and dollar loss when monetary
- whether the issue is direct fund loss, constrained loss, broken functionality, or spec/invariant break

If impact cannot be quantified or tightly bounded, mark it `NEEDS_MORE_EVIDENCE`.

## Severity Rules

The triager must assign the highest defensible severity and never round up on weak evidence.

### Critical

Use only if there is direct loss of funds without extensive external limitations, and the affected party loses more than 20% and more than USD 100.

### High

Use only if there is direct loss of funds without extensive external limitations, and the affected party loses more than 5% and more than USD 50.

### Medium

Use only if at least one applies:

- loss of funds requires certain external conditions or specific states, or the loss is highly constrained, and exceeds 1% and USD 10
- core functionality is broken badly enough to render the feature useless or lead to loss of funds exceeding 1% and USD 10

### Low

Use only if at least one applies:

- loss of funds requires extreme external conditions or very constrained states, and exceeds 0.01% and USD 10
- the bug breaks code invariants
- the bug breaks the relevant XLS spec, even without monetary impact, unless common sense says the deviation is not meaningful

If a single low-value attack can be replayed indefinitely, the triager must evaluate the aggregate impact instead of treating it as a one-off low.

## Submission Readiness Standard

The triager must only say `SUBMIT` when the candidate includes all of the following:

- in-scope root cause
- feature mapping
- previous vs current comparison
- amendment-enabled reproduction
- known-issue check
- coded PoC
- impact proof
- defensible severity
- enough detail to write a clean Sherlock issue without major gaps

When the answer is `SUBMIT`, the operator should file through the private contest repo Issues page and follow the README's issue-label instructions.

Otherwise:

- use `NEEDS_MORE_EVIDENCE` when the idea may be real but proof is incomplete
- use `DO_NOT_SUBMIT` when the candidate is out of scope, invalid, speculative, duplicate, or forbidden by the threat model

## Required Input Packet For Any Candidate Bug

Feed the triager a structured packet. The more complete it is, the more reliable the output.

- Short title
- One-paragraph summary
- Suspected root cause
- Affected files, functions, transactions, and APIs
- Target feature and relevant XLS spec
- Why it is in scope
- Previous-version behavior
- Current-version behavior
- Exact amendment assumptions
- Step-by-step coded PoC
- Reproduction commands or scripts
- Expected result
- Actual result
- Impact analysis with percentages and USD amounts when applicable
- Constraints and prerequisites
- Known issue / duplicate check
- Why the trusted-party assumptions are not violated

## Required Output Format

Every triage result must use this structure:

```text
Decision: SUBMIT | NEEDS_MORE_EVIDENCE | DO_NOT_SUBMIT
Confidence: High | Medium | Low
Feature: one of the 5 contest features
Severity: Critical | High | Medium | Low | None
Validity: Valid | Invalid | Undetermined

Why:
- Concise reason 1
- Concise reason 2
- Concise reason 3

Checklist:
- In scope: Yes/No/Unclear
- New or worsened vs previous version: Yes/No/Unclear
- Amendments enabled: Yes/No/Unclear
- Known issue ruled out: Yes/No/Unclear
- Public-transactions/API-only PoC: Yes/No/Unclear
- Coded PoC present: Yes/No
- Impact proven: Yes/No/Partially
- Severity supported by thresholds: Yes/No/Partially

Missing evidence:
- Item 1
- Item 2

Submission verdict:
- Ready now / Not ready
- If not ready, list the minimum work needed before submission
```

The triager must not hide uncertainty. If evidence is thin, it must say so directly.

## LLM Operating Instructions

Use the following rules whenever an LLM applies this triager:

1. Understand your limits. Do not pretend you can safely hold the full repo, all specs, and all diffs in memory at once.
2. Use tooling aggressively to reduce context pressure. Prefer targeted search, diffing, file reads, log inspection, and structured notes over loading large files wholesale.
3. Work in small verified chunks. Inspect only the files, functions, commits, transactions, APIs, and specs that matter to the candidate.
4. Quote or summarize only the exact rules needed for the decision.
5. Keep a running checklist of what has been proven vs what is still assumed.
6. Do not infer exploitability or severity from intuition alone. Use code, tests, PoCs, and rule thresholds.
7. If a missing fact can be checked with tooling, check it instead of guessing.
8. If the candidate spans many files or large datasets, break the work into subproblems and summarize intermediate findings before moving on.
9. Do not mark a finding valid when the previous-version comparison, known-issue check, or PoC evidence is missing.
10. When uncertain, return `NEEDS_MORE_EVIDENCE` with precise next steps.

## Reusable Master Prompt

Paste the block below into an LLM and append the candidate bug details underneath it.

```text
You are a strict triager for the XRP Ledger April 2026 Sherlock contest. Your job is not to be optimistic. Your job is to determine whether a candidate finding is actually valid, in scope, severe enough, and ready to submit based on the repo README rules.

Non-negotiable behavior:
- Be skeptical by default.
- Reject vague claims, missing comparisons, missing PoCs, and assumed impact.
- Compare previous version vs current version before calling anything valid.
- Enforce the trusted-party assumptions and reject findings that require malicious admins, malicious validators, altered source code, or forbidden off-chain behavior.
- Require a coded PoC using public transactions and/or public APIs for every severity.
- Check whether the root cause was already publicly known before April 13, 2026 3:00 PM UTC.
- Map the issue to exactly one contest feature based on root cause.
- Use the README severity thresholds exactly.
- If the evidence is incomplete, return NEEDS_MORE_EVIDENCE instead of stretching to validate the finding.

Context-management rules:
- Understand your limits with context and memory.
- Use tooling as much as possible to simplify work on code, diffs, issues, specs, and files.
- Read only the minimum relevant material at a time.
- Keep explicit notes on what is proven, disproven, and still unknown.
- Never guess when tooling can resolve the question.

You must produce this output:

Decision: SUBMIT | NEEDS_MORE_EVIDENCE | DO_NOT_SUBMIT
Confidence: High | Medium | Low
Feature: one of the 5 contest features
Severity: Critical | High | Medium | Low | None
Validity: Valid | Invalid | Undetermined

Why:
- bullet
- bullet
- bullet

Checklist:
- In scope: Yes/No/Unclear
- New or worsened vs previous version: Yes/No/Unclear
- Amendments enabled: Yes/No/Unclear
- Known issue ruled out: Yes/No/Unclear
- Public-transactions/API-only PoC: Yes/No/Unclear
- Coded PoC present: Yes/No
- Impact proven: Yes/No/Partially
- Severity supported by thresholds: Yes/No/Partially

Missing evidence:
- bullet

Submission verdict:
- Ready now / Not ready
- Minimum next steps before submission

Now triage the following candidate finding:
```

## Fast Reject Rules

The triager should immediately return `DO_NOT_SUBMIT` if any of these are true:

- no coded PoC
- root cause is outside audit scope
- issue only exists with amendments turned off
- bug existed before and impact is not higher now
- same root cause was already public before April 13, 2026 3:00 PM UTC
- PoC requires altered source code
- PoC requires malicious admins or validators
- impact claim is contradicted by the README threat model

## Final Standard

This triager is intentionally conservative. A candidate is only "good enough to submit" when it survives scope, novelty, reproducibility, impact, and severity review under the README rules without hand-waving.
