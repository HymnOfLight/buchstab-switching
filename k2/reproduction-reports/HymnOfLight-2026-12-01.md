# Independent Reproduction Report

## Metadata

| Field | Value |
| :--- | :--- |
| **Verifier (GitHub Handle)** | `@HymnOfLight` |
| **Date (`YYYY-MM-DD`)** | `2026-12-01` |
| **Commit SHA** | `ea6997f5cf977e0df64c56f74587603fff5afe68` |
| **Local Patches** | `None` (no repository file was modified; only a clone-local `git config core.autocrlf false`, see Section 7) |
| **OS & Arch** | `Microsoft Windows 11 Pro 10.0.22631 x86_64` |
| **CPU & RAM** | `12th Gen Intel(R) Core(TM) i7-12700 (8 P-cores + 4 E-cores, 20 logical) / 31.8 GiB RAM` |
| **Lean Toolchain** | `leanprover/lean4:v4.36.0` |
| **Mathlib Pin** | `fc4f59e577feb1a4956671bc04ac18aaaf8cd842` |
| **Target Package** | `k2/` (`BuchstabSwitchingK2`, pure-GRH `1 + 2`, v2) |

---

## 1. Toolchain Versions & Checksum Locks

```text
$ git rev-parse HEAD
ea6997f5cf977e0df64c56f74587603fff5afe68

$ lake env lean --version
Lean (version 4.36.0, x86_64-w64-windows-gnu, commit 611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9, Release)

$ lake --version
Lake version 5.0.0-src+611c117 (Lean version 4.36.0)

$ python --version
Python 3.12.10
```

> Note: on this Windows host `python3` is the Microsoft Store alias, so `python` was used; `md5sum` / `sha256sum` are the GNU coreutils shipped with Git for Windows (`C:\Program Files\Git\bin\bash.exe`). The toolchain's Lean commit `611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9` matches the `lean.githash` recorded in `verification/v2/export.json`.

```text
$ md5sum -c verification/v2/CHECKSUMS.md5
Challenge.lean: OK
AxiomsCheckK2.lean: OK
BuchstabSwitchingK2/AllEvenOnePlusTwo.lean: OK
lean-toolchain: OK
lake-manifest.json: OK
lakefile.toml: OK
../paper/k2/main.pdf: OK
md5 exit=0

$ sha256sum -c verification/v2/CHECKSUMS.sha256
Challenge.lean: OK
AxiomsCheckK2.lean: OK
BuchstabSwitchingK2/AllEvenOnePlusTwo.lean: OK
lean-toolchain: OK
lake-manifest.json: OK
lakefile.toml: OK
../paper/k2/main.pdf: OK
sha exit=0
```

> `Challenge.lean` matches the locked MD5 `7419a9fa66a36925cbf11e4042939c45` and SHA-256 `0b8c7f87471eac7790454fd7228c484bb51fdf72852e5fca36e0358b83f8d61e`.

---

## 2. Commands Executed

```bash
# Clone (shallow, from upstream; direct GitHub access was unstable on this host, so the
# system proxy 127.0.0.1:7897 was used for this single command only, no global config change)
git -c http.proxy=http://127.0.0.1:7897 -c https.proxy=http://127.0.0.1:7897 \
    clone --depth 1 https://github.com/Visio-Vanitas/buchstab-switching.git
git config core.autocrlf false        # see Section 7: keeps the worktree byte-identical to the locks
git rm -r --cached . && git reset --hard HEAD

cd k2
md5sum -c verification/v2/CHECKSUMS.md5          # Git Bash
sha256sum -c verification/v2/CHECKSUMS.sha256    # Git Bash
lake env lean --version
lake --version
python --version

lake exe cache get
LEAN_NUM_THREADS=3 lake build Challenge BuchstabSwitchingK2   # see Sections 3 and 7
lake build --no-build Challenge BuchstabSwitchingK2           # re-check: All targets up-to-date (21731 jobs)

lake env lean AxiomsCheckK2.lean
python scripts/quick_verify.py
lake env leanchecker -v BuchstabSwitchingK2.AllEvenOnePlusTwo

# Optional: full theorem export (Section 6)
lake env "$TOOLCHAIN_BIN/leanexport" BuchstabSwitchingK2.AllEvenOnePlusTwo -- \
  BuchstabSwitchingK2.all_even_one_plus_two_pure_grh > all-even.ndjson
md5sum all-even.ndjson
sha256sum all-even.ndjson
```

---

## 3. `lake build` Result & Wall Time

