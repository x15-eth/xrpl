# XRP Ledger Bug-Hunting Mental Model

## Purpose

Use this document as the default template for finding deep bugs in this codebase that are:

- in scope for the April 2026 contest,
- rooted in one of the five contest features,
- new or materially worsened versus the previous version,
- strong enough to turn into a coded PoC and a submission.

The core rule is simple:

**Audit ledger delta contracts, not isolated functions.**

In XRPL, the deepest bugs usually come from a mismatch between:

- who is allowed to trigger a state change,
- who actually signs,
- who pays the fee,
- who pays the reserve,
- which ledger entries mutate together,
- which invariants or XLS rules are expected to hold after success and after failure.

## Core Mental Model

For every candidate transaction or feature path, write down this tuple first:

1. Authorization actor
2. Signing actor
3. Fee payer
4. Reserve payer
5. Mutated ledger entries
6. Counters and balances that must stay in sync
7. Invariants and XLS rules that should hold
8. Amendment and feature assumptions
9. Previous-version behavior
10. Current-version behavior

Then trace that tuple through:

1. `preflight`
2. `preclaim`
3. fee calculation and fee charging
4. sequence or ticket consumption
5. `doApply`
6. metadata and invariant checks

If any actor or state component changes meaning between those stages, that is a high-value bug surface.

## How To Hunt

### 1. Start At Feature Seams

Bias toward places where a new feature is plugged into old engine logic.

In this repo, the highest-yield seams are:

- Batch + existing transaction semantics
- Delegation + fee payment or reserve payment
- Sponsorship + object ownership or reserve accounting
- Confidential MPT + non-confidential MPToken accounting
- Tickets or `AccountTxnID` + feature-specific proof binding

These tend to produce upgrade-relevant findings instead of generic pre-existing bugs.

### 2. Track The Actor Tuple

Always ask:

- Is `sfAccount` the same as the signer?
- Is `sfDelegate` changing only authorization, or also fee payment?
- Is `sfSponsor` paying fee, reserve, or both?
- Is a batch signer acting for the outer transaction, the inner transaction, or a counterparty?

Most deep bugs here are actor-confusion bugs.

Typical pattern:

- the code validates one actor in `preclaim`,
- charges a different actor in `payFee`,
- mutates state that belongs to a third actor in `doApply`.

### 3. Track The Ledger Delta Contract

For each success path, list every field that should change together.

Examples:

- owner directory link and unlink
- `OwnerCount`
- sponsor fields
- sponsorship counts
- confidential balances
- regular balances
- outstanding supply
- confidential outstanding supply
- sequence or ticket usage
- parent batch metadata

Then ask:

- Can one field move without the others?
- Can the transaction fail after a partial mutation?
- Does the success path update all mirrored fields?
- Does the failure path leak fees, reserve, or object references?

### 4. Treat `preflight`, `preclaim`, And `doApply` As Separate Programs

Do not assume checks done in one phase still hold in the next phase.

In this codebase, deep bugs often come from:

- `preclaim` reading a static view,
- `apply` consuming fee or sequence later,
- `doApply` assuming earlier conditions still hold,
- invariants only covering one side of the state change.

If a path is safe only because two stages happen to agree, that path deserves adversarial testing.

### 5. For Confidential MPT, Audit Proof Binding And State Binding Separately

A valid proof is not enough.

Ask two independent questions:

1. Is the proof mathematically valid?
2. Is the proof bound to the exact state transition the ledger is about to apply?

The proof should usually bind the right combination of:

- transaction type
- issuance ID
- account or holder
- destination or counterparty
- sequence or ticket value
- confidential version
- ciphertext set

If the proof binds an older or smaller state than `doApply` assumes, replay and drift bugs become possible.

### 6. Always Check Success And Failure Symmetry

For every candidate path:

- What should happen on `tesSUCCESS`?
- What should happen on `tec*`?
- What should happen on `ter*`?
- What should happen if invariant enforcement rejects the mutation?

XRPL bugs often hide in partial-failure semantics:

- fee charged but reserve not restored,
- sequence consumed even though the feature-specific state did not move,
- object inserted into one directory but not another,
- balance reduced on one side without the mirrored encrypted or global field changing.

### 7. Compare Previous And Current Versions Early

Do not wait until the end.

As soon as a bug idea appears, ask:

- Is this root cause new?
- Did it exist before but become reachable only after the upgrade?
- Did the upgrade increase impact or severity?

