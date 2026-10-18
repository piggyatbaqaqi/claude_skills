---
name: spike-inbetweener
description: Run a throwaway spike against a candidate inbetweening, frame-interpolation, or sketch-to-video model for the storymator pencil test — RIFE, Wan-Fun-InP, ToonComposer, FILM, GIMM-VFI, ToonCrafter, or whatever is next. Use this whenever the operator proposes trying a new model on the drawings, asks whether some checkpoint will run on the card, asks what to put in a prompt for one, or wants an existing spike rerun with different settings. Use it also when a spike's result needs writing up, retracting, or defending, because the metric graveyard and the licence record live here rather than in the repo.
---

# Spiking a candidate inbetweener

A spike is throwaway code answering one question about an outside model.
TDD is suspended for the code and **not** for the honesty of the result:
the deliverable is a dated findings document in `docs/planning/`, a
commit, and an archive of evidence out of tree. Downloaded weights are
kept.

Three spikes have run this procedure — ToonComposer, RIFE,
Wan2.1-Fun-InP. Every rule below is here because skipping it cost a
retraction.

## 1. Licence lineage, before anything downloads

**Trace the checkpoint's lineage, not its card.** The model card is the
least reliable document in the chain.

Accepted: Apache-2.0, MIT, BSD, CC-BY, OpenRAIL-M (field-of-use
restrictions cleared for this project 2026-10-13). **Non-commercial
blocks**, for code and weights alike. Ask the operator before accepting
a licence class not already on that list.

Read `references/licence-lineage.md` for the procedure and the record of
what has already been blocked and why. Four candidates were recommended
before their licences were checked; all four were wrong.

## 2. Check for a runner you already have

The Fun-InP spike cost hours instead of days because `diffsynth` was
already installed from the ToonComposer spike and its existing pipeline
already matched the new model's conditioning. Nobody would have guessed
that from the model card, which had no code snippet at all.

Before cloning an inference repo:

```bash
# what does the model actually expect?
cat <snapshot>/config.json          # in_dim, model_type, dim, num_layers
python -I keys.py                   # state-dict keys: img_emb? k_img? patch_embedding shape?
```

Then compare against the pipelines already on disk. `in_dim: 36` with
`img_emb.proj.*` and `cross_attn.{k,v}_img` is Wan2.1-I2V's layout —
16 noisy + 4 mask + 16 reference channels plus CLIP cross-attention —
and any pipeline that drives Wan I2V will drive it. Check how the
candidate pipeline builds its mask: start-and-end conditioning needs the
mask set at the **first and last** frame, not just the first.

A pipeline that needs patching is a cost; say so early. ToonComposer
needed a block-swap patch this card could barely run, and that is why it
is not the lead.

## 3. Read the corpus manifest before opening a single image

`data/corpora/<name>/manifest.json` records things that are not
recoverable from the files: which pass each sheet belongs to, the
drawing number, the pairing, and — the one that has bitten twice —
**capture order is not drawing order**. Sheet sizes are not uniform
either, so absolute pixel coordinates do not transfer between sheets.

Three times a recorded corpus fact has been ignored by later code. Read
the manifest first, print the mapping, and index by the recorded drawing
number.

## 4. Get the acceptance criterion before you measure anything

**The deliverable is motion. Nothing measured on a single frame can see
motion.**

This is the rule three retractions have now been spent on, and it is
the one that is easiest to think you are already following.

A spike reported "the easy test works" from frames that were clean,
single-figure, correctly proportioned, hat on head, cane in hand. The
operator looked and rejected it: the foot *jumps to the end position and
holds*. There is no intermediate pose anywhere in the sequence. **A
coherent drawing that is not between the keys is just a third drawing.**

So before judging anything, settle what the operator is looking for.
For an inbetweener it has been, consistently:

> does an **identifiable part** — a foot, a hand, the tip of a prop —
> travel through positions **intermediate between the two keys**, in
> order, without jumping or holding?

Coherence is a precondition, not the test. Report it as such.

## 5. Look at a part across the sequence, not at frames

Contact sheets catch broken drawings. They do **not** catch a held pose,
because every frame in a hold looks fine on its own. A spike once
reported "no ghosting" from three frames out of 180 — but looking at all
180 would still not have caught the failure above.

Two views, and you need both:

```bash
# whole frames, to find broken drawings
magick montage out/f0{00,01,02,03,04,05,06}.png \
  -tile 7x1 -geometry 380x263+3+3 -label '%f' row1.png

# ONE BAND across every frame, enlarged, to see whether anything travels
for f in 0 1 2 3 4 5 6 7 8; do
  magick "out/f00$f.png" -crop 460x210+150+330 +repage -resize 300% "band_$f.png"
done
magick montage band_*.png -tile 9x1 -geometry 300x137+3+3 band.png
```

