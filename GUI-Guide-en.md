English | [日本語](GUI-Guide-ja)

# Web GUI guide

For the v0.1.0 release downloads. The GUI is in English and runs in your browser. Computation runs locally in `solversd` and `solvers`. The downloads contain the heads-up postflop solver only; the Preflop solver and `derive` are not included.

## Start and connect

1. Extract the entire release archive to a writable folder. Keep the binaries, `ui/`, and launchers together.
2. On Windows, double-click `start-gui.cmd`. On macOS/Linux, run `sh start-gui.sh` from the extracted folder. See [User Guide](User-Guide-en) for platform-specific startup help.
3. Keep the launcher terminal open. The launcher opens the default browser and stores runs in the extracted folder's `runs/` directory.
4. If the browser does not open, copy the complete URL printed after `gui:` in the terminal, including `#token=...`, into your browser.

The token authorizes access to your runs. Do not share the URL, token, or logs containing it. The browser saves the token for this server origin. Use the default local-only server address unless you have configured secure remote access; see [Server and API](Server-and-API-en).

The bottom of the sidebar shows the server address and **Connected**, **Unauthorized**, or **Disconnected**. Click this area (**Connection settings**) to open **Connect to daemon**. Enter the token printed by `solversd` in **Token**, then press **Save**. **Cancel** closes without saving. This dialog sets the token, not the server address. If the daemon restarts with a new token, open its new `gui:` URL or update the token here. A **Protocol mismatch** notice means the GUI and daemon versions differ; use files from the same release.

The sidebar has **Setup**, **Runs**, **Results**, and **Guide**. Closing the browser does not stop the daemon. Stop using the GUI before closing the launcher terminal; saved runs remain on disk.

## Setup

Setup edits one input document. The five tabs are **Table**, **Start**, **Range**, **Tree**, and **Solver**. Switch directly between tabs or use **Next: Start**, **Next: Range**, **Next: Tree**, and **Next: Solver**. The table view, **Validation**, and tree preview appear beside the editor, or below it on a narrow screen.

### Name and table preview

The name above the table is the spot name, run name, and saved TOML name. Leave it empty to use the automatic name shown as the placeholder. Spaces and other filename-unsafe characters become `_` in run IDs and filenames; duplicate run names get a suffix.

The table preview replays the line. It shows the board, button, folded seats, stacks, pot, effective stack, SPR, and the two remaining players' **OOP** (out of position) and **IP** (in position) labels. A table may have more than two seats, but the solve must start on a postflop street with exactly two players remaining.

### Table

| Control | What to set |
|---|---|
| **Players** | Number of seats at the original table. |
| **Same for all** | One **Stack (BB)**, a 0.5 BB small blind, and **Ante**: **None**, **Everyone**, or **BB ante**. |
| **Per seat** | Comma-separated stacks, blinds, and antes in preflop action order. Use this for unequal stacks, a different small blind, or straddles. |
| **Kind: cash** | **Rake rate**, **Rake cap (BB)**, and optional **Rake condition**. Rate is a fraction, such as `0.05` for 5%. |
| **Kind: tournament** | Tournament payouts and field settings. The payouts dialog supports presets and row-by-row changes. |

Switching back to **Same for all** replaces unequal stacks and special blinds with the common settings. Changing **cash** / **tournament** removes the other kind's keys; switching back within the page restores those values. See [Input Reference](Input-Reference-en) for units and constraints.

### Start

Select two seats in the table preview to choose the players who remain. **Pick a history** offers histories such as a single-raised or 3-bet pot. Choose the starting street and prior postflop flow. Preset amounts are fixed; edit **Line** for different amounts.

You can also build the line directly:

- Edit **Line**, or press a dashed next-player badge to open that seat's legal actions.
- For a bet or raise, enter the total amount committed on that street in BB, not an increment.
- Press an earlier action badge to return to before that action. Some automatically implied folds appear dimmed.
- Edit **Board**, or press **Choose** to select cards in flop, turn, river order. Extra cards beyond the street reached by the line are dimmed and ignored for validation, solving, and saving; extending the line can use them later.

The line must reach the beginning of a flop, turn, or river with two players left. Validation reports illegal actions or insufficient board cards.

### Range

Select the **OOP** or **IP** seat tab. Edit the **Range** text, or paint classes on the 13×13 grid using **Paint weight**. The text and grid edit the same range. **Swap OOP and IP** exchanges the two ranges. The panel reports classes and combos excluding board conflicts.

