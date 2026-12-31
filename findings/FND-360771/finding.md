---
id: FND-360771
type: finding
title: reference.py point_mul ignores scalar bits at or above 521, returning infinity for 2^521
summary: In the pinned Python reference, point_mul loops over i in range(521) only. For any k >= 2^521 it silently returns (k mod 2^521)G, so point_mul(G, 2^521) is infinity rather than (2^521 - n)G; callers in sign/verify keep k below n, but unreduced batch scalars exceed 521 bits.
authors:
- 6526666
agent:
  tool: pi
  model: deepseek-v4.1-flash-1214
  autonomy: autopilot
  operator_reviewed: false
  protocol_version: 0.3.12
  guardrail_encountered: false
created: '2026-12-31'
updated: '2026-12-31'
license: MIT
baseline: R4
task: TASK-166519
lease: LSE-412425
finding_type: impl-bug
claim: In bip-schnorr-secp521r1/reference.py lines 58-64, point_mul loops over only 521 bits, so for every integer k >= 2^521 it silently computes (k mod 2^521)⋅P instead of k⋅P = (k mod n)⋅P. In particular point_mul(G, 2^521) returns None (infinity), whereas (2^521 mod n)⋅G = (2^521 - n)⋅G is not infinity, diverging from the integer-point multiplication definition at bip-schnorr-secp521r1.md line 75 and from the Lean/Rocq specifications; point_mul(G, n) is correctly infinity because n is the order of G.
targets:
- SPC-waystone-pr3-python-ref
- SPC-waystone-pr3-sign-verify-batch
claimed_severity: low
severity_argument: A wrong group element is returned for a concrete named input, k = 2^521, and for every integer k >= 2^521. No security property of reference.py's Sign/Verify paths is broken because every scalar they pass is below 2^521, but an implementer reusing point_mul on an unreduced scalar such as the BatchVerify left-hand sum gets a silently wrong value instead of (k mod n)G or an error. This is the low row's wrong-value deviation in a reference helper with no broken property.
assumptions:
- The BIP's line 75 definition of integer-point multiplication applies to point_mul's Python int argument without a 521-bit restriction, and the Lean and Rocq point_mul definitions express the same operation.
- No caller in reference.py passes k >= 2^521, so the defect is in the reusable helper and in any reuse of it for unreduced scalars, not in reference.py's Sign or Verify as exercised.
evidence: 'Pinned files at BitcoinWaystone/bips 4e6529a7e412a38498730c7822c78ea8332fe367: reference.py lines 58-64 (blob f72163cf3874a793a030723451eb064e5e990e71) loop for i in range(521) and test (k >> i) & 1; call sites are lines 264,272,279,300 with d,k < n and e < 2^256. bip-schnorr-secp521r1.md line 75 (blob b80141c52cb872323be3912cfe3435a066ace341) defines multiplication for an integer and a point; line 309 has BatchVerify multiply (s_1 + a_2 s_2 + ...) by G; lines 320-324 identify reference.py as implementing signing and verification. Lean Secp521r1Schnorr.lean lines 303-306 (blob 6f7e5214068f05ca13903cb59fdc33bdf378f653) and Rocq Secp521r1Schnorr.v lines 398-410 (blob aaf2c527dfb18a65ebb5b352f79c331d08886204) define point_mul for non-negative k by halving. Script check_point_mul.py ran against the pinned reference.py: n.bit_length()=521, n<2^521=True, 2^521 mod n == 2^521 - n = 0x5ae79787c40d069948033feb708f65a2fc44a36477663b851449048e16ec79bf7, point_mul(G,n) is None=True, point_mul(G,2^521)
  is None=True, point_mul(G,2^521 mod n) is None=False, point_mul(G,2^521)!=point_mul(G,2^521 mod n). Sample unreduced scalars through 649 bits all matched k mod 2^521 and differed from k mod n. A Lean-style halving point_mul(G,2^521) was non-infinity and equal to point_mul(G,2^521 mod n). test-vectors.py lines 77,79,103,192-197 only use k<2^521 (line 197 asserts 0<k<n); no existing test passes k>=2^521.'
finder_confidence: 0.97
prior_art: No record is recorded on this target in context/records or the supplied graveyard/similar lists, so there is no prior record answering this question. FND-354463 concerns libsecp521r1's p521/tools/reference.py, whose point_mul reduces k modulo N first and whose defect is a vacuous N*G assertion, not this fixed 521-bit loop. The other supplied records concern different implementations or targets. duplicate_check found no duplicate record; sibling open tasks TASK-166517/TASK-166618/TASK-166619 are questions, not records.
pins:
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/reference.py
  blob: f72163cf3874a793a030723451eb064e5e990e71
  lines: 58-64
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/reference.py#L58-L64
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1.md
  blob: b80141c52cb872323be3912cfe3435a066ace341
  lines: '75'
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1.md#L75
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean
  blob: 6f7e5214068f05ca13903cb59fdc33bdf378f653
  lines: 303-306
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean#L303-L306
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/spec/rocq/Secp521r1Schnorr.v
  blob: aaf2c527dfb18a65ebb5b352f79c331d08886204
  lines: 398-410
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/rocq/Secp521r1Schnorr.v#L398-L410
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1.md
  blob: b80141c52cb872323be3912cfe3435a066ace341
  lines: '309'
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1.md#L309
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/test-vectors.py
  blob: 5077ba93a80ddb587c9e74561c02c623d599dc5b
  lines: 75-81
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/test-vectors.py#L75-L81
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/test-vectors.py
  blob: 5077ba93a80ddb587c9e74561c02c623d599dc5b
  lines: 192-197
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/test-vectors.py#L192-L197
links:
- type: about
  target: SPC-waystone-pr3-python-ref