- **Exit code:** `0` (`Build completed successfully (21731 jobs).`)
- **Final invocation wall time:** `1h 49m 15s`
- **Total elapsed (including interruptions and restarts):** about `30.6` hours (2026-11-30 09:51 → 2026-12-01 16:30). The build was restarted several times because of parallelism experiments, memory-watchdog auto-stops, one BSOD and one hard hang; Lake is incremental, so completed modules were never lost.
- **Cache status:** Mathlib obtained via `lake exe cache get` (it reported `No files to download`, served from a pre-existing local shared cache); **`k2/` itself was built from scratch**
- **Parallelism:** `LEAN_NUM_THREADS=3` for the final run (this Lake version does not support `-j`, see Section 7)
- **Artifacts:** `6,754` `.olean` files (matching `entrypoint_source_modules: 6755` in `verification/v2/stats.json`); build directory `17.67 GB`
- **Peak RAM:** lowest available memory during the final configuration was `5.76 GB`

```text
✔ [21719/21731] Built BuchstabSwitchingK2.FiniteSlabs.OrdAuditChunks.OrdAll18 (2.7s)
✔ [21721/21731] Built BuchstabSwitchingK2.FiniteSlabs.OrdAuditChunks.OrdinaryAllChunks (20s)
✔ [21723/21731] Built BuchstabSwitchingK2.AllEvenAssembly (11s)
✔ [21725/21731] Built BuchstabSwitchingK2.AllEvenOnePlusTwo (9.8s)
✔ [21727/21731] Built BuchstabSwitchingK2.FiniteSlabs.FiniteSlabTheorem (9.9s)
✔ [21729/21731] Built BuchstabSwitchingK2 (7.8s)
Build completed successfully (21731 jobs).

$ lake build --no-build Challenge BuchstabSwitchingK2
All targets up-to-date (21731 jobs).
```

---

## 4. `AxiomsCheckK2.lean` & `#print axioms` Output

- **Exit code:** `0`
- **Wall time:** `11.47s`
- **Axiom lists checked:** `247` (exactly matching `axiom_lists_checked: 247` in `verification/v2/stats.json`)

```text
$ lake env lean AxiomsCheckK2.lean      # exit 0

# Distribution of axiom sets over all 247 `#print axioms` records:
  223  [propext, Classical.choice, Quot.sound]
   20  [propext]
    3  [propext, Quot.sound]
    1  [propext, sorryAx, Classical.choice, Quot.sound]

# The only declaration carrying sorryAx:
'all_even_one_plus_two' depends on axioms: [propext, sorryAx, Classical.choice, Quot.sound]

# Top-level theorems:
BuchstabSwitchingK2.chen_above_4e18_pure_grh       -> [propext, Classical.choice, Quot.sound]
BuchstabSwitchingK2.all_even_one_plus_two_pure_grh -> [propext, Classical.choice, Quot.sound]
```

Every passing criterion is met: all proved theorems depend only on `[propext, Classical.choice, Quot.sound]` or a subset thereof; `sorryAx` appears **only** on the standalone challenge signature `_root_.all_even_one_plus_two` in `Challenge.lean`; `AxiomsCheckK2.lean` exits `0`, so all five `Iff.rfl` definitional-agreement checks between the library definitions and `Challenge.lean` hold.

---

## 5. `scripts/quick_verify.py` & `leanchecker` Output

```text
$ python scripts/quick_verify.py        # exit 0, 21.17s
[1/4] AST ZERO-FLOAT & DECIMAL-TRAP AUDIT
  PASS scripts\certify_pure_grh_1p2.py: ZERO_FLOAT_LEAKS=[]
  PASS scripts\quick_verify.py: ZERO_FLOAT_LEAKS=[]
  PASS scripts\sieve_core\__init__.py: ZERO_FLOAT_LEAKS=[]
  PASS scripts\sieve_core\constants.py: ZERO_FLOAT_LEAKS=[]
  PASS scripts\sieve_core\interval.py: ZERO_FLOAT_LEAKS=[]
  PASS Decimal Inexact/Rounded traps armed, Iv.sqrt outward check on [2, 200)
[2/4] NAMING & PURE-GRH ISOLATION HYGIENE: PASS (0 forbidden terms, 0 B1/B2/plateau symbols)
[3/4] PURE-GRH CERTIFICATE CONSISTENCY: PASS (Bochner-Sqfree premise-free quad 10^287 net=+0.001138, Bochner premise-free quad 10^301 net=+0.004041, PolySpline premise-free quad 10^478 net=+0.004049, Parzen quad 10^316 net=+0.001251, Sharp 10^1668)
[4/4] LEAN 4 KERNEL HYGIENE
  PASS 6959 Lean files contain zero sorry/admit/axiom/native_decide

QUICK VERIFICATION SUMMARY: ALL 4 CHECKS PASSED.