The band crop is what made the foot legible. Pick the band around the
part that carries the motion, keep the crop **identical** across frames
so positions are comparable, and enlarge it.

Then put the generated frames and the artist's drawings in **two rows of
the same montage**, at the same positions. A difference you cannot see
in that picture is not a finding.

## 6. Every metric is a hypothesis until a picture agrees with it

Four have now been refuted on this corpus. Read
`references/refuted-metrics.md` before proposing a fifth — and add yours
to it, either way.

The standing conclusion: **ink-density statistics cannot see
structure.** Ink fraction, ink centroid, and IoU-against-the-keys have
each been demonstrated blind to duplicated limbs or to the difference
between a good inbetween and a hallucination. Do not invent a threshold
and report a pass rate from it; one such invented threshold produced a
"28 of 33 frames match" claim that the operator refuted by looking,
with *"the adult grows a third arm."*

Thresholds must be a **fraction of the image's own range**, never a
fixed offset — a fixed offset made one preprocessing arm look eight
times better than another for no reason but its brightness.

## 7. Check the defaults you inherited

That third arm was a `--cfg 3.0` against the upstream default of 7.5.
Before blaming a model, diff your settings against the ones its authors
ship, and say in the write-up which you used.

## 8. Vary the knob that is not on the question list

The Fun-InP spike's most useful result — frame count dominates
everything, including the prompt — was not one of the questions asked.
A spike that only answers its brief is half a spike. Sweep one
structural parameter the brief takes for granted.

For generative video models specifically: **the frame count is a claim
about how much motion exists between the keys**, and it is bounded on
*both* sides.

Too many frames and the model invents motion and ignores the keys —
these are trained on 81-frame clips, so 21 frames between two drawings
one drawing apart buys most a second of hallucinated running.

Too few and there is physically nowhere for an intermediate pose to
live. Wan-family VAEs compress time 4:1, and the pipeline allocates
`(num_frames - 1) // 4 + 1` latent frames with the start/end mask
grouped by four. Count the latent groups that are **fully interior** —
neither key pinned inside them:

| num_frames | latent frames | fully-interior latents |
|---|---|---|
| 5 | 2 | **none** — interior shares a latent with the end key |
| 9 | 3 | 1 — the minimum that can represent travel |
| 13 | 4 | 2 |
| 21 | 6 | 4, and far enough from the keys to drift |

At five frames the interior is decoder upsampling of the end pose, so
the foot jumps and holds no matter what prompt, cfg or step count is
used. **Compute this table for any new model before running a sweep**;
it tells you the floor, and it costs one script.

## 9. Run configuration questions as a matrix, not from theory

When the operator asks what to put in a prompt, or which setting to use,
**build the matrix and run it.** A well-formed prior about how text
conditioning works was half wrong, and only the run showed which half.

Design the arms so each adds exactly one kind of information, so the
responsible kind can be isolated. Then **say plainly which arms you did
not run** — a four-arm table reporting two arms reads as four.

## 10. The write-up

`docs/planning/<model>-poc.md`, dated, cross-linked to
`pencil-test-architecture.md` and the previous spike. Structure that has
worked:

1. **What was asked** — quote the operator's brief.
2. **Does it run here** — licence, sizes, runner, VRAM, throughput table.
3. … the findings, each as its own section with the evidence in it.
4. **What is refuted** — including your own prior, named as yours.
5. **Standing against the architecture** — a table of prior claims with
   confirmed / unsettled / refuted against each.
6. **Open** — the questions the spike raised and did not answer.
7. **Artefacts** — the out-of-tree path.

Then update, in the same commit: the candidate table in
`pencil-test-architecture.md` §3, the spike log in
`inking-and-tween-plugins.md` §7a (as a new dated pass), and
`docs/bibliography.bib` with the model and any inference library used,
each `note` carrying the licence and the date its lineage was traced.

## 11. Archive the evidence out of tree

The corpus art is owned by the client and is not published, so
**generated frames derive from it and are not published either.**

```bash
OUT=~/lab/storymator/spikes/<model>-<date>
mkdir -p "$OUT"/{montages,frames}
# montages, every generated frame, the throwaway runner, every log
```

Name the path in the write-up's final section.

## 12. Commit, and state the disposition

Never `git add -A` — it sweeps up whatever the operator left in the tree.
Add the paths you touched, by name.

The commit message carries the findings, not the file list. Then report
to the operator with a disposition table: every finding, what was
recorded, where (file and section), and the commit. **Name anything you
chose not to record, with the rationale.** A git hash alone is not a
disposition.

## Environment

Read `references/environment-traps.md` before the first long run. It
holds the conda, pip, GPU and backgrounding failures that have eaten
whole runs on this machine — several of them silent, which is why they
are worth a file.