When a line change replaces a remaining player, the form can transfer a range to the new seat. Review the notice and adjust the range for that player; transferring the key does not change the range's contents. Direct TOML editing does not perform this transfer.

### Tree tab: bet sizes

| Control | Meaning |
|---|---|
| **Size table** | Bet and raise menus for each street, separately for OOP and IP. Separate sizes with spaces or commas. An empty cell omits that action. |
| **Script** | Edit the tree rules directly. Use this for rules the size table cannot represent. |
| **No donk bets** | Prevent an OOP lead into the previous street's last aggressor. |
| **Re-raises are all-in only** | Restrict re-raises to all-in. |
| **All-in merge threshold** | Control when a size merges into all-in. |
| **Add all-in at every node (include_allin)** | Add all-in to the action menus. |
| **Flop limit / Turn limit / River limit** | Per-street aggression limits. |

In size menus, `33` means 33% pot, `1bb` means 1 BB, and `a` means all-in. Rows before the starting street are dimmed. If a script cannot be represented as a size table, **Replace with the default size table** replaces those rules; it is not a lossless conversion. See [Input Reference](Input-Reference-en) for the complete size and script syntax.

### Solver

| Section | Controls |
|---|---|
| **Stopping** | **Target**, **Max iterations**, **Check every**, **Max time**. |
| **Resources and output** | **Threads**, **Memory limit**, **Saved streets**, **Checkpoint interval**, **Checkpoint at the end**. |
| **Algorithm** | **Schedule**, **CFR precision**, **Storage**. |

A target such as `0.1%pot` sets a convergence threshold. A time or iteration limit can stop a solve before it reaches that target. **Check every** accepts `auto` or a fixed iteration interval. **Saved streets** offers `full` and `no-rivers`; choosing `no-rivers` means the GUI cannot display the unsaved river strategies. Use [CLI Reference](CLI-Reference-en) for detailed option meanings.

### Templates and TOML files

- **Load template** opens the bundled template chooser. Selecting a template replaces the document. It lists the spot's table, line, and board; `river_small` is suitable for a quick first run. Template names are removed from the spot's explicit name so automatic naming can follow your edits.
- **Edit TOML** opens the complete document with syntax coloring. Press it again to return to the previous tab. Every parseable edit updates the forms; form edits rewrite the TOML. While TOML is invalid, the forms retain the last parseable state and **Solve** is unavailable.
- Form edits can rewrite comments and ordering. Keys without a form control are retained and listed below the editor. Use triple single quotes (`'''`) for a multiline tree script.
- **Open TOML** reads a local input file into Setup. **Save TOML** downloads the current input. These are browser file operations, not paths on the daemon's machine.

### Validation and tree preview

Edits automatically trigger server-side validation. The **Validation** panel shows:

- Validity, **Nodes**, **Terminals**, selected **Storage**, and **Memory estimate** versus the memory limit.
- Warnings, even when the document is valid. A memory estimate is a planning figure, not a guarantee of total system memory use.
- An error at the matching input and a marker on its tab. **Fix in** opens that tab. Errors for keys without a form control lead to **Edit TOML**. The server reports one validation error at a time.
- **Validate again** to request another check, and **Save effective config** to download normalized TOML with defaults made explicit.

After validation passes, the separate **Tree** panel previews the public game tree, not a solved strategy. Press a child action to descend. Press a path badge such as **root** to return. Chance nodes show available cards. Each node shows its street, acting seat, pot, or terminal status.

### First small solve

To avoid starting with a large flop tree, press **Edit TOML** and replace the entire document with this river example:

```toml
schema = "solvers.nlh/v1"

[table]
players = 2
stack_bb = 5

[spot]
line = "BTN r2.5, BB c / BB x, BTN x / BB x, BTN x"
board = "Ks 7h 2d 3c 9s"

[ranges]
BTN = "AhAd,QhQd"
BB = "JhJd,ThTd"

[tree]
script = '''river { replace bet [1bb] }
river when !unopened { replace raise [a] }'''

[solver.stop]
max_iterations = 16
check_every = 4

[run]
threads = 1
```

Wait for **valid**. This example has 15 nodes and 9 terminals. The warning **no stop target: runs until max_iterations or max_time** is expected. This tiny range and 16-iteration budget are for learning the interface, not for a general poker recommendation.

