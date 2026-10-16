English | [日本語](Input-Reference-ja)

# TOML input reference

For the v0.1.0 heads-up postflop solver. The Preflop solver and `derive` are not included in the downloads.

## 1. File rules and validation

Save a UTF-8 TOML file. All chip amounts use BB: the big blind is 1, and amounts must be multiples of **0.001 BB**. Strings, position names, action lines and boards are case-sensitive except where the range rules below say otherwise. Unknown keys and keys for a different solver are errors, not ignored settings.

```sh
./solvers config new --product p1 --template full --out config.toml
./solvers validate config.toml --show-effective
./solvers validate config.toml --write-effective effective.toml
```

`--product p1` is the command's literal selector for the heads-up postflop template. In Windows PowerShell use `.\solvers.exe` instead of `./solvers`.

The full template is a valid small river example, **not** a list of every optional setting. It explicitly sets some non-default values, including its stack, ante, river action cap and iteration budget. The defaults below were checked with `validate --show-effective` after omitting those settings. Optional values without defaults remain absent. A relative file path is relative to the input file's directory; environment variables, `~`, includes and inheritance are not expanded. Normalization embeds external tree source as `script`.

| Top-level key/table | Required/default | Meaning |
|---|---|---|
| `schema` | Required string: `"solvers.nlh/v1"` | Exact format identifier. |
| `[meta]` | Optional | Descriptive metadata. |
| `[table]` | Required | Original table, stacks and forced contributions. |
| `[economics]` | Cash without rake | Cash BB utility or tournament ICM utility. |
| `[spot]` | Required for a usable postflop input | Complete history through the preceding street, and board. |
| `[ranges]` | Both remaining positions required | Ranges at the starting spot. |
| `[tree]` | No bets/raises | Future action menus. |
| `[solver]` | Defaults below | Computation and stopping. |
| `[run]` | Defaults below | Resource and checkpoint settings. |
| `[output]` | Full solution | Saved streets. |

## 2. Metadata and table

All `[meta]` values are optional and do not affect computation. `name` and `description` are strings. `derived_from` is an optional inline table or `[meta.derived_from]` table with optional string keys `run_id`, `solution_hash`, `line`, `board`; it records provenance, not an instruction to load another run.

| `[table]` key | Type; default | Allowed values and meaning |
|---|---|---|
| `players` | Integer; required | 2–9 original seats. Exactly two must remain at the spot. |
| `stack_bb` | Number; required unless every seat has an override | Positive starting stack before forced payments; common fallback. |
| `sb_bb` | Number; `0.5` | `0 < value <= 1`. |
| `ante_bb` | Number; `0` | Nonnegative ante paid by everyone. |
| `bb_ante_bb` | Number; `0` | Nonnegative dead ante paid only by BB. Cannot be positive together with `ante_bb`. |
| `straddles_bb` | Number array; `[]` | Live straddle targets. At most `players - 2` entries; none heads-up. Each is at least twice the preceding live forced bet. |
| `[table.stacks_bb]` | Position-to-number map; absent | Positive per-seat overrides, e.g. `BTN = 80`. With no `stack_bb`, supply every seat. |

Forced payments are ante, BB ante, blinds, then straddles. A short stack can become all-in during forced payments. Straddlers must have chips left after posting. The first straddle belongs to the first preflop actor in the following table; subsequent straddles follow clockwise. Preflop action starts after the last straddler. The last straddle becomes the preflop minimum-bet/raise basis, but amounts still use the original BB unit. Postflop minimum bet remains 1 BB.

| Seats | Preflop order without straddles | Postflop order |
|---:|---|---|
| 2 | BTN (also SB), BB | BB, BTN |
| 3 | BTN, SB, BB | SB, BB, BTN |
| 4 | CO, BTN, SB, BB | SB, BB, CO, BTN |
| 5 | HJ, CO, BTN, SB, BB | SB, BB, HJ, CO, BTN |
| 6 | UTG, HJ, CO, BTN, SB, BB | SB, BB, UTG, HJ, CO, BTN |
| 7 | UTG, LJ, HJ, CO, BTN, SB, BB | SB, BB, UTG, LJ, HJ, CO, BTN |
| 8 | UTG, UTG1, LJ, HJ, CO, BTN, SB, BB | SB, BB, UTG, UTG1, LJ, HJ, CO, BTN |
| 9 | UTG, UTG1, UTG2, LJ, HJ, CO, BTN, SB, BB | SB, BB, UTG, UTG1, UTG2, LJ, HJ, CO, BTN |

