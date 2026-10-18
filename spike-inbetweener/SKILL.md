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

## 4. Look at the frames. All of them. Before any metric.

This is the rule the project exists to enforce.

A spike once reported "no ghosting" from three frames out of 180. The
operator opened the rest: *"gen_04.png has two heads and maybe 3 feet;
gen_05.png has two bodies and three arms."* The retraction cost more
than looking would have.

So: build contact sheets and read them, then open the frames that matter
at full size.

```bash
magick montage out/f0{00,01,02,03,04,05,06}.png \
  -tile 7x1 -geometry 380x263+3+3 -label '%f' row1.png
```

Put the generated frames and the artist's drawings in **two rows of the
same montage**, at the same positions. A difference you cannot see in
that picture is not a finding.

## 5. Every metric is a hypothesis until a picture agrees with it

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

## 6. Check the defaults you inherited

That third arm was a `--cfg 3.0` against the upstream default of 7.5.
Before blaming a model, diff your settings against the ones its authors
ship, and say in the write-up which you used.

## 7. Vary the knob that is not on the question list

The Fun-InP spike's most useful result — frame count dominates
everything, including the prompt — was not one of the questions asked.
A spike that only answers its brief is half a spike. Sweep one
structural parameter the brief takes for granted.

For generative video models specifically: **the frame count is a claim
about how much motion exists between the keys.** These models are
trained on 81-frame clips. Ask for 21 frames between two drawings one
drawing apart and the model will invent most of a second of motion and
ignore both keys. Drive the generator at the frame count the chart
implies.

## 8. Run configuration questions as a matrix, not from theory

When the operator asks what to put in a prompt, or which setting to use,
**build the matrix and run it.** A well-formed prior about how text
conditioning works was half wrong, and only the run showed which half.

Design the arms so each adds exactly one kind of information, so the
responsible kind can be isolated. Then **say plainly which arms you did
not run** — a four-arm table reporting two arms reads as four.

## 9. The write-up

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

## 10. Archive the evidence out of tree

The corpus art is owned by the client and is not published, so
**generated frames derive from it and are not published either.**

```bash
OUT=~/lab/storymator/spikes/<model>-<date>
mkdir -p "$OUT"/{montages,frames}
# montages, every generated frame, the throwaway runner, every log
```

Name the path in the write-up's final section.

## 11. Commit, and state the disposition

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
