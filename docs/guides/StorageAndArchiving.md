# NERSC working storage, quota monitoring and durable archiving

Our MTAS data layout separates **shared software**, **shared prepared inputs**, and **independent campaigns**. CFS is the chosen destination for verified historical software, production-test bundles and reports. The full 100k dataset and active library still need verified durable copies; CFS/HPSS or another approved storage endpoint can be used.

## Directory policy

```text
/global/common/software/gen0018/mtas/
  root-env/                      shared ROOT/Python environment
  mtas-simulation/               preserved historical v1.2.1
  mtas-simulation-v1.2.2/         preserved maintenance release
  mtas-simulation-v1.2.3/         patched software for new campaigns (after promotion)

/global/cfs/cdirs/gen0018/MTAS/
  inputs/                        existing persistent/master input sources
  library/binary/                existing master response-library copy
  archive/                       verified historical packages, tests and reports

/pscratch/sd/m/michals/MTAS/
  library/binary/{electrons,gammas}/  ACTIVE 296-GiB response library
  inputs/                        active working references/background
  contaminants/                  prepared source event/histogram ROOT files
  production/
    ProjectName/
      config/                    editable independent six INIs
      runs/run_0001/
        config/                  immutable run snapshot
        inputs/ schemes/ cases/ jobs/ reports/
```

**No campaign copies the entire response library.** The active library is on **Scratch**, not CFS. The production controller checks the runtime library path and uses the same files in all shards. A named contaminant file may be on Scratch, but it is hashed and referenced as frozen input; keep its upstream/master source separately.

## Space and inode limits

The reported Scratch quota was 20 TiB / 10 million inodes. The completed 100k run occupied about 1.2 TiB (measured with `du -h`); earlier tests projected ~2.7 million inodes, not a final measured inode count. Check current group CFS capacity and personal Scratch quotas separately. Leave headroom for simultaneous intermediates, input data and new cases.

Check before, during and after production:

```bash
showquota
"$PY" "$TREE/scripts/production_project.py" status --run-dir "$RUN"  # use the run's original tree
# When the run is complete:
"$PY" "$TREE/scripts/campaign_metrics.py" \
  --run-dir "$RUN" --require-complete --report-dir "$RUN/reports"
```

For **small completed** runs `du -sh "$RUN"` and `find "$RUN" -xdev -type f | wc -l` can help. For 100,000 active case directories, avoid repeated unbounded filesystem traversals during heavy parallel writes; prefer existing campaign report data and periodic sampling.

## Scratch retention and library completeness

NERSC's [Scratch policy](https://docs.nersc.gov/filesystems/perlmutter-scratch/) says files not accessed for eight weeks (56 days) may be purged when the filesystem reaches its threshold. Eligibility is per file; this is not a guaranteed grace period after campaign completion. Scratch is not backed up. See [data policy](https://docs.nersc.gov/policies/data-policy/policy/) and [backups](https://docs.nersc.gov/filesystems/backups/). Do not use artificial reads or timestamp changes to evade purging. Check candidate and deletion records under `$SCRATCH/.purge/` (not exhaustive); archive important data regardless.

Preflight verifies the active library root and electron/gamma directories, not every file. Binary readers check the opened records; `GenerateResponse --validate-only` does not load the library. The 92Y run cannot prove completeness at higher energies. A quick read-only check for the documented grid (10–1000 keV in 1-keV steps, 1010–10000 keV in 10-keV steps) compares names:

```bash
python3 - <<'PY'
from pathlib import Path
root = Path('/pscratch/sd/m/michals/MTAS/library/binary')
energies = list(range(10, 1001)) + list(range(1010, 10001, 10))
for folder, particle in [('electrons', 'Electron'), ('gammas', 'Gamma')]:
    expected = {f'Pure_{particle}_{e}keV.mtasbin' for e in energies}
    actual = {p.name for p in (root/folder).glob('*.mtasbin') if p.is_file()}
    print(folder, 'expected', len(expected), 'present', len(actual))
    print('missing:', sorted(expected-actual))
    print('unexpected:', sorted(actual-expected))
PY
```