## 3. Economics: cash, rake and tournament ICM

| `[economics]` key | Type; default | Allowed values and meaning |
|---|---|---|
| `kind` | String; `"cash"` | `"cash"` or `"tournament"`. |
| `payouts` | Number array; required for tournament | Finite, nonnegative, nonincreasing prizes in finishing order. Missing places receive zero. No more entries than remaining field size; the completed prize vector cannot be constant. |
| `outside_field_bb` | Number array; `[]` for tournament | Positive stacks of remaining players not seated at this table; 0.001 BB grid. |

Do not combine tournament economics with rake. Tournament utility uses the final stacks of everyone at the table, including folded players, plus the outside field. The total field is limited to 10,000. ICM is exact for up to 15 players; larger fields use deterministic numerical integration, not sampling. Players eliminated in the hand finish below survivors; among simultaneous eliminations, larger starting stacks finish higher and tied stacks split the relevant prizes. Cash EV is in BB and tournament EV is in prize units, relative to the starting spot; see [Results and output](Results-and-Output-en).

`[economics.rake]` is optional; absent means no rake.

| Rake key | Type; default | Allowed values and meaning |
|---|---|---|
| `rate` | Number; required when table exists | Finite 0–1 fraction of pot. |
| `cap_bb` | Number; absent (uncapped) | Nonnegative cap. |
| `when` | String; `"flop_dealt"` | Boolean expression described below. |
| `allocation` | String; `"main-first"` | `"main-first"` or `"proportional"`. |
| `rounding` | String; `"down"` | `"down"`, `"nearest"` (ties up), `"up"`. |
| `rounding_unit_bb` | Number; `0.001` | Positive multiple of 0.001 BB. |

After returning uncalled wagers, rake is rate × total pot, rounded to the configured unit, capped, and limited to the pot. The cap need not be a multiple of the rounding unit. Allocation takes rake from main pot first or in proportion to gross pots; it makes no difference for a single heads-up pot.

`when` supports parentheses, `!`, `&&`, `||` in that precedence order. Boolean facts: `flop_dealt`, `showdown`, `won_without_showdown`; constants: `true`, `false`. Count facts: `players_dealt`, `players_saw_flop`, followed by `<`, `<=`, `==`, `!=`, `>=` or `>` and a nonnegative decimal integer. No arithmetic or comparisons between variables. Example: `"flop_dealt && players_dealt >= 3"`. In this solver, `flop_dealt` is true, `players_dealt` is `table.players`, and `players_saw_flop` is 2. Showdown facts depend on the terminal outcome.

## 4. Starting spot: line and board

| `[spot]` key | Type; default | Meaning |
|---|---|---|
| `line` | String; `""` | History after forced payments. An empty history does not describe a supported postflop spot. |
| `board` | String; no default | Required: 3, 4 or 5 cards matching the next street after the completed history. |

```text
line   = street *( " / " street )
street = action *( ", " action )
action = POSITION " " MOVE
```

| Move | Meaning |
|---|---|
| `x` | Check when nothing is owed. |
| `c` | Call, including a short all-in call. |
| `b1.5` | Bet to a total street contribution of 1.5 BB; postflop only, before any wager. |
| `r7` | Raise to a total street contribution of 7 BB, including the preflop open. |
| `a` | All-in bet/raise; not an all-in call. |

Amounts are **raise-to**, not increments. Use shortest decimal notation: `2.5`, `3`, `12.25`, not `2.50`, `3.0`, `03` or `+3`. Use `a`, not a numeric bet/raise, when committing the actor's entire remaining stack. Names and moves must have the exact case and spacing shown.

