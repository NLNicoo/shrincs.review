---
id: FND-358750
type: finding
title: Rocq test-vector hex decoder silently accepts odd-length and non-hex input
summary: 'In test-vectors-to-rocq.py, the generated Rocq unhex/hex_digit decoder and its Python emitter perform no hex validation: odd-length strings drop their final character and non-hex ASCII characters map to arbitrary integers, so a malformed CSV cell silently yields a corrupted list Z.'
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
task: TASK-168582
lease: LSE-410372
finding_type: impl-bug
claim: At PIN-EXT-ext-waystone-pr3-secp521r1 commit 4e6529a7e412a38498730c7822c78ea8332fe367, bip-schnorr-secp521r1/spec/rocq/test-vectors-to-rocq.py lines 24-33 define hex_digit and unhex and lines 54-55 interpolate CSV cells into Rocq string literals without checking that each non-empty hex field is even-length and drawn from 0-9a-fA-F. An odd-length field silently drops its last character (unhex "abc" = [171]) and a non-hex character yields an arbitrary integer (':' -> 3, '[' -> 4, 'g' -> 16, '{' -> 36, space or 'G' -> -16; unhex "0g" = [16], unhex " G" = [-272]), so a malformed or edited CSV cell silently becomes a corrupted list Z in the generated TestVectors.v.
targets:
- SPC-waystone-pr3-rocq-spec-equiv
- SPC-waystone-pr3-test-vectors
claimed_severity: low
severity_argument: A contributor who edits or extends the CSV test vectors and leaves an odd-length or non-hexadecimal hex field gets a silently corrupted list Z in the generated TestVectors.v, with no error from the generator or the Rocq decoder; the resulting lemmas check different bytes and can still be proved. The pinned CSV files contain only valid even-length hex, so this is a test-helper input-validation defect with no security consequence and a rare trigger, matching the low row of policy/severity.yaml.
assumptions:
- The pinned CSV files in the same commit are the inputs passed by the Makefile at bip-schnorr-secp521r1/spec/rocq/Makefile lines 15-16; a contributor may edit or extend them.
- The Rocq definitions at lines 24-33 are the ones emitted into the generated TestVectors.v and checked by make in spec/rocq.
evidence: 'Files and blobs at PIN-EXT-ext-waystone-pr3-secp521r1 commit 4e6529a7e412a38498730c7822c78ea8332fe367: bip-schnorr-secp521r1/spec/rocq/test-vectors-to-rocq.py (blob 5b91ad92ab7d70f4cac26f214af90de07bf125da, lines 24-33, 54-55, 10-17), test-vectors.csv (blob 19e3b5c375ef343b4fcf527fca55dc70e9d5fa51, 103 rows), point-test-vectors.csv (blob 853f2742c462aac7bb69d3df2c5c1b12f9f0d480, 13 rows), spec/rocq/Makefile (blob a000d30f268734976a7b18df0531d54786ef2bde, lines 15-16). Checks run in the work folder against those pinned files: (1) coqc 8.20.1 on a local reproduction of the exact hex_digit/unhex definitions at bip-schnorr-secp521r1/spec/rocq/test-vectors-to-rocq.py lines 24-33 evaluated unhex "0a"=[10], "0A"=[10], "0g"=[16], "0z"=[35], "abc"=[171], "0:"=[3], "0["=[4], "0{"=[36], " G"=[-272], ""=[]; (2) a Python csv scan of both pinned CSV files found 438 and 25 non-empty hex cells respectively, all even-length and in 0-9a-fA-F, and running the pinned generator produced 454 unhex
  definitions with no malformed literal; (3) running the pinned generator on local CSV fixtures containing fields "abc" and "0g" exited 0 and emitted Definition m_0 : list Z := unhex "abc", Definition sig_0 := unhex "0g" and Definition point_0 := unhex "0g" with empty stderr; (4) the Lean checker at spec/lean4/TestVectors.lean lines 12-16 uses the same size/2 truncation and unvalidated digit map.'
