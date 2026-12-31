---
id: FND-358501
type: finding
title: TestVectors.lean silently maps unknown cXOF names to xSHA256 and unknown results to false
summary: TestVectors.lean lines 50-53 map unknown cXOF names to xSHA256 and line 57 maps results other than TRUE to false; test-vectors-to-rocq.py lines 85-86 and 92 raise KeyError, so malformed vector labels are silently accepted when the computation matches the default.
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
task: TASK-166757
lease: LSE-410113
finding_type: impl-bug
claim: In bip-schnorr-secp521r1/spec/lean4/TestVectors.lean at commit 4e6529a7e412a38498730c7822c78ea8332fe367, any cXOF name other than cSHAKE128 or SHAKE128 is silently mapped to xSHA256 (lines 50-53) and any verification result string other than TRUE is silently mapped to false (line 57), whereas test-vectors-to-rocq.py (lines 85-86 and 92) raises KeyError on the same inputs and the BIP restricts the cXOF column to xSHA256, cSHAKE128, or SHAKE128 (line 326).
targets:
- SPC-waystone-pr3-test-vectors
- SPC-waystone-pr3-lean4-spec
claimed_severity: low
severity_argument: 'Low: the defect is confined to the offline test scripts and affects only malformed vector columns; it cannot alter signature validity, computed verification results on well-formed rows, or key secrecy. A corrupt CSV row with an unrecognized cXOF or result label can be accepted without an error by TestVectors.lean while test-vectors-to-rocq.py aborts, which is a concrete default-used-in-silence and edge-case non-interoperability consequence for anyone editing the vector suite (low row: deviation with no plausible path to a broken property; test-only code and a rare trigger do not make it harmless).'
assumptions:
- Read-only inspection and execution of the pinned BitcoinWaystone/bips files at commit 4e6529a7e412a38498730c7822c78ea8332fe367; no Lean toolchain is installed, so TestVectors.lean behavior was read from source and the Python generator behavior was executed on mutated copies of test-vectors.csv.
- A malformed vector row means a CSV row whose cXOF or verification result token is outside the strings the BIP and vector generator define; the pinned test-vectors.csv itself contains only valid tokens.
evidence: Pinned commit 4e6529a7e412a38498730c7822c78ea8332fe367 (PIN-EXT-ext-waystone-pr3-secp521r1). bip-schnorr-secp521r1.md line 326 states the cXOF column contains "xSHA256", "cSHAKE128", or "SHAKE128"; lines 328-329 say cXOF and verification result are empty for verify-only and invalid-secret-key rows. TestVectors.lean (blob e68c3c2542e4ffe9c34e3d6841a0e18fec99ee5d) lines 50-53 default unknown cXOF to xSHA256 and line 57 treats result != "TRUE" as false, skipping only rows where pk is empty (lines 35-44) and reading cXOF only when sk is nonempty (line 46), matching the CSV's empty columns. test-vectors-to-rocq.py (blob 5b91ad92ab7d70f4cac26f214af90de07bf125da) lines 85-86 raise KeyError on unknown cxof when pk and sk are nonempty and line 92 raises KeyError on unknown result for every row with pk nonempty; line 78 skips pk-empty rows. test-vectors.csv (blob 19e3b5c375ef343b4fcf527fca55dc70e9d5fa51) has 103 rows with cXOF values only {'', xSHA256, cSHAKE128, SHAKE128} and result values
  only {'', TRUE, FALSE}. test-vectors.py line 290 writes only TRUE/FALSE; reference.py line 354 raises KeyError on unknown cxof (line 343 also treats result == 'TRUE' as the default). Script check_lookup.py ran the pinned generator main() on the unmodified CSV (no error), on the first signing row with cXOF changed to 'xSHA256 ' (KeyError('xSHA256 ')), with result changed to 'true' (KeyError('true')), and on a verify-only row with result changed to 'FALSE ' (KeyError('FALSE ')); it also printed the source-derived Lean branch results (unknown -> xSHA256 / false). The lead's line numbers 84-85 and 91 are off by one from the pinned file; the lookups are at lines 85-86 and 92.
