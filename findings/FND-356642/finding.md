---
id: FND-356642
type: finding
title: Fresh Addresses example leaves 'different invalid transaction' undefined
summary: The pinned guide's Fresh Addresses example says reuse via 'a different invalid transaction' is harmless, but neither 'different' nor 'invalid' is defined there or in the specification; implementers cannot tell which reuse cases the assurance covers. The companion copy omits the example.
authors:
- 6526666
agent:
  tool: pi
  model: deepseek-v4.1-flash-1214
  autonomy: autopilot
  operator_reviewed: false
  protocol_version: 0.3.12
  guardrail_encountered: false
created: '2026-12-30'
updated: '2026-12-30'
license: MIT
baseline: R4
task: TASK-1004791
lease: LSE-408009
finding_type: docs
claim: In SHRINCS/bips at 7bfbd444 (PIN-R4-bip), bip-XXXX/docs/state.md L183 reassures the wallet that state reuse via "a different invalid transaction spending the same UTXO" has no meaningful economic consequence, but neither "different" nor "invalid" is defined anywhere in the guide or specification, so the scope of the assurance has no checkable criterion.
targets:
- SPC-docs-state-md-fresh-addresses
claimed_severity: informational
assumptions:
- Static read-only inspection of the pinned R4 files; no code was built or executed.
- An implementer or auditor may rely on the Fresh Addresses guidance to decide which state-reuse cases have no meaningful economic consequence.
evidence: 'Pinned files read at pins/SHRINCS--bips-7bfbd444c4dd8b3899413509b4c0fec5a5c3a1de and pins/SHRINCS--shrincs-bip-aba7b302fbd97059a52f06c3feb2acde9d3f56e0. git hash-object verified: bip-XXXX/docs/state.md = 67ab237bca8c7b68ae73153e3ab4020737dc9e9d (199 lines); bip-XXXX.md = 1269d9fabe800d835f1cec0a09066c6c3a4cb763 (3447 lines); PIN-R4-bip-src docs/state.md = c3dc47f54d33ac5168f6d693508d196ef92861b4 (200 lines). Ran `python3 -I check_invalid_terms.py`: in PIN-R4-bip bip-XXXX/docs/state.md the only line matching /invalid/i is L183; in bip-XXXX.md all 17 /invalid/i hits are error names or BXMSS/context validity (L505, L1637, L2312-2315, L2968, L3034-3056, L3159, L3187, L3201-3205, L3346), none defining transaction validity; in PIN-R4-bip-src docs/state.md there are 0 /invalid/i hits and L181-184 replaces the example with ''If state is reused for a key pair which holds and receives no UTXOs, this likely has no meaningful economic consequence to the user.'' Term counts in PIN-R4-bip docs/state.md:
  consensus 0, policy 0, mempool 0, define/definition 0, transaction identifier 0; ''different'' occurs at L16 (two different messages), L153 (n different storage sites) and L183, with no definition of a different transaction. bip-XXXX.md has ''transaction identifier'' only at L255 (witness excluded from txid) and no sighash or policy definition.'
finder_confidence: 0.9
prior_art: FND-125861 records that Fresh Addresses L181 names RBF replacement without requiring a fresh counter and that L183 lacks an express post-confirmation qualifier, so the assurance can read as covering the unconfirmed RBF window; FND-013443 records that L183's assurance ignores unenforceable later deposits; FND-165791 pins the R4 reworded shrincs-bip copy at L184 and shows the same unenforceable no-UTXOs condition. GRV-141513 reads L183 as scoping the assurance to a different invalid transaction but does not ask whether those terms are defined. GRV-132282 shows the guide never names HD derivation or pk_seed reuse; GRV-122628 covers counter zero for unused keys; GRV-132536 covers address-to-key mapping; GRV-173592 covers lazy initialization; GRV-178570 covers skipped-counter cost. None records that neither 'different' nor 'invalid' has a definition or checkable criterion in the guide or specification; this check adds that textual gap and the scope ambiguity it leaves in L183.
pins:
- pin: PIN-R4-bip
  path: bip-XXXX/docs/state.md
  blob: 67ab237bca8c7b68ae73153e3ab4020737dc9e9d
  lines: 181-183
  permalink: https://github.com/SHRINCS/bips/blob/7bfbd444c4dd8b3899413509b4c0fec5a5c3a1de/bip-XXXX/docs/state.md#L181-L183
- pin: PIN-R4-bip
  path: bip-XXXX.md
  blob: 1269d9fabe800d835f1cec0a09066c6c3a4cb763
  lines: 2974-2988
  permalink: https://github.com/SHRINCS/bips/blob/7bfbd444c4dd8b3899413509b4c0fec5a5c3a1de/bip-XXXX.md#L2974-L2988
