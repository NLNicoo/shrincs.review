---
id: FND-355782
type: finding
title: HD derivation's permitted zero hash scalar is not exercised by tests
summary: HD child derivation is required to permit a zero SHAKE256-derived scalar, but the fixed vectors all have nonzero scalars and the exhaustive-order suite never calls HD; a wrong version rejecting zero would pass every test.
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
task: TASK-108776
lease: LSE-407022
finding_type: vector-gap
claim: 'In rbitcoin-org/libsecp521r1 at commit 5576d1da62415864b2046e0e208ad63f89d95258, p521/doc/hd.md lines 13 and 17 permit a zero SHAKE256-derived child scalar il for hardened and normal HD derivation, rejecting only a zero child key or infinite point. No existing pinned test exercises il == 0: the three fixed HD vectors in p521/src/test_verify.c lines 168-220 have nonzero derivations, p521/src/tests_exhaustive_order_impl.h never calls HD, and a wrong implementation rejecting il == 0 would pass every existing test.'
targets:
- IMP-ext-libsecp521r1
- COD-ext-libsecp521r1-scalar-group-ecmult
- COD-ext-libsecp521r1-shake256-hash-sizing
claimed_severity: informational
assumptions:
- The pinned artifact is rbitcoin-org/libsecp521r1 at commit 5576d1da62415864b2046e0e208ad63f89d95258; all file hashes were computed as git blobs from the pinned tree.
- The requirement that il == 0 is permitted comes from p521/doc/hd.md lines 13 and 17 (and matches comments in p521/src/modules/hd/main_impl.h lines 181-182 and 236).
- The pinned HD tests are exactly test_verify.c lines 168-220, ctime_tests.c lines 287-307, and no HD calls in tests_exhaustive.c/tests_exhaustive_order_impl.h or tests.c (grep across p521/src).
- A plausible wrong version is one that adds a zero-scalar rejection for il in HD child derivation, analogous to the master sk == 0 check at hd/main_impl.h lines 65-66.
evidence: 'Pinned commit 5576d1da62415864b2046e0e208ad63f89d95258. Blob hashes: p521/src/scalar_low_impl.h f8f7771f2433ba5a622a35dcaa225e986225c1fe (lines 74-100); p521/src/scalar_impl.h 8278df4baf268279963cdadd4825db7f699ccb2d (176-232); p521/src/modules/hd/main_impl.h 31370d670de098ffc26d7814324f28f8257b9b87 (65-66, 181-185, 236-243); p521/doc/hd.md 5b84dc147554ebe8f69f2e5fa4b8a7397cbc8eef (13, 17); p521/src/test_verify.c 1fb434483a53abc660fb0ad4d2fd02f4a6713806 (168-220); p521/src/tests_exhaustive_order_impl.h f66c556771aa63c1215aeb5dbdfcb329b3af4a5f (191-365); p521/src/ctime_tests.c ae2df246c225fc0d39776ca1858ed25c598b32b4 (287-307); p521/vectors/roasbeef_packed66/hd.txt a11f6ae2cb50981605747073b1fbf6f55261cdb7 (1-18). Source read: scalar_low_impl.h lines 92-94 delegate wide reduction to set_b66 and produce r=0 for multiples of EXHAUSTIVE_TEST_ORDER, while set_b66_seckey lines 96-100 return 0; scalar_impl.h lines 176-207 reduce all 528 bits by folding hi*NC and lines 226-232 zero the
  output on failure. Runner: executed check_zero_wide.sh against unmodified pinned headers/tables; output showed production verify_eq(e=0,s=3,R=sG)=1, wrong s rejected, tweak_add(t=0)=1 unchanged, 200 randomize calls finite; EXHAUSTIVE_TEST_ORDER=7,17,61 each gave set_b66_wide(k*order)=0, set_b66_seckey(k*order)=0 with r=0 for k=0..5, tweak_add(t=0)=1 unchanged, verify_eq(e=0)=1, 40 randomize calls finite, FAILS=0. This confirms HD callers at main_impl.h:183 and :237 accept zero t; the gap is test coverage: test_verify.c''s only HD vectors are master/hardened-7''/normal-42 and their child key scalar differs from parent in hd.txt (Python comparison: 65 and 64 differing bytes, so il != 0); grep returned no secp521r1_hd_/p521_hd_ calls in tests_exhaustive.c or tests_exhaustive_order_impl.h; ctime_tests.c lines 287-307 uses the same seed 0..63 and hardened index 7''.'