finder_confidence: 0.96
prior_art: Nothing in context/records, context/similar.md, context/graveyard.md or the duplicate check concerns TestVectors.lean or the test-vectors-to-rocq.py dictionary lookups. FND-016009 and FND-307314 are KeyError findings in unrelated repositories; FND-053420 and GRV-213254 concern other targets. No prior record answers this question or reports this defect.
pins:
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/spec/lean4/TestVectors.lean
  blob: e68c3c2542e4ffe9c34e3d6841a0e18fec99ee5d
  lines: 50-57
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/lean4/TestVectors.lean#L50-L57
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/spec/rocq/test-vectors-to-rocq.py
  blob: 5b91ad92ab7d70f4cac26f214af90de07bf125da
  lines: 85-92
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/rocq/test-vectors-to-rocq.py#L85-L92
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1.md
  blob: b80141c52cb872323be3912cfe3435a066ace341
  lines: 318-329
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1.md#L318-L329
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/test-vectors.csv
  blob: 19e3b5c375ef343b4fcf527fca55dc70e9d5fa51
  lines: 1-104
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/test-vectors.csv#L1-L104
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/reference.py
  blob: f72163cf3874a793a030723451eb064e5e990e71
  lines: 343-354
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/reference.py#L343-L354
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/test-vectors.py
  blob: 5077ba93a80ddb587c9e74561c02c623d599dc5b
  lines: 288-291
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/test-vectors.py#L288-L291
links:
- type: about
  target: SPC-waystone-pr3-test-vectors
- type: cites
  target: FND-016009
- type: cites
  target: FND-307314
- type: cites
  target: FND-053420
- type: cites
  target: GRV-213254
---

# TestVectors.lean silently maps unknown cXOF names to xSHA256 and unknown results to false

## What the text says

The BIP says the cXOF column of the test vector file contains xSHA256, cSHAKE128, or SHAKE128, and the vector generator writes only TRUE or FALSE in the verification result column. The Rocq generator looks up each cXOF name and result string and raises KeyError for any other value (test-vectors-to-rocq.py, lines 85-86 and 92). TestVectors.lean instead checks the specification against the same CSV file (lines 33-60).

## The issue

In TestVectors.lean lines 50-53, any cXOF string other than cSHAKE128 or SHAKE128 falls through to xSHA256, and at line 57 any result string other than TRUE becomes false. Thus a row whose cXOF or result value is not one of the defined strings is interpreted as xSHA256 or false rather than rejected, unlike the Rocq generator, which raises KeyError on the same input. This is a defect in TestVectors.lean only, not in the specification or the vector file.

## Does it matter

An implementer who edits or regenerates the test vector CSV and runs TestVectors.lean can have a cXOF value outside the three names or a result value outside TRUE and FALSE accepted without a diagnostic whenever the row's computation matches the default. The signature and verification checks still run, so no cryptographic property or consensus rule is affected; the consequence is limited to the test scripts.

## What would fix it

Reject any cXOF string outside the three defined names and any result string outside TRUE and FALSE with an explicit error, matching the lookups in test-vectors-to-rocq.py and the cXOF lookup in reference.py (line 354).

## Words I introduce

None.

# Working notes: TASK-166757 (LSE-410113)

Question: do the dictionary lookups in `test-vectors-to-rocq.py` reject typos that
`TestVectors.lean` silently defaults?

Sources examined (all PIN-EXT-ext-waystone-pr3-secp521r1, BitcoinWaystone/bips at
commit 4e6529a7e412a38498730c7822c78ea8332fe367):

| file | git blob | lines checked |
|---|---|---|
| `bip-schnorr-secp521r1/spec/rocq/test-vectors-to-rocq.py` | 5b91ad92ab7d70f4cac26f214af90de07bf125da | 59-94, 112-126 |
| `bip-schnorr-secp521r1/spec/lean4/TestVectors.lean` | e68c3c2542e4ffe9c34e3d6841a0e18fec99ee5d | 33-60, 75-83 |
| `bip-schnorr-secp521r1/test-vectors.csv` | 19e3b5c375ef343b4fcf527fca55dc70e9d5fa51 | 1-104 (103 data rows) |
| `bip-schnorr-secp521r1.md` | b80141c52cb872323be3912cfe3435a066ace341 | 318-329 |
| `bip-schnorr-secp521r1/reference.py` | f72163cf3874a793a030723451eb064e5e990e71 | 320-375 |
| `bip-schnorr-secp521r1/test-vectors.py` | 5077ba93a80ddb587c9e74561c02c623d599dc5b | 288-291 |