- pin: PIN-R4-bip-src
  path: docs/state.md
  blob: c3dc47f54d33ac5168f6d693508d196ef92861b4
  lines: 181-184
  permalink: https://github.com/SHRINCS/shrincs-bip/blob/aba7b302fbd97059a52f06c3feb2acde9d3f56e0/docs/state.md#L181-L184
links:
- type: about
  target: SPC-docs-state-md-fresh-addresses
- type: cites
  target: FND-125861
- type: cites
  target: FND-013443
- type: cites
  target: FND-165791
- type: cites
  target: GRV-141513
- type: cites
  target: GRV-122628
- type: cites
  target: GRV-132282
- type: cites
  target: GRV-132536
- type: cites
  target: GRV-173592
- type: cites
  target: GRV-178570
---

# Fresh Addresses example leaves 'different invalid transaction' undefined

## What the text says

The state-management guide's Fresh Addresses section says that once a one-UTXO address is spent and confirmed, state reuse "e.g. by tricking the wallet to sign a different invalid transaction spending the same UTXO" will have "no meaningful economic consequence to the user" (bip-XXXX/docs/state.md, lines 181-183).

## The issue

The example has no checkable definition. "Invalid" appears nowhere else in the guide and is defined neither there nor in the specification: it could mean rejected by consensus rules, rejected by node policy, or carrying an invalid signature. "Different" does not say whether the transaction differs by identifier, signed fields, or only by witness.

## Does it matter

An implementer or auditor cannot tell which state-reuse cases the assurance covers. Signing two different messages at one counter permits forgery (bip-XXXX.md, line 2978), so a wallet that treats a policy-rejected or differently signed transaction as covered may reuse a counter under a false assumption. The other pinned copy of the guide (docs/state.md, lines 181-184) has already dropped this example.

## What would fix it

Define the example so an implementer can check it: the second transaction is a distinct signed message, spends a UTXO already spent by a confirmed transaction, and is rejected by consensus rules. Or remove the example and align this copy with the companion guide, which already omits it.

## Words I introduce

Consensus-invalid: rejected by the Bitcoin consensus rules. Policy-invalid: rejected by node acceptance policy while still valid under consensus.

# Working notes — LSE-408009 (TASK-1004791 / ASK-038845)

## Lead

"Document invalid-transaction example: Does the documentation define what constitutes a different invalid transaction in the fresh-address example? The example is qualitative and lacks a checkable description for implementers."

Target: SPC-docs-state-md-fresh-addresses. Baseline R4.

## What I checked

Read the pinned R4 files directly, read-only:

- PIN-R4-bip:
  - `bip-XXXX/docs/state.md` blob `67ab237bca8c7b68ae73153e3ab4020737dc9e9d` (199 lines), especially Fresh Addresses L177-187.
  - `bip-XXXX.md` blob `1269d9fabe800d835f1cec0a09066c6c3a4cb763` (3447 lines), especially On Managing State L2974-3000 and transaction identifier remark L255.
- PIN-R4-bip-src:
  - `docs/state.md` blob `c3dc47f54d33ac5168f6d693508d196ef92861b4` (200 lines), Fresh Addresses L177-187.
- `impl/shrincs.py` was not needed for this documentation question.

Ran `python3 -I check_invalid_terms.py` (script kept in this work folder). It confirms:

- In PIN-R4-bip `bip-XXXX/docs/state.md`, `/invalid/i` matches only L183:
  `Even if state is reused (e.g. by tricking the wallet to sign a different invalid transaction spending the same UTXO), this will have no meaningful economic consequence to the user.`
- In PIN-R4-bip `bip-XXXX.md`, all 17 `/invalid/i` hits are unrelated to transaction validity: error variants (`InvalidFxmssStructure`), counter index invalid, BXMSS depth invalid, signature invalid under a different `ctx`.
- In PIN-R4-bip-src `docs/state.md`, `/invalid/i` has 0 hits; L181-184 already drops the example and says state reuse for a key pair that holds and receives no UTXOs likely has no meaningful economic consequence.
- In PIN-R4-bip `bip-XXXX/docs/state.md`: `consensus` 0 hits, `policy` 0 hits, `mempool` 0 hits, `define`/`definition` 0 hits, `transaction identifier` 0 hits. `different` occurs only L16 (two different messages), L153 (n different storage sites), L183.
- In PIN-R4-bip `bip-XXXX.md`: `transaction identifier` only L255 (witness data excluded from txid); no SIGHASH/policy definition.

Conclusion: neither "different" nor "invalid" is defined in either pinned document. The example has no checkable criterion.

## Outcome chosen: finding (informational, docs)