Expected 1,891 per particle (3,782 total). Filename completeness is not a checksum; keep a durable master manifest and check sizes and headers after restoration. No standalone complete library audit is implemented in v1.2.2.

## Actual archive layout

```text
/global/cfs/cdirs/gen0018/MTAS/archive/
  software-history/
    MTAS_legacy_patch_packages_Nov2026.tar.gz   # confirmed; 23 originals removed
    MTAS_preconsolidation_sources_Nov2026.tar.gz # verify if second cleanup executed
    home-packages/                              # verify if home ZIP cleanup executed
  production-tests/
    MTAS_pre100k_production_tests_Nov2026.tar.gz # confirmed 24 GiB; 7 originals removed
    MTAS_pre100k_production_tests_Nov2026.tar.gz.sha256
  production-reports/Production_100k_candidate_v1/
    metrics/metrics.json
    scaling/report.json
    scaling/array_shards.csv
    mtas_full_scaling_report.txt
```

Historical patch archive, production-test archive and reports are confirmed. The production acceptance run for v1.2.2 is stored on **Scratch**, not in this CFS archive tree. Preconsolidation and home-package cleanup instructions were supplied but no completion log was reported. Verify their presence before relying on them. Neither the full 100k run nor library was archived by these operations.

To recover an archive, verify its SHA-256 if provided, list contents with `tar -tzf`, then extract into a new writable recovery directory using `tar -xzf ARCHIVE -C DEST --no-same-owner`. Do not extract over active software or frozen runs. Stop jobs before archiving, compare original and archived content, check for additional unarchived files and live dependencies, then explicitly delete only verified originals. Archive symlinks do not include external targets: preserve the referenced master inputs. CFS is not an independent disaster backup; HPSS and/or another site should hold critical copies.

## Read-only sharing with gen0018

This section describes **read-only** collaboration, where group `gen0018` may inspect the project, data and reports but not edit the scientific run. The normal target is directory mode `2750` (`drwxr-s---`), regular file mode `0640` (`-rw-r-----`), and group `gen0018`. Other, less restrictive modes can also allow reading, but do not assume that a group-owned directory is accessible: **every ancestor needs group traversal (`x`), every directory within the run needs group read/traverse (`r-x`), and the file itself needs group read (`r`)**.

For example, the observed ancestor modes `drwx--x--- michals:gen0018` on `/pscratch/sd/m/michals`, `MTAS`, and `production` are adequate **for traversal to a known path**. Setgid on `Subsets_92Y`, `variation1` and `runs` propagates group ownership, but **does not prevent restrictive modes** on a staged run.

