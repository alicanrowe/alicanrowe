![Stinger, the K vessel mold and the dovetail glove, on black](.github/banner.png)

# Alican Rowe

Designer-maker building **PHLASMA**: a design tool for robots and platforms where an agent submits a job, a deterministic judge checks the physics, and the result is a sealed evidence record anyone can verify offline.

## The 60-second version

| | |
|---|---|
| **Problem** | Hardware designs ship with claims ("the motor has margin", "the mold has draft") that a reviewer cannot re-check. Agents make this worse: fast output, no audit trail. |
| **System** | [phlasma-studio](https://github.com/alicanrowe/phlasma-studio): constraint-driven parametric CAD, mechanism and drive checks against vendor motor curves, tolerance stack-ups, MuJoCo robot sims, STEP in and out. Apache-2.0, Python, one Rust verifier. |
| **Proven** | 342 test functions, 213 merged PRs. CI, docker, regression and repro workflows green on `main` (16 Dec 2026); the `portable` build workflow is red and being fixed. Stinger r14b: 28 of 28 requirements pass in `phlasma verify` (re-run 17 Dec, 68 s on a clean install; all 28 are results imported into the record), with the balance recomputed by hand ([report](https://github.com/alicanrowe/phlasma-studio/blob/main/examples/mech/stinger_r14/reports/stinger_r14_balance_independent.md)). Held-out STEP tests are published with their failures. |
| **Run it** | `pip install "git+https://github.com/alicanrowe/phlasma-studio[robot]"` then `phlasma verify examples/mech/stinger_r14/stinger_r14.verify.json --out out`. Details in the [repo README](https://github.com/alicanrowe/phlasma-studio#readme). |
| **Next** | Build and measure. Nothing below has been built, printed, poured or cut yet. The first bench tests (stone friction, honing removal rate) are written; the numbers that would calibrate the simulator do not exist until they run. |

Status words used below: **designed** (CAD exists), **simulated** (physics run on it), **verified** (checked by a deterministic judge and sealed), **built** (exists in the world). Today nothing here is built.

## How a design gets judged

```mermaid
flowchart LR
  J["JSON job<br/>requirements + inputs"] --> D["Deterministic judge<br/>named algorithms, seeded"]
  D --> E["Evidence record<br/>verdict, margin, assumptions, open items"]
  E --> S["Seal<br/>SHA-256 chain, optional Ed25519"]
  S --> V["Offline verify<br/>Python or static Rust binary"]
```

A language model may read the input sentence and nothing else. Every judgement is a named algorithm with a reference and a validation, or the record says "none yet" and lists it as open. Tamper with a sealed record and verification fails.

## Current work

| Project | State on 17 Dec 2026 | Evidence |
|---|---|---|
| **Stinger**: a revolver robot that sharpens a full chisel set on Ohishi stones | Designed and verified in simulation (r14b). Order and cut package prepared; drives checked against vendor pull-out charts; balance recomputed by hand. **Not built.** Weakest input: stone friction is assumed, a bench pull test would settle it. | [examples/mech/stinger_r14](https://github.com/alicanrowe/phlasma-studio/tree/main/examples/mech/stinger_r14) |
| **K**: a concrete vessel and its 53-part multi-part printable mold | Rev d passes thickness and draft gates (recorded results; the mold source is private, so CI does not re-run them). Three 6 mm thin spots are documented, not forced. **Nothing printed or poured.** | [examples/cad/k_mold](https://github.com/alicanrowe/phlasma-studio/tree/main/examples/cad/k_mold) |
| **IKIYA**: a laser-cut leather coat | In progress. Cloth-sim gates (seam 3 mm, stretch 3 %, penetration 0.5 %) recorded as rows. | [examples/cad/ikiya](https://github.com/alicanrowe/phlasma-studio/tree/main/examples/cad/ikiya) |

![The assembled K mold in outline beside all 53 of its parts laid flat](.github/k-parts.png)

![Stinger in outline beside all 91 made parts laid flat](.github/stinger-parts.png)

## Also

- **MOTHRON** ([mothron.com](https://mothron.com)): an abliterated model family, large "Trons" and small "Moths". Weapons and malware end uses stay refused. Source is private. A public small model: [phlasma/Qwen3-4B-Instruct-2507-heretic](https://huggingface.co/phlasma/Qwen3-4B-Instruct-2507-heretic) (15 Dec 2026), derived from Qwen3-4B-Instruct-2507 with the heretic method by p-e-w.
- **P0XTER** ([p0xter.com](https://p0xter.com)): a prompt router and second brain; [live.p0xter.com](https://live.p0xter.com) shows machine load.
- **Compute:** a home tower with an RTX 4090 and a DGX Spark run the sims.
- **Skills:** 17 small Claude Code skills for design and making ([hardwood-furniture-cad](https://github.com/alicanrowe/hardwood-furniture-cad), [seating-load-check](https://github.com/alicanrowe/seating-load-check), [website-publishing](https://github.com/alicanrowe/website-publishing), [design-taste](https://github.com/alicanrowe/design-taste) and others). Supporting tools, not the lead.

Portfolio: [alicanrowe.com](https://www.alicanrowe.com) · Product: [phlasma.com](https://www.phlasma.com)