**Never write folds.** Preflop players skipped before the named actor, or left owing action at the end of preflop, fold implicitly only if facing a positive call amount. A player allowed to check must act explicitly, e.g. `BTN c, BB x` heads-up. Postflop has no implicit folds. `f` is rejected.

Use ` / ` only between completed streets, never as a trailing separator. All postflop streets in the history must be complete: starting partway through a street is unsupported. The history must leave two players able to act. It is checked against poker rules, not the future `[tree]` sizes.

| Starting street | Example history | Board |
|---|---|---|
| Flop | `BTN r2.5, BB c` | `Ks 7h 2d` |
| Turn | `BTN r2.5, BB c / BB x, BTN x` | `Ks 7h 2d 3c` |
| River | `BTN r2.5, BB c / BB x, BTN x / BB x, BTN x` | `Ks 7h 2d 3c 9s` |

Cards use uppercase ranks `A K Q J T 9 8 7 6 5 4 3 2`, lowercase suits `s h d c`, and one space between cards. No duplicates. Flop is the first three cards, then turn, then river.

The pot and remaining stacks are derived from the original table and line, including folded players' dead money. The future tree uses the smaller remaining stack as the effective stack for both players; payouts and ICM retain actual stacks. `validate` reports pot, OOP/IP, effective stack and implicit folds.

## 5. Ranges

`[ranges]` is a position-to-string map. Supply exactly the two remaining positions, no folded seats. Ranges are at the starting spot, before removing board collisions, not automatically filtered from an earlier strategy.

| Syntax | Meaning |
|---|---|
| `AA` | Pair class: 6 combinations. |
| `AKs`, `AKo`, `AK` | Suited (4), offsuit (12), or both (16). |
| `22+`, `A2s+` | Pairs up to AA; fixed first rank with increasing kicker up to K. |
| `TT-77`, `ATs-A5s` | Inclusive pair or fixed-first-rank interval. |
| `T9s-54s`, `J9s-64s` | Inclusive interval preserving rank gap. |
| `AhKh` | One exact two-card combination. |
| `AA:0.5`, `A2s+:0.25` | Entry weight; finite 32-bit float from 0 to 1, default 1. |
| `random` | Entire string only: all 1,326 combinations at weight 1. Cannot be mixed with entries. |

Separate entries with commas. Surrounding whitespace and empty entries are ignored. Later entries overwrite earlier weights for overlapping combinations, e.g. `AA,AhAd:0` removes that exact combination. Class rank order may be reversed; range ranks and `s`/`o` accept either case. Pairs cannot have `s`/`o`. Interval ends must have the same suitedness; either endpoint order is accepted. Exact combinations cannot repeat a card, and their card order does not matter.

An empty/all-zero range is invalid. Board-colliding combinations are removed. There must be at least one pair of mutually non-overlapping combinations across both players. Folded players' card removal is not modeled.

## 6. Tree keys and betting sizes

| Key under `[tree]` | Type; default | Meaning |
|---|---|---|
| `script` | String; empty | Inline tree language below. |
| `source` | String; absent | External script path; mutually exclusive with `script`. Normalization embeds its contents. |
| `include_allin` | Boolean; `false` | Add structurally legal all-ins before script rules. Rules can remove them. |
| `allin_threshold` | Number; absent | Finite `0 < value <= 1`. Merge sizes at or above this fraction of maximum street target into all-in. Works even when `include_allin = false`. |
| `[tree.max_aggressive_actions]` | Integer map | `preflop = 4`, `flop = 3`, `turn = 3`, `river = 3`. Per-street count of bets plus raises; zero allowed. Postflop caps must fit unsigned 32-bit integers. |
| `[tree.params]` | Map; empty | Overrides declared script params. Values: string, integer, finite float, Boolean; each must resolve to one token. |
| `preflop_reraise_jam_above_stack` | Inline table; absent | Accepted but has **no effect** here; positive integer `numerator` and `denominator`. Preflop rules and a non-default preflop cap also have no effect; validation warns. |

There is no separate `sizes` TOML key. Write size lists in the script. With no script and `include_allin = false`, the tree checks down; facing wagers, the baseline menu is fold/call.