finder_confidence: 0.97
prior_art: No finding or null result exists on this target; the six records available in context/records concern other implementations and were read as prior art only. The nearest are FND-186344 and FND-306399 (C hex parsers in Hashstone and Anthropic 000002 test drivers that silently truncate odd-length input), FND-120093 (libsecp521r1 reference.py hex loader accepting whitespace/duplicates), FND-007608 (Rue test generator emitting unvalidated hex literals) and FND-006491 (libshrincs KAT translator). None concerns test-vectors-to-rocq.py lines 24-33. The duplicate list contains two open lead questions, TASK-166750 and TASK-166751, which restate these same two unvalidated-parser questions but are tasks, not records; this finding answers them with the exact decoded values and the committed-corpus scan.
pins:
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/spec/rocq/test-vectors-to-rocq.py
  blob: 5b91ad92ab7d70f4cac26f214af90de07bf125da
  lines: 24-33
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/rocq/test-vectors-to-rocq.py#L24-L33
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/spec/rocq/test-vectors-to-rocq.py
  blob: 5b91ad92ab7d70f4cac26f214af90de07bf125da
  lines: 54-55
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/rocq/test-vectors-to-rocq.py#L54-L55
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/spec/rocq/test-vectors-to-rocq.py
  blob: 5b91ad92ab7d70f4cac26f214af90de07bf125da
  lines: 10-17
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/rocq/test-vectors-to-rocq.py#L10-L17
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/test-vectors.csv
  blob: 19e3b5c375ef343b4fcf527fca55dc70e9d5fa51
  lines: 1-104
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/test-vectors.csv#L1-L104
- pin: PIN-EXT-ext-waystone-pr3-secp521r1
  path: bip-schnorr-secp521r1/point-test-vectors.csv
  blob: 853f2742c462aac7bb69d3df2c5c1b12f9f0d480
  lines: 1-14
  permalink: https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/point-test-vectors.csv#L1-L14
links:
- type: about
  target: SPC-waystone-pr3-rocq-spec-equiv
- type: cites
  target: FND-186344
- type: cites
  target: FND-306399
- type: cites
  target: FND-120093
- type: cites
  target: FND-007608
- type: cites
  target: FND-006491
- type: cites
  target: FND-357941
---

# Rocq test-vector hex decoder silently accepts odd-length and non-hex input

## What the text says

Lines 24-33 define the Rocq functions hex_digit and unhex. hex_digit maps an ascii character to an integer by subtracting 48, 55, or 87; unhex pairs consecutive characters as 16 * hex_digit c1 + hex_digit c2 and returns the empty list for a final unpaired character. Its comment calls the result the byte array with the hexadecimal encoding s. Lines 54-55 write each CSV cell into a Rocq string literal unchecked.

## The issue

This concerns the Rocq test-vector generator, not the scheme itself. Neither the generated decoder nor the generator rejects non-hexadecimal input. An odd-length string drops its last character silently: unhex "abc" computes [171]. Non-hex ASCII characters produce arbitrary integers: ':' maps to 3, '[' to 4, 'g' to 16, '{' to 36, and space or 'G' to -16, so unhex "0g" returns [16] and unhex " G" returns [-272].

## Does it matter

The generated preamble says every lemma states a result on a test vector. A malformed or edited CSV cell with odd length, punctuation, or whitespace is accepted silently and becomes a different list Z, so lemmas check corrupted bytes and can still be proved. All stored cells are valid even-length hex, so the present build is unaffected; the fault appears when a vector file changes.

## What would fix it

Validate every non-empty hex field before emitting it: require an even number of characters from 0-9, a-f, and A-F, and fail otherwise. The Rocq decoder could also return an explicit error for invalid characters and odd lengths.

## Words I introduce

None.

# LSE-410372 — TASK-168582 working notes

**Baseline:** R4 (lease LSE-410372)
**Target:** SPC-waystone-pr3-rocq-spec-equiv (also relevant: SPC-waystone-pr3-test-vectors)
**Outcome:** finding (impl-bug, low)

## Lead

The lead asks how `spec/rocq/test-vectors-to-rocq.py` lines 24-33 handle odd-length hex strings
and non-hex ASCII punctuation: "silently dropping a trailing nibble via `| _ => []`" and
"computing bogus integer values outside `0..15` without failing", with the consequence that a
malformed CSV cell in `test-vectors.csv` would silently decode to a corrupted `list Z` in
`TestVectors.v`.

Lines 24-33 of that file are inside the Python `PREAMBLE` string and are **Rocq** code, not Python:
`hex_digit` (24-26) and `unhex` (28-33). The Python wrapper `unhex(name, data)` is at lines 54-55.