finder_confidence: 0.93
prior_art: FND-139249 lists the six HD and MuSig p521_scalar_set_b66_wide callers omitted from GRV-080951 but treats runtime behavior as unaffected and does not check whether zero derivation scalars are tested. FND-120449 verifies 0x00^66 through the production set_b66_wide reduction in tests.c, and FND-120546 inventories p521_scalar_set_b66 call sites. This check runs the exhaustive-order zero path, confirms the HD wide callers accept t == 0, and reports that p521/doc/hd.md lines 13 and 17's il == 0 permission is untested because all fixed HD vectors have nonzero il and the exhaustive-order suite never calls HD.
follow_ups:
- title: Do exhaustive-order tests ever reach a zero Schnorr challenge?
  question: In p521/src/tests_exhaustive_order_impl.h lines 191-240, does the SHAKE256 challenge produced by p521_schnorr_challenge ever reduce to e == 0 for EXHAUSTIVE_TEST_ORDER 7, 17 or 61, or is the e == 0 fallback in p521/src/p521_impl.h lines 864-890 reached only by direct synthetic calls?
  why: A verifier that wrongly rejected e == 0 instead of taking the s*G fallback would fail only when a zero challenge occurs; production tests cannot reach that event and the current exhaustive suite may miss it.
  targets:
  - COD-ext-libsecp521r1-scalar-group-ecmult
  - COD-ext-libsecp521r1-shake256-hash-sizing
  severity_guess: informational
  suggested_kind: lead-research
- title: Are HD zero-child-key and infinite-point rejection cases tested?
  question: In p521/src/modules/hd/main_impl.h lines 181-196 and 236-243, do the fixed vectors or any exhaustive-order test force child_d == 0 in private derivation or an infinite child point in public derivation, and do both paths reject while still accepting a zero derivation scalar?
  why: The HD specification permits a zero derivation scalar and rejects only a zero child key or infinite point; the existing vectors hit neither boundary, so a wrong acceptance or rejection would pass all tests.
  targets:
  - IMP-ext-libsecp521r1
  - COD-ext-libsecp521r1-scalar-group-ecmult
  severity_guess: informational
  suggested_kind: lead-research
pins:
- pin: PIN-EXT-ext-libsecp521r1
  path: p521/src/scalar_low_impl.h
  blob: f8f7771f2433ba5a622a35dcaa225e986225c1fe
  lines: 74-100
  permalink: https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/scalar_low_impl.h#L74-L100
- pin: PIN-EXT-ext-libsecp521r1
  path: p521/src/modules/hd/main_impl.h
  blob: 31370d670de098ffc26d7814324f28f8257b9b87
  lines: 181-185
  permalink: https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/modules/hd/main_impl.h#L181-L185
- pin: PIN-EXT-ext-libsecp521r1
  path: p521/src/modules/hd/main_impl.h
  blob: 31370d670de098ffc26d7814324f28f8257b9b87
  lines: 236-243
  permalink: https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/modules/hd/main_impl.h#L236-L243
- pin: PIN-EXT-ext-libsecp521r1
  path: p521/doc/hd.md
  blob: 5b84dc147554ebe8f69f2e5fa4b8a7397cbc8eef
  lines: 11-17
  permalink: https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/doc/hd.md#L11-L17
- pin: PIN-EXT-ext-libsecp521r1
  path: p521/src/test_verify.c
  blob: 1fb434483a53abc660fb0ad4d2fd02f4a6713806
  lines: 168-220
  permalink: https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/test_verify.c#L168-L220
