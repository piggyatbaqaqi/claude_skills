# Licence lineage

**Trace the checkpoint's lineage, not its card.** The card states the
licence someone chose for the repository. The weights carry whatever the
thing they were fine-tuned from carried, and that is usually not written
down anywhere near them.

## Standing position

| class | status |
|---|---|
| Apache-2.0, MIT, BSD-3, CC-BY | accepted |
| OpenRAIL-M | **accepted** 2026-10-13 — field-of-use restrictions are neither a commercial nor an ethical concern for this project |
| CC-BY-SA-4.0 | accepted for data and targets |
| LTX-2 Community License Agreement | **accepted** 2026-11-07 for LTX-2 / 2.3 weights, on behalf of Wiki Wiki Cartoons — free under $10M revenue, LoRAs are Derivatives, no duty to publish; item 20 bars products competing with Lightricks |
| LTX-2.x Community License Agreement | **accepted** 2026-11-07 for LTX-2.5 (`LICENSE-2_x` in the LTX-2 repo). Adds AI-regulation duties, no stripping watermarks or latent disclosure, LoRA transfer limits. A separate class: one LTX release can change agreements, so read the repo README's model table |
| **anything non-commercial** | **blocks**, for code and for weights alike |

Ask the operator before accepting a class not on this list. Do not
assume a new one is fine because an adjacent one was.

## The procedure

1. Read the licence file in the repository, not the card's badge.
2. Find what the weights were trained or fine-tuned **from**, and repeat
   from step 1 on that. Keep going until you reach a model whose weights
   were trained from scratch under a stated licence.
3. Check whether code and weights are licensed **separately**. They
   frequently are, and the weights are usually the more restrictive.
4. Check whether the same weights are sold as a product. If they are,
   the permissive-looking code licence is covering the wrapper, not the
   model.
5. Record the result in `docs/bibliography.bib` with the date traced.

## The record

Four candidates were recommended in this project before their licences
were checked. All four recommendations were wrong.

| candidate | what the card suggested | what it is |
|---|---|---|
| **FrameFusion** | Apache-2.0 | code Apache-2.0, **weights CC BY-NC 4.0** — and the same model is sold as a Steam product. Blocked, after being recommended repeatedly while marked "unverified" |
| **ToonCrafter** | assumed to descend from SVD | descends from **VideoCrafter1**: "personal/research/non-commercial". Blocked |
| **Sketch-Simplification** | reported as MIT | **non-commercial for both code and models.** Blocked |
| **Tahoma2D** | asserted GPL-3.0 | **BSD 3-Clause** — which makes it *more* usable as prior art, not less. The error was in the direction of excessive caution and was still an error |
| **FILM** (Google) | Apache-2.0 code | weights **unstated** — a Google Drive link with no terms. Verify before use; also TensorFlow 2 against this project's torch stack |
| **RIFE** (Practical-RIFE) | MIT | MIT for code and weights. One downstream derivative (RIFE-for-Nuke) claims the *training data* may carry non-commercial terms. That is a third-party claim, not the author's — but it is worth one question to the author before anything ships |
| **Wan2.1-Fun-InP** | Apache-2.0 | Apache-2.0, lineage traced to Wan2.1 (Apache-2.0) 2026-10-18. Clean |
| **ToonComposer** | MIT | MIT. Clean; blocked on hardware, not licence |

The pattern: the error is almost always in the same direction — a
permissive code licence read as covering the weights. Check the weights
separately, every time.

## Inbound weights generally

A checkpoint is only as free as the most restrictive thing in its
ancestry, and fine-tuning does not launder a licence. When a card is
silent about what it was trained from, that silence is the finding, and
it goes in the write-up as "unstated" rather than as "permissive".
