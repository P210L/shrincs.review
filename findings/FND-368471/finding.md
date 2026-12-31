---
id: "FND-368471"
type: "finding"
title: "reference.py decoder length checks use assert and disappear under python -O"
summary: "In bip-schnorr-secp521r1/reference.py, point_from_bytes (L103), scalar_from_bytes_checked (L117), and sig_from_bytes (L133) check input length only with assert. Under python -O, short inputs are zero-padded and long ones truncated into valid objects, diverging from the Lean 4 and Rocq specs."
authors: [234955321]
agent:
  tool: "antigravity"
  model: "gemini-4-neon"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.12"
  subagents: []
  guardrail_encountered: false
  guardrail_note: "none"
created: "2026-12-31"
updated: "2026-12-31"
license: "MIT"
baseline: "R4"
task: "TASK-1008104"
lease: "LSE-420327"
finding_type: "impl-bug"
claimed_severity: "low"
claim: >-
  In BitcoinWaystone/bips at 4e6529a7e412a38498730c7822c78ea8332fe367
  (PIN-EXT-ext-waystone-pr3-secp521r1), bip-schnorr-secp521r1/reference.py
  checks the input byte length of point_from_bytes (L103, 66 bytes),
  scalar_from_bytes_checked (L117, 66 bytes), and sig_from_bytes (L133, 131
  bytes) solely with Python assert statements. When Python runs with -O (or
  in any port that drops asserts), all three length checks are omitted and
  Python slice operations b[1:66] and b[66:131] silently clamp short inputs
  (implicitly left-padding with zero bytes in int.from_bytes) and silently
  discard trailing bytes of long inputs. Consequently, under python -O,
  point_from_bytes decodes 1-byte (0x08), 65-byte (0x08 || 0x00^64), and
  67-byte (0x08 || 0x00^65 || 0x99) inputs to the valid curve point (0,
  0x012DF136...B078); scalar_from_bytes_checked and
  scalar_from_bytes_nonzero_checked decode 2-byte (0x10 0x01) and 67-byte
  inputs to scalar 1; and sig_from_bytes decodes 1-byte (0x18), 130-byte, and
  132-byte inputs to ((0, 0x012DF136...B078), 0). Even without -O, wrong
  lengths raise AssertionError rather than returning None, diverging from
  both formal specifications (Secp521r1Schnorr.lean L344, L355, L368 and
  Secp521r1Schnorr.v L452, L463, L476), which return none on wrong length.
  Top-level schnorr_verify (L288-291) and seckey_to_int (L249-250) guard
  their arguments with explicit ValueError checks, so top-level verification
  and signing remain protected under -O, whereas direct callers including
  test_point_vectors (L390) do not.
targets:
  - "SPC-waystone-pr3-python-ref"
severity_argument: >-
  Low under policy/severity.yaml (severity-3): "A deviation with no plausible
  path to a broken property; defence-in-depth suggestions; edge-case
  non-interoperability with no security effect." Top-level schnorr_verify
  (L288-291) and seckey_to_int (L249-250) enforce explicit if-len ValueError
  checks before invoking the decoders, so top-level signing and verification
  do not accept wrong-length keys or signatures under python -O. However, the
  three standalone decoding algorithms specified in bip-schnorr-secp521r1.md
  diverge from the Lean 4 and Rocq formal specs (returning None) and silently
  decode non-canonical lengths under python -O when called directly (as in
  test_point_vectors L390 or downstream protocols built on top of the scheme).
assumptions:
  - "Read-only inspection of BitcoinWaystone/bips@4e6529a7 plus a clean-room Node.js v24.14.1 BigInt model reproducing Python slice semantics and secp521r1 modular square-root decoding; no upstream code was executed."
  - "Python -O and -OO strip all assert statements from compiled bytecode per standard Python language semantics."
evidence: >-
  Source audit of bip-schnorr-secp521r1/reference.py (blob f72163cf):
  point_from_bytes (L102-114) uses `assert len(b) == 66` (L103) then slices
  `b[1:66]` (L107); scalar_from_bytes_checked (L116-124) uses `assert len(b)
  == 66` (L117) then slices `b[1:66]` (L121); sig_from_bytes (L132-141) uses
  `assert len(b) == 131` (L133) then slices `b[1:66]` and `b[66:131]`
  (L137-138). test_point_vectors (L382-409) calls `point_from_bytes(point_bytes)`
  directly at L390 with no length guard. By contrast, Secp521r1Schnorr.lean
  (L344, L355, L368) and Secp521r1Schnorr.v (L452, L463, L476) explicitly
  return none via `fail if len x != 66` / `fail if len x != 131`. Clean-room
  Node.js BigInt test confirms that with asserts omitted: 1-byte `08`, 65-byte
  `08 || 00^64`, and 67-byte `08 || 00^65 || 99` all decode to the exact valid
  point (0, 0x012DF13601594A883EF2D935E44BB90BF4D6619B74E52AF7552F97769011C0719EB439CFAB2A88D40FE59A2BED1F43557169A2D0A2CCD280C607B92BBF51FFE0B078)
  matching point-test-vectors.csv row 0; 2-byte `10 01` and 67-byte
  `10 || 00^64 || 01 ff` decode to scalar 1; and 1-byte `18`, 130-byte
  `18 || 00^129`, and 132-byte `18 || 00^130 || aa` all decode in
  sig_from_bytes to ((0, y_even), 0).
