# The metric graveyard

Every automatic quality measure tried on the pencil-test corpus, and how
it died. **Add to this file whenever a new one is proposed, whether it
survives or not.** A metric that is merely untested belongs here too,
marked as such.

The standing conclusion, demonstrated three separate times: **ink-density
statistics cannot see structure.** A drawing with two heads has the same
amount of ink on it as a drawing with one.

## Refuted

### Self-invented MAE threshold

Reported "28 of 33 frames match the reference" from a pass/fail cut
chosen to make the numbers come out. The operator looked at the frames:
*"the adult grows a third arm."*

Dead because **the threshold was invented to fit, and never validated
against a picture.** A pass rate computed from an unvalidated threshold
is not evidence, it is arithmetic.

### Ink centroid, as a measure of travel

Proposed as the tracked feature for `HarnessSpacingError` — measure how
far the drawing has travelled by where its ink sits.

Dead because **the artist's own middle drawing does not sit at the
middle.** Measured across the corpus, the artist's inbetween sits at
mean fraction 0.427 with sd 0.202 — nowhere near 0.5, and far too
variable to use as a spacing contract. The feature measures shape
change, not travel.

### Ink fraction, as a failure detector

Proposed after it correctly flagged a ghosted frame at 5.9% against a
3.2% key.

Dead because it is **blind to hallucination.** In a run whose middle
frames were headless smears with a detached floating hat, every one of
those frames measured 2.4–3.1% — indistinguishable from a good key. It
detects *superimposition*, which is one failure mode out of several, and
reporting it as a quality measure overstates it badly.

Keep it, narrowly, as a **ghosting** signal. Never call it quality.

### IoU against the conditioning keys

Proposed as a drift detector: a frame that resembles neither key has
wandered off.

Dead because **a good inbetween is a new pose that resembles neither
key.** It flagged the bad middle of one run and the *good* middle of
another at the same values. It measures novelty, not wrongness.

### Fixed-offset ink thresholds

Not a metric but the preprocessing under several of them. A fixed
offset from white made one preprocessing arm appear eight times better
than another purely because its images were brighter.

**Thresholds must be a fraction of the image's own range** — e.g. the
1st and 99th percentiles, then a fraction of the span between them.

### Frame-by-frame coherence, read by eye

Not an automatic metric but my own judgment, and it failed the same way
the automatic ones did, which is why it belongs in this file.

Judging each frame on whether the drawing holds together — one head, two
legs, hat attached, cane in a hand, no doubling — passed a sequence in
which the front foot **jumps to the end position and holds for three
frames**. Every one of those frames is a fine drawing. None of them is
an inbetween.

Dead because **coherence is a precondition, not the criterion.**
Intermediacy is a property of a part's position *across* a sequence and
is invisible in any single frame, so no per-frame check of any kind —
human or automatic — can find it.

The replacement view: crop one identical band around the moving part
across every frame, enlarge, and montage. See SKILL.md §5.

## Still standing, unvalidated

### Position of an identifiable extremity

The operator's own criterion, stated while rejecting eleven of twelve
sequences: does a named part — the front foot — travel through positions
intermediate between the two keys, in order, without jumping or holding?

This is the first candidate that measures **travel** rather than shape
change, which is exactly what the refuted ink centroid failed to do, and
it comes from watching an animator read drawings rather than from
inventing a statistic.

Untested as code. It needs a part detector or a tracked point, which is
real work; but it is the only candidate so far whose failure mode is not
already known.

### Connected-component topology

Count components, or compare the component graph against a key's. The
hypothesis is that duplicated limbs and detached props change the
topology even when they do not change the ink.

Untested. This is the natural next candidate because it is the first one
on the list that is **structural rather than photometric**, which is the
property every refuted metric lacked.

### Skeleton with a limb count

Thin the drawing to a skeleton and count terminal branches. Two heads
and three arms is a limb-count error, and that is exactly the failure
the operator catches by eye in one second.

Untested, and more expensive than the above. Try components first.

## The rule this file exists to enforce

Report a metric as a **hypothesis** until a picture agrees with it, and
state the disagreement when one does not. The cost of the four entries
above was three retractions, each of which had to be written after the
operator looked at frames the spike had not.

Look first. Then measure. Then check the measurement against what you
saw.