- pin: PIN-EXT-ext-libsecp521r1
  path: p521/src/tests_exhaustive_order_impl.h
  blob: f66c556771aa63c1215aeb5dbdfcb329b3af4a5f
  lines: 191-365
  permalink: https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/tests_exhaustive_order_impl.h#L191-L365
- pin: PIN-EXT-ext-libsecp521r1
  path: p521/src/ctime_tests.c
  blob: ae2df246c225fc0d39776ca1858ed25c598b32b4
  lines: 287-307
  permalink: https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/ctime_tests.c#L287-L307
- pin: PIN-EXT-ext-libsecp521r1
  path: p521/vectors/roasbeef_packed66/hd.txt
  blob: a11f6ae2cb50981605747073b1fbf6f55261cdb7
  lines: 1-18
  permalink: https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/vectors/roasbeef_packed66/hd.txt#L1-L18
links:
- type: about
  target: IMP-ext-libsecp521r1
- type: cites
  target: FND-139249
- type: cites
  target: FND-120449
- type: cites
  target: FND-120546
- type: cites
  target: GRV-080951
---

# HD derivation's permitted zero hash scalar is not exercised by tests

## What the text says

The HD documentation states that for both hardened and normal child derivation a zero scalar il is permitted; only a zero child secret key or an infinite child point is rejected (p521/doc/hd.md, lines 11-17). The code follows this in p521/src/modules/hd/main_impl.h, lines 181-185 and 236-243.

## The issue

This finding concerns the libsecp521r1 implementation, not the SHRINCS scheme itself. The permitted zero-scalar path is never exercised by the existing tests. The HD vectors in p521/src/test_verify.c, lines 168-220, are three fixed derivations whose child keys differ from their parents, so the derivation scalar is nonzero. The exhaustive-order suite in p521/src/tests_exhaustive_order_impl.h, lines 191-365, never calls the HD module. A wrong implementation rejecting il == 0 would pass every existing test while disobeying the stated rule.

## Does it matter

The stated permission is left untested and an implementer can plausibly reject a zero derivation scalar by treating it like the master zero-key check. The current code is correct, but a regression would be invisible.

## What would fix it

Add a deterministic exhaustive-order test that reaches a zero SHAKE256-derived scalar in hardened and normal HD derivation and checks that the key stays unchanged while metadata advances, and that zero child keys and infinite child points are rejected.

## Words I introduce

None.

# LSE-407022 working notes

Task: TASK-108776, baseline R4. Lead: check zero-scalar acceptance in `p521_scalar_set_b66_wide` callers (`lines 92-94`), and verify hash-to-scalar callers handle zero outputs safely.

## Source identity

Pinned external implementation: `PIN-EXT-ext-libsecp521r1`, rbitcoin-org/libsecp521r1 commit `5576d1da62415864b2046e0e208ad63f89d95258`. The line numbers 92-94 and 96-100 in the title/question are `p521/src/scalar_low_impl.h` (EXHAUSTIVE_TEST_ORDER scalar implementation):

- blob `f8f7771f2433ba5a622a35dcaa225e986225c1fe`: `p521/src/scalar_low_impl.h` L74-100. `p521_scalar_set_b66` accumulates all 66 bytes mod `EXHAUSTIVE_TEST_ORDER`, sets `overflow` when any prefix >= order, and writes residue to `*r`; `p521_scalar_set_b66_wide` (L92-94) calls it with `overflow = NULL`; `p521_scalar_set_b66_seckey` (L96-100) returns `(!overflow) & (!(*r == 0))`.
- Production counterpart: `p521/src/scalar_impl.h` blob `8278df4baf268279963cdadd4825db7f699ccb2d`, `p521_scalar_set_b66_wide` L176-207 folds 528 bits with `hi = w[8] >> 9` and `hi * p521_sc_nc`, then one conditional subtraction.

## What was checked

