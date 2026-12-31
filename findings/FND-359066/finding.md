---
id: FND-359066
type: finding
title: Waystone p2mr_sign_script omits the 128-level Merkle path check its sibling makes
summary: bip-waystone.md lines 152-163 build a witness from any script_tree, so a tree 129 levels deep yields a 4,129-byte control block, over the consensus 1+32m, m <= 128 limit; p2mr_output_script lines 143-145 already rejects that tree. Direct callers get an invalid witness instead of ValueError.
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
task: TASK-170432
lease: LSE-410688
finding_type: impl-bug
claim: In BitcoinWaystone/bips at e656aaba7c9838165a531de302e754f3c4307cac, bip-waystone.md p2mr_sign_script (lines 152-163) returns a witness with a control block for any script_tree depth, including 4,129 bytes at depth 129, whereas p2mr_output_script (lines 143-145) raises ValueError for the same tree because consensus caps the control block at 1 + 32*128 bytes (line 69).
targets:
- SPC-waystone-pr2-python-helpers
- SPC-waystone-pr2-tree-construction
claimed_severity: low
severity_argument: 'Low row of policy/severity.yaml: a deviation with no plausible path to a broken property; edge-case non-interoperability with no security effect. The helper accepts a tree deeper than consensus permits and returns an oversized control block instead of the ValueError its sibling raises. p2mr_output_script already enforces the limit, so a wallet following the documented construction path is unaffected; only direct callers supplying an over-deep tree are. This is a reference-helper defect, not a consensus failure.'
assumptions:
- The consensus control-block rule in bip-waystone.md line 69 bounds m to 0 through 128 inclusive; a depth-129 tree has 129 sibling hashes in its path.
- A caller can pass any script_tree satisfying the documented tuple/list shape directly to p2mr_sign_script; no pinned caller is required.
- The pinned inline helper code was extracted and executed verbatim from the markdown; check.py confirms the depths and raises.
- 'The lead''s hypothetical backup format is not defined by bip-waystone.md: taproot_tree_helper requires an explicit (leaf_version, script) tuple and raises when the version is omitted, so the pinned helper has no default to 0xc0.'
evidence: 'PIN-EXT-ext-waystone-pr2-waystone, bip-waystone.md blob 5a058c6f8b4cdf093ff60449e61e902018ba35cd, lines 69 (control block 1+32m, m 0..=128), 129-146 (p2mr_output_script, depth check at 143-145), 149-164 (p2mr_sign_script). check.py extracts the four fenced Python blocks at lines 108-164 verbatim and executes them with a standard ser_script helper. Output: leaf_hash(0xc2)=3df2fdb95396c3ad049240dd88e6096bb717e7991ef5843eb96699b174c751d7, leaf_hash(0xc0)=798d1ac26830c4777a2d5c0dc1659c56c023d1af8750fd122b8e767cc39325ba; roots and output scripts differ; omitted leaf version raises ValueError for one-tuples and TypeError for bare bytes; p2mr_output_script accepts 0xc0 and 0x50; depth 128 is accepted by p2mr_output_script and p2mr_sign_script returns a 4,097-byte control block; depth 129 makes p2mr_output_script raise ValueError(''Merkle path exceeds 128 levels'') while p2mr_sign_script returns a 4,129-byte control block. The hypothetical omitted-version backup would indeed give a different
  0xc0 root and an undefined 0xc0 change leaf, but no pinned Waystone or R4 backup serializer/parser defaults to 0xc0.'
finder_confidence: 0.95
prior_art: 'GRV-002444 records that the R4 mr() descriptor path runs no leaf-version, P-521 or weight checks at receive time; FND-002862 records the fixed mr() change-address consequence; neither examines the Waystone reference helpers. FND-048367 reports one descriptor string building 0xc0 leaves in one library and 0xc2 leaves in another, the same dual-failure consequence but a different pin and parser. FND-021866 and FND-270822 report the node helper defaulting omitted leaf versions to 0xc0. FND-188266 reports the BIP 360 reference p2mr.py compute_control_block losing its depth bound. This finding is the separate Waystone inline p2mr_sign_script: it accepts a depth-129 tree that its sibling p2mr_output_script rejects. The lead''s premise that a pinned descriptor backup omits the version and defaults it to 0xc0 does not hold here: Waystone''s taproot_tree_helper requires the tuple and mr() derives 0xc2/0xc4 from key types.'
pins:
- pin: PIN-EXT-ext-waystone-pr2-waystone
  path: bip-waystone.md
  blob: 5a058c6f8b4cdf093ff60449e61e902018ba35cd
  lines: '69'
  permalink: https://github.com/BitcoinWaystone/bips/blob/e656aaba7c9838165a531de302e754f3c4307cac/bip-waystone.md#L69