## Answer to the question

Yes, for every row where the lookup runs:

- `test-vectors-to-rocq.py` lines 85-86:
  `sign = {'xSHA256': 'Sign', 'cSHAKE128': 'Sign_with cxof_cshake128', 'SHAKE128': 'Sign_with cxof_shake128'}[cxof]`
  is executed only when `pk != ''` (line 64) and `sk != ''` (line 82), and raises
  `KeyError` on any other `cxof` value.
- `test-vectors-to-rocq.py` line 92:
  `expected = {'TRUE': 'true', 'FALSE': 'false'}[result]`
  is executed for every row with `pk != ''` and raises `KeyError` on any other
  `result` value.
- `TestVectors.lean` lines 50-53: `cxof` is evaluated only when `pk != ''` (line 35)
  and `sk != ''` (line 46). `"cSHAKE128"` -> `cxof_cshake128`, `"SHAKE128"` ->
  `cxof_shake128`, everything else -> `xSHA256`.
- `TestVectors.lean` line 57: `let expected := result == "TRUE"`. Any result string
  other than `"TRUE"` (including `"FALSE"`, `"true"`, trailing whitespace, anything)
  becomes `false`.

So the Python lookups reject, and the Lean checker silently maps an unknown cXOF
name to xSHA256 and an unknown result string to false.

Line-number note: the task text gives 84-85 and 91, but in the pinned file the
lookups are at 85-86 and 92 (the lead is off by one; the range 84-92 covers them).
The line count of the pinned file is 131, matching sources.txt.

## Pinned CSV contents

Header: `index,secret key,public key,cXOF,aux_rand,message,signature,verification result,comment`

103 rows:

- 66 signing rows: pk nonempty, sk nonempty, cXOF one of xSHA256/cSHAKE128/SHAKE128
  (22 each), result TRUE.
- 25 verify-only rows: pk nonempty, sk empty, cXOF empty; 24 result FALSE, 1 result TRUE.
- 12 invalid-secret-key rows: pk empty, sk nonempty, cXOF empty, result empty.

BIP lines 326-329 document exactly those column domains and the empty columns for
verify-only and invalid-secret-key vectors. `test-vectors.py` line 290 emits only
`TRUE`/`FALSE` for a non-None result (`None` only for the invalid-secret-key rows).
`reference.py` line 343 uses `result_str == 'TRUE'` (same silent default as Lean),
while line 354 uses `cxofs[cxof_name]` and raises `KeyError` on an unknown cXOF.

## Reproduction

`python3 check_lookup.py` (in this folder) imports the pinned generator and runs
`main()` on copies of the pinned CSV, redirecting its stdout. Output: base CSV
produces no error; changing row 1 cXOF from `xSHA256` to `xSHA256 ` produces
`KeyError('xSHA256 ')`; changing row 1 result from `TRUE` to `true` produces
`KeyError('true')`; changing a verify-only row result from `TRUE` to `FALSE `
produces `KeyError('FALSE ')`. It also prints the source-derived Lean branch
results. No Lean binary is installed in the sandbox, so the Lean side is source
reading, not execution.

## Why this is a finding and not a null result

- Written requirement: BIP line 326 fixes the cXOF column to exactly xSHA256,
  cSHAKE128, or SHAKE128; test-vectors.py line 290 fixes the verification result
  column to TRUE or FALSE. TestVectors.lean accepts tokens outside those sets by
  silently substituting xSHA256 or false.
- Corrupt fixture accepted: a CSV row with cXOF `"xSHA256 "` (typo for xSHA256) and
  an xSHA256 signature, or a row with an invalid signature and result `"true"` or
  `"FALSE "`, passes TestVectors.lean with no diagnostic, while the Rocq generator
  raises KeyError on the same file. A row actually produced by cSHAKE128/SHAKE128
  with a misspelled cXOF would fail the signature comparison under the xSHA256
  default, so the silent acceptance is limited to mislabelled rows whose computation
  already matches the default, plus any non-TRUE token on a FALSE row.
- No test exercises the malformed-token paths: pinned CSV contains only valid
  tokens, and TestVectors.lean has no assertion checking the raw token domain.

