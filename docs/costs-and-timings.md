# Costs and timings at a glance

Written 2026-12-02. This page gathers the measured times and costs from the records in this repository on one page. It is a record of what checking a very large Lean archive costs on small or rented hardware. It is not part of the verification of the proof, which others completed with more checks and larger machines ([`related-work.md`](related-work.md)).

**How the costs were worked out.** Each cost is the machine's seconds in the ledger ([`../records/cloud/ledger.tsv`](../records/cloud/ledger.tsv)) multiplied by the launcher's ledger rate.
- **The ledger rate** is Google's list price on 2026-11-20 for `us-central1`, rounded up so that it roughly covers the machine and its disks. For example, it is 2.00 USD an hour for `n4d-highmem-32` on demand, where the list price of the machine alone is about 1.78.
- **The figures are therefore somewhat above list price**, and they are not invoice amounts.
- **Not included:** bucket storage, network egress and tax.
- **Zones:** some runs were in `us-east1-b`, but every run is costed at the `us-central1` rate.
- Prices change, and Spot prices change without notice.

## The original archive

The archive is Alpöge's proof: 175,187 modules, Lean v4.33.1.

| What | Machine | Time | Cost (USD) | Record |
|---|---|---|---|---|
| **C1 build:** all 175,187 modules | `n4d-highmem-32` Spot (32 vCPUs, 256 GB) | 13.8 h over two machines, including restart tests and work lost to the reclaim (12.6 h on the second machine) | in the row below | [full run](../records/cloud/full-run/README.md) |
| **C2:** `#print axioms` and a walk of every constant | as above | 59 s and 551 s | in the row below | as above |
| **C3:** `leanchecker` on every module, each with only its imports visible (70 modules that import modules beneath them also had those visible) | as above | 7.2 h | in the row below | as above |
| **The run above, end to end:** one Spot reclaim, a restart from saved parts, and about 4.5 h of idle machine waiting to be collected | as above | 26.0 h in the ledger | 31.21, of which 5.38 is the idle time | as above |
| **Export:** byte-for-byte equal to the published export; `con-leche` (plain and `--compare`) accepts it | `n4d-highmem-32` on demand | 2.2 h | 4.49 | [export check](../records/cloud/export-check/README.md) |
| **Checkers on the published copy of that export** (same SHA-256): `nanoda` (40 min), `con-ron --compare` (10 min; a port of `con-leche`, not a further kernel), `lake comparator` with Lean's kernel in its sandbox (10 h 4 min), Lean's paranoid kernel (10 h 36 min) | `n4d-highmem-32` on demand | 11.5 h | 22.97 | [kernel check](../records/cloud/kernel-check/README.md) |
| **The three runs above** | | | **58.67** | |
| **Everything launched for this work:** pilot, rehearsals and the second-archive runs included | | | **70.01** | [ledger](../records/cloud/ledger.tsv) |
| **C1 on a laptop:** 10-core Apple silicon, 24 GB memory, external SSD | | 11.2 days wall, about 10 days running | electricity | [Mac build](../records/mac-build/README.md#the-finished-build) |

**Parts of the published record not repeated here:**
- a sandboxed build;
- `lake comparator` with stock settings: the run here passed an allocator setting through a wrapper, and ran the configuration's other two kernels beside it rather than inside it;
- Lean's default and paranoid kernels without the allocator setting;
- `lean4lean` and the standalone Comparator;
- the record's second part, on Robin's criterion.

Neither record has a `lake comparator --paranoid` run of this archive.

None of these runs is a sealed run: one user built and checked on a machine they controlled.

**What drives the time:**
- **Lean's own kernel on the export** runs on one thread. It runs much faster with an allocator setting (`MIMALLOC_GENERIC_COLLECT=1000000`): about 9.5 hours here (9 h 8 min in the published record), against 48 hours without it in the published record.
- **The independent kernels are fast.** `con-leche` takes under 8 minutes and `nanoda` 40 minutes, both on 32 vCPUs.
- **Memory:** peak memory was 79 to 99 GiB for `nanoda` and Lean's two kernels, 44.5 GiB for `con-leche` and 41.8 GiB for `con-ron`.
- **On the laptop**, the last 5% of modules took about a fifth of the running time, over two days, at many times the earlier seconds per module. The slow ones each import 16 to 94 GB of compiled files, which are read through a file cache of 5 to 6 GiB.

## The shorter proof (`grh-compact`)

| What | Machine | Time | Cost (USD) | Record |
|---|---|---|---|---|
| **The whole run:** C1 build (32 min; 791 modules by the build and 3 by the earlier smoke build), C2 with its deep walk, and C3 `leanchecker` on all 794 modules (6 min) | `n4d-standard-16` (16 vCPUs, the 64 GB type: 62 GB as the machine reports it) | 45.5 min in the ledger | 0.57 | [target runs](../records/cloud/target-runs/README.md) |
| **Rehearsal** | `n4d-standard-8` | 6 min | 0.04 | as above |

The archive is the compact edition of `lsernau/grh-lean`, commit `72fead1`: 794 modules, Lean v4.35.0. It ran through the same scripts with a target profile ([`adapting-to-another-proof.md`](adapting-to-another-proof.md)).

This was not a sealed run. It had no export, no independent kernel and no Comparator; the published record of the shorter proof has all three.