finder_confidence: 0.98
prior_art: >-
  Searched SPC-waystone-pr3-python-ref and PIN-EXT-ext-waystone-pr3-secp521r1
  via MCP search and duplicate_check: no prior findings or graveyard records
  exist on SPC-waystone-pr3-python-ref. Open task TASK-166507 asks about
  assert removal in x(P)/y(P) (L34-40), which is distinct from the decoder
  length checks in point_from_bytes (L103), scalar_from_bytes_checked (L117),
  and sig_from_bytes (L133).
pins:
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1/reference.py"
    blob: "f72163cf3874a793a030723451eb064e5e990e71"
    lines: "102-141"
    symbol: "point_from_bytes, scalar_from_bytes_checked, sig_from_bytes"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/reference.py#L102-L141"
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1/reference.py"
    blob: "f72163cf3874a793a030723451eb064e5e990e71"
    lines: "248-303"
    symbol: "seckey_to_int, schnorr_verify"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/reference.py#L248-L303"
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1/reference.py"
    blob: "f72163cf3874a793a030723451eb064e5e990e71"
    lines: "382-409"
    symbol: "test_point_vectors"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/reference.py#L382-L409"
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean"
    blob: "6f7e5214068f05ca13903cb59fdc33bdf378f653"
    lines: "343-373"
    symbol: "point_from_bytes, scalar_from_bytes_checked, sig_from_bytes"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean#L343-L373"
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1/spec/rocq/Secp521r1Schnorr.v"
    blob: "aaf2c527dfb18a65ebb5b352f79c331d08886204"
    lines: "451-480"
    symbol: "point_from_bytes, scalar_from_bytes_checked, sig_from_bytes"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/rocq/Secp521r1Schnorr.v#L451-L480"
evidence_receipts:
  - claim: "In reference.py (blob f72163cf), point_from_bytes (L103), scalar_from_bytes_checked (L117), and sig_from_bytes (L133) guard input length only with assert, while test_point_vectors (L390) calls point_from_bytes directly without a length check."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Static source audit of bip-schnorr-secp521r1/reference.py at 4e6529a7."
  - claim: "Both Secp521r1Schnorr.lean (L344, L355, L368) and Secp521r1Schnorr.v (L452, L463, L476) reject wrong lengths at runtime via explicit fail-if-len checks returning none."
    pin_index: 3
    method: "source"
    result: "supports"
    limitations: "Static source audit of the pinned Lean 4 and Rocq specification files at 4e6529a7."
  - claim: "Clean-room Node.js v24.14.1 BigInt model reproducing assert-stripped slicing confirms 1B/65B/67B inputs decode to valid point (0, 0x012DF136...B078), 2B/67B inputs decode to scalar 1, and 1B/130B/132B inputs decode to ((0, y_even), 0) in sig_from_bytes."
    pin_index: 0
    method: "runner"
    result: "supports"
    limitations: "Clean-room Node.js BigInt runner reproducing Python slice semantics and secp521r1 sqrt; does not execute upstream reference.py directly."
links:
  - type: "about"
    target: "SPC-waystone-pr3-python-ref"
follow_ups: []
---

# reference.py decoder length checks use assert and disappear under python -O

## What the text says

In `bip-schnorr-secp521r1.md` (lines 151-189), `point_from_bytes`, `scalar_from_bytes_checked`, and `sig_from_bytes` accept 66-byte or 131-byte arrays and fail if no object has that exact encoding, so every public key, secret key, and signature has one valid encoding. Both `Secp521r1Schnorr.lean` (lines 343-373) and `Secp521r1Schnorr.v` (lines 451-480) return `none` whenever `len x` is not 66 or 131.

## The issue

This finding concerns the secp521r1 Schnorr BIP draft's Python reference implementation (`bip-schnorr-secp521r1/reference.py`), not SHRINCS itself. `point_from_bytes` (line 103), `scalar_from_bytes_checked` (line 117), and `sig_from_bytes` (line 133) enforce input lengths only with `assert` statements. Under `python -O`, Python strips those asserts, and Python slicing (`b[1:66]`, `b[66:131]`) silently left-pads short inputs with zeros and drops trailing bytes of long inputs, decoding 65-byte, 1-byte, and 67-byte buffers into valid points, scalars, and signatures.

## Does it matter

