English | [日本語](User-Guide-ja)

# User guide — v0.1.0

## What you can solve

The heads-up postflop solver handles no-limit Hold'em with **two players remaining**, starting at the beginning of the flop, turn, or river. The table and earlier action line can include players who have folded. It supports cash games with optional rake and tournaments with ICM utilities.

It evaluates best responses exactly **within the configured action tree and ranges**. It does not search every possible bet size or infer opponents' ranges. The computed strategy is iterative and has numerical error; a small convergence measure does not prove that your chosen tree or ranges represent the real game. Tournament ICM is exact for up to 15 total players (table plus outside field); larger fields, up to 10,000, use deterministic numerical integration.

The downloads do not include the Preflop solver or the `derive` command's functionality.

## Install and check the download

Follow the [README quick start](https://github.com/HIRO15254/solvers/blob/main/README.md#quick-start) and download the archive and `SHA256SUMS` from [Releases](https://github.com/HIRO15254/solvers/releases/tag/v0.1.0). Archive names follow `solvers-<version>-<target>[-compat]`.

| System | Target / archive | CPU requirement |
|---|---|---|
| Windows x86-64 | `x86_64-pc-windows-msvc.zip` | Standard: x86-64-v3, including AVX2; `-compat.zip`: x86-64-v2 |
| Linux x86-64 | `x86_64-unknown-linux-gnu.tar.gz` | Standard: x86-64-v3, including AVX2; `-compat.tar.gz`: x86-64-v2 |
| macOS Apple Silicon | `aarch64-apple-darwin.tar.gz` | Apple Silicon |
| macOS Intel | `x86_64-apple-darwin.tar.gz` | x86-64-v2; one build |

The compatibility build is not compatible with every 64-bit CPU. On Windows, [Coreinfo](https://learn.microsoft.com/en-us/sysinternals/downloads/coreinfo) (`coreinfo -f`) shows AVX2 support; on Linux, inspect `lscpu` flags.

Before extracting, compare the hash with the **same filename** in `SHA256SUMS`. Do not run a mismatching download. A checksum is not a code signature.

```powershell
Get-FileHash .\solvers-0.1.0-x86_64-pc-windows-msvc.zip -Algorithm SHA256
```

```sh
# Linux
sha256sum solvers-0.1.0-x86_64-unknown-linux-gnu.tar.gz
# macOS
shasum -a 256 solvers-0.1.0-aarch64-apple-darwin.tar.gz
```

Extract the **whole archive**. Keep `solvers`/`solvers.exe`, `solversd`, `ui/`, and the launchers together. No Rust, Node.js, or GPU is required.

v0.1.0 is unsigned. Only after checking a trusted download, use **More info → Run anyway** in Windows SmartScreen, or unblock the downloaded ZIP in Properties before extracting. On macOS, use **System Settings → Privacy & Security → Open Anyway**, or remove quarantine from the extracted folder only:

```sh
xattr -dr com.apple.quarantine /path/to/extracted-folder
```

Do not disable Gatekeeper globally. See [Troubleshooting](Troubleshooting-en).

### Requirements

| Item | Requirement / planning guidance |
|---|---|
| Windows | 64-bit Windows 10 or later |
| macOS | Apple Silicon: macOS 11 or later; Intel: macOS 10.12 or later |
| Linux | x86-64, glibc 2.35 or later; no musl or Linux ARM download |
| CPU | As listed above; no GPU required |
| Memory | Depends on the tree, ranges, and storage. Check `validate --resources` before solving. Large trees can require several GiB or more. |
| Disk | Space for the archive, extracted files, and each run's solution and checkpoints. There is no fixed minimum; tree size, saved streets, and compression matter. |
| GUI | A current web browser |

OS minimums describe target/build requirements, not testing on every oldest supported OS. Memory estimates are not total process memory limits: tree data, rank tables, and thread scratch space also need RAM.

## First solve in the GUI

1. On Windows, open `start-gui.cmd`. On macOS/Linux, run `sh start-gui.sh` in the extracted folder. Keep its terminal open.
2. In **Setup**, begin with the displayed example. Inspect **Table**, **Start**, **Range**, **Tree**, and **Solver**. Check **Validation**, especially its memory estimate and warnings.
3. Press **Solve**. Use **Runs** to monitor convergence and saving.
4. Open **Results** to inspect strategies and EVs.

For the controls and editing workflow, see [GUI guide](GUI-Guide-en).

## First solve from the CLI

Open a terminal in the extracted folder. The following examples use macOS/Linux syntax. **In Windows PowerShell, replace every `./solvers` with `.\solvers.exe`.** Adding the folder to PATH is optional.

```sh
./solvers config new --product p1 --template minimal --out spot.toml
```

The literal `--product p1` selects the heads-up postflop template. It creates a small river example. Open `spot.toml` in a text editor. For a reproducible first run, keep its board, ranges, and tree unchanged and add `target` to its **existing** `[solver.stop]` table:

```toml
[solver.stop]
target = "0.1%pot"
max_iterations = 100
```

Do not add a second table with the same name. Then run:

```sh
./solvers validate spot.toml --resources
./solvers solve spot.toml --out runs/first --threads 2 --memory 512MiB --max-time 10s
./solvers export runs/first/solution.sol summary
```

Use a new output directory for each new solve. The example above was validated and solved with the release-equivalent binary. Its root pot is 4 BB; the target is 0.004 BB. The 100-iteration/time ceilings are safety budgets, not a guarantee of reaching that target.

For another spot, edit the table, economics, action line, board, ranges, and tree using [Input reference](Input-Reference-en). Repository examples are **not bundled in the archive**; see the online [small river example](https://github.com/HIRO15254/solvers/blob/main/examples/hu-postflop/river_small.toml) or [small turn example](https://github.com/HIRO15254/solvers/blob/main/examples/hu-postflop/turn_small.toml).

## Make the tree fit your machine

Run `validate spot.toml --resources` after changing the tree. Check the selected storage, `memoryEstimateBytes`, `memoryLimitBytes`, and `withinLimit`. Successful validation alone does not guarantee enough RAM for the entire process.

| Control | Practical use |
|---|---|
| Bet/raise sizes | Start with fewer sizes, especially on the flop. Every extra branch multiplies later work. A turn or river start is a smaller first experiment. |
| `[solver] storage` | `auto` chooses `f32` if it fits, then `i16-f32avg`; it does not automatically choose `i16`. `i16` uses less storage but quantization can limit convergence. `i16-f32avg` keeps average-strategy accumulation in floating point but still quantizes regrets. |
| `--memory 2GiB` / `[run] memory` | Set a budget with headroom for the OS and other applications. The default automatic budget is 80% of physical RAM. This is not a hard RSS cap. If neither automatic storage choice fits, solving fails with exit 75. |
| `--threads 2` / `[run] threads` | Control workers. More threads are not always faster and require scratch memory. Reduce them on a busy or memory-limited machine. |
| `--max-time 5m` / `[run] max_time` | Limit cumulative solve time. Time is checked at computation boundaries, so stopping and saving are not instantaneous. |
| `[solver.stop] target` | Set a quality goal such as `"0.1%pot"` for cash or `"0.1%prizes"` for ICM. Check the final measurement, not just elapsed time. |

A smaller action tree changes the game being solved. Compare important choices before using the result for decisions. See [CLI reference](CLI-Reference-en) for flags and [Input reference](Input-Reference-en) for keys.

## Stop and resume

Press **Ctrl-C once** in the solve terminal for a cooperative stop. Wait for saving to finish. A second Ctrl-C exits immediately and can prevent final saving. By default, a final `checkpoint.ckpt` is saved; `[run] final_checkpoint = false` disables that final checkpoint. With no final checkpoint, only an earlier periodic checkpoint can be resumed; with no checkpoint at all, solve again from the config. Ctrl-C in `watch` stops only monitoring, not the solve.

```sh
./solvers status runs/first
./solvers resume runs/first --max-time 10m
```

Resume continues toward the saved iteration ceiling and target; it does not reset them. The time limit is **cumulative**, including time before resuming. Do not change the game, ranges, tree, or solver settings to resume a different problem; start a new solve instead. Only run settings and metadata are editable for a compatible resume.

## Read convergence and find results

`NashConv` is the sum of the two players' gains from unilaterally switching to their best response against the saved average strategy. The usual heads-up exploitability is **NashConv / 2**, and the stop target applies to that value. For cash, `%pot` means a percentage of the **starting pot**, not the pot at the viewed node. ICM uses prize units or `%prizes`, not BB or `%pot`.

For example, with a 4 BB starting pot, `"0.1%pot"` means NashConv / 2 ≤ 0.004 BB. The summary's `nash_conv` is the **full** NashConv, so divide it by two before comparing to that target. With rake or ICM, the game need not be zero-sum: treat this as a unilateral-deviation measure within the chosen tree, not an unrestricted-game guarantee. Reaching a time or iteration limit does not mean reaching the quality target.

GUI launchers store runs under `runs/` beside the extracted binaries. CLI output goes wherever `--out` specifies. Keep the entire run folder for reliable resume and history.

| File | Purpose |
|---|---|
| `run.toml` | Effective configuration, including applied overrides |
| `solution.sol` | Strategy and values for viewing/export |
| `checkpoint.ckpt` | State for resuming, when saved |
| `progress.jsonl`, `events.jsonl` | Convergence measurements and lifecycle events |
| `run.json`, `manifest.json` | Summary and run state |

See [Results and output](Results-and-Output-en), [Server and API](Server-and-API-en), [Troubleshooting](Troubleshooting-en), and [Release notes](Release-Notes).
