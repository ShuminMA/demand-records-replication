# The Price of Precision in Buying Demand Records

## Replication code and data

[Download the replication archive (ZIP, 2.1 MB)](https://github.com/ShuminMA/demand-records-replication/raw/refs/heads/main/IJOC_replication_double_blind.zip)

The archive contains the Python scripts, derived electricity demand counts, numerical results and four LaTeX excerpts used to check the paper. It is the same file supplied with the manuscript. The files omit author details, but the owner of this public repository is visible.

The SHA-256 digest of `IJOC_replication_double_blind.zip` is

```text
0410cd9cd5bafdc7bb4026aae32eb9d273e1c5e75031559a067db3100d4d6327
```

Extract `IJOC_replication_double_blind.zip` into a new directory. Keep `paper/` and `replication/` side by side. No separate manuscript download or LaTeX installation is needed.

### Verify the article results

Use a clean Python 3.12 environment with assertions enabled. In a terminal, start in the extracted directory and run

```sh
cd replication
python -m pip install -r requirements.txt
python -B verify.py
```

A successful run ends with `PASS`. It checks the archived simulation summaries, both customer lists, selected table entries and the plotted coordinates for Figures 2 and 3. The checks use the included count files and run offline after dependency installation. See the replication guide in `replication/README.md` for the table-by-table mapping and input definitions.

### Regenerate the experiments

On Apple silicon, read the build note below before starting this check. From the same `replication/` directory, run the following for the longer simulation and replay checks.

```sh
python -B verify.py --regenerate
```

This command writes regenerated results in temporary directories and compares them with the archived results. It excludes machine-dependent timings from the numerical comparison. Use a separate working copy to run individual scripts that write to the archive, especially `scaling.py`.

### Strict regeneration on Apple silicon

The standard check works with the pinned binary packages. For the longer `--regenerate` check, the NumPy build can affect the random draws. The macOS arm64 wheel tested here gave a maximum absolute difference of 4.15 × 10⁻⁸ in four of 1,080 simulated mean risk ratios. All four occurred for the two-record rule at the midpoint of the narrowest interval. The failure counts, checks of reported table values and coordinates of Figures 2 and 3 were unchanged.

The difference occurs when rounding a multiply-add in the binomial step of NumPy's multinomial sampler. For strict agreement on this platform, use the same NumPy version built with floating-point contraction disabled. With the other dependencies already installed, run these commands from `replication/` in a dedicated Python 3.12 environment with the macOS command-line build tools available. The first command requires internet access and a fresh target directory outside the extracted package.

```sh
CFLAGS="-ffp-contract=off" CXXFLAGS="-ffp-contract=off" python -m pip install --no-cache-dir --no-binary=numpy --no-deps --target ../../numpy_separate numpy==2.3.5
PYTHONPATH="$(cd ../../numpy_separate && pwd)" python -B verify.py --regenerate
```

The source build changes only the numerical environment. The scripts, seeds, reference outputs and comparison tolerances are the same for both commands.

### Package contents

| Location | Purpose |
| --- | --- |
| `replication/data/` | Derived electricity counts for Portugal and Australia |
| `replication/results/`, `replication/diagnostics.csv`, `replication/scaling_runs.csv` | Archived results, chart coordinates and timings |
| `replication/foundation.zip` | Supporting code, simulation records and numerical certificates. Leave it zipped for both commands. Its historical numbering and separate environment apply only to standalone work inside that archive. |
| `paper/` | Four anonymous LaTeX inputs used by the checks. These are excerpts from the paper and supplement. |
| `SHA256SUMS.txt` | SHA-256 checksums for every other file in the extracted package |

### Data provenance

The “Data and provenance” section in `replication/README.md` credits Artur Trindade and the UCI Machine Learning Repository for the Portuguese data and Ausgrid for the Australian data. It gives source links, transformations, usage terms and optional commands for checking locally obtained source files. Raw meter readings are excluded. The Portuguese meter labels are the public dataset codes. Names in third-party data credits identify the providers.

The software and generated results are supplied for peer review and reproduction. The original data attribution and review terms are retained in `LICENSE.txt` inside `foundation.zip`.
