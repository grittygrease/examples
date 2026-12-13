# ProofFrog formalization of draft-irtf-cfrg-hybrid-kems

FrogLang models and machine-checked ProofFrog proofs of the four hybrid
KEM frameworks specified in:

> CFRG, *Hybrid PQ/T Key Encapsulation Mechanisms*,
> [draft-irtf-cfrg-hybrid-kems](https://datatracker.ietf.org/doc/draft-irtf-cfrg-hybrid-kems/).
> Models were built against **-10**; see the report for the differences from -12.

The four frameworks (draft Sections 5.3 to 5.6) each combine a post-quantum KEM
(`KEM_PQ`) with a traditional component, either another KEM (`KEM_T`) or a
nominal group (`NG`, draft Section 4), via a key-derivation function (`KDF`).
This directory contains scheme definitions for all four, together with
127 proofs of correctness, IND-CCA (including explicit-rejection CK), LEAK-BIND-K-{CT,PK} (including all 24 explicit-rejection variants), full CDM24 MAL-BIND (modes g = 0, 1, 2), and
HON-BIND-K-{CT,PK}.

> This README describes what the artifact contains and how to run it.
> The results, the assumptions they rest on, the modelling choices and
> their limits, and our comments to the research group are in
> **[REPORT-CFRG-20260722.md](REPORT-CFRG-20260722.md)**; the per-proof
> assumption counts are in its companion
> **[BOUNDS-CFRG-20260722.md](BOUNDS-CFRG-20260722.md)**. Read the report
> before citing anything from this directory, in particular its Section 5
> (scope and caveats), which characterizes what these proofs establish.

## Directory layout

| Path | Contents |
|------|----------|
| [`primitives/`](primitives/) | `KEM`, `NominalGroup`, `KDF`, `PRG`, `Label`, `HashInputPacking` |
| [`games/KEM/`](games/KEM/) | `INDCCA`, `INDCCA_ROM`, `Correctness`, `CorrectnessWithDK`, `KeyGenEquiv`, `C2PRI`, plus [`Binding/`](games/KEM/Binding/) and its ROM variants |
| [`games/Group/`](games/Group/) | `SDH`, `SDH_SS`, `NGCorrectness`, `RandomScalarDist` |
| [`games/KDF/`](games/KDF/) | `KDFCollisionResistance`, `KDFFirstKeyPRF`, `KDFSecondKeyPRF`, `KDFPRFSec` |
| [`games/PRG/`](games/PRG/) | `PRGSec` |
| [`games/ROM/`](games/ROM/) | Statistical helper games: `LazyROTwoViewsExcluded[Programmed]`, `LazyRO{One,Two}Seeded`, `CGLazyRO{One,Two}Seeded`. All six carry an LLM-written EasyCrypt proof of their declared bound (`*.ec` alongside). |
| [`schemes/{UG,UK,CG,CK}/`](schemes/) | `*_seedbased.scheme`, `*_expanded.scheme`; RO-flavoured PRG/KDF wrapper schemes |
| [`schemes/Helpers/`](schemes/Helpers/) | `SeededKEMWrapper.scheme` |
| [`proofs/{UG,UK,CG,CK}/`](proofs/) | All correctness, IND-CCA, and binding proofs |
| [`proofs/Generic/`](proofs/Generic/) | `LEAK_implies_HON_BIND_K_{CT,PK}` |

## Naming conventions

Proof filenames are `<framework>_<form>_<property>.proof`.

- **Framework.** `UG`, `UK`, `CG`, `CK`. The first letter is the combiner
  (`U` = UniversalCombiner, draft Sections 5.3 and 5.4; `C` = C2PRICombiner,
  Sections 5.5 and 5.6); the second is the traditional component
  (`G` = nominal group, `K` = KEM).
- **Form.** `seedbased` (draft -12 Section 5.2's primary definition: `dk` is
  the seed and `Decaps` re-runs `expandDecapsKey*` on every call) or
  `expanded` (`dk = (dk_PQ, ek_PQ, dk_T, ek_T)`, the alternative that the
  same section permits).
- **Property.** `Correctness`, `INDCCA_{PQ,T}` for the two complementary
  branches, and `{LEAK,HON}_BIND_K_{PK,CT_DIFFKEY,CT_SAMEKEY}`.

`K-CT` binding is split across two files. Figure 5 of
[CDM24](REPORT-CFRG-20260722.md#ref-cdm24), the source of the binding notions,
gives an `X-BIND-K-CT` that lets the adversary choose a bit selecting
between two scenarios: two
independently generated receiver keypairs (`DIFFKEY`) or a single keypair
with a re-encapsulation collision (`SAMEKEY`). A KEM is K-CT-binding iff
it withstands both, so each is mechanized as a straight-line game and both
are proved. Draft -12 Section 6.4.2 describes the same case distinction.

## Mapping from draft sections to files

| Draft section | File |
|---|---|
| Section 4.1 (KEMs) | [`primitives/KEM.primitive`](primitives/KEM.primitive) |
| Section 4.2 (Nominal groups) | [`primitives/NominalGroup.primitive`](primitives/NominalGroup.primitive) |
| Section 5.2 (Seed-form decapsulation key) | All `*_seedbased.scheme` files |
| Section 5.2 (Expanded decapsulation key) | All `*_expanded.scheme` files |
| Section 5.3 (UniversalCombiner with `NG`) | [`schemes/UG/`](schemes/UG/) |
| Section 5.4 (UniversalCombiner with two KEMs) | [`schemes/UK/`](schemes/UK/) |
| Section 5.5 (C2PRICombiner with `NG`) | [`schemes/CG/`](schemes/CG/) |
| Section 5.6 (C2PRICombiner with two KEMs) | [`schemes/CK/`](schemes/CK/) |
| Section 6.1.2 (C2PRI) | [`games/KEM/C2PRI.game`](games/KEM/C2PRI.game) |
| Section 6.1.3 (Strong Diffie-Hellman) | [`games/Group/SDH.game`](games/Group/SDH.game); our proofs use the variant [`games/Group/SDH_SS.game`](games/Group/SDH_SS.game) instead, as discussed in [Finding F2 of the report](REPORT-CFRG-20260722.md#f2-the-traditional-branches-of-ug-and-cg-depend-on-a-variant-of-sdh-over-shared-secret-encodings-not-group-elements) |
| Section 6.1.4 (Binding properties) | [`games/KEM/Binding/`](games/KEM/Binding/) |
| Section 6.1.6 (PRG requirements) | [`games/PRG/PRGSec.game`](games/PRG/PRGSec.game) |
| Sections 6.2.1 and 6.4.1 (IND-CCA) | [`proofs/*/[A-Z]*_INDCCA_{PQ,T}.proof`](proofs/) |
| Sections 6.2.2 and 6.4.2 (Binding) | [`proofs/*/[A-Z]*_BIND_*.proof`](proofs/) |

## Verifying

From the repository root:

```bash
D=examples/applications/cfrg-hybrid-kems

# Parse the primitives and games.
for f in $D/primitives/*.primitive $D/games/*/*.game $D/games/*/*/*.game; do
    python -m proof_frog parse "$f" || echo "FAIL: $f"
done

# Type-check the schemes.
for f in $D/schemes/*/*.scheme; do
    python -m proof_frog check "$f" || echo "FAIL: $f"
done

# Verify every proof.
for f in $D/proofs/*/*.proof; do
    python -m proof_frog prove "$f" || echo "FAIL: $f"
done

# Or via the integration suite.
pytest tests/integration/test_proofs.py -k cfrg-hybrid-kems
```

Each proof declares a `bound:` clause stating the concrete advantage bound
it establishes; `prove` checks the claim against the bound it synthesizes
from the hop sequence.

To inspect a single proof:

```bash
python -m proof_frog prove   <file>.proof   # verify, print the hop table and bound
python -m proof_frog describe <file>.game   # human-readable game description
```

## EasyCrypt re-checking

As an independent check, proofs are also exported to EasyCrypt, where 28 of
the 57 are currently accepted. That coverage and its caveats, including that
the exported EasyCrypt models and proofs have not been reviewed by an
EasyCrypt expert, are in
[Section 3.5 of the report](REPORT-CFRG-20260722.md#35-exporting-from-prooffrog-to-easycrypt).

## Out of scope

- Concrete instantiations (ML-KEM, X25519, P-256, and so on). All proofs are
  generic over the component KEM and nominal group.
- Explicitly rejecting IND-CCA for UG, UK, and CG (explicit-rejection CK IND-CCA and all 24 explicit-rejection LEAK-BIND variants are proved in `proofs/*/Explicit*.proof`).
- Quantum-attacker reasoning; ROM results do not lift to the QROM.

See [Section 5 of the report](REPORT-CFRG-20260722.md#5-scope-and-caveats) for the
full statement of what these proofs do and do not establish.

## Explicit-rejection CK IND-CCA proofs

To cover the explicitly rejecting component model of `draft-irtf-cfrg-hybrid-kems`
Section Error Handling and Section 6.4.1 (extending `COS+26` beyond total decapsulation
functions), this directory provides native-option (`SharedSecret?`) IND-CCA proofs for CK:

- **Primitive & schemes:** `primitives/OptionExplicitKEM.primitive`,
  `schemes/CK/OptionExplicitCK_expanded.scheme`, and
  `schemes/CK/OptionExplicitCK_seedbased.scheme`.
- **Games:** `games/KEM/ExplicitKEM_{INDCCA,C2PRI}.game`,
  `games/KEM/ExplicitKEMCorrectnessWithDK.game`, and
  `games/KEM/OptionExplicitKEMKeyGenEquiv.game`.
- **Proofs (3):** `proofs/CK/ExplicitCK_expanded_INDCCA_{PQ,T}.proof` and the modular
  hidden-seed bridge `proofs/CK/ExplicitCK_seedbased_from_expanded_INDCCA.proof`
  (via `PRGSec` and `OptionExplicitKEMKeyGenEquiv`, covering both branches).

## Explicit-rejection and fallible nominal-group LEAK-BIND proofs

Covers all 24 `(framework, format, property)` `LEAK-BIND` variants under explicit
rejection and fallible nominal-group operations (`Exp` invalid encodings for P-256 /
P-384 and `ElementToSharedSecret` non-contributory rejection for X25519) in the
standard model:

- **Primitives & schemes:** `primitives/ExplicitKEM.primitive` (tagged `[Bool, T]`
  representation; equivalent to `SharedSecret?` for stateless standard-model `H`
  and total encoders), `primitives/ExplicitNominalGroup.primitive`, and all eight
  `schemes/{UG,UK,CG,CK}/Explicit{UG,UK,CG,CK}_{expanded,seedbased}.scheme` variants.
- **Games:** `games/KEM/Binding/ExplicitLEAK_BIND_{K_PK,K_CT_DIFFKEY,K_CT_SAMEKEY}.game`,
  `games/KEM/Binding/ExplicitMALSEED_BIND_K_CT_SAMEKEY.game`,
  `games/Group/ExplicitNGKeyCollision.game`, `games/KEM/ExplicitKEMKeyCollision.game`,
  `games/KEM/ExplicitKEMKeyGenEquiv.game`, and
  `games/Seeded/Explicit{CG,CK}SeededTKeyCollision.game`.
- **Proofs (27):** all 24 explicit-rejection `LEAK-BIND` proofs in the standard model
  (extending PR #56's `TKeyCollisionEvent` lemmas and PR #58's `MALSEED-BIND-K-CT-SAMEKEY`
  reduction), both `Explicit{CG,CK}_seedbased_TKeyCollisionEvent.proof` lemmas, and
  `proofs/Generic/ExplicitMALSEED_implies_LEAK_BIND_K_CT_SAMEKEY.proof`.

## Full CDM24 MAL-BIND proofs (modes g = 0, 1, 2)

Covers all three modes of CDM24 Figure 6 (`g = 0` Encaps/Encaps via Appendix A
`EncapsDerand`, `g = 1` Decaps/Decaps, and `g = 2` Encaps/Decaps) under explicit
rejection and fallible nominal groups:

- **Games (10):**
  - Mode `g = 0`: `ExplicitMAL_BIND_K_{CT,PK}_ENCAPS.game`.
  - Mode `g = 1`: `ExplicitMAL_BIND_K_CT_DECAPS.game`,
    `ExplicitMAL_BIND_K_CT_DIFFKEY_Seeded.game`, `ExplicitMAL_BIND_K_PK_Seeded.game`
    (plus `ExplicitMALSEED_BIND_K_CT_SAMEKEY.game` from Branch 2b).
  - Mode `g = 2`: `ExplicitMAL_BIND_K_CT_MIXED.game`,
    `ExplicitMALSEED_BIND_K_{CT,PK}_MIXED.game`.
  - Seeded key-derivation collision resistance (for `CG`/`CK` `g = 1` distinct-seed):
    `games/Group/SeededNGKeyCR.game` and `games/KEM/ExplicitSeededKEMKeyCR.game`
    (justified when `G` is modeled as a random oracle: `q_G(q_G-1)/2 * gamma_T`
    classically, and `O(q_G^3 * p_max)` in the QROM for uniform / bounded-multiplicity
    derived keys, independent of DLP/SDH hardness).
- **Proofs (34):**
  - `UG` and `UK` (16 proofs): full `MAL-BIND-K-CT` (`g = 0, 1, 2`, expanded and
    seeded) and full seeded `MAL-BIND-K-PK` (`g = 0, 1, 2`, canonical derived `ek`)
    in the standard model from `KDFCollisionResistance(H)` alone.
  - `CG` and `CK` (14 proofs): full seeded `MAL-BIND-K-CT` and `MAL-BIND-K-PK`
    (`g = 0, 1, 2`) from `KDFCollisionResistance(H)`, `Seeded{NG,KEM}KeyCR` (`g = 1`
    distinct seeds, requiring no two-key `MAL-BIND` assumption on `KEM_PQ`), and
    seed-derived `KEM_PQ` binding (`g = 0` `MAL-BIND`, `g = 1` `MALSEED-SAMEKEY`,
    `g = 2` `MALSEED-MIXED`). Note that `expanded.EncapsDerand` is syntactically
    identical to `seedbased.EncapsDerand`, so `g = 0` carries over directly to
    expanded keys.
  - `Generic` (4 proofs): `ExplicitMAL_implies_{MALSEED_BIND_K_CT_SAMEKEY,MALSEED_BIND_K_CT_MIXED,LEAK_BIND_K_CT_DIFFKEY,LEAK_BIND_K_CT_SAMEKEY}.proof`.