- pin: PIN-EXT-ext-waystone-pr2-waystone
  path: bip-waystone.md
  blob: 5a058c6f8b4cdf093ff60449e61e902018ba35cd
  lines: 129-146
  permalink: https://github.com/BitcoinWaystone/bips/blob/e656aaba7c9838165a531de302e754f3c4307cac/bip-waystone.md#L129-L146
- pin: PIN-EXT-ext-waystone-pr2-waystone
  path: bip-waystone.md
  blob: 5a058c6f8b4cdf093ff60449e61e902018ba35cd
  lines: 149-164
  permalink: https://github.com/BitcoinWaystone/bips/blob/e656aaba7c9838165a531de302e754f3c4307cac/bip-waystone.md#L149-L164
links:
- type: about
  target: SPC-waystone-pr2-python-helpers
- type: cites
  target: GRV-002444
- type: cites
  target: FND-002862
- type: cites
  target: FND-048367
- type: cites
  target: FND-021866
- type: cites
  target: FND-188266
- type: cites
  target: FND-270822
---

# Waystone p2mr_sign_script omits the 128-level Merkle path check its sibling makes

## What the text says

In bip-waystone.md, p2mr_output_script enforces the consensus Merkle-path limit. Its comment notes that the path may contain at most 128 sibling hashes, and lines 144-145 raise ValueError when any leaf exceeds that. p2mr_sign_script takes the same script_tree shape and builds the witness stack, including a control block of one leaf-version byte plus the chosen leaf's Merkle path.

## The issue

p2mr_sign_script does not perform the depth check. For a tree 129 levels deep, it returns a control block of 4,129 bytes, while p2mr_output_script refuses that same tree. A control block must have length 1 + 32m with m from 0 to 128, so the signed witness cannot be accepted under the BIP's own validation rules.

## Does it matter

A wallet or test that calls p2mr_sign_script directly on a deep tree receives a witness that consensus rejects, rather than the ValueError its sibling raises. Trees produced by p2mr_output_script are safe today, but callers that build or restore trees separately lose the shared precondition. The consequence is confined to reference helper code.

## What would fix it

Apply the same 128-level Merkle-path check inside p2mr_sign_script before building the control block, ideally through shared code used by both helpers.

## Words I introduce

None.

# LSE-410688 / TASK-170432 working notes

## Question and short answer

The lead asks: under `bip-waystone.md` lines 82 and 135-146, if an unstandardized P2MR wallet backup omits the explicit `0xc2` leaf-version tag and the restoring wallet parser reuses Taproot's default `0xc0`, what dual failure follows?

The conditional failure described by the lead is real:

1. **Restore root mismatch.** `taproot_tree_helper` hashes the leaf version in the TapLeaf preimage (`bip-waystone.md` line 118: `hash_TapLeaf(bytes([leaf_version]) + ser_script(script))`). The same script under `0xc2` and `0xc0` therefore produces different leaf hashes, different Merkle roots, and different `OP_2 <32-byte>` scriptPubKeys. A wallet restoring a descriptor with `0xc0` instead of `0xc2` will not recognize its historical `0xc2` UTXOs.
2. **New change outputs are anyone-can-spend.** Line 82 says Wayscript `0xc2` is the only defined leaf version and that all others, including `0xc0`, are undefined. Lines 138-140 state that for a `0xc0` leaf nodes verify the Merkle proof without executing the script, and anyone who knows the script and Merkle path can spend the output. A change address built from a tree whose leaves are hashed as `0xc0` therefore commits to unexecuted leaves.

However, **no pinned target implements such a backup serializer/parser default**:

- Waystone's inline Python helpers require an explicit `(leaf_version, script)` tuple. `taproot_tree_helper` (lines 115-119) does no defaulting. Supplying a one-tuple or bare bytes raises `ValueError`/`TypeError` rather than using `0xc0`; `0xc0` is accepted only when the caller explicitly supplies it, and the `p2mr_output_script` docstring explicitly warns about that hazard.
- The R4 miniscript `mr()` descriptor (`src/descriptor/mr.rs`) encodes leaf version through the key kind: `shrincs`/`hybrid` keys produce `MrLeafVersion::Pqc` = `0xc2`, `p521` keys produce `Ecc` = `0xc4`. `MrLeaf::parse_script(script, version)` requires the version argument, `MrLeafVersion::from_consensus` only accepts `0xc2`/`0xc4`, and no `0xc0` constant appears in `mr.rs`.
- The bdk-dev wallet (`src/p2mr/mod.rs`, `src/wallet/export.rs`) has no P2MR leaf backup serialization. Its P2MR descriptor builders emit `mr({pk_mr(...),pk_mr(...)})`; the FullyNoded/Caravan descriptor export/import path does not serialize P2MR script leaves with an omitted version, and `FullyNodedExport::is_compatible_with_core` rejects the `mr()` form.
- The only pinned helper with an actual `0xc0` default is the hashstone-pin BIP 360 reference `bip-0360/ref-impl/python/p2mr.py` `tapleaf_hash(script, tapleaf_ver=0xc0)`, and all its in-tree callers pass an explicit version. That is not a Waystone or R4 descriptor-backup path.