If the answer is unclear, the candidate is not ready yet.

### 8. Convert Every Real Bug Idea Into A PoC Path Quickly

A good bug idea in this contest must be convertible into:

- a JTX test,
- a unit test,
- or a public transaction / public API reproduction.

If you cannot sketch the PoC path early, the idea is probably too abstract.

## Highest-Yield Bug Classes In This Repo

### Actor Confusion

Look for mismatches between:

- `sfAccount`
- `sfDelegate`
- `sfSponsor`
- `sfCounterparty`
- batch signer accounts
- fee payer returned by `getFeePayer()`

These can create:

- unauthorized state changes,
- wrong-account fee charging,
- reserve bypasses,
- or cross-feature privilege escalation.

### Static-View Versus Apply-View Bugs

Look for places where:

- `preclaim` checks a snapshot,
- later transactions in the same ledger can change affordability or state,
- `apply` or `reset` behaves differently than the feature code assumes.

This is a classic source of over-commit and partial-failure bugs.

### Mirrored Accounting Bugs

Look for any flow that must keep multiple fields in lockstep, especially:

- owner directory entries
- owner counts
- sponsorship counts
- sponsor field presence
- MPT token balance
- confidential balance fields
- global outstanding amounts

These are ideal candidates for invariant or spec-break findings.

### Proof Or Context Binding Bugs

Focus on whether the exact replay boundary is correct:

- sequence
- ticket
- destination
- holder
- batch parent
- confidential version
- issuance ID

If one relevant component is missing from the proof context, the proof may still verify while authorizing the wrong transition.

### Cross-Feature Gaps

Look for feature A assuming legacy behavior while feature B silently changes it.

Priority combinations:

- `delegate + sponsor`
- `delegate + batch`
- `sponsor + batch`
- `sponsor + permissioned domains`
- `sponsor + MPToken holdings`
- `confidential transfer + delegation`
- `confidential transfer + tickets`
- `confidential transfer + batch`

## Repo-Specific Files To Anchor On

Use these files as the initial map:

- `rippled/src/libxrpl/tx/Transactor.cpp`
- `rippled/src/libxrpl/tx/applySteps.cpp`
- `rippled/src/libxrpl/tx/transactors/system/Batch.cpp`
- `rippled/src/libxrpl/tx/transactors/delegate/DelegateSet.cpp`
- `rippled/src/libxrpl/tx/transactors/Sponsor/SponsorshipSet.cpp`
- `rippled/src/libxrpl/tx/transactors/Sponsor/SponsorshipTransfer.cpp`
- `rippled/src/libxrpl/tx/transactors/token/ConfidentialMPTConvert.cpp`
- `rippled/src/libxrpl/tx/transactors/token/ConfidentialMPTSend.cpp`
- `rippled/src/libxrpl/tx/transactors/token/ConfidentialMPTConvertBack.cpp`
- `rippled/src/libxrpl/tx/transactors/token/ConfidentialMPTClawback.cpp`
- `rippled/src/libxrpl/ledger/helpers/MPTokenHelpers.cpp`
- `rippled/src/libxrpl/tx/invariants/PermissionedDomainInvariant.cpp`
- `rippled/src/libxrpl/tx/invariants/SponsorshipInvariant.cpp`

Use the matching test suites as the fastest PoC scaffold:

- `rippled/src/test/app/Batch_test.cpp`
- `rippled/src/test/app/Delegate_test.cpp`
- `rippled/src/test/app/PermissionedDomains_test.cpp`
- `rippled/src/test/app/MPToken_test.cpp`
- `rippled/src/test/app/ConfidentialTransfer_test.cpp`

## Tooling Needed To Perform This Well

### Fast Code Navigation

Use:

- `rg`
- `rg --files`
- `sed`
- `nl -ba`

You need to be able to answer quickly:

- where a field is validated,
- where it is charged,
- where it is applied,
- where it is invariant-checked,
- where it is tested.

### Build And Dependency Stack

For `rippled`, the local docs expect:

- Python 3.11+
- Conan 2.17+
- CMake 3.22+
- a C++20 compiler
- Ninja

For `mpt-crypto`, the local docs expect:

- CMake
- a C compiler
- Conan through the `rippled` dependency flow

### Test Harnesses

Use all of these, not just one:

- `xrpld --unittest`
- focused app-suite runs such as `Batch`, `Delegate`, `PermissionedDomains`, `MPToken`, `ConfidentialTransfer`
- `ctest --output-on-failure` in `mpt-crypto`
- direct `mpt-crypto` test binaries for proof-level debugging

The fastest path is usually:

1. start from an existing JTX test,
2. mutate it into a cross-feature adversarial case,
3. only escalate if you can prove a wrong ledger delta.

### Sanitizers

You should be comfortable running:

- ASAN
- UBSAN
- TSAN when concurrency is relevant

The local sanitizer guide is:

- `rippled/docs/build/sanitizers.md`

Sanitizers are especially useful for:

- malformed object transitions,
- lifetime errors in crypto or parser code,
- edge-case arithmetic and undefined behavior,
- concurrency bugs outside pure transaction logic.

### Debuggers And Runtime Inspection

Useful tools:

- `lldb` or `gdb`
- targeted log capture in tests
- breakpoints in fee charging, reserve checks, and `doApply`

You should be able to stop execution at:

- fee payer selection
- sequence or ticket consumption
- object creation and deletion
- homomorphic balance updates
- invariant finalization

### Contest-Triage Tooling

Keep these sources close while hunting:

- `README.md`
- `TRIAGER_RULEBOOK.md`

A bug is only valuable if it survives:

- in-scope root-cause review,
- previous vs current comparison,
- amendment-enabled reproduction,
- known-issue review,
- coded PoC requirements.

## Libraries And Frameworks You Need To Understand

### External Libraries

- `OpenSSL`
  - hashing
  - randomness
  - some crypto plumbing in `mpt-crypto`
- `libsecp256k1`
  - elliptic curve point parsing
  - ElGamal-style operations
  - bulletproof and sigma proof support in the MPT crypto stack

### Internal XRPL Frameworks

- `STTx`, `STObject`, `STArray`
  - transaction and field encoding
- `SLE`
  - ledger entry mutation
- `Keylet`
  - object addressing
- `ApplyView`, `ReadView`, `Sandbox`
  - state transition surfaces
- `Transactor`
  - generic fee, signature, sequence, and apply flow
- invariant framework
  - final ledger-delta sanity checks
- JTX and Beast unit test framework
  - fastest way to turn ideas into PoCs

### Repo-Specific Crypto Assets

- `mpt-crypto`
  - proof generation and verification
  - homomorphic ciphertext arithmetic
  - bulletproofs and compact sigma proofs
- `mpt-crypto/src/utility/mpt_utility.cpp`
  - helper utility for generating confidential transfer proofs

## Suggested Commands

### Code Search

```bash
rg -n "preflight|preclaim|doApply|checkFee|payFee|adjustOwnerCount|Invariant" rippled/src rippled/include
rg -n "sfDelegate|sfSponsor|spfSponsor|tfInnerBatchTxn|sfParentBatchID" rippled/src rippled/include
rg -n "ConfidentialMPT|MPToken|Proof|ContextHash|ConfidentialBalanceVersion" rippled/src mpt-crypto/src mpt-crypto/include
```

### Run Focused `xrpld` Suites

```bash
./xrpld --unittest=Batch,Delegate,PermissionedDomains,MPToken,ConfidentialTransfer --unittest-jobs=5
```

### Run `mpt-crypto` Tests

```bash
ctest --output-on-failure
./tests/test_elgamal
./tests/test_bulletproof_agg
./tests/test_equality_proof
```

### Build `rippled` In Debug With Sanitizers

```bash
export SANITIZERS=address,undefinedbehavior
conan install .. --output-folder . --build missing --settings build_type=Debug
cmake .. -G Ninja -DCMAKE_TOOLCHAIN_FILE:FILEPATH=build/generators/conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Debug -Dtests=ON -Dxrpld=ON
cmake --build . --parallel 4
```

## Submission-Ready Checklist

Do not call a finding real until you can answer all of these:

- Which exact feature owns the root cause?
- Which exact code path mutates the wrong state?
- What is the actor tuple?
- What is the ledger delta that becomes inconsistent?
- Why is this new or more severe in the current version?
- Which amendment assumptions are required?
- Can I reproduce it with public transactions or public APIs only?
- Can I express it as a coded PoC?
- What severity threshold does it actually meet?

## Short Version

If you only remember one line, remember this:

**Find the place where authorization, fee payment, reserve payment, proof binding, and ledger mutation stop talking about the same transaction.**