$ lake env leanchecker -v BuchstabSwitchingK2.AllEvenOnePlusTwo    # exit 0, 31.83s
replaying BuchstabSwitchingK2.AllEvenOnePlusTwo
```

---

## 6. Optional: Full Export & Independent External Kernel Checkers

- **Export command:** `lake env "$TOOLCHAIN_BIN/leanexport" BuchstabSwitchingK2.AllEvenOnePlusTwo -- BuchstabSwitchingK2.all_even_one_plus_two_pure_grh > all-even.ndjson`
- **Export wall time:** `8m 43s`
- **Export bytes:** `5,665,725,784` (identical to `bytes` in `verification/v2/export.json`)
- **Export MD5:** `d51f7116fb5fd57d542112ae83042d3c` — **matches the reference value**
- **Export SHA-256:** `f7395d97ce50e35cc258bde2fd26be27fd5e9f1b28c65f2a3464d70417fb54af` — **matches the reference value**

```text
$ leanexport ... > all-even.ndjson      # exit 0, 00:08:42.99, stderr empty
$ md5    all-even.ndjson
d51f7116fb5fd57d542112ae83042d3c
$ sha256 all-even.ndjson
f7395d97ce50e35cc258bde2fd26be27fd5e9f1b28c65f2a3464d70417fb54af
```

> The export is **bit-identical** to the one recorded in the maintainer's v2 acceptance record (size, MD5 and SHA-256 all match), i.e. the proof objects produced by this from-scratch build are exactly the ones the maintainer accepted.

### External kernel checkers

The three checkers were run against the same `all-even.ndjson` on a separate cloud host (AutoDL, Ubuntu 22.04, 20 vCPU Intel Xeon Platinum 8470Q, 90 GB RAM) using the official `lean-4.36.0-linux.tar.zst` toolchain, launched detached with `setsid nohup` and **without any time limit**.

| Checker | Command | Exit code | Wall time | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| `leanchecker-paranoid` | `leanchecker-paranoid --from-export all-even.ndjson` | — | **still running** (> 8.5 h at the time of this update) | pending |
| `lean4lean` | `lean4lean --import all-even.ndjson` | `1` | `1,785 s` | **resource limit**, not a rejection: `uncaught exception: at BuchstabSwitchingK2.FiniteSlabs.SwAuditChunks.momTraj_8_47T_1: (kernel) deterministic timeout` |
| `nanoda_bin` | `nanoda_bin nanoda-v2.json` (`num_threads=16`, `permitted_axioms=[propext, Classical.choice, Quot.sound]`, `unpermitted_axiom_hard_error=true`) | `137` (SIGKILL) | `18,889 s` | **no verdict** — killed by a SIGKILL from outside the checker; the container's cgroup reports `oom_kill 0`, so this was **not** a cgroup OOM kill (see note below) |

`lean4lean` progress output immediately before it stopped:

```text
[anonymous]:thmDecl BuchstabSwitchingK2.FiniteSlabs.SwAuditChunks.momStep_1_0F_2_38._proof_1: lean4lean took 1636
...
[anonymous]:thmDecl BuchstabSwitchingK2.FiniteSlabs.SwAuditChunks.momInit_8_47T_1._proof_1: lean4lean took 9239

stderr:
uncaught exception: at BuchstabSwitchingK2.FiniteSlabs.SwAuditChunks.momTraj_8_47T_1: (kernel) deterministic timeout
```

> **Neither non-zero exit is a proof rejection.** `lean4lean` hit its internal heartbeat cap ("deterministic timeout") while re-checking a single declaration, and `nanoda_bin` was killed by the operating system rather than by the checker. For reference, the Lean kernel accepted the same declarations during this reproduction (`lake build` exit `0`, 21,731 jobs) and the official `leanchecker` replay of the entry module passed (exit `0`).

> Each checker has to independently re-check the 151,053 theorem records in the export, and there is no published timing baseline at the 5.66 GB scale. On the Windows reproduction host `leanchecker-paranoid` ran for 5 h 55 min without finishing (that run was then terminated by a task time limit I had set, not by the checker); `nanoda_bin` still needs a re-run on its own.

**Container memory evidence for the `nanoda_bin` kill** (collected on the AutoDL host after the run):

```text
$ cat /sys/fs/cgroup/memory.max
96636764160            # 90.0 GiB hard limit

