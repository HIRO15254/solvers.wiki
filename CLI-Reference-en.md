English | [日本語](CLI-Reference-ja)

# CLI reference — v0.1.0

The downloads contain the heads-up postflop solver. Preflop solver operations, `evaluate`, and `derive` require the full source build; although some remain visible in help, they are not usable in the downloads.

Run commands from the extracted release directory. Examples use `./solvers`; in Windows PowerShell, replace it with `.\solvers.exe`. Paths are relative to your current directory. The archive does not contain the repository's `examples/` directory.

## Global options and help

```sh
./solvers [--cache-dir DIR] COMMAND
./solvers --version
./solvers --help
./solvers help export
./solvers export --help
```

| Option | Meaning |
|---|---|
| `--cache-dir DIR` | Machine-local cache directory. Available on every subcommand. Defaults to `SOLVERS_CACHE_DIR`, then the OS per-user cache directory. Do not put this path in the input file. |
| `-h`, `--help` | Show help; use `--help` on individual subcommands for their options. |
| `-V`, `--version` | Show version and build hash. The release-only suffix `P1 only` means that the download contains only the heads-up postflop solver. |

`NO_COLOR` disables ANSI colors. The `help` command accepts a subcommand path, for example `./solvers help config new`.

## Example used throughout

Generate the bundled small river template. This example has two narrow ranges, a 4 BB starting pot, and 8 BB remaining effective stacks. It stops after 100 iterations, not after reaching a quality target.

```sh
./solvers config new --out river.toml
```

The generated input is equivalent to:

```toml
schema = "solvers.nlh/v1"

[table]
players = 2
stack_bb = 10
ante_bb = 1

[spot]
line = "BTN c, BB x / BB x, BTN x / BB x, BTN x"
board = "2c 7d 9h Js Qs"

[ranges]
BTN = "AA,KK"
BB = "AA,KK"

[tree]
script = '''river { replace bet [50] replace raise [50] }
'''
include_allin = false

[tree.max_aggressive_actions]
river = 2

[solver.stop]
max_iterations = 100
```

Use a fresh output directory for each new solve. Examples below refer to this input and its `runs/river` output.

## `config new`

```text
solvers config new [--product PRODUCT] [--template TEMPLATE] [--out PATH]
```

| Option | Default | Meaning |
|---|---|---|
| `--product PRODUCT` | `p1` | Use `p1` for the heads-up postflop template. Other product values shown in help are rejected in the download. |
| `--template TEMPLATE` | `minimal` | `minimal`: short valid input. `full`: expanded settings and documented options. |
| `--out PATH` | stdout | Write the template to a file. Its parent directory must already exist. |

Example: `./solvers config new --out river.toml`.

## `validate`

```text
solvers validate CONFIG [--format human|json] [--show-effective]
    [--write-effective PATH] [--resources]
```

| Option | Default | Meaning |
|---|---|---|
| `--format human|json` | `human` | Human-readable diagnostics or structured JSON. |
| `--show-effective` | off | Also show normalized settings with defaults expanded and external tree sources inlined. |
| `--write-effective PATH` | none | Save reparsable effective TOML. |
| `--resources` | off | Include tree counts, storage estimates, and memory-limit information. |

```sh
./solvers validate river.toml --format json --resources --write-effective effective.toml
```

Validation does not solve. A memory estimate exceeding the limit is reported here; solving refuses the allocation. See [Input reference](Input-Reference-en).

## `tree`

```text
solvers tree CONFIG [--node NODE]... [--format human|json]
```

| Option | Default | Meaning |
|---|---|---|
| `--node NODE` | `root` | History or slash-separated action labels. Repeat for multiple nodes. `all` selects every action node. Explicit selectors may also select chance or terminal nodes. |
| `--format human|json` | `human` | Text or JSON rows. |

```sh
./solvers tree river.toml --node root --format json
```

Builds the public tree without solving or creating a run. Each row gives history, kind, street, actor, pot, actions, child histories, and child kinds. Use a returned child history as the next selector. Unknown selectors fail rather than falling back to root.

## `line`

```text
solvers line CONFIG [--moves COMMA-LIST] [--format human|json]
```

| Option | Default | Meaning |
|---|---|---|
| `--moves COMMA-LIST` | input's `spot.line` | Replace the line with explicit action-order tokens, such as `c,x,x,x,x,x`. An empty string selects the initial table state. |
| `--format human|json` | `human` | Text or JSON. |

```sh
./solvers line river.toml --format json
```

Replays only the table and line; it does not validate ranges, board, tree, or solver settings. Shows the next actor and legal action inputs. Bet/raise amounts are total contributions on the current street, not extra chips. `complete` describes a postflop starting state, not validity of the entire solver input.

## `solve`

```text
solvers solve CONFIG --out DIR [--threads N] [--memory SIZE] [--max-time DUR]
```