For size formulas let W be the actor's current street contribution, C the smaller of amount owed and remaining stack, P the current pot **plus C**, T = W + C, and M the actor's maximum street target in the effective-stack tree.

| Literal | Target street contribution |
|---|---|
| `50` | T + round(P × 0.50): 50% pot **after calling**. Bare percentages must be at least 1. |
| `2.5bb` | Exactly 2.5 BB, on the 0.001 BB grid. |
| `3x` | Three times the current largest street wager; multiplier must exceed 1. |
| `a` | M, the all-in target. |
| `min` | Minimum full bet/raise. |
| `60%stack` | round(M × 0.60). |
| `80%effective` | The corresponding fraction of the effective maximum target; same as `%stack` in this solver. |
| `e`, `3e` | Geometric target T + round(P × ((1 + 2(M−T)/P)^(1/n) − 1) / 2). `e` uses remaining streets including this one (flop 3, turn 2, river 1); `3e` uses n = 3. Explicit n is an integer 1–255. If P or M−T is zero, target is M. |

Numbers in size tokens are positive finite decimals, without signs/exponents; `%stack`/`%effective` may exceed 100. Round to 0.001 BB, ties up; lift undersized targets to the minimum full raise, cap at the effective all-in, apply `allin_threshold`, then deduplicate. Short all-ins are allowed. Targets not exceeding the current wager are discarded. Old spellings such as `allin`, `50%pot`, `20c` and `geometric(...)` are rejected. The aggressive-action cap and poker legality always win over the script.

## 7. Tree script language

```text
param cb = 33
# Board-sensitive size
param big = 75
define wet = flush_possible || straight_possible
flop when cbet {
  replace bet [cb]
  when wet { replace bet [cb, big] }
}
turn, river {
  if spr <= 2 { force bet [a] }
  else if unopened { replace bet [66] }
  else { remove raise }
}
```

This illustrates syntax, not a recommended complete strategy tree. A `force bet` at a node where only a raise is legal can leave an empty menu and fail validation.

Street names are `preflop`, `flop`, `turn`, `river`. List streets with commas; no `postflop` shorthand or repeated street within one list. Comments start with `#`. Blocks cannot be empty; the whole script can be empty. Use whitespace/newlines, not semicolons. Rules apply in source order, including later matching rules. `when` nests by AND; `if` / `else if` / `else` branches are exclusive. A street-level `when` is shorthand for a nested condition.

| Statement | Effect |
|---|---|
| `add ACTION [sizes]` | Add legal candidates of that action type. |
| `remove ACTION` | Remove all candidates of that type; no list allowed. |
| `replace ACTION [sizes]` | Remove that type, then add its legal candidates. |
| `force ACTION [sizes]` | Replace the entire menu with legal candidates of that type. |
| `checkdown` | Keep only check when nothing is owed, otherwise fold. No action/list. |

Actions are `fold`, `check`, `call`, `bet`, `raise`. Add/replace/force require brackets; `[]` is allowed. Sizes do not affect fold/check/call; `force call []` keeps a legal call only. Illegal candidate types contribute nothing; there is no automatic fallback from an empty final menu. `checkdown` applies only to the matching actor at that node, not to all subsequent decisions. Menus are sorted and deduplicated after each effect.

`param NAME = TOKEN` declares a single-token default; `[tree.params]` overrides declared names only. `define NAME = CONDITION` declares a condition alias, not an overridable param. Declarations are top-level, unique, and can reference only earlier declarations. No self/forward references, loops, functions or includes. Language keywords, action/street names, condition variables and `a`, `e`, `min`, `true`, `false` are reserved. Consecutive comments immediately before a param become its description in validation/GUI diagnostics.

### Conditions

Use `!`, `&&`, `||`, parentheses, comparisons `< <= == != >= >`, or `variable in [literal, ...]`. Precedence: parentheses, predicates, `!`, `&&`, `||`. The right side is a literal, not a variable/expression. Numbers may have signs/exponents but must be finite. Text literals can be bare tokens or quoted strings without escape syntax. Text supports only `==`, `!=`, `in`; Booleans support bare variables or `==`/`!=` with `true`/`false`, not `in`. `true`/`false` alone are not condition predicates; omit `when` for an unconditional rule.

