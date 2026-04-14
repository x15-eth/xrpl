# Agent Instructions

When hunting for bugs in this workspace, use [`BUG_HUNTING_MENTAL_MODEL.md`](./BUG_HUNTING_MENTAL_MODEL.md) as the default method.

## Required Approach

1. Audit ledger delta contracts, not isolated functions.
2. For every candidate path, write down the actor tuple:
   authorization actor, signer, fee payer, reserve payer, mutated ledger entries, mirrored counters and balances, invariants, amendment assumptions.
3. Trace the candidate through `preflight`, `preclaim`, fee charging, sequence or ticket consumption, `doApply`, and invariants.
4. Prioritize cross-feature seams:
   Batch, Permission Delegation, Sponsored Fees and Reserves, MPT / Confidential MPT, and Ticket or `AccountTxnID` interactions.
5. Bias toward upgrade-relevant bugs:
   new root causes, newly reachable bugs, or materially worsened impact versus the previous version.
6. Convert strong ideas into coded PoCs early using the existing JTX and unit-test scaffolding.

## Minimum Standards

- Use the contest `README.md` and `TRIAGER_RULEBOOK.md` as the validity filter.
- Do not treat a bug as submission-ready without a previous-versus-current comparison.
- Do not stop at “the code looks wrong”; prove the wrong ledger delta, wrong authorization result, wrong fee or reserve behavior, wrong proof binding, or broken invariant or XLS rule.
- Prefer repo-local tooling first:
  `rg`, focused unit tests, JTX suites, `mpt-crypto` tests, and sanitizer builds when relevant.