## Pinned source facts checked

Pinned repo: `BitcoinWaystone/bips` at commit `4e6529a7e412a38498730c7822c78ea8332fe367`
(`PIN-EXT-ext-waystone-pr3-secp521r1`).

Blob hashes (git hash-object of the pinned working tree):

| File | Blob |
|---|---|
| `bip-schnorr-secp521r1/spec/rocq/test-vectors-to-rocq.py` | `5b91ad92ab7d70f4cac26f214af90de07bf125da` |
| `bip-schnorr-secp521r1/test-vectors.csv` | `19e3b5c375ef343b4fcf527fca55dc70e9d5fa51` |
| `bip-schnorr-secp521r1/point-test-vectors.csv` | `853f2742c462aac7bb69d3df2c5c1b12f9f0d480` |
| `bip-schnorr-secp521r1/spec/lean4/TestVectors.lean` | `e68c3c2542e4ffe9c34e3d6841a0e18fec99ee5d` |
| `bip-schnorr-secp521r1/reference.py` | `f72163cf3874a793a030723451eb064e5e990e71` |
| `bip-schnorr-secp521r1/spec/rocq/Makefile` | `a000d30f268734976a7b18df0531d54786ef2bde` |
| `bip-schnorr-secp521r1/spec/rocq/Secp521r1Schnorr.v` | `aaf2c527dfb18a65ebb5b352f79c331d08886204` |
| `bip-schnorr-secp521r1/spec/rocq/Fast.v` | `e5b57923c1f3759df8f6654cfcceb2c570750a9f` |

The exact text at lines 24-33:

```
24  Definition hex_digit (c : ascii) : Z :=
25    let v := Z.of_N (N_of_ascii c) in
26    if v <? 58 then v - 48 else if v <? 71 then v - 55 else v - 87.
27
28  (** The byte array with the hexadecimal encoding [s]. *)
29  Fixpoint unhex (s : string) : list Z :=
30    match s with
31    | String c1 (String c2 s') => (16 * hex_digit c1 + hex_digit c2) :: unhex s'
32    | _ => []
33    end.
```

Line 54-55:

```
54  def unhex(name, data):
55      return 'Definition %s : list Z := unhex "%s".' % (name, data)
```

Preamble contract (lines 10-17, especially 15-17):

```
Every lemma states the result of an algorithm of the specification
[Secp521r1Schnorr] on a test vector.
```

Makefile lines 15-16 are the only caller in the pin:

```
TestVectors.v: test-vectors-to-rocq.py ../../test-vectors.csv ../../point-test-vectors.csv
	python3 $^ > $@
```

## Verification performed

### 1. Exact Rocq evaluation (coqc 8.20.1)

Repeated the exact definitions (changing `From Stdlib` to `From Coq` only for the locally
installed Coq 8.20.1) and evaluated:

```
unhex "0a" = [10]
unhex "0A" = [10]        (* uppercase handled correctly *)
unhex "0g" = [16]        (* 'g' -> 103-87 = 16; silently becomes byte 0x10 *)
unhex "0z" = [35]        (* 'z' -> 35, outside byte/nibble range *)
unhex "abc" = [171]      (* trailing 'c' dropped; only 0xab produced *)
unhex "0:" = [3]         (* ':' -> 58-55 = 3, collides with hex value 3 *)
unhex "0[" = [4]         (* '[' -> 91-87 = 4 *)
unhex "0{" = [36]        (* '{' -> 123-87 = 36, > 15 *)
unhex " G" = [-272]      (* space -> -16, G -> 71-87 = -16 *)
unhex "" = []
```