1. Read `scalar_low_impl.h` L74-100 and production `scalar_impl.h` L176-232. In exhaustive mode, every multiple of `EXHAUSTIVE_TEST_ORDER` reduces to `*r == 0` through `set_b66_wide` with no error indication; `set_b66_seckey` both reduces to zero and returns 0. Note: unlike production `scalar_impl.h` L231, `scalar_low_impl.h` L96-100 does not `cmov` `*r` to zero when a non-multiple input overflows; all inspected callers clear or `cmov` on failure.
2. Built and ran the pinned exhaustive test suite at orders 7, 17 and 61 (`tests_exhaustive.c`, `precomputed_ecmult*.c`): all passed.
3. Wrote and ran `check_zero_wide.sh`, a self-contained runner that compiles generated C against pinned unmodified headers and links pinned precomputed tables. Output in `check_zero_wide.out`:
   - Production build: `verify_eq(e=0,s=3,R=sG)` returns 1; wrong `s` rejected; `tweak_add(t=0)` returns 1 and leaves key unchanged; 200 `context_randomize` calls all keep finite `ge_offset`.
   - EXHAUSTIVE_TEST_ORDER=7,17,61: for `k = 0..5`, `set_b66_wide(k*order) == 0`, `set_b66_seckey(k*order) == 0` with `*r == 0`; `tweak_add(t=0)` returns 1 unchanged; `verify_eq(e=0,s=3,R=sG)` returns 1 and wrong `s` rejects; 40 randomize calls keep finite `ge_offset`.
4. Audited production hash-to-scalar callers in pinned source:
   - `p521/src/ecmult_gen_impl.h` blobs `4aff7f1cfacda0895129a00726ce293943824a68`, L139-157: SHAKE256 132B blind output split; scalar blind loaded by `set_b66_wide` L156, then `p521_scalar_cmov(&b,&one,is_zero(&b))` L157 ensures nonzero blind.
   - `p521/src/modules/schnorrsig/main_impl.h` blob `1388b9f9aba2f0ae14d5b561a090cee6b1fba50e`: L51-58 and L153-162 load nonces with `set_b66_wide` and reject zero (`ret &= !is_zero`); L112-124 verify accepts zero `s` and challenge `e`; L227-230 and L261-264 verify/adapt accept zero scalar where comment L263 says Schnorr allows `s == 0`; L261-268 extract/adapt.
   - `p521/src/p521_impl.h` blob `96863a2cd061c76388cd4fe181b1edc6cbefa648`: `p521_schnorr_challenge` L843-854 uses `set_b66_wide`; `p521_schnorr_verify_equation` L857-890 explicitly skips half-GCD when `e == 0` and takes fallback `s*G - e*P == R`; tests confirm.
   - `p521/src/modules/hd/main_impl.h` blob `31370d670de098ffc26d7814324f28f8257b9b87`: master L61-67 rejects zero scalar; hardened/normal derive_priv L170-197 loads `t` with `set_b66_wide` L183, adds, checks only child scalar nonzero L185; derive_pub L230-243 loads `t` with `set_b66_wide` L237 and calls `p521_eckey_pubkey_tweak_add` L239, whose zero-tweak path (`p521/src/eckey_impl.h` blob `ffa2d7c46d333bc5c2ac4d9864092369fae28f3c` L111-122) leaves the point unchanged and returns 1 on finite input; infinity returns 0.
   - `p521/src/modules/silentpayments/main_impl.h` blob `6c109d312c71c08a3f45acb6a9fe7493c84b7fb6`: L61-65 rejects zero/overflow for input hash scalar; L100-109 same for output tweak; L681-684 same for label tweak.
   - Out-of-scope modules (`ecdsa_impl.h`, MuSig, Elligator, ECDH) inspected only as needed for caller inventory; no claim made on them.

## Lead result

The lead's premise holds and callers do not assume nonzero scalars:

- `p521_scalar_set_b66_wide` in exhaustive mode does produce `*r == 0` for multiples of `EXHAUSTIVE_TEST_ORDER`; `set_b66_seckey` reports failure for the same inputs.
- Every in-scope production caller either rejects/retries zero (Schnorr nonce, Silent Payments hash, master HD), forces nonzero (blinding `cmov`), or handles zero by construction (challenge `e=0` fallback, HD child `t=0` permitted, MuSig coefficient/noncecoef zero allowed). No wrong value or crash occurs on zero.

## Finding found while applying the test-gap rule

The permitted zero-scalar path in HD child derivation is specified but untested:

- Requirement: `p521/doc/hd.md` blob `5b84dc147554ebe8f69f2e5fa4b8a7397cbc8eef` L11-17: for hardened and normal child derivation, `il = int(I[0..65]) mod n`, "`il == 0` is permitted ... only `child_sk == 0` is rejected" / "`il == 0` is permitted, rejecting only `child_sk == 0` / infinity". Code comments `hd/main_impl.h` L181-182 and L236 agree.
- Existing tests: `p521/src/test_verify.c` blob `1fb434483a53abc660fb0ad4d2fd02f4a6713806` L168-220 contains the only HD tests: fixed master (seed 0..63), hardened index 7', normal index 42. The scalar fields in `p521/vectors/roasbeef_packed66/hd.txt` blob `a11f6ae2cb50981605747073b1fbf6f55261cdb7` show child key differs from parent for hardened (65 differing bytes) and normal (64 differing bytes), so `il != 0` in all vectors.
- `p521/src/tests_exhaustive_order_impl.h` blob `f66c556771aa63c1215aeb5dbdfcb329b3af4a5f` L191-365 tests ECDSA/Schnorr/ECDH/extrakeys/MuSig/adaptor but contains no `secp521r1_hd_*` call (grep empty). `p521/src/ctime_tests.c` blob `ae2df246c225fc0d39776ca1858ed25c598b32b4` L287-307 uses the same seed and hardened 7' path, not zero `il`.
- Plausible wrong version: reject `il == 0` in `hd_derive_priv`/`hd_derive_pub` (confusing it with master's zero rejection). It would pass every existing test because no test reaches `il == 0`, while violating the documented permission. Current code is correct, so this is an informational test-coverage (vector-gap) defect.

## Prior records

- FND-120449: establishes production `set_b66_wide` fold bound and that `p521_sc_vecs[0].a = 0x00^66` reaches `set_b66_wide` via `tests.c` L253-257; does not examine `scalar_low_impl.h` or HD zero hash outputs.
- FND-120546: inventory/correction of `set_b66` call sites (50 sites, 7 NULL overflow); does not audit zero-output behavior/tests.
- FND-139249: lists six HD/MuSig `set_b66_wide` callers omitted from GRV-080951, but treats runtime behavior as unaffected and does not note the untested HD `il == 0` path.
- Context records read: FND-352877, FND-352904, FND-354184, FND-354321, FND-354415, GRV-215359; FND-120226 also read in passing. None duplicates this HD zero-scalar test gap.

## Work folder artifacts

- `check_zero_wide.sh` — self-contained reproducible runner; compiles against pinned source and runs production plus orders 7/17/61.
- `check_zero_wide.out` — captured output (all PASS, FAILS=0).
- Earlier scratch `check_zero_wide.c`, `debug_verify.c` and `build/` retained; answer refers to `check_zero_wide.sh`.


## Script check_zero_wide.sh

```sh
#!/bin/sh
# Re-run the EXHAUSTIVE_TEST_ORDER zero-scalar checks against the pinned source.
set -e
cd "$(dirname "$0")"
PIN="${PIN:-/data/pins/rbitcoin-org--libsecp521r1-5576d1da62415864b2046e0e208ad63f89d95258}"
mkdir -p build
cat > build/check_zero_wide_gen.c <<'CEOF'
#include <stdio.h>
#include <string.h>
#include "p521_impl.h"
#include "ecmult_compute_table_impl.h"
#include "ecmult_gen_compute_table_impl.h"

static void put_be66(unsigned char b[66], unsigned int v) {
    int i;
    memset(b, 0, 66);
    for (i = 65; i >= 0; i--) { b[i] = (unsigned char)(v & 0xffU); v >>= 8; }
}

int main(void) {
    secp521r1_context *ctx;
    int k, fail = 0;
    p521_ecmult_compute_two_tables(p521_pre_g, p521_pre_g_261, WINDOW_G, &p521_ge_const_g);
    p521_ecmult_gen_compute_table(&p521_ecmult_gen_prec_table[0][0], &p521_ge_const_g, COMB_BLOCKS, COMB_TEETH, COMB_SPACING);
    ctx = secp521r1_context_create(SECP521R1_CONTEXT_NONE);
    if (!ctx) return 2;

    for (k = 0; k <= 5; k++) {
        unsigned char b[66];
        p521_scalar r = 123, r2 = 123;
        int ok;
        put_be66(b, (unsigned int)(k * EXHAUSTIVE_TEST_ORDER));
        p521_scalar_set_b66_wide(&r, b);
        ok = p521_scalar_set_b66_seckey(&r2, b);
        printf("EX=%d input=%d*order: wide_r=%u seckey_ret=%d seckey_r=%u\n",
               EXHAUSTIVE_TEST_ORDER, k, (unsigned)r, ok, (unsigned)r2);
        if ((unsigned)r != 0U) fail++;
        if ((unsigned)r2 != 0U) fail++;
        if (ok != 0) fail++;
    }

    {
        p521_scalar t0; p521_ge p, g;
        p521_scalar_set_int(&t0, 0);
        p521_ge_set_xy(&g, &p521_ge_const_g.x, &p521_ge_const_g.y);
        p = g;
        if (!p521_eckey_pubkey_tweak_add(&p, &t0)) {
            printf("EX=%d tweak_add(t=0) returned 0\n", EXHAUSTIVE_TEST_ORDER); fail++;
        } else {
            printf("EX=%d tweak_add(t=0) returned 1, eq_G=%d\n", EXHAUSTIVE_TEST_ORDER, p521_ge_eq_var(&p, &g));
            if (!p521_ge_eq_var(&p, &g)) fail++;
        }
    }

    {
        p521_scalar s, e;
        p521_ge R;
        p521_gej Rj;
        p521_scalar_set_int(&s, 3);
        p521_scalar_set_int(&e, 0);
        p521_ecmult_gen(&ctx->ecmult_gen_ctx, &Rj, &s);
        p521_ge_set_gej(&R, &Rj);
        if (!p521_schnorr_verify_equation(&R, &p521_ge_const_g, &e, &s)) {
            printf("EX=%d verify_eq(e=0,s=3,R=sG) returned 0\n", EXHAUSTIVE_TEST_ORDER); fail++;
        } else {
            printf("EX=%d verify_eq(e=0,s=3,R=sG) returned 1\n", EXHAUSTIVE_TEST_ORDER);
        }
        p521_scalar_set_int(&s, 4);
        if (p521_schnorr_verify_equation(&R, &p521_ge_const_g, &e, &s)) {
            printf("EX=%d verify_eq(e=0, wrong s) accepted\n", EXHAUSTIVE_TEST_ORDER); fail++;
        }
    }

    {
        unsigned char seed[32];
        int i;
        memset(seed, 0x42, sizeof(seed));
        for (i = 0; i < 40; i++) {
            seed[0] = (unsigned char)i;
            if (!secp521r1_context_randomize(ctx, seed)) { fail++; break; }
            if (p521_ge_is_infinity(&ctx->ecmult_gen_ctx.ge_offset)) {
                printf("EX=%d blind ge_offset infinity at seed %d\n", EXHAUSTIVE_TEST_ORDER, i); fail++; break;
            }
        }
        printf("EX=%d 40 randomize calls finite offsets=%s\n", EXHAUSTIVE_TEST_ORDER, fail ? "NO" : "yes");
    }

    secp521r1_context_destroy(ctx);
    printf("EX=%d FAILS=%d\n", EXHAUSTIVE_TEST_ORDER, fail);
    return fail ? 1 : 0;
}
CEOF

cat > build/check_zero_prod_gen.c <<'CEOF2'
#include <stdio.h>
#include <string.h>
#include "p521_impl.h"
int main(void) {
    secp521r1_context *ctx = secp521r1_context_create(SECP521R1_CONTEXT_NONE);
    p521_scalar s, e, t0; p521_ge R, p, g; p521_gej Rj;
    int fail = 0;
    if (!ctx) return 2;
    p521_scalar_set_int(&s, 3); p521_scalar_set_int(&e, 0); p521_scalar_set_int(&t0, 0);
    p521_ecmult_gen(&ctx->ecmult_gen_ctx, &Rj, &s);
    p521_ge_set_gej(&R, &Rj);
    if (!p521_schnorr_verify_equation(&R, &p521_ge_const_g, &e, &s)) { printf("prod verify_eq(e=0,s=3) failed\n"); fail++; }
    else printf("prod verify_eq(e=0,s=3,R=sG) returned 1\n");
    p521_scalar_set_int(&s, 4);
    if (p521_schnorr_verify_equation(&R, &p521_ge_const_g, &e, &s)) { printf("prod verify_eq(e=0,wrong s) accepted\n"); fail++; }
    else printf("prod verify_eq(e=0,wrong s) rejected\n");
    p521_ge_set_xy(&g, &p521_ge_const_g.x, &p521_ge_const_g.y);
    p = g;
    if (!p521_eckey_pubkey_tweak_add(&p, &t0) || !p521_ge_eq_var(&p, &g)) { printf("prod tweak_add(0) failed\n"); fail++; }
    else printf("prod tweak_add(t=0) returns 1 and key unchanged\n");
    {
        unsigned char seed[32]; int i; memset(seed, 0x42, sizeof(seed));
        for (i = 0; i < 200; i++) {
            seed[0] = (unsigned char)i; seed[1] = (unsigned char)(i >> 8);
            if (!secp521r1_context_randomize(ctx, seed)) { fail++; break; }
            if (p521_ge_is_infinity(&ctx->ecmult_gen_ctx.ge_offset)) { printf("prod blind offset infinity at %d\n", i); fail++; break; }
        }
        printf("prod 200 randomize calls finite offsets=%s\n", fail ? "NO" : "yes");
    }
    secp521r1_context_destroy(ctx);
    printf("prod FAILS=%d\n", fail);
    return fail ? 1 : 0;
}
CEOF2
cc -O2 -std=c89 -Wno-long-long -Wno-unused-function \
  -DECMULT_WINDOW_SIZE=13 -DENABLE_MODULE_EXTRAKEYS -DENABLE_MODULE_SCHNORRSIG -DVERIFY \
  -I"$PIN/p521/include" -I"$PIN/p521/src" -I"$PIN/src" \
  build/check_zero_prod_gen.c "$PIN/p521/src/precomputed_ecmult.c" "$PIN/p521/src/precomputed_ecmult_gen.c" \
  -o build/check_zero_prod
./build/check_zero_prod

for o in 7 17 61; do
  cc -O2 -std=c89 -Wno-long-long -Wno-unused-function \
    -DECMULT_WINDOW_SIZE=13 -DENABLE_MODULE_EXTRAKEYS -DENABLE_MODULE_SCHNORRSIG \
    -DVERIFY -DEXHAUSTIVE_TEST_ORDER=$o \
    -I"$PIN/p521/include" -I"$PIN/p521/src" -I"$PIN/src" \
    build/check_zero_wide_gen.c "$PIN/p521/src/precomputed_ecmult.c" "$PIN/p521/src/precomputed_ecmult_gen.c" \
    -o build/check_zero_wide_$o
  ./build/check_zero_wide_$o
done
```