| Variable | Type | Meaning at the acting node |
|---|---|---|
| `aggressions`, `raises` | Number | Bets + raises on this street, including short all-ins, excluding forced payments. |
| `unopened` | Boolean | No aggression this street. |
| `players` | Number | Non-folded players, including all-ins; 2 here. |
| `position` | Text | Actor's fixed seat name. |
| `in_position` | Boolean | Actor is last among remaining seats in postflop order. |
| `spr` | Number | Effective remaining stack / current pot; infinite if pot is zero. |
| `pot` | Number | Pot in BB, including dead money and current wagers. |
| `to_call` | Number | Largest street wager minus actor's wager, even if stack is insufficient. |
| `facing_pct` | Number | `to_call / pot * 100`, or zero if pot is zero. |
| `cbet` | Boolean | Unopened and actor was previous street's last aggressor. |
| `donk` | Boolean | Unopened and previous street's last aggressor exists and is someone else. |
| `limpers` | Number | Calls before the first preflop raise. |
| `flats` | Number | Calls after the last preflop raise; resets with another preflop raise. |
| `open_cold_calls` | Number | At one preflop aggression, first-voluntary-action calls by non-BB seats; excludes limp-recalls and BB defense. |
| `preflop_participant` | Boolean | Actor voluntarily called or bet/raised preflop; forced posts/checks/folds do not count. |
| `last_preflop_aggressor_position` | Text | Last preflop raiser's position, or empty string. |
| `squeeze`, `in_position_to_last_aggressor` | Boolean | Always false in the postflop tree. |
| `board_cards`, `board_suits`, `board_ranks` | Number | Board cards, distinct suits, distinct ranks. |
| `straight_ranks` | Number | Maximum distinct board ranks within any five-rank straight window; ace can be high or low. |
| `paired` | Boolean | Fewer distinct ranks than board cards. |
| `monotone`, `two_tone`, `rainbow` | Boolean | Distinct suits equal 1, 2, or board card count, respectively. |
| `flush_possible` | Boolean | At least three board cards of one suit. |
| `straight_possible` | Boolean | `straight_ranks >= 3`. |
| `high_card`, `low_card` | Text | Highest/lowest board rank (`A` through `2`); ace is high for both. |

`cbet`/`donk` are false if the previous street checked through. Starting-street values come from the line. Preflop counters and actor participation are derived from the line and retained. Board predicates read the board at each node, including future chance cards. Conditions do not inspect hole cards or arbitrary history. Unmatched rules are warnings, not errors; rules before the starting street do not apply.

## 8. Solver, discount schedules and stopping

| `[solver]` key | Type; default | Allowed values and meaning |
|---|---|---|
| `iso_merging` | Boolean; `true` | Exact turn/river suit-isomorphism merging. |
| `storage` | String; `"auto"` | `"auto"`, `"f32"`, `"i16"`, `"i16-f32avg"`. |
| `cfr_precision` | String; `"f32"` | `"f32"` or `"f64"` CFR arithmetic; evaluation, average strategy and saved EV remain f64. |

`auto` selects f32 if the memory estimate fits the resolved limit; otherwise i16 regrets with f32 average-strategy accumulation if that fits. It never chooses i16 for both arrays. If neither fits, solve fails with a resource error. Validation retains `auto`; a run's embedded config records the resolved choice. `f32` uses f32 regrets/accumulation; `i16` quantizes both and uses the least memory; `i16-f32avg` quantizes only regrets. Quantization can limit attainable accuracy.

Keys below belong directly in `[solver.algorithm]`, **not** nested schedule-named tables.