**Known v1.2.3 limitation:** `stage_inputs.py` uses `tempfile.mkdtemp()` to stage the frozen `run_0001` directory; the temporary run root starts with mode `0700` and is renamed in place. A shared parent with `2750` and `umask 027` does not correct this. Follow [New campaign §5](NewCampaign.md#5-freeze-one-immutable-run) and apply the documented group-access repair **immediately after `freeze`, before submission**. A software correction remains necessary to eliminate this workaround.

### Repair an existing completed run

First confirm no jobs are writing to it, and restrict the operation to the **specific run**, not to all production data:

```bash
export RUN=/pscratch/sd/m/michals/MTAS/production/Subsets_92Y/variation1/runs/run_0001

# Correct group ownership without dereferencing input symlinks.
find "$RUN" ! -group gen0018 -exec chgrp -h gen0018 {} +
# Correct group read/traversal; exclude unrelated users.
chmod -R g+rX,o-rwx "$RUN"
# Keep the group inherited by future generated subdirectories.
find "$RUN" -type d -exec chmod g+s {} +

# Check the *full* path to an actual output, not just to run_0001.
namei -l "$RUN/cases/case_000000/outputs/physical.root"
stat -c '%A %U:%G %n' "$RUN/cases/case_000000/outputs/physical.root"
```

On a large completed campaign this recursive operation may walk millions of files/inodes. Avoid running it repeatedly or while Slurm jobs are active. These commands change group/mode metadata **without altering file contents or SHA-256 values**, but they update filesystem `ctime`. The v1.2.3 scheme index checks stable identity fields and hashes rather than rejecting a harmless `ctime` change. Do not apply blanket permission changes to historical runs unrelated to the access problem.

If the case ROOT file is readable by its group but a collaborator is still blocked, inspect the entire path with `namei -l`, and check their current `gen0018` membership. If the input was staged as a symbolic link (`stage_mode=link`), permissions on the **target file and its actual path** must also allow reading; a symlink's group does not confer access to its target. Ask the collaborator to actually open a representative ROOT file from their own account.

**Two distinct lessons:** (1) The v1.2.2 live smoke test created files with mode `0640` but group `michals`, because the group-owned setgid parent was missing; (2) the new shared v1.2.3 `Subsets_92Y/variation1` project had the proper group-owned ancestors, but its frozen run and/or descendants still required repair. Both group inheritance **and** appropriate modes throughout the output tree are necessary. Setting `umask 027` alone does not solve either problem, and special files created with owner-only modes may require a post-run check even after the freeze workaround.


## Temporary outputs and peak storage

Keep `physical.root` and `ml.root` for full-scope ML data. `intermediate.root` can be ~13 MiB per case (example), and is removed only **after** full validation. At 256 active processes/node and several active nodes, many intermediate files may exist simultaneously. The peak working-set space is larger than the final ROOT estimate; memory pressure and Scratch metadata load may also increase with many simultaneous jobs.

If validation fails, preserve the intermediate for diagnosis; do not run cleanup logic that deletes evidence. Scope `response`/`physical` intentionally retains the intermediate. Record the scope and expected products rather than treating these as errors.

## What to retain for scientific reproducibility

| Content | Retain? | Reason |
|---|---|---|
| `physical.root` | Yes for physical spectrum analysis | Final and elementary additive weighted counts |
| `ml.root` | Yes when used for training | Shared-log data and matrix; inverse metadata |
| Frozen six INIs and run manifests | Yes | Precise scientific, seed and executable provenance |
| Scheme XML for every case | Yes or verified reproducible archive | β/γ nuclear model labels, target reconstruction |
| `validation.json` and stage statuses | Yes / validated aggregate with per-case traceability | Identifies what actually passed and failed |
| Slurm job IDs, logs and cost reports | Yes / summarized with access to failures | Reproducible resource and debugging history |
| Raw `intermediate.root` | No **after passing full validation** | Large temporary, no longer needed for standard final products |
| `EventInfo` raw trees | Only if explicitly required | Huge; not part of direct-sort full default |
| Input electron/gamma response library | One shared, versioned master + manifest | Avoid N × 296-GiB duplication |
| Background/correction/contaminant inputs | Preserve or reference their verified masters | Reproducing the actual simulation conditions |

## Destination-neutral archive workflow

1. **Choose** CFS **or another machine**; verify free capacity, inode or file-count limit, retention/purge policy, permissions, availability and transfer method. The decision must occur before Scratch could become the sole fragile copy of valuable output.
2. Generate a verified inventory: run IDs, case count, file paths/bytes/hashes, final ROOT outputs, XML, frozen configs, reports, validation and input/software provenance. Preserve each case's traceability.
3. Transfer in monitored batches using a method supported by the chosen endpoints. Do not assume NERSC login/compute nodes are appropriate for large transfers; use the site-approved transfer path.
4. Verify destination file count, bytes and **SHA-256** versus source manifests. A successful copy command alone is not proof that the scientific dataset is complete.
5. Record destination path/URI, date, operator and check results. Ensure authorized collaborators can actually read the archive.
6. Only then consider removing Scratch copies, after an explicit retention review; do not automatically delete successful results merely because an archive job started.

For public GitHub, publish **code, documentation, test fixtures and small examples**, not the multi-terabyte simulation dataset.

Related [performance](PerformanceAndStorage.md), [output guide](InspectOutputs.md), [production 100k walkthrough](Production100k.md), [job status](CheckingJobs.md).