$ cat /sys/fs/cgroup/memory.events
low 0
high 67459             # memory pressure: high-watermark events
max 0
oom 0
oom_kill 0             # no cgroup OOM kill ever happened
```

`oom_kill 0` rules out a cgroup OOM kill, so the `exit 137` cause is **undetermined** (host-level reclamation, platform policy or an external kill). The container did experience sustained memory pressure (`high 67459`), which is why the checkers were subsequently run one at a time. `dmesg` is not readable inside the container (`read kernel buffer failed: Operation not permitted`) and the image has no `/usr/bin/time`, so no peak-RSS or signal record was captured for that run.

---

## 7. Limitations & Notes

### 7.1 Environment quirks (useful for other reproducers)

1. **`lake build -j <N>` is not supported by this toolchain.** The `lake build -j <N>` suggested in the repository README fails on Lake `5.0.0-src+611c117` with `error: unknown short option '-j'` (`--jobs` is rejected as well). The parallelism knob that actually works here is the environment variable **`LEAN_NUM_THREADS`**: setting it to N makes Lake schedule exactly N lean processes (measured: N=2 → 2 processes, N=12 → 12 processes).

2. **Process priority has a large effect on throughput (this host is a hybrid 8 P-core + 4 E-core CPU).** Controlled experiment with a pure CPU-bound busy loop:

   | Priority class | CPU available per process |
   | :--- | :--- |
   | BelowNormal | about 0.10 cores |
   | Normal | about 0.35–0.52 cores |
   | High | **about 0.97–0.99 cores** |

   The Windows heterogeneous scheduler places Normal-priority threads on E-cores. The final configuration was **High priority + affinity mask `0xFFFF8`** (logical CPUs 0/1/2 excluded, reserving 15% of the CPU for interactive use).

3. **Lake's output must be redirected to a file.** Each module's deprecation warnings are multi-line; when they are written through a background-task pipe or a PowerShell pipeline, the pipe fills up and the build stalls (measured: 12 lean processes consuming only 1.12 cores). Redirecting straight to a file handle via `Start-Process -RedirectStandardOutput` restored normal behaviour.

4. **`core.autocrlf` must be disabled on Windows.** The default `core.autocrlf=true` converts worktree text files to CRLF, which makes every entry of `CHECKSUMS.md5` / `CHECKSUMS.sha256` fail. Running `git config core.autocrlf false && git rm -r --cached . && git reset --hard HEAD` after cloning yields a worktree that is byte-identical to the locks.

5. **`python3` is the Microsoft Store alias on this host**, so `python` was used; `md5sum` / `sha256sum` come from the GNU coreutils bundled with Git for Windows.

6. **Direct GitHub access was unstable on this host**, so the clone went through the system proxy (`127.0.0.1:7897`); the proxy was applied to that single command via `git -c http.proxy=...` and no global configuration was changed.

### 7.2 Cache provenance

`lake exe cache get` reported `No files to download`: the precompiled Mathlib cache came from a pre-existing local shared cache at `C:\Users\liuqi\.cache\mathlib` (9,117 `.ltar` files, created before this session). **The `k2/` project itself (6,957 Lean source files) was built from scratch**, with no project-level precompiled artifacts.

### 7.3 Interruptions during the build

The build was not a single continuous invocation; total elapsed time was about 30.6 hours, during which:

- **One BSOD**: 2026-11-30 13:35, BugCheck `0x0000007F` (parameter 1 = `0x8`, double fault). At that moment the build was running 10 jobs, available memory had dropped to 0.93 GiB, the page file had grown to 70 GiB and hard page faults were around 6,447/s. Build artifacts and the Git worktree were verified intact afterwards.
- **One hard hang**: 2026-12-01 09:09 (Kernel-Power 41, no new BugCheck record). Before the hang the build was running 2 jobs with about 15 GiB of available memory.
- **Three memory-watchdog auto-stops** (available memory below 0.8 GiB for 60 s), used to avoid triggering another system-level failure; after each stop the build was restarted with lower parallelism.

> This machine already had an unexpected-shutdown record before this work started (2026-11-18 23:08), so the two failures above **cannot be attributed entirely** to the build load; this report records them as observed and makes no causal claim.

### 7.4 Scope of this verification

- This verification covers the complete build of `k2/`, the Lean kernel check, the axiom audit, the automated integrity audit, the official `leanchecker` module replay, and the full theorem export compared against the reference digests.
- The theorem premises are as declared in the library: the pure-GRH part covers even N ≥ 4×10^18; the all-even N ≥ 4 corollary additionally takes the explicit premise `External.SmallEvenPremise` (the classical finite verification for 4 ≤ N < 4×10^18). The **upstream proof** of the GRH premise `DirichletLNonvanishingRightOfHalf` lives in `lsernau/grh-lean`, outside this repository, and was not verified here.
- The verified commit is `HEAD = ea6997f5cf977e0df64c56f74587603fff5afe68`, which is newer than the proof commit `c47c50856b` annotated in the v2 lock files; all 7 locked files still match at this commit.
- This report file itself passes the forbidden-keyword scan of `quick_verify.py` check [2/4] (re-running `quick_verify.py` before submission still yields 4/4 PASS).