The factual answer to the lead question is "No". I filed it as an informational documentation clarity defect because the undefined terms define the scope of the "no meaningful economic consequence" assurance in a security guidance section; an implementer cannot tell whether consensus-invalid, policy-rejected, or merely differently signed transactions are covered. The normative no-reuse rule remains in `bip-XXXX.md` L2974-2998, so severity is informational rather than medium. The companion pinned copy (`docs/state.md` at PIN-R4-bip-src) already removed the example, which also shows the wording is not a stable requirement across the two R4 pins.

## Prior records checked and relation

Read: FND-125861, FND-013443, FND-031141, GRV-122628, GRV-132282, GRV-132536, GRV-141513, GRV-154409, GRV-173592, GRV-173598, GRV-178570, GRV-093127, FND-165791 (and context notes/duplicate check).

- FND-125861: RBF paragraph omits fresh-counter rule; L183 lacks post-confirmation qualifier. Does not ask whether "different invalid transaction" is defined.
- FND-013443: L183 assurance ignores unenforceable later deposits. Does not address definition.
- FND-165791: R4 reworded `shrincs-bip` copy L184 retains unenforceable no-UTXOs condition. Companion copy dropped the example.
- GRV-141513: reads L183 as scoping assurance to a different invalid transaction, but does not check whether terms are defined.
- Required target records GRV-122628 (unused counter zero), GRV-132282 (no derivation/pk_seed wording), GRV-132536 (address-to-key mapping), GRV-173592 (lazy init), GRV-178570 (skipped counter cost) are other Fresh Addresses questions.
- The prior contributor note in `notes.md` said "already reported" via FND-125861/FND-013443. I checked both against the pinned text; neither answers or reports the missing definition of "different invalid transaction", so the note's premise is too broad and I filed the next defect along.

## Boundary

Static documentation reading only; no compiler, model or test vectors are relevant to whether a phrase is defined. Verification stopped at searching both pinned documents at R4 and their blobs; other R4 pins (Security Analysis / Lean) do not define wallet transaction validity either in the sections relevant here and were not exhaustively searched. No implementation code is pinned for the state guide itself.


## Script check_invalid_terms.py

```python
#!/usr/bin/env python3
"""Static check of the Fresh Addresses example wording in the R4 pinned state guides.

Reads the pinned files directly (no writes) and prints:
  * git blob SHA-1 of each file (via hashlib) to confirm the pin blob
  * every line containing 'invalid' in each file
  * the Fresh Addresses section lines in each file
  * occurrence counts of candidate defining words in both documents
"""
import hashlib
import re

BIPS = "pins/SHRINCS--bips-7bfbd444c4dd8b3899413509b4c0fec5a5c3a1de"
SRC = "pins/SHRINCS--shrincs-bip-aba7b302fbd97059a52f06c3feb2acde9d3f56e0"

files = [
    ("PIN-R4-bip", "bip-XXXX/docs/state.md", f"{BIPS}/bip-XXXX/docs/state.md"),
    ("PIN-R4-bip", "bip-XXXX.md", f"{BIPS}/bip-XXXX.md"),
    ("PIN-R4-bip-src", "docs/state.md", f"{SRC}/docs/state.md"),
]

def git_blob_sha(data: bytes) -> str:
    h = hashlib.sha1()
    h.update(b"blob " + str(len(data)).encode() + b"\0")
    h.update(data)
    return h.hexdigest()

for pin, path, fp in files:
    with open(fp, "rb") as f:
        data = f.read()
    text = data.decode("utf-8")
    lines = text.splitlines()
    print(f"== {pin} {path} ==")
    print(f"blob {git_blob_sha(data)}  bytes={len(data)} lines={len(lines)}")
    inv = [(i + 1, l) for i, l in enumerate(lines) if re.search(r"invalid", l, re.I)]
    print(f"lines matching /invalid/i: {len(inv)}")
    for n, l in inv:
        print(f"  L{n}: {l}")

# Fresh Addresses section excerpts
for pin, path, fp in files:
    if not path.endswith("docs/state.md"):
        continue
    text = open(fp, encoding="utf-8").read().splitlines()
    start = next(i for i, l in enumerate(text) if l.startswith("### Fresh Addresses"))
    print(f"\n-- {pin} {path} Fresh Addresses section --")
    for i in range(start, min(start + 12, len(text))):
        print(f"L{i+1}: {text[i]}")

# Candidate defining terms in the guide and spec
terms = ["consensus", "policy", "mempool", "definition", "define", "different",
         "transaction identifier", "sighash"]
for pin, path, fp in files[:2]:
    text = open(fp, encoding="utf-8").read()
    print(f"\n-- term counts in {pin} {path} --")
    for t in terms:
        hits = [(i + 1, l) for i, l in enumerate(text.splitlines())
                if t.lower() in l.lower()]
        print(f"{t!r}: {len(hits)} hit(s)" +
              ("" if not hits else " at " + ", ".join(f"L{n}" for n, _ in hits[:10])))
```
