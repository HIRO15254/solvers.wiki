English | [日本語](Results-and-Output-ja)

# Results and output

This page describes the released heads-up postflop solver v0.1.0. The Preflop solver and `derive` are not included in the downloads.

## 1. Open a result

A solve writes a run directory. Read its summary first, then inspect the tree and the strategy at a selected node.

```sh
./solvers export runs/first/solution.sol summary
./solvers export runs/first/solution.sol tree
./solvers export runs/first/solution.sol actions
./solvers export runs/first/solution.sol strategy --format csv --output strategy.csv
./solvers export runs/first/solution.sol ev --format json --output ev.json
```

In Windows PowerShell, use `.\solvers.exe` instead of `./solvers`. Paths are relative to your current directory. See [User Guide](User-Guide-en) for creating a run and [GUI Guide](GUI-Guide-en) for browsing it visually.

For a small reproducible input, download [river_small.toml](https://github.com/HIRO15254/solvers/blob/main/examples/hu-postflop/river_small.toml) or [turn_small.toml](https://github.com/HIRO15254/solvers/blob/main/examples/hu-postflop/turn_small.toml). The repository's `examples/` directory is not included in the release archive. Save the file locally, validate it, then solve it into a new directory:

```sh
./solvers validate river_small.toml
./solvers solve river_small.toml --out runs/river
./solvers export runs/river/solution.sol summary
```

These examples stop after 16 iterations. They demonstrate the format, not a recommended accuracy budget.

## 2. Files in a run directory

| File | Purpose |
|---|---|
| `run.toml` | Normalized effective input, including resolved defaults and inline tree script. Keep this to reproduce the solve. |
| `manifest.json` | Run identity, state, process ID, timestamps, completion/failure information. Replaced atomically when the state changes. |
| `progress.jsonl` | One JSON object per evaluation boundary: numerical progress. |
| `events.jsonl` | Append-only state changes, notices, checkpoints, stop reasons and failures. |
| `run.json` | Summary of the completed solve/resume segment, with cumulative iterations and solve time. |
| `solution.sol` | Saved average strategy and values for browsing/exporting. Not a resumable solver state. |
| `checkpoint.ckpt` | Solver state for `resume`. Periodic saves and, by default, a final save. |
| `stdout.log` | Child-process stdout/stderr when launched by the server. A direct CLI solve need not create it. |
| `run.lock` | OS-level exclusive write lock held for the process lifetime; not a result artifact. |

A leftover `run.lock` file does not mean a run is busy. The OS releases the lock when the process exits or crashes. Do not delete it to bypass a live writer.

`[run] final_checkpoint = false` skips the final checkpoint for every stop reason, but does not disable periodic checkpoints or the solution file. You can resume only from the last saved checkpoint. Without one, solve again from `run.toml`.

### Manifest and run states

Manifest keys include `schemaVersion`, `runId`, `state`, `gameKind`, `configSchema`, `configHash`, `cliVersion`, `command`, `pid`, `createdUnixMs`, `startedUnixMs`, `finishedUnixMs`, `failure`, and `completion`. Optional values can be null. `cliVersion` is a plain version number. The input identity is `configSchema: "solvers.nlh/v1"`; the program records `gameKind: "hu-postflop"` for this solver.

| State | Meaning |
|---|---|
| `queued` | Accepted by the server, waiting to start. |
| `running` | Calculation is active according to the manifest. |
| `completed` | Finished normally, including a time or iteration budget limit. Not a quality certificate. |
| `canceled` | Cooperatively stopped. Check whether a checkpoint exists before resuming. |
| `failed` | Failed; inspect `failure`, events and, for a server job, `stdout.log`. |
| `interrupted` | A reader on the execution host found that a manifest marked running no longer has its owning process. This is a derived state, not a normal completion. |

The manifest's `completion` is not the numerical stopping criterion: for example, the verified river run had `completion: "completed"` and an event with `reason: "max-iterations"`.

| Stop event `reason` | Meaning |
|---|---|
| `target-reached` | The evaluated stopping metric met the configured target. |
| `max-iterations` | Iteration budget exhausted. |
| `time-limit` | Time budget reached. |
| `cancelled` | Cooperative cancellation. Note the spelling differs from the `canceled` state. |

### Progress, events and final summary

`progress.jsonl` uses these exact keys:

| Key | Meaning |
|---|---|
| `iteration` | Cumulative completed iterations. |
| `elapsed_secs` | Cumulative solve seconds. |
| `expl_p0`, `expl_p1` | OOP and IP unilateral best-response gains, in utility units. |
| `nash_conv` | Sum of the two gains. |

With `check_every = "auto"` and a target, evaluation intervals adapt; do not assume equally spaced samples. Without a target, auto evaluates every 25 iterations; a positive integer selects a fixed interval. After resume, duplicate iteration rows can occur; the latest row for that iteration is used for evaluation history.

Events have `seq` (monotonically increasing from 0), `unixMs`, `level`, `kind`, and kind-specific fields. Examples are `state` for a state event, `reason` for a stop event, `message` for a notice, and `sweeps` for a checkpoint event. For this solver, `sweeps` means iterations. Resume appends to the existing stream. Readers ignore an incomplete trailing JSONL line until it is complete.

`run.json` uses `kind`, `gameKind`, `configSchema`, `configHash`, `utilityUnit`, `iterations`, `wallSecs`, `evP0`, `evP1`, `explP0`, `explP1`, and `nashConv`. The suffix `0` denotes OOP and `1` denotes IP. `utilityUnit` is `BB` for cash or `prizes` for ICM. `configHash` identifies the entire effective configuration. `wallSecs` excludes tree preparation and is measured before final artifact output; it is not total process wall time. Checkpoint time can differ from this final summary time.

## 3. Accuracy and stopping targets

The solver evaluates a best response against the average strategy in the configured finite betting tree.

- `expl_oop` / `expl_ip` (summary), `explP0` / `explP1` (run summary), and `expl_p0` / `expl_p1` (progress) are the respective seat's gain from deviating alone.
- `NashConv = OOP gain + IP gain`.
- The usual heads-up exploitability convention is `NashConv / 2`.
- `[solver.stop] target` stops when `NashConv / 2 <= target` at an evaluation boundary. There is no default target.

For cash, gains and EV are in big blinds. For ICM, they are in prize units. A target written as `%pot` is a percentage of the **starting** pot, `bb` is a big-blind amount, and `%prizes` is a percentage of the total prize pool. For example, with a 5 bb starting pot, `target = "0.1%pot"` means `NashConv / 2 <= 0.005 bb`, not `NashConv <= 0.005 bb`.

The verified river example produced `nash_conv = 0.005069732666015625`: half is about `0.002535 bb`, or `0.0507%` of its 5 bb starting pot. It still stopped for `max-iterations`, because that input has no target.

For rake or ICM/general-sum settings, read both seat-specific deviation gains, not just their average. Small NashConv is a property of the evaluated profile; it is not a zero-sum CFR convergence guarantee in a general-sum game. Accuracy applies only to the supplied ranges and betting tree, not to bet sizes omitted from it. Reaching a time/iteration limit alone says nothing about target achievement.

## 4. Strategy, EV, ranges and equity

| Quantity | How to read it |
|---|---|
| Strategy probability | Chance of an action for one exact two-card combo at that node, from the saved average strategy. `0..1`; multiply by 100 for percent. |
| Action frequency | Combo-weighted aggregate action probability at that node. Not an unweighted average of hand classes. |
| Combo | An exact pair of cards such as `ThTd`; not the entire `TT` class. |
| Range weight | Relative combo mass; not automatically a percentage or normalized to sum to 1. `range` exports starting weights; per-node views export reach weights. |
| EV | Expected utility from the original spot-start baseline, including later wagers as costs. Not equity and not simply the current pot multiplied by win probability. |
| Equity | Showdown share (`0..1`), including tie shares. The report's `oop_equity` is weighted by the OOP root range; it is not EV. |

Pot, stack and action amounts are in bb. Cash EV uses the starting pot as dead money: without rake, `EV(OOP) + EV(IP) = starting pot`; with rake, the sum is starting pot minus expected rake. The EVs need not be negatives of each other. At later nodes, do not add the reached pot or earlier wagers back to exported EV.

ICM EV is expected terminal ICM equity minus baseline ICM equity excluding the starting pot, in prize units. Do not compare the sum of ICM EVs with a pot expressed in bb.

Only positive-weight starting-range support is exported. A zero-weight starting combo has no saved slot. At later nodes, blocked/unreachable combos can disappear or carry zero reach weight; zero-weight entries are not an instruction to play them. An out-of-support query is empty or an error, not a meaningful zero EV.

## 5. Node names and selectors

Input `spot.line` and exported `history` use different grammars. Export history concatenates tokens without player names or street separators. Root history is the empty string `""`; select it with `--node root`.

| History token | Meaning |
|---|---|
| `x` | Check. |
| `f` | Fold. |
| `c` | Call. |
| `rN` | Bet/raise; N is the actor's cumulative contribution since the spot started, in bb, **not** a street-local raise-to amount. |
| `[Th]` | Chance branch dealing that card. |
| `[dealN]` | All-in runout without a recorded card; N is the zero-based child position at that parent. |

Amounts use a 0.001 bb grid and shortest decimal spelling. A history can look like `xr5c[Th]xx`. Slash-separated label paths also work, such as `check/check/Th`. Isomorphism-merged chance labels use a representative card with `*`; histories use the representative card. Copy `tree.children` into the next `--node` rather than guessing a path.

```sh
./solvers export runs/river/solution.sol actions --node root --node x --format csv
./solvers export runs/turn/solution.sol tree --node xx
./solvers export runs/turn/solution.sol strategy --node "xx[Th]"
```

The turn commands assume you solved `turn_small.toml` to `runs/turn`. Here `xx` is a river-dealing chance node; in the river example, `xx` is terminal. `tree` accepts action, chance and terminal nodes. `actions`, `strategy`, and `ev` require an action node. Unknown selectors or a non-action strategy/value selector fail with exit 2. `--node all` means **saved action nodes**, not every node kind. Repeated `--node` options concatenate results in the requested order. `summary` and `range` ignore the selector.

## 6. Export field and column reference

`--format json` is the default. `summary` returns one object; other views return arrays of row objects. CSV uses the columns below. Array-valued CSV cells join elements with `|`; JSON keeps arrays. Tree nulls become empty CSV cells. Exported CSV numbers may be rounded more than JSON numbers.

### `summary`

CSV order: `board,pot,effective_stack,min_bet,iterations,ev_oop,ev_ip,expl_oop,expl_ip,nash_conv,storage,wall_secs,streets_stored,nodes,stored_nodes`.

| Fields | Meaning |
|---|---|
| `board` | Starting board cards. |
| `pot`, `effective_stack`, `min_bet` | Starting pot, effective remaining stack and minimum bet, in bb. |
| `iterations`, `wall_secs` | Cumulative iterations and solve time. |
| `ev_oop`, `ev_ip` | Root EVs in utility units. |
| `expl_oop`, `expl_ip`, `nash_conv` | Root best-response gains and their sum; not already halved exploitability. |
| `storage` | Resolved calculation storage mode. |
| `streets_stored` | `full` or `no-rivers`. |
| `nodes`, `stored_nodes` | Total tree nodes and saved action nodes. |

### `tree`

CSV order: `history,kind,street,actor,pot,stored,actions,children,child_kinds`.

`kind` is `action`, `chance` or `terminal`. `street` is the action street, street being dealt, or terminal street respectively. Only action nodes have `actor` (`oop`/`ip`) and `pot` (bb); the others use null. `stored` means a saved strategy/value block exists; chance and terminal nodes are false. `actions`, `children`, and `child_kinds` correspond by array position. Chance actions are deal labels; terminal arrays are empty.

### `actions`

CSV order: `history,street,actor,action,frequency`.

One row per action. `action` is a display label such as `check` or `bet 1`; `frequency` is its node-reach-weighted probability (`0..1`).

### `strategy`

CSV order: `history,actor,combo,weight,probabilities`.

One row per acting-seat combo. `weight` is its node reach weight. `probabilities` is an array in the same order as that node's `tree.actions` (or the `actions` rows). The export does not repeat action labels in this array.

### `ev`

CSV order: `history,seat,combo,weight,ev`.

One row per seat/combo, including both `oop` and `ip`. `weight` is the node reach weight; `ev` is the combo's saved utility value under the average strategy, not its best-response gain.

### `range`

CSV order: `seat,combo,weight`.

Both seats' starting combo weights. This is not a conditional range at `--node`.

## 7. Compare two solutions

```sh
./solvers compare runs/left/solution.sol runs/right/solution.sol
```

The command outputs JSON. Normally board, pot, effective stack, each seat's combo list and sized action labels must match, as well as tree shape and saved-node/block shapes. Range weights may differ. `--cross-game` relaxes the spot/combo/action identity checks, **not** structural compatibility; use it only when the resulting correspondence is meaningful.

| JSON field | Meaning |
|---|---|
| `nodes` | Number of saved action nodes compared. |
| `mean_strategy_l1` | Mean over nodes of the combo-averaged sum of absolute action-probability differences. Not reach-weighted. |
| `max_strategy_l1`, `max_strategy_node` | Largest such node distance and its history. L1 is 0 for identical play, up to 2 for disjoint action distributions. |
| `mean_max_ev_delta` | Mean over nodes of each node's largest absolute combo EV difference, across both seats. |
| `max_ev_delta`, `max_ev_node` | Largest absolute combo EV difference and its node history. |
| `ev_oop`, `ev_ip`, `nash_conv` | Two-element arrays `[left, right]` of root metrics. |

EV differences are bb for cash and prize units for ICM. Differences compare saved, quantized values. An empty maximum-node history can denote root; with identical solutions it is also the default when no positive difference exists. Comparing the river solution with itself produced zero strategy and EV differences across 6 saved nodes.

## 8. Report across boards

`report` performs new solves, rather than reading an existing solution. It replaces the input board, replays the line, and summarizes the root once per board. Board length must fit the line's starting street. Time limits apply separately to each board.

```sh
./solvers report river_small.toml --boards "Ks7h2d3c9s,Ks7h2d3c8s" --output boards.csv
```

The first seven CSV columns are `board,iterations,wall_s,nash_conv,ev_oop,ev_ip,oop_equity`. Their units match the descriptions above; `wall_s` is seconds and `oop_equity` is `0..1`. Further columns are `freq_*`, for the union of root action labels in first-seen board order. The verified example adds `freq_check,freq_bet_1`. Frequencies are `0..1`. An empty cell means the action does not exist on that board, whereas `0` means it exists with zero frequency.

Report evaluates the newly calculated profile. Export reads the quantized saved profile, so action frequencies or hand EVs need not match to every printed digit.

## 9. Precision, saved streets and compatibility

Calculation storage and solution-file quantization are separate:

| `[solver] storage` | Effect |
|---|---|
| `auto` | Default. Chooses `f32` if it fits the memory limit, otherwise `i16-f32avg`. Never chooses `i16`; fails if neither fits. The effective configuration records the concrete choice. |
| `f32` | Regrets and accumulated strategy use f32, with no integer storage quantization. |
| `i16` | Both use scaled i16. Lowest storage requirement, but quantization can cause an accuracy floor around 0.1% pot or above on some trees. |
| `i16-f32avg` | Scaled i16 regrets and f32 accumulated strategy. Avoids strategy-sum quantization, but regret quantization remains. No universal accuracy guarantee. |

`cfr_precision = "f32"` (default) or `"f64"` controls CFR arithmetic, not the storage mode. Evaluation, average-strategy normalization and EV calculation use f64. Floating-point error still exists.

Regardless of storage mode, `.sol` packs strategy into u16 and values into block-scaled i16. Value resolution is approximately the block peak divided by 32767. Small differences between summary EV and aggregated exported hand EV are therefore expected; file quantization is separate from solve convergence.

`[output] solution_streets = "full"` (default) saves strategy and values for all action nodes. `"no-rivers"` omits river strategy/value blocks, reducing saved coverage, not removing rivers from the solved tree. A river-start solve forces `full`. Exporting omitted strategy/values fails; `tree` still navigates those nodes. An interactive `inspect` re-solve of an omitted river is a new computation, not the value originally saved.

In v0.1.0, the reader accepts solution format version 4 and checkpoint version 5. Earlier solution versions 1–3 and checkpoint versions 1–4 are rejected, not converted. During 0.x, artifact formats may change at minor releases; the input compatibility unit is `solvers.nlh/v1`, not the artifact version. If a solution/checkpoint or its embedded configuration is rejected, use a current valid input and solve again. Keep `run.toml`; do not rename extensions or edit binary artifacts to bypass rejection.

See [Input Reference](Input-Reference-en), [CLI Reference](CLI-Reference-en), [Server and API](Server-and-API-en), [Troubleshooting](Troubleshooting-en), and [Release Notes](Release-Notes).