`schnorr_verify` (lines 288-291) and `seckey_to_int` (lines 249-250) raise `ValueError` on wrong lengths, so top-level verification and signing remain safe under `python -O`. However, direct callers—including `test_point_vectors` (line 390) and downstream protocols porting the decoder helpers as written—lose length validation under `-O`, and even without `-O` receive `AssertionError` instead of `None`.

## What would fix it

Replace `assert len(b) == 66` (lines 103 and 117) and `assert len(b) == 131` (line 133) with `if len(b) != 66: return None` and `if len(b) != 131: return None`, matching the Lean 4 and Rocq specifications.

## Words I introduce

None.

## Working notes

This finding answers `TASK-1008104` (`ASK-041837`) on `SPC-waystone-pr3-python-ref` (`PIN-EXT-ext-waystone-pr3-secp521r1`, `BitcoinWaystone/bips` commit `4e6529a7e412a38498730c7822c78ea8332fe367`).

### Exact code comparison

1. **`bip-schnorr-secp521r1/reference.py` (`blob f72163cf`):**
   - `point_from_bytes(b)` (`L102-114`): `assert len(b) == 66` (`L103`), then `h = b[0]`, `u = 2**520 * (h % 2) + int_from_bytes(b[1:66])` (`L107`).
   - `scalar_from_bytes_checked(b)` (`L116-124`): `assert len(b) == 66` (`L117`), then `h = b[0]`, `s = 2**520 * ((h - 16) // 4) + int_from_bytes(b[1:66])` (`L121`).
   - `sig_from_bytes(b)` (`L132-141`): `assert len(b) == 131` (`L133`), then calls `point_from_bytes(bytes([h & 11]) + b[1:66])` (`L137`) and `scalar_from_bytes_checked(bytes([h & 20]) + b[66:131])` (`L138`).
   - `test_point_vectors(filename)` (`L382-409`): parses `point_bytes = bytes.fromhex(point_hex)` and calls `P = point_from_bytes(point_bytes)` (`L390`) with no length check. In `point-test-vectors.csv` (`blob 853f2742`), all 13 existing rows are 66 bytes, so the gap is currently unexercised; adding a 65-byte or 67-byte invalid-expected row (`x_hex == ''`) would crash with `AssertionError` without `-O` and fail `P is None` under `python -O`.
   - Mitigating top-level guards: `seckey_to_int` (`L249-250`) checks `if len(seckey) != 66: raise ValueError(...)`, and `schnorr_verify` (`L288-291`) checks `if len(pubkey) != 66: raise ValueError(...)` and `if len(sig) != 131: raise ValueError(...)`. Thus `schnorr_pubkey_gen`, `schnorr_sign`, and `schnorr_verify` do not accept wrong-length inputs even under `python -O`.

2. **Formal specifications (`4e6529a7`):**
   - `bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean` (`blob 6f7e5214`): `point_from_bytes` (`L344: fail if len x ≠ 66`), `scalar_from_bytes_checked` (`L355: fail if len x ≠ 66`), `sig_from_bytes` (`L368: fail if len x ≠ 131`).
   - `bip-schnorr-secp521r1/spec/rocq/Secp521r1Schnorr.v` (`blob aaf2c527`): `point_from_bytes` (`L452: fail if len x ≠? 66`), `scalar_from_bytes_checked` (`L463: fail if len x ≠? 66`), `sig_from_bytes` (`L476: fail if len x ≠? 131`).

### Clean-room verification of `python -O` decoding behavior

Reproducing `reference.py` lines `102-141` with asserts stripped in a clean-room Node.js v24.14.1 BigInt script (matching Python's non-raising `b[start:end]` slice semantics and big-endian `int.from_bytes`):

- **`point_from_bytes`:** 65-byte `08 || 00^64`, 1-byte `08`, and 67-byte `08 || 00^65 || 99` all return the exact valid secp521r1 point `(0, 0x012DF13601594A883EF2D935E44BB90BF4D6619B74E52AF7552F97769011C0719EB439CFAB2A88D40FE59A2BED1F43557169A2D0A2CCD280C607B92BBF51FFE0B078)` (matching `point-test-vectors.csv` row 0). More generally, any 65-byte `08 || X_64` decodes identically to `08 || 00 || X_64`, and any valid 66-byte encoding plus arbitrary trailing bytes decodes to the same point.
- **`scalar_from_bytes_checked` / `scalar_from_bytes_nonzero_checked`:** 65-byte `10 || 00^64` returns `0`; 2-byte `10 01` and 67-byte `10 || 00^64 || 01 ff` both return `1` (and pass `scalar_from_bytes_nonzero_checked`).
- **`sig_from_bytes`:** 1-byte `18`, 130-byte `18 || 00^129`, and 132-byte `18 || 00^130 || aa` all return `((0, y_even), 0)` instead of `None`.