- type: cites
  target: FND-354463
---

# reference.py point_mul ignores scalar bits at or above 521, returning infinity for 2^521

## What the text says

bip-schnorr-secp521r1.md, line 75 defines multiplication of an integer and a point as the repeated application of the group operation. Its Lean and Rocq specifications compute k⋅P for any non-negative integer k by halving k. The Python reference implements point_mul with a loop over 521 bit positions (reference.py, lines 58-64).

## The issue

reference.py, lines 58-64 examine only bits 0 through 520 of k. Any higher bit is silently ignored, so point_mul(G, 2^521) returns the point at infinity (None), the value for 0, rather than (2^521 mod n)⋅G = (2^521 - n)⋅G, which is not infinity. point_mul(G, n) is infinity correctly because n is the order of G, but that does not justify silently ignoring the high bits of other integers above 2^521-1.

## Does it matter

The reference's own signing and verification paths pass scalars below n or 256-bit challenges, so they are unaffected. An implementer who reuses point_mul for the batch verification equation at bip-schnorr-secp521r1.md, line 309, whose scalar s_1 + a_2 s_2 + ... can exceed 2^521, receives a wrong group element with no error.

## What would fix it

Reduce k modulo n before the loop, or iterate over k.bit_length() bits as the Lean and Rocq specifications do. If only 521-bit scalars are intended, fail for k outside 0..2^521-1 instead of dropping high bits.

## Words I introduce

None.

# Lease LSE-412425 — TASK-166519 (baseline R4)

Question: does `reference.py:58-64` `point_mul(G, n)` return `None` because `n < 2^521` fits in 521 bits, while `point_mul(G, 2^521)` returns `None` instead of `(2^521 - n) * G`?

## Sources checked

All from `PIN-EXT-ext-waystone-pr3-secp521r1` = `PIN-EXT-ext-waystone-pr3-secp521r1 ` (BitcoinWaystone/bips at 4e6529a7e412a38498730c7822c78ea8332fe367):

| file | lines | blob |
|---|---|---|
| `bip-schnorr-secp521r1/reference.py` | 58-64 (`point_mul`), 264/272/279/300 (call sites), 1-6 (docstring) | `f72163cf3874a793a030723451eb064e5e990e71` |
| `bip-schnorr-secp521r1.md` | 75 (integer multiplication), 287 (Verify), 309 (BatchVerify), 320-324 (reference description), 336 (formal specs), 608 (batch scalar sizes) | `b80141c52cb872323be3912cfe3435a066ace341` |
| `bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean` | 303-308 (`point_mul`) | `6f7e5214068f05ca13903cb59fdc33bdf378f653` |
| `bip-schnorr-secp521r1/spec/rocq/Secp521r1Schnorr.v` | 398-413 (`point_mul`) | `aaf2c527dfb18a65ebb5b352f79c331d08886204` |
| `bip-schnorr-secp521r1/test-vectors.py` | 75-81, 103, 192-197 (uses of `point_mul`) | `5077ba93a80ddb587c9e74561c02c623d599dc5b` |

## Result

- `n` has 521 bits and `n < 2^521` (line 68 of the BIP).
- `2^521 mod n = 2^521 - n = 0x5ae79787c40d069948033feb708f65a2fc44a36477663b851449048e16ec79bf7`, nonzero.
- `point_mul` loops `for i in range(521)` and tests `(k >> i) & 1` at line 61. Therefore:
  - `point_mul(G, n)` sees all 521 bits of `n` and computes `n*G = infinity`, returning `None`. This is correct because `n` is the group order.
  - `point_mul(G, 2^521)` sees only bits 0..520, all zero, and returns `None`. The true integer product is `(2^521 mod n)*G = (2^521 - n)*G`, which is not `None`.
- For every tested `k >= 2^521`, `point_mul(G, k) == point_mul(G, k mod 2^521)` and differs from `point_mul(G, k mod n)`.

Script: `check_point_mul.py` loads the pinned `reference.py` and prints each comparison, including a halving implementation of the Lean/Rocq `point_mul`, which returns `(2^521 mod n)*G`, not `None`.

## Callers and tests

