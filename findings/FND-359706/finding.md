---
id: FND-359706
type: finding
title: Truncated CSV rows silently pass the Lean point-vector check
summary: TestVectors.lean indexes rows with row[i]! without checking row width; Lean's get! returns an empty string past the end, so a short point row has X = "" and point_from_bytes returns none, matching expected none and reporting no failure. Short signature rows likewise pass. Committed CSVs are clean.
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
task: TASK-166916
lease: LSE-411332
finding_type: impl-bug
claim: At PIN-EXT-ext-waystone-pr3-secp521r1, TestVectors.lean lines 76-83 (with readRows lines 18-22) index point rows with row[0]! to row[3]! without checking row width; Lean's get! returns an empty string past the end, so a truncated point row with a missing or malformed encoded point yields X = "" and P = none, matching expected = none and leaving failures at 0. Lines 32-61 apply the same defaulting to test-vectors.csv, where a short row can enter the empty-public-key branch or produce expected = false.
targets:
- SPC-waystone-pr3-lean4-spec
- SPC-waystone-pr3-test-vectors
claimed_severity: low
severity_argument: 'Low under policy/severity.yaml: a deviation in the Lean test program with no plausible path to a broken cryptographic or consensus property. On a corrupted or truncated point-test-vectors.csv row whose encoded point is missing or malformed, the program prints 0 failures and exits 0 while counting the row as a checked negative vector; the same defaulting affects short test-vectors.csv rows. The committed files are well formed and report 0 failures. The wrong value is a successful summary in the test helper, with no effect on the specification or on any signature or verification result.'
assumptions:
- Lean 4 Array.get! returns the Inhabited default for an out-of-bounds index, which for String is the empty string; no Lean toolchain is installed in the sandbox, so this was taken from Lean 4 semantics and modeled in check_rows.py.
- point_from_bytes rejects any input whose length is not 66 bytes, so an empty or short unhex result yields none (Secp521r1Schnorr.lean lines 343-352).
- The committed point-test-vectors.csv and test-vectors.csv were not modified; malformed rows were modeled only in the script.
evidence: 'Pinned files at BitcoinWaystone/bips commit 4e6529a7e412a38498730c7822c78ea8332fe367 (PIN-EXT-ext-waystone-pr3-secp521r1): bip-schnorr-secp521r1/spec/lean4/TestVectors.lean (blob e68c3c2542e4ffe9c34e3d6841a0e18fec99ee5d), lines 18-22 readRows, 32-61 signature loop, 75-84 point loop; bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean (blob 6f7e5214068f05ca13903cb59fdc33bdf378f653), lines 343-352 point_from_bytes; bip-schnorr-secp521r1/point-test-vectors.csv (blob 853f2742c462aac7bb69d3df2c5c1b12f9f0d480), lines 1-14; bip-schnorr-secp521r1/test-vectors.csv (blob 19e3b5c375ef343b4fcf527fca55dc70e9d5fa51), lines 1-104; bip-schnorr-secp521r1/reference.py lines 319-405 and spec/rocq/test-vectors-to-rocq.py lines 66-130 use strict named-column unpacking, so a short row raises instead of defaulting. Clean-room script check_rows.py modeled readRows, unhex, point_from_bytes and point_to_bytes: all 13 committed point rows (field counts 5, 6, 7) report no failure; malformed rows [''13''],
  [''13'',''''], [''13'',''dead''], and [''13'', <66-byte invalid header>] all yield P = none, expected = none, REPORTS_FAILURE = False; [''13'', <valid 66-byte point encoding>] yields P = some, expected = none, REPORTS_FAILURE = True. A one-field signature row ''13'' has pk = "", sk length 0 and aux length 0, so PubKey and Sign (requiring 66-byte scalar and 32-byte aux, Secp521r1Schnorr.lean lines 354-365 and 406-410) return none and the blank-public-key branch counts no failure. Commands: python3 check_rows.py; git hash-object on the four pinned files.'
finder_confidence: 0.93
prior_art: No record targets SPC-waystone-pr3-lean4-spec or SPC-waystone-pr3-test-vectors; grep of findings/ and graveyard/ for waystone-pr3, TestVectors.lean, and row[2]/row[1] found no matching record. FND-239175 reports malformed rows counted as passing by the C vector verifier on another target; FND-056065 and FND-087520 cover malformed fixtures reaching span/index accesses in other test harnesses, and FND-207969 covers a different Lean Test/Vectors.lean on another project. None addresses this Lean CSV reader.
pins:
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/spec/lean4/TestVectors.lean
  blob: e68c3c2542e4ffe9c34e3d6841a0e18fec99ee5d
  lines: 18-22
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/lean4/TestVectors.lean#L18-L22
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/spec/lean4/TestVectors.lean
  blob: e68c3c2542e4ffe9c34e3d6841a0e18fec99ee5d
  lines: 75-84
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/lean4/TestVectors.lean#L75-L84
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/spec/lean4/TestVectors.lean
  blob: e68c3c2542e4ffe9c34e3d6841a0e18fec99ee5d
  lines: 32-61
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/lean4/TestVectors.lean#L32-L61
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean
  blob: 6f7e5214068f05ca13903cb59fdc33bdf378f653
  lines: 343-352
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean#L343-L352
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/point-test-vectors.csv
  blob: 853f2742c462aac7bb69d3df2c5c1b12f9f0d480
  lines: 1-14
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/point-test-vectors.csv#L1-L14
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/test-vectors.csv
  blob: 19e3b5c375ef343b4fcf527fca55dc70e9d5fa51
  lines: 1-104
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/test-vectors.csv#L1-L104
links:
- type: about
  target: SPC-waystone-pr3-lean4-spec
- type: cites
  target: FND-239175
- type: cites
  target: FND-056065
- type: cites
  target: FND-087520
- type: cites
  target: FND-207969
- type: cites
  target: FND-357795
---

# Truncated CSV rows silently pass the Lean point-vector check

## What the text says

The Lean vector checker drops the header, splits each line at commas, and says only the comment column may contain commas. It reads a point row as index, encoded point, X and Y through row[0]! to row[3]!. An empty X means point_from_bytes should return none, and a row fails only when the decoded point differs or does not re-encode to the input bytes (TestVectors.lean, lines 18-22 and 76-83).

## The issue

This concerns the Lean test program, not the scheme. Lean's row[i]! returns the empty string past the end of a row, and lines 77-81 never check that the four named columns exist. A short point row, such as a bare index or an index with a short encoded point, therefore has X = "" and point_from_bytes returns none; none equals none, so the row silently counts as a passing negative vector. Lines 33-61 similarly default missing signature-row columns to the empty-public-key or expected-false case. The companion Python checker rejects short rows by unpacking the named columns.

## Does it matter

A corrupted or truncated vector file can make the program print zero failures and exit successfully while counting malformed rows as checked negative vectors. The committed point and signature files have all columns and report zero failures.

## What would fix it

Before indexing, check that at least the four point-row fields, or eight signature-row fields, are present, and report a failure when a row is shorter. Empty X, empty public key and FALSE should count only when that column exists.

## Words I introduce

short row: a row with fewer comma-separated fields than the columns the program reads.

# Working notes: LSE-411332 / TASK-166916

Baseline R4, target `PIN-EXT-ext-waystone-pr3-secp521r1` (BitcoinWaystone/bips at
`4e6529a7e412a38498730c7822c78ea8332fe367`). No record in `context/records/` or in
`findings` + `graveyard` targets this pin's `TestVectors.lean`
or `point-test-vectors.csv` reader.

## Pinned files and blob hashes (git hash-object)

| file | blob |
|---|---|
| `bip-schnorr-secp521r1/spec/lean4/TestVectors.lean` | `e68c3c2542e4ffe9c34e3d6841a0e18fec99ee5d` |
| `bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean` | `6f7e5214068f05ca13903cb59fdc33bdf378f653` |
| `bip-schnorr-secp521r1/point-test-vectors.csv` | `853f2742c462aac7bb69d3df2c5c1b12f9f0d480` |
| `bip-schnorr-secp521r1/test-vectors.csv` | `19e3b5c375ef343b4fcf527fca55dc70e9d5fa51` |

## What the source does

`TestVectors.lean` lines 18-22:

```
/-- The rows of a CSV file without its header, split at commas. Only the last
    column (the comment) may contain commas. -/
def readRows (path : String) : IO (List (Array String)) := do
  let lines := ((← IO.FS.readFile path).splitOn "\n").filter (· ≠ "")
  return (lines.drop 1).map fun line => (line.splitOn ",").toArray
```

There is no row-width check. The point loop, lines 75-84:

```
  let pointRows ← readRows pointPath
  for row in pointRows do
    let (index, encoded, X, Y) := (row[0]!, unhex row[1]!, row[2]!, row[3]!)
    let expected := if X == "" then none else
      some (Point.affine (int_from_bytes (unhex X)) (int_from_bytes (unhex Y)))
    let P := point_from_bytes encoded
    if P ≠ expected ∨ (P.map point_to_bytes |>.getD encoded) ≠ encoded then
      IO.println s!"Point test vector #{index}: point_from_bytes gives an unexpected result"
      failures := failures + 1
  IO.println s!"{sigRows.length} test vectors and {pointRows.length} point test vectors checked, {failures} failures."
```

`row[i]!` is Lean's `Array.get!`, which returns `Inhabited.default` when `i` is
out of bounds; for `String` that default is `""`. Thus:

* missing encoded point -> `unhex "" = empty ByteArray` (line 12-16: `cs.size / 2 = 0`);
* missing X -> `X = ""` -> `expected = none`;
* `point_from_bytes` (Secp521r1Schnorr.lean lines 343-352) starts with
  `fail if len x ≠ 66`, so an empty or short encoded point gives `P = none`;
* `P ≠ expected` is `false`; `P.map point_to_bytes` is `none`, so
  `(none.getD encoded) ≠ encoded` is `false` (assuming `encoded` is identity);
* no `failures` increment, but the row is still counted in `pointRows.length`.

The only exception in the `≤ 2`-column case is when `row[1]!` is a 66-byte
valid point encoding: then `P = some ...` but `expected = none`, so the row
*fails*. A 3-column row with explicit empty X behaves like a 2-column row;
with non-empty X it computes `expected = some (Point.affine x 0)` (missing Y
defaults to 0) and usually fails.

The signature loop has the same pattern at lines 32-61. With fewer than 8
fields, `pk = row[2]!` defaults to `""` and enters the "invalid secret key"
branch (lines 35-44); `PubKey` and `Sign` fail on empty/short key or aux
(`scalar_from_bytes_nonzero_checked` requires 66 bytes, `Sign` requires 32-byte
`a`), so both assertions pass. With `pk` nonempty and `row[7]!` missing,
`expected = false`; a malformed signature verifies false, so the row passes.
This is modelled by the script for a one-field row.

Companion implementations reject short rows: `reference.py` lines 319-405
unpack `(index, seckey_hex, pubkey_hex, cxof_name, aux_rand_hex, msg_hex,
sig_hex, result_str, comment) = row` and `(index, point_hex, x_hex, y_hex,
comment) = row`; `spec/rocq/test-vectors-to-rocq.py` lines 66-130 unpacks the
same tuples. Python raises `ValueError` on a short row, so the Lean harness is
the odd one out.

## Script output (`python3 check_rows.py`)

Committed files:
* 13 point rows, field counts {5, 6, 7} (extra fields from commas in comments),
  all report no failure in the clean-room model;
* 103 signature rows, field counts {9, 10, 11}.

Malformed point-row cases (clean-room model of `readRows`, `unhex`,
`point_from_bytes`, `point_to_bytes`):

| row fields | P | expected | reports failure |
|---|---|---|---|
| `["13"]` | none | none | no (passes) |
| `["13", ""]` | none | none | no (passes) |
| `["13", "dead"]` | none | none | no (passes) |
| `["13", <66-byte header 0>]` | none | none | no (passes) |
| `["13", <valid point encoding>]` | some | none | yes |
| `["13", <66-byte header 0>, "", ""]` | none | none | no (passes) |

So the lead's hypothesis is confirmed for a truncated line whose `row[1]!` is
missing, short or an invalid 66-byte encoding. It is not true for a 2-column
line carrying a valid 66-byte point encoding, which fails the comparison.

## Verification boundary

No Lean toolchain (`lean`, `lake`) is installed in the sandbox, and contributor
code was not executed. The `Array.get!` default-to-`""` behaviour was taken from
Lean 4 core semantics and modelled in Python (`check_rows.py`). The test-vector
CSV parsing, point decoding arithmetic and re-encoding were reimplemented from
the pinned Lean source. The published CSV files were not modified.


## Script check_rows.py

```python
#!/usr/bin/env python3
"""Re-check the row parsing and point_from_bytes logic of
bip-schnorr-secp521r1/spec/lean4/TestVectors.lean (PIN-EXT-ext-waystone-pr3-secp521r1)
against clean-room models of the Lean functions in Secp521r1Schnorr.lean."""
import os, sys

BASE = "pins/BitcoinWaystone--bips-4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1"
p = (1 << 521) - 1
b = 0x0051953eb9618e1c9a1f929a21a0b68540eea2da725b99b315f3b8b489918ef109e156193951ec7e937b1652c0bd3bb1bf073573df883d2c34f1ef451fd46b503f00
n = 0x01fffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffa51868783bf2f966b7fcc0148f709a5d03bb5c9b8899c47aebb6fb71e91386409

def unhex(s):
    # Lean TestVectors.unhex: pairs of chars, digit lowercases else -'a'+10
    cs = list(s)
    out = []
    for i in range(len(cs)//2):
        def digit(c):
            if c.isdigit():
                return ord(c) - ord('0')
            return ord(c.lower()) - ord('a') + 10
        out.append((16 * digit(cs[2*i]) + digit(cs[2*i+1])) & 0xff)
    return bytes(out)

def int_from_bytes(bs):
    x = 0
    for byte in bs:
        x = 256 * x + byte
    return x

def int_to_bytes(x, l):
    return bytes((x >> (8 * (l - 1 - i))) & 0xff for i in range(l))

def mod_p(x): return x % p

def point_from_bytes(x):
    if len(x) != 66: return None
    h = int_from_bytes(x[0:1])
    if h < 8 or h > 11: return None
    u = int_from_bytes(int_to_bytes(h & 1, 1) + x[1:66])
    if u >= p: return None
    c = (pow(u, 3, p) - 3*u + b) % p
    y = pow(c, (p + 1)//4, p)
    if c != (y*y) % p: return None
    if (y & 1) == ((h >> 1) & 1):
        yy = y
    else:
        yy = p - y
    return (u, yy)

def point_to_bytes(pt):
    if pt is None:  # .infinity
        return int_to_bytes(9, 1) + int_to_bytes(n, 66)[1:66]
    x, y = pt
    return int_to_bytes(8 + 2*(y & 1) + (x >> 520), 1) + int_to_bytes(x, 66)[1:66]

def read_rows(path):
    with open(path) as f:
        lines = [l for l in f.read().split("\n") if l != ""]
    return [line.split(",") for line in lines[1:]]

def field(row, i):
    # Lean Array.get! returns Inhabited.default ("" for String) out of bounds
    return row[i] if i < len(row) else ""

def point_row_condition(row):
    index = field(row, 0)
    encoded = unhex(field(row, 1))
    X = field(row, 2)
    Y = field(row, 3)
    expected = None if X == "" else (int_from_bytes(unhex(X)), int_from_bytes(unhex(Y)))
    P = point_from_bytes(encoded)
    cond_fail = (P != expected) or ((point_to_bytes(P) if P is not None else encoded) != encoded)
    return {
        "index": index, "nfields": len(row), "encoded_len": len(encoded),
        "X": X, "P_is_none": P is None,
        "expected_is_none": expected is None,
        "fails": cond_fail,
    }

point_path = os.path.join(BASE, "point-test-vectors.csv")
sig_path = os.path.join(BASE, "test-vectors.csv")
prows = read_rows(point_path)
srows = read_rows(sig_path)
print("committed point rows:", len(prows), "field counts:", sorted(set(len(r) for r in prows)))
print("committed sig rows:", len(srows), "field counts:", sorted(set(len(r) for r in srows)))
# committed point rows under model
pfail = sum(point_row_condition(r)["fails"] for r in prows)
print("committed point rows that would report failure (model):", pfail)

# A real valid point row encoded value from row index 0
valid_encoded = prows[0][1]
print("valid_encoded len bytes:", len(unhex(valid_encoded)))
cases = [
    ["13"],
    ["13", ""],
    ["13", "dead"],
    ["13", valid_encoded],
    ["13", "00"*66],
    ["13", "00"*66, ""],
    ["13", "00"*66, "", ""],
    ["13", "00"*66, "00"*66, "00"*66, "comment"],
]
print("\n-- malformed point rows --")
for row in cases:
    r = point_row_condition(row)
    print(repr(row[:2]), "nfields=", r["nfields"], "enc_len=", r["encoded_len"],
          "X_is_empty=", r["X"]=="", "P_is_none=", r["P_is_none"],
          "expected_is_none=", r["expected_is_none"], "REPORTS_FAILURE=", r["fails"])

# Point-row outcome for one-field line and truncated real line
print("\nOutcome of a one-field line '13' in point CSV:",
      "PASS" if not point_row_condition(["13"])["fails"] else "FAIL")
print("Outcome of '13,dead' (2 fields):",
      "PASS" if not point_row_condition(["13", "dead"])["fails"] else "FAIL")
print("Outcome of 2-field row with valid 66-byte point encoding:",
      "PASS" if not point_row_condition(["13", valid_encoded])["fails"] else "FAIL")

# Sig-row check for empty pk branch: PubKey/Sign from the spec fail for empty sk
# scalar_from_bytes_nonzero_checked requires len 66 and nonzero; a is required len 32
print("\nSig CSV one-field row '13': pk field is '' -> blank-pk branch;")
print("  unhex(sk) len =", len(unhex(field(["13"], 1))), "(needs 66; fails)")
print("  unhex(aux) len =", len(unhex(field(["13"], 4))), "(needs 32; fails)")
print("  PubKey/ Sign return none, so both blank-pk assertions pass and no failure is counted.")
```

## Records on this target

Added by the operator's tooling on 2026-12-31: FND-357795 is an earlier record on this target. This record was written without it and is not compared with it here.