| Algorithm key | Type; default | Allowed values and meaning |
|---|---|---|
| `schedule` | String; `"dcfr"` | `"vanilla"`, `"cfr-plus"`, `"dcfr"`, `"linear-cfr"`, `"hs-dcfr"`. |
| `alpha`, `beta`, `gamma` | Finite numbers; `1.25`, `0.5`, `4` | DCFR only: positive-regret, negative-regret and average-weight discount parameters. Negative numbers are accepted. |
| `pow4_reset` | Boolean; storage-dependent | DCFR only. Default true for explicitly selected `storage = "i16"`, false for auto/f32/i16-f32avg. Reset average strategy at iterations 4, 16, 64, …; explicit value wins. |
| `gamma0` | Finite number; `30` | hs-dcfr only. Initial average-weight discount parameter; negative values accepted. |

Vanilla has no discount; CFR+ clips negative regrets; linear CFR uses iteration-proportional averaging. They accept only `schedule`. Parameters for another schedule are rejected. There is no `[solver.discount]` table for this solver.

| `[solver.stop]` key | Type; default | Allowed values and meaning |
|---|---|---|
| `target` | String; absent | Cash: e.g. `"0.3%pot"` or `"0.05bb"`. Tournament: e.g. `"0.01%prizes"`. Positive finite decimal without signs/exponents. |
| `max_iterations` | Positive integer; `1000000` | Iteration budget, not a convergence guarantee. |
| `check_every` | String/integer; `"auto"` | `"auto"` or positive integer evaluation interval. |

The target compares **NashConv / 2 <= target**. `%pot` uses the starting pot; `%prizes` uses total prizes. Mismatched economics/units are rejected. Without a target, validation warns and computation runs to an iteration/time limit. Auto evaluates first at iteration 25 (or budget end), then adapts between 3 and 50 iterations from evaluation history when a target exists. Without a target it evaluates every 25 iterations. A numeric interval stays fixed. General-sum rake/ICM games use the same stopping quantity without a zero-sum convergence guarantee.

| `[solver.parallel]` key | Type; default | Meaning |
|---|---|---|
| `chance_depth` | Nonnegative unsigned 32-bit integer; `2` | Chance-branch parallelization depth. |
| `min_children` | Positive platform-sized integer; `12` | Minimum children for parallel execution. |

TOML integers are limited to signed 64-bit values; positive solver iteration/interval fields must also fit their unsigned runtime type.

## 9. Run and output

| `[run]` key | Type; default | Allowed values and meaning |
|---|---|---|
| `threads` | String/integer; `"auto"` | Auto uses logical CPU count; or a positive integer. |
| `memory` | String/integer; `"auto"` | Auto uses 80% of physical RAM; or positive integer bytes, or integer + `KiB`/`MiB`/`GiB`, e.g. `"4GiB"`. Binary units. |
| `max_time` | String; absent | Positive finite decimal + lowercase `s`/`m`/`h`, e.g. `"0.5s"`, `"30m"`. Cumulative solve time, excluding validation/cache construction. |
| `checkpoint_interval` | String; `"15m"` | Positive duration using the same syntax; wall-clock save interval. |
| `final_checkpoint` | Boolean; `true` | Save resumable state at every normal stop reason, including target, iteration/time limit and cancellation. |

Duration strings cannot contain signs, exponents or spaces. Memory strings cannot contain spaces, fractions or `GB`. Memory is an accounting limit for solver storage and save/compression workspace, **not a process RSS limit**; tree, rank tables, construction temporaries and thread scratch need extra memory. CLI resource overrides are covered in [CLI reference](CLI-Reference-en).

`final_checkpoint = false` skips the final checkpoint but still writes the solution and preserves periodic checkpoint behavior. Resume then starts from the last periodic checkpoint, if any; without one, solve again. Time limits and checkpoint/cancellation requests are handled at computation boundaries, not as hard I/O deadlines. Auto evaluation uses sub-batches of at most 25 iterations for these checks.

| `[output]` key | Type; default | Allowed values and meaning |
|---|---|---|
| `solution_streets` | String; `"full"` | `"full"` or `"no-rivers"`; the latter omits river nodes from the saved solution, not from computation. |

For a river-start solve, saving is forced to `full` so the solution is not empty. `validate --show-effective` still preserves an explicitly requested `"no-rivers"` value.

## 10. Settings rejected by the downloads

These keys are not available in the downloads (rejected); do not add them to a heads-up postflop input.