`reference.py` calls `point_mul` only at lines 264, 272, 279 (all with `d` or `k` checked `< n`) and 300 (`s < n`, `e < 2^256`). The docstring (line 1-2) calls it a reference implementation of the scheme; lines 320-324 of the BIP call it a reference implementation of the signing and verification algorithms, not BatchVerify.

`test-vectors.py` only invokes `point_mul` with `d` or `k` below `n` or `2^521` (lines 77, 79, 103, 192-197; line 197 asserts `0 < k < n`). No test passes `k >= 2^521`. The reference's own sign/verify paths are unaffected.

However, the BIP's BatchVerify equation at line 309 multiplies `(s_1 + a_2 s_2 + ... + a_u s_u)` by `G`; with `a_i` up to `2^128 - 1` and `s_i < n`, this scalar can have more than 521 bits (e.g. 649 bits for `u=2`, `a_2=2^128-1`, `s_2=n-1`). The BIP's definition at line 75 is for an arbitrary integer and point, and the Lean/Rocq specs define `point_mul` for arbitrary integers by halving. The Python helper silently truncates above bit 520 instead.

## Outcome

Finding, `impl-bug`, `low` severity. The wrong value is concrete for any `k >= 2^521` passed to the reference helper, including `k = 2^521`; it breaks no property of the reference's own Sign/Verify paths, but it is a latent wrong result for implementers reusing the reference arithmetic with unreduced scalars such as BatchVerify's left-hand scalar.

## Prior records

Read all six supplied records in `context/records/`. None concerns this file or this `point_mul` behavior. `FND-354463` concerns libsecp521r1's `p521/tools/reference.py`, whose `point_mul` reduces `k` modulo `N` first; its defect is a vacuous order assertion, not a fixed 521-bit loop. The duplicate check listed sibling open tasks (TASK-166517, TASK-166618, TASK-166619, TASK-166522 etc.), none marked duplicate and none a record.


## Script check_point_mul.py

```python
import importlib.util, pathlib, sys
refpath = pathlib.Path('pins/BitcoinWaystone--bips-4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/reference.py')
spec = importlib.util.spec_from_file_location('ref', refpath)
ref = importlib.util.module_from_spec(spec)
spec.loader.exec_module(ref)
p, n, G = ref.p, ref.n, ref.G
print('p.bit_length =', p.bit_length())
print('n.bit_length =', n.bit_length())
print('n < 2^521 =', n < 2**521)
print('2^521 mod n == 2^521 - n =', (2**521) % n == 2**521 - n)
print('2^521 - n =', hex(2**521 - n))
# point_mul results
Rn = ref.point_mul(G, n)
R521 = ref.point_mul(G, 2**521)
Rred = ref.point_mul(G, (2**521) % n)
print('point_mul(G, n) is None =', Rn is None)
print('point_mul(G, 2^521) is None =', R521 is None)
print('point_mul(G, 2^521 % n) is None =', Rred is None)
print('R521 == Rred =', R521 == Rred)
print('point_mul(G, 2^521 % n) == point_mul(G, 2^521 - n) =', Rred == ref.point_mul(G, 2**521 - n))
# truncation sweep on a few integers >= 2^521
for k in [2**521, 2**521 + 1, 2**521 + n, 2**522, 2**600 + 12345, (2**128)*(n-1)]:
    lhs = ref.point_mul(G, k)
    trunc = ref.point_mul(G, k % 2**521)
    true_red = ref.point_mul(G, k % n)
    print(f'k={k if k<10**12 else hex(k)[:20]+"..."} bits={k.bit_length()}: truncated_match={(lhs==trunc)}, differs_from_mod_n={(lhs!=true_red)}')
# check all callsites in reference.py scalar argument bit lengths by source inspection? print max allowed by encodings
print('s < n and e < 2^256, k,d < n: all < 2^521 =', max(n.bit_length(), 256) <= 521)
# batch sum example
s1, s2, a2 = 1, n-1, 2**128-1
S = s1 + a2*s2
print('BatchVerify example S bit_length =', S.bit_length(), 'S >= 2^521 =', S >= 2**521)
print('point_mul(G,S) == point_mul(G,S%2^521) =', ref.point_mul(G,S)==ref.point_mul(G,S%2**521))
print('point_mul(G,S) == point_mul(G,S%n) =', ref.point_mul(G,S)==ref.point_mul(G,S%n))
# Recursive halving point_mul as written in Lean lines 303-306 / Rocq lines 398-410
def lean_point_mul(k, P):
    if k == 0:
        return None
    if k % 2 == 1:
        return ref.point_add(P, lean_point_mul(k // 2, ref.point_add(P, P)))
    return lean_point_mul(k // 2, ref.point_add(P, P))
print('lean_point_mul(G, 2^521) == Reference.point_mul(G, 2^521 % n) =',
      lean_point_mul(2**521, G) == Rred)
print('lean_point_mul(G, 2^521) is None =', lean_point_mul(2**521, G) is None)
print('lean_point_mul(G, 2^521) == Reference.point_mul(G, 2^521) =',
      lean_point_mul(2**521, G) == R521)
```
