# Local build records

Started on 2026-11-20 while the build was running; the build finished on 2026-12-01, and the section [The finished build](#the-finished-build) was added on 2026-12-02. Times in these files are the local time of the build machine (US Central).

## The machine

A 10-core Apple silicon Mac with 4 performance cores and 6 efficiency cores, 24 GB of memory, and the working directory on an external SSD. The toolchain is the one the source pins, Lean `v4.33.1`, with Mathlib's prebuilt cache for the pinned revision.

## State when these records were taken

At 15:44 local time on 2026-11-20 there were 10,815 compiled project modules (`.olean` files) on disk out of 175,187, and the build logs contained no failed-job line. The build was still running. This is a snapshot: the count goes out of date at once, and the modules compiled first are the ones with the fewest imports beneath them.

A module that compiles has had each of its declarations accepted by the Lean kernel during compilation. That is true of the modules compiled so far and of nothing else. The headline theorem is in the last module to be compiled.

## Files

### `build-status.txt`

One `START` line each time `lake build` was launched and one `END` line each time it stopped.

```
START <local time> epoch=<Unix time> threads=<cap> log=<WORKDIR>/logs/build-<timestamp>.log
END   <local time> epoch=<Unix time> rc=<exit status>
```

- `threads` is the value of `LEAN_NUM_THREADS` given to `lake build`, which limits how many modules are compiled at once. `default` means it was not set.
- `rc=143` means the process was ended by a termination signal (128 + 15). That is how the build was stopped on purpose, usually to restart it with a different cap. `rc=0` means `lake build` finished and reported success; only the last `END` line has it.
- Lake keeps the modules already compiled, so each `START` continues the same build.
- Two `START` lines have no `END`. The run started 2026-11-20 14:18:26 ended when the computer restarted (its log was last written 2026-11-23 10:33). The run started 2026-11-23 17:02:12 stopped compiling after the write errors of 2026-11-28 (its log was last written 16:03:43 that day) and, by the operator's account, was stopped by hand before the restart of 2026-11-29; see [The finished build](#the-finished-build).
- `<WORKDIR>` stands for the working directory (`RH_WORKDIR`). The log files named on these lines are not included in the records.

### `tuning.tsv` and `tuning2.tsv`

Two passes that compared parallelism caps. For each cap the build was stopped, restarted with that cap, left to warm up for 100 seconds, and then measured over one window.

| Column | Meaning |
|---|---|
| `cap` | `LEAN_NUM_THREADS` for that window |
| `modules` | Modules that finished compiling during the window (new `.olean` files) |
| `seconds` | Length of the window |
| `modules_per_hour` | `modules * 3600 / seconds` |
| `cpu_user`, `cpu_sys`, `cpu_idle` | Whole-machine CPU percentages from a single sample of `top` at the end of the window |
| `failed_total` | Failed-job lines in all build logs up to that moment. It is 0 in every row |

`tuning.tsv` is the first pass (caps 5, 3, 7, 4, 6 in that order, windows of about 380 seconds, 11:26 to 12:06). `tuning2.tsv` is the second (caps 8, 5, 10, 6, 7, 9, windows of about 300 seconds, 13:37 to 14:18). The rows are in the order the windows were run.

What the tables support, and what they do not:

- In the second pass a cap of 8 gave the highest rate, 3,230 modules per hour. At a cap of 10 nearly half of all CPU time was system time and the rate was lower.
- Each window compiled different modules, and one window of five or six minutes per setting is a small sample. A cap of 5 measured 2,331 modules per hour in the first pass and 2,057 in the second. A cap of 7 measured 914 in the first pass, with 39% of the CPU idle, and 2,858 in the second. Differences of that size between settings are therefore not significant.
- These rates are for early modules, which import little. Later modules import far more and take longer, so the rates cannot be extrapolated to the whole tree.

### `checker-sample-times.txt`

Results of running `leanchecker`, the kernel replay tool shipped with the toolchain, on 24 modules taken from those that had been compiled by then. Each module was replayed in its own process between 14:22 and 14:25, while the build was running on the same machine.

```
<module name> rc=<exit status> real <seconds> user <seconds> sys <seconds>
```

- All 24 lines have `rc=0`: the tool accepted each module and printed nothing else.
- Run this way (without `--fresh`), `leanchecker` loads the compiled files of everything the module imports and replays through the kernel only the declarations of the named module. Each run therefore re-checks one module and trusts its imports.
- Wall time was 13.8 to 28.1 seconds per module. User time was about 2 seconds in 23 of the 24 runs and system time 9 to 13 seconds. A plausible reading is that loading the imported modules dominates and kernel checking of one small module is quick; that split was not measured separately. (Later the same day that reading was found to be wrong: most of the system time is `leanchecker` listing every compiled file on the search path, once per process. See [`../../docs/performance-notes.md`](../../docs/performance-notes.md), section 10.)

This is a timing sample taken to plan a full replay. It covers 24 of 175,187 modules, all from the first few percent to be compiled, and it is not a verification result for the proof.

### `replay-method-comparison.tsv`

The kernel replay's results file from the Mac build as it stood at 05:20 UTC on 2026-11-21, with about 34,000 modules compiled and the build running: 170 result lines, written by [`../../scripts/09_kernel_replay.sh`](../../scripts/09_kernel_replay.sh).

```
module <TAB> exit status <TAB> seconds <TAB> stamp of the compiled file <TAB> time (epoch) <TAB> method
```

- 140 lines by `rhv-replay`, all with exit status 0: a random sample of 120 compiled modules (`--method rhv-replay --sample 120 --seed 77`), then, after the changes that followed the first review of that program, 20 more (`--method rhv-replay --sample 20 --seed 4242`).
- 30 lines by `leanchecker`, all with exit status 0: the first 30 modules of the 120, replayed again by the stock tool (`--list` with those names). The stamp on each of those 30 lines is the same as on the `rhv-replay` line for the same module: both tools were given the same compiled file.
- Seconds per module, two checks at a time: `rhv-replay` 6.8 on average over the 120 and 7.2 over the 20; `leanchecker` 28 on average, 17 to 90.

A seeded sample is drawn from the modules compiled at the time, so the same command on a build that has moved on picks different modules; the names here are the record of which were checked. This is a comparison of two ways of running one check on 30 modules, and a timing sample. It covers modules from the first fifth of the tree and is not a verification result for the proof. Background: [`../../docs/performance-notes.md`](../../docs/performance-notes.md), section 10.

### `closure-directory-checks.json`

`leanchecker` run on single modules of this build with a search path that holds, of the project, only hard links to the compiled files of the module and of what it imports, on 2026-11-21 with about 59,000 modules compiled and the build running.

- `by_hand`: six modules with import closures of 1 to 7,753 modules, each checked that way and then again with the whole project library on the search path. Both ways passed all six; 10 to 18 seconds against 20 to 31.
- `through_the_script`: `scripts/09_kernel_replay.sh --sample 24 --seed 31337 --jobs 2 --batch 6`, which does the same for a random sample. 24 of 24 passed, 17.5 seconds per check on average and 95 for the longest. The 24 result lines are included, with the hash of each compiled file and the SHA-256 of the `leanchecker` binary.
- `through_the_script_again_after_the_review`: the same with `--sample 12`, after the script had been changed in response to a review ([`../cloud/closure_replay_review.json`](../cloud/closure_replay_review.json)). 12 of 12 passed, 23.8 seconds per check on average.

It shows that the stock tool accepts such a search path and gives the same verdict, and what a check costs on this machine while it is busy. It is not a timing for a rented machine and not a verification result for the proof. Background: [`../../docs/performance-notes.md`](../../docs/performance-notes.md), section 10.

### `mapped-files-sample.txt`

A count of the files one running compiler process had memory-mapped, by file type and by where the files came from, read once with `vmmap` on 2026-11-20 at about 19:40 local time. It is the basis for the figures of five mapped files per library module and about one per project module in [`../../docs/performance-notes.md`](../../docs/performance-notes.md), section 7. It is one process on macOS; the Linux count is estimated separately in [`../cloud/pilot/pilot_estimate.json`](../cloud/pilot/pilot_estimate.json) under `open_files`.

### `progress-20261120-2001.txt`

A dated snapshot of the build: the output of `scripts/06_progress.sh` followed by `scripts/prune_setup_files.sh` in report mode, taken at 20:01 local time on 2026-11-20 (02:01 UTC on 2026-11-21). It records 23,981 compiled modules of 175,187 and no failed job, and 23,991 setup files occupying 156.1 GB. Nothing was removed. It supersedes the count under "State when these records were taken" above as the latest recorded figure.

### `progress-20261121-0931.txt`

A later snapshot, taken at 09:31 local time on 2026-11-21 (15:31 UTC): the output of `scripts/06_progress.sh`, then two lines computed from the import graph for the modules compiled at that moment. It records 59,988 compiled modules of 175,187 and no failed job. The compiled modules import 892 other project modules on average, and the deepest of them 34,926; the cloud pilot's deepest was 17,860. This build keeps no per-module times, so that says the Mac has compiled deeper modules than any rented machine has, and nothing about what they cost. It supersedes the earlier snapshot as the latest recorded figure.

### `progress-20261126-0233.txt`

A snapshot taken at 02:33 local time on 2026-11-26 (08:33 UTC): the output of `scripts/06_progress.sh`. It records 149,438 compiled modules of 175,187 and no failed job, 57.5 hours into a run of the build that began on 2026-11-23 after the computer restarted, at 495 modules an hour over that run with 8 jobs.

## The finished build

Added 2026-12-02.

`lake build` finished at 14:31:25 on 2026-12-01 with exit status 0 and the line `Build completed successfully (183903 jobs).` All 175,187 project modules have a compiled file ([`progress-20261202-1214.txt`](progress-20261202-1214.txt)). This meets criterion C1 (the build) on this laptop. The 16 jobs that failed on 2026-11-28 failed to write files and were re-run, as the rule for failures of the machine in [`../../PREREGISTRATION.md`](../../PREREGISTRATION.md) says. Criteria C2 (axioms) and C3 (kernel replay) were not run on the laptop; they are recorded for a rented machine in [`../cloud/full-run/`](../cloud/full-run/README.md). This is a record of what a build costs on a small computer. It adds nothing to the verification record kept by others ([`../../docs/related-work.md`](../../docs/related-work.md)).

### Timeline

- **Wall time:** 11.2 days, from the first `START` at 10:18 on 2026-11-20 to the `END` at 14:31 on 2026-12-01.
- **Not running:** about 25 hours. About 6.5 hours passed between the computer restarting on 2026-11-23 and the build being started again. About 18.5 hours passed between the build stalling on 2026-11-28 and its restart.
- **Other use:** the computer was also in everyday use, including, for part of the time, other heavy software.
- **2026-11-20, tuning:** a first run at the default setting, short runs to compare job counts (`tuning.tsv`, `tuning2.tsv`) and two longer runs with 5 jobs, then a run with 8 jobs. That run ended when the computer restarted.
- **2026-11-23 to 2026-11-28:** one run with 8 jobs.
  - On 2026-11-28 sixteen jobs failed, every one because a file could not be written to the external drive ([`failed-20261128.txt`](failed-20261128.txt)):
    - Seven failed because Lean could not create the compiled file (`failed to create file`).
    - Nine failed because writing a `.setup.json` file returned `interrupted system call`.
  - By Lake's job times, eight of the sixteen had been running about 7.8 hours when they failed, and the other eight about an hour.
  - None of these is an error in the proof. Lean reported no error in the source of any of them.
  - The log was last written at 16:03:43. When looked at on the morning of 2026-11-29, Lake was still running but no compiler was.
  - The drive stayed mounted and became writable again. The cause was not found.
- **2026-11-29, restart:** stopped by hand (by the operator's account) and started again at 10:34 with 8 jobs. Lake kept the compiled modules. All sixteen failed modules were compiled again without error in that run.
- **2026-11-29, job counts:** two more restarts compared job counts: 4 jobs at 19:13, then 6 jobs at 19:54. The run with 6 jobs finished the build.

The `END` line of the run started 2026-11-23 is missing; see `build-status.txt` above.

### Where the time went at the end

[`late-stage-module-times.tsv`](late-stage-module-times.tsv) has one row for each module compiled by the last three runs: 1,362 with 8 jobs, 76 with 4, and 7,543 with 6.

| Column | Meaning |
|---|---|
| `jobs` | The run's job count |
| `module` | The module |
| `lake_seconds` | Lake's reported time for the compile |
| `compiler_start_epoch` | When its compiler started (modification time of its `.setup.json`) |
| `olean_written_epoch` | When its compiled file was written |
| `closure_modules` | How many project modules it imports, directly or indirectly |
| `closure_gb` | The total size of those modules' compiled files, in GB |

Read with that table, the last stretch of the build looks like this:

- **Seconds per module grew late in the build.** The median was 9 seconds on 20–23 November, 53 on 23–28 November and 162 in the 8-job run of 29 November. The median depends on which modules a run happened to compile: it was 61 over the final 6-job run.
- **Loading imports, not proof checking, appears to dominate the late modules.**
  - Each module maps the compiled files of everything it imports. In the last three runs, modules importing 16 to 25 GB took about two thirds of the compile time, and the nine that import most of the project import 83.5 to 94 GB each.
  - This computer kept about 4 to 8 GiB of files in memory, so those files are read from the drive again and again. When measured on the evening of 29 November, the drive was moving about 310 to 360 MB/s.
  - A compiler sampled during one of these jobs spent its time in `lean_mark_persistent`, which runs while imports are loaded. That is one sample of one process.
  - No `lean` or Lake option in this version removes that cost without changing the project.
- **The import size explains only part of a module's time.** Over the 8-job run, the correlation between a module's seconds and its import size is 0.78. Within the 15–18 GB group it is 0.17 or less: a module's time also depends on what else is compiling beside it.
- **Job count.** We compared 4, 6 and 8 jobs by restarting the build, and scored modules from their file dates, weighted by import size.
  - 4 jobs was slower than 6 or 8: 12 to 17% fewer GB of imports per second over each run.
  - 6 and 8 jobs could not be told apart on the evening of 29 November. At that point the 6-job run averaged 0.406 GB of imports per second and the 8-job run 0.409.
  - In one 44-minute stretch on two families of modules, 8 jobs compiled 15–18 GB modules about 16% faster, though the 6-job measurement overlapped our own diagnostics. Earlier the same day 8 jobs ran below the 6-job rate.
  - Over its whole length up to the serial tail, the 6-job run averaged 0.365 GB per second, against 0.409 for the 8-job run. The two runs compiled different modules, so this does not separate the effect of the job count from the effect of the work.
  - A comparison like this needs like-for-like stretches of time. The script [`../../scripts/07_tune_jobs.sh`](../../scripts/07_tune_jobs.sh) restarts the build once per setting and counts every module the same. Late in a build that misleads, because modules range from under 1 GB to 94 GB in import size.
- **The 6-job run.** It took 42.6 hours and ended in a serial tail. From about 11:05 on 2026-12-01, apart from three minutes at 11:26, no more than four compilers were running.
  - Two modules of 86 and 91.5 GB ran together for 1,721 seconds each.
  - The last five, about 94 GB each, then took 1,351 to 1,552 seconds apiece, one at a time.
  - The longest single module took 5,062 seconds with 8 jobs; its import closure is 81 GB.
  - The longest with 6 jobs took 4,295 seconds; its closure is 83.5 GB.
- **Memory.** About 9 GiB was wired memory, just over half of it page tables, about 0.6 GiB for each compiler. Swap in use was 7.5 to 11 GiB when checked. Nothing ran out of memory.

The analysis files behind these figures (scoring scripts, samples and two independent reviews) are kept in the work directory under `analysis/mac-tuning-20261129/`. They are not in the repository.

### What to take from it

- **It fits, but slowly.** The 17-million-line archive can be built on a 24 GB laptop from an external drive. It took 11 days with interruptions, about 10 days of it running.
- **What to do differently:**
  - Expect the last 5% of modules to take about a fifth of the running time, and the last 15% about half.
  - Do not judge the job count by modules per hour late in the build.
  - Keep the build on a drive whose write errors you can rule out.
