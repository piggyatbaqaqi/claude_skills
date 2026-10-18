# Environment traps on this machine

Every one of these has eaten a run. Several fail **silently**, which is
what makes them worth a file rather than a line.

- [Conda](#conda)
- [pip](#pip)
- [Long runs](#long-runs)
- [GPU](#gpu)
- [CPU](#cpu)
- [Downloaded data](#downloaded-data)

## Conda

**`conda run -n <env>` silently resolves to a different environment.**
It happened repeatedly across three spikes, and the symptom is a clean
run with the wrong library versions — or nine fewer tests passing, with
no error anywhere.

Use the interpreter path directly:

```bash
P=/data/piggy/miniconda3/envs/<env>/bin/python
$P script.py
```

`storymator` is the environment for pytest and ComfyUI. It is not
`skol`. A green run in the wrong environment is silently lighter than a
real one.

**`conda run python - <<'PY' … PY` produces no output at all.** The
heredoc is swallowed; the command exits 0 having done nothing. This has
happened several times, including once in the middle of an analysis
whose results then appeared simply to be missing.

Write the script to a file and pass the path:

```bash
cat > /tmp/x.py <<'PY'
...
PY
$P -I /tmp/x.py
```

## pip

The operator's `pip.conf` carries a `cu129` extra-index, so a plain
`pip install` pulls CUDA builds into whatever environment is active.
When that is not wanted:

```bash
PIP_CONFIG_FILE=/dev/null pip install ...
```

## Long runs

**Never pipe a long run through `tail`.** When the command is killed —
and a long one will be — the entire output is lost, including the part
that had already scrolled past. Redirect to a file and read the file.

**`nohup` alone does not survive session teardown. `setsid` does.**

```bash
cd "$SP" && setsid $P run.py --out out_x > x.log 2>&1 &
```

A `setsid` job is invisible to the harness's task tracking: the wrapper
shell exits immediately and the completion notification fires then, not
when the work finishes. Wait on the log instead:

```bash
while ! grep -q "ALL DONE\|Traceback" "$SP/x.log" 2>/dev/null; do sleep 25; done
```

Have the runner print a terminal sentinel (`ALL DONE`) and write its
`meta.json` after **every** sub-run, not at the end, so a killed job
still leaves a record of what finished.

## GPU

Check what is already resident before sizing anything — this card often
has several GB held by another process, and the budget is what is left,
not what is printed on the box:

```bash
nvidia-smi --query-gpu=memory.used,memory.total,utilization.gpu --format=csv
```

Throughput varies by a factor of two between otherwise identical runs
when something else is using the card. Do not read a timing difference
as a model property without checking.

**diffsynth's `num_persistent_param_in_dit=None` means *no cap*, not
"stream everything".** Reading it the other way produced a CUDA OOM at
22.80 of 23.42 GiB. For a 1.3B model on this card, no cap is correct and
the parameter should simply be left alone.

## CPU

**24 threads ran 10× slower than 16** on this machine — 0.35 s/frame to
3.50 s/frame — because the cores are heterogeneous and the slow ones
become the critical path. Do not assume more threads is faster; measure
at 8, 16 and 24 before committing to a thread count for a long sweep.

## Downloaded data

Weights, datasets and extracted archives are untrusted. Put each in its
own empty directory, keep the scripts somewhere else, pass paths as
arguments, and run the readers with `python -I` — otherwise a planted
`json.py` in the data directory executes on `import json`.