So both lead claims are factually confirmed: odd-length strings silently drop the last
character, and non-hex ASCII characters yield arbitrary integers (some negative, some >15,
some colliding with 0..15). Note: the lead says punctuation computes values "outside 0..15";
that is true for `{`..`~`, space and `G`..`Z`, but punctuation `:`..`@` and `[`..`` ` `` maps
to 3..9, still bogus but inside 0..15. Either way no failure is reported.

ASCII branch boundaries:
- codes <=57 (`v <? 58`): `v - 48`; digits 48..57 -> 0..9; chars below `0` -> -16..-1.
- 58..70 (`v <? 71`): `v - 55`; `:`..`@` -> 3..9; `A`..`F` -> 10..15.
- codes >=71: `v - 87`; `G`..`Z` -> -16..3; `[`..`` ` `` -> 4..9; `a`..`f` -> 10..15;
  `g`..`~` -> 16..39. Lowercase `a`..`f` decode correctly.

### 2. Pinned corpus scan

Parsed the two pinned CSVs with Python `csv.reader` and checked every field that flows through
`unhex` (all except comment/index enough): `secret key`, `public key`, `aux_rand`, `message`,
`signature` in `test-vectors.csv`; `encoded point`, `X`, `Y` in `point-test-vectors.csv`.

Result:
- `test-vectors.csv`: 103 rows, 438 non-empty hex cells, **0** odd-length or non-hex cells.
- `point-test-vectors.csv`: 13 rows, 25 non-empty hex cells, **0** odd-length or non-hex cells.
- Running the pinned generator on the pinned CSVs produced 454 `unhex "..."` definitions, **none**
  malformed.

Thus the committed corpus is unaffected; the defect is triggered only by malformed/edited input.

### 3. End-to-end malformed-input run

Created `work/bad-vectors.csv` with `message = abc` (odd length) and `signature = 0g`
(non-hex), and `work/bad-points.csv` with `encoded point = 0g`. Ran the pinned generator:

```
python3 .../test-vectors-to-rocq.py work/bad-vectors.csv work/bad-points.csv > work/bad.out
exit=0
stderr empty
emitted:
  Definition m_0 : list Z := unhex "abc".
  Definition sig_0 : list Z := unhex "0g".
  Definition point_0 : list Z := unhex "0g".
```

No validation in the Python emitter and no error from the generated Rocq decoder.

### 4. Cross-references

- `spec/lean4/TestVectors.lean` lines 12-16 has the same pattern: `Array.range (cs.size / 2)`
  silently floors odd lengths, and `digit` maps non-hex chars (`c.toLower.toNat - 'a'.toNat + 10`)
  to arbitrary values. So the Lean vector checker shares the weakness; the finding is stated
  against the Rocq converter named by the lead.
- `reference.py` lines 326-395 use Python `bytes.fromhex`, which rejects odd-length and non-hex
  input (though it accepts internal whitespace; see FND-120093). So the Python reference checker
  is stricter on these malformed cases than the Rocq/Lean test-vector decoders.

## Outcome judgement

The lead's described behavior really occurs and yields wrong values on named inputs:
`unhex "abc" = [171]` (last character dropped) and `unhex "0g" = [16]` / `unhex " G" = [-272]`
(non-hex characters mapped to arbitrary integers, including negative values outside byte range).
The code's stated contract ("the byte array with the hexadecimal encoding [s]" and the preamble
claim that every lemma states a result on a test vector) is not met silently: a malformed or
edited CSV cell becomes a different `list Z` and the lemmas can still be proved against corrupted
bytes.

Per the task instructions, a missing check in shipped code / code going wrong on a nameable input
is a defect, not a harmless coverage gap, and a wrong value in a script/test helper on a rare
trigger belongs at low severity ("no security effect", "test-only code", "rare trigger" are low-row
descriptions). The committed CSVs are clean so the present build works, which is recorded in
"matters" and the severity argument.

## Prior art / records read

- `context/records/FND-006491.md`, `FND-007608.md`, `FND-120093.md`, `FND-184076.md`,
  `FND-186344.md`, `FND-306399.md`: all about other implementations' parsers/translators; none
  about `test-vectors-to-rocq.py`.
- `context/4-duplicate_check.json` lists open tasks TASK-166750 (hex_digit validation) and
  TASK-166751 (odd-length truncation) on the same file; these are tasks, not records, and this
  finding covers both.
- `context/graveyard.md` has no record on this target; GRV-143825 / GRV-141679 concern a different
  Lean vector file (`SPC-anthropic-000011-vectors-lean`).

No prior record on this target; `prior: []`, `prior_quote` omitted.

## Local checks

The computations above were run in `the work folder` against the pinned files: a local Rocq reproduction of lines 24-33, a Python scan of the two pinned CSV files, and generated malformed-input fixtures. The evidence rests on the pinned source files and the results recorded here.

## Records on this target

Added by the operator's tooling on 2026-12-31: FND-357941 is an earlier record on this target. This record was written without it and is not compared with it here.