| Table | Unavailable keys |
|---|---|
| `[solver]` | `kind`, `seed`, `opponent_exploration`, `batch_sweeps` |
| `[solver.abstraction]` / `[solver.abstraction.buckets]` | `kind`; `flop`, `turn`, `river` |
| `[solver.discount]` | `kind`, `every_sweeps`, `until_sweeps` |
| `[solver.pruning]` | `kind` |
| `[solver.stop]` | `max_sweeps`, `check_every_sweeps`, `confirmations`, `evaluation_samples`, `deviator_traversals` |
| `[output]` | `probability_encoding` |

## 11. Complete examples

Each example below was checked with the release-equivalent v0.1.0 binary using `validate --show-effective`. Save a block as `config.toml` and validate it with the command in section 1. The narrow ranges and small iteration/time budgets are instructional, not accuracy recommendations. All three derive a starting pot of 5.5 BB, BB out of position, BTN in position, and effective stack 97.5 BB; other seats fold implicitly. The source repository's `examples/` directory is not bundled in downloads.

### River

The flop and turn checked through. A bare `50` is a half-pot bet; `a` is an effective-stack all-in raise.

```toml
schema = "solvers.nlh/v1"

[table]
players = 6
stack_bb = 100

[spot]
line = "BTN r2.5, BB c / BB x, BTN x / BB x, BTN x"
board = "Ks 7h 2d 3c 9s"

[ranges]
BTN = "AA,KK,AKs:0.5"
BB = "QQ,JJ,AQs:0.5"

# Percent-of-pot bet; raises use the effective all-in.
[tree]
script = '''river { replace bet [50] replace raise [a] }'''

[tree.max_aggressive_actions]
flop = 2
turn = 2
river = 2

[solver.stop]
target = "0.3%pot"
max_iterations = 100

[run]
threads = 1
max_time = "10s"
```

### Turn

Only the flop checked through. The same menu applies on turn and river, including future river cards.

```toml
schema = "solvers.nlh/v1"

[table]
players = 6
stack_bb = 100

[spot]
line = "BTN r2.5, BB c / BB x, BTN x"
board = "Ks 7h 2d 3c"

[ranges]
BTN = "AA,KK,AKs:0.5"
BB = "QQ,JJ,AQs:0.5"

# Percent-of-pot bet; raises use the effective all-in.
[tree]
script = '''turn, river { replace bet [50] replace raise [a] }'''

[tree.max_aggressive_actions]
flop = 2
turn = 2
river = 2

[solver.stop]
target = "0.3%pot"
max_iterations = 100

[run]
threads = 1
max_time = "10s"
```

### Flop single-raised pot

BTN opened to 2.5 BB and BB called. The script defines all three future streets. Weighted suited hands demonstrate range weights, not a recommended preflop strategy.

```toml
schema = "solvers.nlh/v1"

[table]
players = 6
stack_bb = 100

[spot]
line = "BTN r2.5, BB c"
board = "Ks 7h 2d"

[ranges]
BTN = "AA,KK,AKs:0.5"
BB = "QQ,JJ,AQs:0.5"

# Percent-of-pot bet; raises use the effective all-in.
[tree]
script = '''flop, turn, river { replace bet [50] replace raise [a] }'''

[tree.max_aggressive_actions]
flop = 2
turn = 2
river = 2

[solver.stop]
target = "0.3%pot"
max_iterations = 100

[run]
threads = 1
max_time = "10s"
```

## 12. Diagnostics and related pages

Input errors exit with code 2. `NLH001`: missing/unknown schema; `NLH002`: TOML syntax/type/unknown or inapplicable key; `NLH003`: invalid value, range, card or script; `NLH004`: invalid line, illegal action or street/board mismatch; `NLH005`: unsupported spot. Actual resource limits are separate errors (exit 75). Validation does not certify that a solve will fit memory or meet an accuracy target.

[User guide](User-Guide-en) · [GUI guide](GUI-Guide-en) · [CLI reference](CLI-Reference-en) · [Results and output](Results-and-Output-en) · [Server and API](Server-and-API-en) · [Troubleshooting](Troubleshooting-en) · [Release notes](Release-Notes)