Press **Solve** in the header or at the bottom of **Solver**. It creates a run and opens its detail in **Runs**. Review the memory estimate before submitting a larger tree.

## Runs

The list shows **Status**, **Run**, **Line**, **iteration**, **NashConv / 2**, and **Elapsed**. Select a row to open its detail.

| Control | Use |
|---|---|
| **Search runs** | Search run ID, spot name, line, or board. |
| **All** | Show all states. |
| **Running** | Show nonterminal runs, including queued runs. |
| **Finished** | Show terminal states, including canceled or failed runs, not only successful solves. |
| **Refresh** | Reload the list. |
| **New run** | Return to Setup. |

The detail shows the spot, board, iterations, elapsed time, stopping target, resources, and economics. The **NashConv / 2** chart plots evaluation points against iterations. Cash figures use percent of the starting pot; tournament ICM figures use percent of total prizes. Evaluation intervals need not be equal. No points appear until an evaluation has been written. Reaching an iteration/time limit is not proof that the target was reached.

**Events** shows state changes, stop reasons, and checkpoints. **Artifacts** lists downloadable files; press a filename to save it through your browser. Files appear as the run produces them. Common files include `run.toml`, `run.json`, `progress.jsonl`, `events.jsonl`, `solution.sol`, `checkpoint.ckpt`, and `stdout.log`. See [Results and Output](Results-and-Output-en) for their meanings.

Press **Cancel** to request a stop. **Stopping (saving)** means the solver is finishing checkpoint/solution writes; wait rather than closing the terminal. **Resume** is offered for eligible stopped runs. **Results** opens a run when a solution is available. A canceled run may have a usable saved solution; a failed run may have none.

## Results

### Choose a run and navigate

Use the **Run** picker in the header. It includes finished heads-up postflop runs, including terminal runs that were canceled or failed; viewing requires a usable `solution.sol`.

The action-history cards show the starting board and the chosen line through the solved tree. Press an action (for example **check** or **bet 1**) to descend. Choose a different action in an earlier card to change the continuation. At a chance node, select an available card; **Choose another card** returns to that choice. A representative card can stand for a suit-isomorphic group. A **Terminal node (hand ended)** message means there is no further decision; select an earlier action to continue elsewhere.

### Grid and details

The 13×13 grid has pairs on the diagonal, suited classes above it, and offsuit classes below it. Unreachable classes are disabled. Values are aggregated by class using reach weights, not a simple average of every possible combo.

| View | Read it as |
|---|---|
| **Strategy** | The acting player's action mix. Cell height shows relative reach weight; colored widths show action probabilities. Fold is blue, check/call green, bet/raise shades of red. |
| **EV** | Acting player's EV by class, weighted by reach. Values are measured from the start of the spot. Positive values are green, negative red; stronger tint means larger absolute EV. |
| **Range** | Selected seat's reach weight. Switch between the seat tabs. The largest class at the node is shown as 100%. |

**Overview** shows action frequencies, weighted combo counts, and each player's EV and combos at the node. **Hands** shows combo-level strategy and EV for a selected class. Click a reachable class in the grid to select it and open **Hands**. Its combo count is a sum of reach weights and can be fractional.

**Export** downloads the current node's **strategy CSV**, even when **EV** or **Range** is selected. It is not a whole-tree export. It is disabled at chance/terminal nodes and at nodes without stored strategy.

For **Strategy is not stored for this node**, the run used `no-rivers`. The GUI does not re-solve that river. Use `solvers inspect --sol` as described in [CLI Reference](CLI-Reference-en), or make a new solve with **Saved streets: full**. In Windows PowerShell, invoke the binary as `.\solvers.exe` instead of `./solvers`.

## Guide and further help

**Guide** is the built-in English operating guide. Its contents buttons jump to **Setup: the table and the name**, **Start: building the line**, **Range**, **Tree: bet sizes**, **Tree viewer**, **Validation**, **TOML**, **Runs**, and **Results**. It explains the workflow without changing your input or starting a run.

- [User Guide](User-Guide-en): install and first use.
- [Input Reference](Input-Reference-en): ranges, lines, sizing, and solver settings.
- [Troubleshooting](Troubleshooting-en): startup, validation, memory, and result errors.
- [Release Notes](Release-Notes): release scope and changes.