| Option | Default | Meaning |
|---|---|---|
| `--out DIR` | required | New run directory. An existing nonempty directory is normally rejected. |
| `--threads N` | input setting | Override worker threads. |
| `--memory SIZE` | input setting | Override memory budget: bytes, `KiB`, `MiB`, `GiB`, or `auto` (80% of physical RAM). |
| `--max-time DUR` | input setting | Override the cumulative solve-time budget; for example `2s` or `15m`. |

```sh
./solvers solve river.toml --out runs/river --threads 1 --memory 256MiB --max-time 2s
```

Overrides are recorded in `run.toml`. Output includes `solution.sol`, run metadata and logs, and a checkpoint when enabled. Exit 0 at an iteration/time ceiling does not establish that a quality target was reached. See [Results and output](Results-and-Output-en).

## `resume`

```text
solvers resume RUN [--out DIR] [--threads N] [--memory SIZE]
    [--max-time DUR] [--checkpoint-interval DUR]
```

`RUN` is a run directory or a self-contained `.ckpt` checkpoint, not `solution.sol`.

| Option | Default | Meaning |
|---|---|---|
| `--out DIR` | source directory | Fork into a new empty directory instead of updating the source. |
| `--threads N` | saved setting | Override worker threads. |
| `--memory SIZE` | saved setting | Override memory budget, as for `solve`. |
| `--max-time DUR` | saved setting | Cumulative budget, including time before resuming. |
| `--checkpoint-interval DUR` | saved setting | Periodic checkpoint interval, for example `1m`. |
| `--max-sweeps N`, `--stop-target X`, `--evaluation-samples N`, `--evaluation-cadence N` | — | Listed by help but not applicable to heads-up postflop; specifying them is rejected. |

```sh
./solvers resume runs/river --out runs/resumed --checkpoint-interval 1m
```

Continues to the saved iteration/quality ceiling; this example already reached 100 iterations, so it only regenerates the forked output. It does not add another 100 iterations. `solution.sol` and `run.json` are updated. An active in-place run is rejected with exit 1; `--out` may fork an active source without changing it. The presence of a stale lock file alone does not prevent resuming.

Final checkpoint saving follows `[run] final_checkpoint` (default `true`); there is no CLI override. If disabled, resume starts at the last periodic checkpoint. Without any checkpoint, solve again from `run.toml`.

## `status`, `watch`, and `runs ls`

```text
solvers status RUN [--format human|json]
solvers watch RUN [--from OFFSET] [--poll-secs SECS] [--format human|json]
solvers runs ls ROOT [--format human|json]
```

| Command / option | Default | Meaning |
|---|---|---|
| all: `--format human|json` | `human` | Text or JSON. `watch` JSON has one event per line. |
| `watch --from OFFSET` | `0` | Byte offset in `events.jsonl`; use `eventsOffset` from `status` to continue. |
| `watch --poll-secs SECS` | `1` | Polling interval, minimum 0.05 seconds. |

```sh
./solvers status runs/river --format json
./solvers watch runs/river --from 0 --poll-secs 0.1 --format json
./solvers runs ls runs --format json
```

`status` reads recorded state and progress. `watch` follows events until the run stops; watching a completed run prints its existing events and exits. Stopping `watch` does not stop solving. `runs ls` lists only directories directly under `ROOT`. A displayed resumability indication is not an artifact-compatibility guarantee.

## `inspect` — interactive explorer

```text
solvers inspect CONFIG [--iterations N] [--target-nash-conv X]
solvers inspect --sol PATH [--river-iterations N] [--river-target X]
```

| Option | Default | Meaning |
|---|---|---|
| `--iterations N` | input setting | Live solve iteration ceiling. |
| `--target-nash-conv X` | input setting | Live solve NashConv ceiling, in utility units (not NashConv / 2). |
| `--sol PATH` | none | Open a saved `.sol` instead of solving. Mutually exclusive with `CONFIG`. |
| `--river-iterations N` | `500` | Iteration budget for lazy re-solving an unsaved river when opening `.sol`. |
| `--river-target X` | none | NashConv ceiling for that river re-solve. |
| `--node NODE`, `--view VIEW`, `--actor SEAT`, `--samples N`, `--seed N`, `--br-traversals N` | `root`, `node`, none, `4096`, `1`, `20000` | Help also lists these artifact-view options; they are not heads-up explorer controls. Use the interactive commands below. |

The help-listed `--view` choices are `node`, `summary`, `strategy`, `range`, and `ev`.

```sh
./solvers inspect --sol runs/river/solution.sol
./solvers inspect river.toml --iterations 25
```

At the prompt:

| Command | Meaning |
|---|---|
| `show` | Current actor, actions, and overall frequencies. |
| `go <action-or-index>` | Enter a child; supply a card at a chance node. Indices are zero-based. |
| `up`, `root` | Parent or root. |
| `grid <action-or-index>` | 13×13 class action-frequency grid. |
| `range oop`, `range ip` | Root-range weights. |
| `eq` | Out-of-position class equity against the in-position range, using the current board and reach. |
| `combos AA` | Combo-level probabilities for the named class. |
| `ev` | Root summary EV, exploitability, NashConv, and iterations. |
| `help` | Interactive help. |
| `quit`, `exit` | Leave the explorer. |

Example session: `show`, `go check`, `grid 0`, `combos AA`, `up`, `range oop`, `eq`, `ev`, `quit`.

Iso-merged chance deals show a representative card with `*`; member-card remapping is not supported. Unsaved river strategies/values are re-solved values, not the original saved result.

## `export`

```text
solvers export SOLUTION VIEW [--node NODE]... [--format json|csv] [--output PATH]
```

`SOLUTION` is `solution.sol`, not a checkpoint.

| Option | Default | Meaning |
|---|---|---|
| `--node NODE` | `root` | Root, history, slash-separated labels, or `all` (every stored action node). Repeat to concatenate rows in the specified order from one load. |
| `--format json|csv` | `json` | Output format. |
| `--output PATH` | stdout | Write to a file. |

| `VIEW` | Contents |
|---|---|
| `summary` | Root summary and metadata. |
| `tree` | Node structure, actions, and child histories. |
| `actions` | Aggregated action frequencies. |
| `strategy` | Combo-level action probabilities. |
| `ev` | Combo-level values. |
| `range` | Range weights. |

```sh
./solvers export runs/river/solution.sol summary
./solvers export runs/river/solution.sol tree --node root
./solvers export runs/river/solution.sol actions --node root --node x --format csv --output actions.csv
./solvers export runs/river/solution.sol strategy --output strategy.json
./solvers export runs/river/solution.sol ev --output ev.json
./solvers export runs/river/solution.sol range --output range.json
```

Use `tree` child histories as selectors. History `x` and label `check` both select the first checked child in this example. In later streets, a path can include a dealt card, such as `check/check/Th`; the card and path must exist in your tree.

`tree` accepts action, chance, and terminal nodes. `actions`, `strategy`, and `ev` require action nodes. Invalid selectors fail with exit 2. Unsaved river strategy/value data cannot be exported; inspect may re-solve it interactively. Queries cover only positive-weight starting-range support. See [Results and output](Results-and-Output-en) for columns, units, and saved-value limits.

## `compare`

```text
solvers compare LEFT RIGHT [--cross-game]
```

| Option | Default | Meaning |
|---|---|---|
| `--cross-game` | off | Relax board, pot, stack, combo-list, and sized-action matching. Tree and stored-node shapes must still match. |

```sh
./solvers compare runs/river/solution.sol runs/resumed/solution.sol
```

Writes JSON strategy differences, hand EV differences, and both root summaries. Normally the tree, stored node set, board, pot, effective stack, seat-specific combos, and action labels must match. Different range weights are allowed. An incompatible comparison fails; `--cross-game` is not a format-compatibility override.

## `report`

```text
solvers report CONFIG [--boards LIST] [--boards-file PATH] [--output PATH]
```

| Option | Default | Meaning |
|---|---|---|
| `--boards LIST` | none | Comma-separated boards of 3, 4, or 5 cards. |
| `--boards-file PATH` | none | One board per line; blank lines and lines beginning with `#` are skipped. |
| `--output PATH` | stdout | CSV output file. |

```sh
./solvers report river.toml --boards "2c7d9hJsQs,2c7d9hJsQd" --output report.csv
```

Solves once per replacement board, with one root-summary CSV row per board. Boards must match the line's starting street. Input storage, thread, and parallel settings apply. The time budget applies separately to each board. Unused-rule warnings are combined across boards.

## Exit codes and stopping

| Code | Meaning |
|---|---|
| `0` | Success, including stopping at a configured budget. Not a quality guarantee. |
| `1` | Other failures such as I/O errors or writing/resuming in place in an active run directory. |
| `2` | CLI/input/tree/line errors, including `NLH001`–`NLH005`, unsupported input operations, and invalid node selectors. |
| `3` | Corrupt, incompatible, or unsupported artifacts/run data. |
| `75` | Resource limits, such as memory or node limits. |
| `130` | Cooperative interruption of `solve` or `resume`. |

Press Ctrl-C once to request stopping at a computation boundary. On Windows, Ctrl-Break is also supported. Final checkpoint saving respects `final_checkpoint`; press a second time for immediate termination. Keep `run.toml` so that you can solve again if an artifact is incompatible with a future version.

## Related pages

[User guide](User-Guide-en) · [GUI guide](GUI-Guide-en) · [Input reference](Input-Reference-en) · [Results and output](Results-and-Output-en) · [Server and API](Server-and-API-en) · [Troubleshooting](Troubleshooting-en) · [Release notes](Release-Notes)