Severity: low. Offline test-harness code; a default used in silence on malformed
input; no signature-validity, consensus, or key-secrecy effect. Matches the low row
("deviation with no plausible path to a broken property; edge-case
non-interoperability with no security effect"). Not informational because it is an
actual defaulting behavior on a named input, not merely an absent test.

## Prior work

Read all six records in context/records (FND-307314, FND-016009, FND-193615,
GRV-213254, GRV-120802, FND-053420), context/similar.md, context/graveyard.md, and
context/4-duplicate_check.json. None concerns TestVectors.lean or this lookup
question. The nearby duplicate-check tasks (e.g. TASK-166755, TASK-166760,
TASK-166788) are open, unanswered questions about other lines/topics.


## Script check_lookup.py

```python
import csv, hashlib, importlib.util, io, contextlib
from pathlib import Path

PIN = Path('pins/BitcoinWaystone--bips-4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1')
ROCQ = PIN/'spec/rocq/test-vectors-to-rocq.py'
LEAN = PIN/'spec/lean4/TestVectors.lean'
CSV = PIN/'test-vectors.csv'
POINT = PIN/'point-test-vectors.csv'

def sha1(p): return hashlib.sha1(p.read_bytes()).hexdigest()
def blob(p):
    b = p.read_bytes()
    return hashlib.sha1(b'blob %d\0' % len(b) + b).hexdigest()

for p in [ROCQ, LEAN, CSV, POINT]:
    print(p.name, 'sha1', sha1(p), 'git-blob', blob(p))

print('\nExact relevant lines:')
for p, lo, hi in [(ROCQ, 82, 94), (LEAN, 33, 60)]:
    for i, line in enumerate(p.read_text().splitlines(), 1):
        if lo <= i <= hi:
            print(f'{p.name}:{i}: {line}')

rows = list(csv.reader(CSV.open()))
print('\nCSV header:', rows[0])
print('cXOF field values:', sorted({r[3] for r in rows[1:]}))
print('result field values:', sorted({r[7] for r in rows[1:]}))
print('rows:', len(rows)-1)
from collections import Counter
print('row classes:', Counter(
    ('pk' if r[2] else 'pk_empty', 'sk' if r[1] else 'sk_empty',
     'cxof='+(r[3] or '<empty>'), 'res='+(r[7] or '<empty>'))
    for r in rows[1:]))

spec = importlib.util.spec_from_file_location('tv', ROCQ)
tv = importlib.util.module_from_spec(spec); spec.loader.exec_module(tv)

work = Path('tmp_check'); work.mkdir(exist_ok=True)
pt = work/'point.csv'; pt.write_bytes(POINT.read_bytes())

def run_case(name, mutate=None):
    rs = list(csv.reader(CSV.open(newline='')))
    if mutate: mutate(rs)
    sig = work/f'{name}.csv'
    with sig.open('w', newline='') as f:
        csv.writer(f).writerows(rs)
    try:
        with contextlib.redirect_stdout(io.StringIO()):
            tv.main(str(sig), str(pt))
        print(f'{name}: NO ERROR')
    except Exception as e:
        print(f'{name}: {type(e).__name__}({e!r})')

def mut_cxof(rs): rs[1][3] = 'xSHA256 '
def mut_res(rs): rs[1][7] = 'true'
def mut_res_vo(rs):
    for r in rs[1:]:
        if r[1] == '' and r[2] != '':
            r[7] = 'FALSE '; break

print('\nRocq generator behaviour:')
run_case('base')
run_case('cxof_typo', mut_cxof)
run_case('result_typo', mut_res)
run_case('verifyonly_result_typo', mut_res_vo)

print('\nLean TestVectors.lean mapping (lines 50-53, 57) for those tokens:')
lean_cxof = lambda s: 'cxof_cshake128' if s=='cSHAKE128' else ('cxof_shake128' if s=='SHAKE128' else 'xSHA256')
lean_result = lambda s: s == 'TRUE'
for t in ['xSHA256', 'cSHAKE128', 'SHAKE128', 'xSHA256 ', 'xsHA256']:
    print(' cXOF', repr(t), '->', lean_cxof(t))
for t in ['TRUE', 'FALSE', 'true', 'FALSE ', '', 'yes']:
    print(' result', repr(t), '->', lean_result(t))
```