## Concrete defect found in the cited Waystone helper

While verifying the cited lines, the inline Python helpers in `bip-waystone.md` lines 143-163 show a sibling-validation asymmetry:

- `p2mr_output_script` (lines 129-146) checks `if any(len(path) > 32 * 128 for _, path in info): raise ValueError("Merkle path exceeds 128 levels")` (lines 143-145), matching the consensus control-block rule in line 69 (`1 + 32m`, `m` in `0..=128`).
- `p2mr_sign_script` (lines 152-163) accepts the same `script_tree` shape, gets `info` from `taproot_tree_helper`, and builds `control_block = bytes([leaf_version]) + path` without any depth check.
- At depth 128, it returns a 4,097-byte control block (valid at the limit). At depth 129, where `p2mr_output_script` raises `ValueError`, `p2mr_sign_script` returns a 4,129-byte control block, which cannot satisfy line 69 and therefore cannot spend a P2MR output.

This is a low-severity implementation defect under the review rule that a validation one function makes and a sibling with the same documented input/contract does not is a defect in the second function, even if ordinary callers construct trees through the first function.

## Reproducible check

`check.py` extracts the four fenced Python blocks verbatim from `PIN-EXT-ext-waystone-pr2-waystone bip-waystone.md` lines 108-164 and executes them with a standard `ser_script` helper. It confirms:

```
leaf_hash(0xc2) = 3df2fdb95396c3ad049240dd88e6096bb717e7991ef5843eb96699b174c751d7
leaf_hash(0xc0) = 798d1ac26830c4777a2d5c0dc1659c56c023d1af8750fd122b8e767cc39325ba
roots differ: True
output scripts differ: True
control byte for 0xc2 leaf: 0xc2
control byte for 0xc0 leaf: 0xc0
omitted version (one-tuple, p2mr_output_script) raises ValueError: not enough values to unpack (expected 2, got 1)
omitted version (bare bytes, p2mr_output_script) raises TypeError: 'int' object is not subscriptable
0xc0 accepted by p2mr_output_script: True
0x50 accepted by p2mr_output_script: True
depth 128 accepted by p2mr_output_script
depth 129 refused by p2mr_output_script: ValueError Merkle path exceeds 128 levels
p2mr_sign_script depth 128 control block length: 4097
p2mr_sign_script depth 129 control block length: 4129
```

## Prior records considered

- `GRV-002444`: R4 `mr()` does not check leaf version, P-521 validity or weight at receive time, and accepts trees without a `0xc2` leaf. Different code path and fields from the Waystone helper.
- `FND-002862`: fixed `mr()` descriptors have only one change address, making change-address reuse prevention impossible; about change-address reuse, not leaf-version hashing.
- `FND-048367`: one checksummed `mr()` descriptor parses in bdk-hashcover as `0xc0` leaves and in rust-miniscript-dev as `0xc2` leaves, giving different roots/addresses and the same dual-failure consequence. It concerns two descriptor libraries at different pins, not the Waystone inline helper or the missing depth check.
- `FND-021866`, `FND-270822`: node test helper `p2mr_construct`/`taproot_tree_helper` silently defaults 2-tuples or longer malformed tuples to `0xc0`; already reported there, not present in Waystone's tuple-unpacking helper.
- `FND-188266`: BIP 360 reference `p2mr.py` `compute_control_block` loses its depth bound for sibling subtrees. Different function and pin; not the Waystone `p2mr_sign_script` sibling check.
- Required prior list also read: `FND-006021`, `FND-017837`, `FND-018339`, `FND-065361`, `FND-065533`, `GRV-013716`, `GRV-024649`, `GRV-111827`, `GRV-111828`.

## Outcome

Finding, low severity: `p2mr_sign_script` omits the 128-level Merkle path check that `p2mr_output_script` enforces. The lead's hypothetical `0xc0` backup default is not present in any pinned Waystone or R4 backup path, and its conditional dual failure is correctly described by the lead and by `FND-048367`.


The agent wrote check.py (4739 characters) as well. That is too long to carry here, so what it establishes is stated above instead.
