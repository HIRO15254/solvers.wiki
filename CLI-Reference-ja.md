[English](CLI-Reference-en) | 日本語

# CLI リファレンス — v0.1.0

配布物には heads-up postflop solver が含まれます。Preflop solver の操作、`evaluate`、`derive` はソース全機能ビルドが必要で、一部が help に表示されても配布物では利用できません。

展開した配布ディレクトリで実行します。例では `./solvers` と表記します。Windows PowerShell では `.\solvers.exe` に置き換えてください。パスは現在のディレクトリからの相対パスです。配布物にリポジトリの `examples/` は含まれません。

## 共通オプションと help

```sh
./solvers [--cache-dir DIR] COMMAND
./solvers --version
./solvers --help
./solvers help export
./solvers export --help
```

| オプション | 意味 |
|---|---|
| `--cache-dir DIR` | マシン固有のキャッシュ保存先。全サブコマンドで使用できます。未指定なら `SOLVERS_CACHE_DIR`、次に OS の利用者別キャッシュディレクトリを使います。このパスを入力ファイルには書きません。 |
| `-h`, `--help` | help を表示。各サブコマンドにも `--help` を指定できます。 |
| `-V`, `--version` | バージョンとビルドのハッシュを表示。配布ビルドの末尾の `P1 only` は heads-up postflop solver のみを含むという意味です。 |

`NO_COLOR` で ANSI 色を無効にできます。`help` にはサブコマンドの階層を渡せます。例: `./solvers help config new`。

## このページで使う例

付属の小さい River テンプレートを生成します。狭い 2 つのレンジ、開始 pot 4 BB、残り effective stack 8 BB の例です。品質目標ではなく、100 iteration の上限で停止します。

```sh
./solvers config new --out river.toml
```

生成される入力は次と同等です。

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

新しく solve するときは別の出力ディレクトリを指定します。以下ではこの入力と `runs/river` の出力を使います。

## `config new`

```text
solvers config new [--product PRODUCT] [--template TEMPLATE] [--out PATH]
```

| オプション | 既定 | 意味 |
|---|---|---|
| `--product PRODUCT` | `p1` | heads-up postflop 用には `p1` を使います。help に表示される他の製品値は配布物では拒否されます。 |
| `--template TEMPLATE` | `minimal` | `minimal`: 短い有効な入力。`full`: 展開した設定と選択肢の説明。 |
| `--out PATH` | 標準出力 | ファイルに保存。親ディレクトリは事前に作成してください。 |

例: `./solvers config new --out river.toml`。

## `validate`

```text
solvers validate CONFIG [--format human|json] [--show-effective]
    [--write-effective PATH] [--resources]
```

| オプション | 既定 | 意味 |
|---|---|---|
| `--format human|json` | `human` | 説明文または構造化 JSON。 |
| `--show-effective` | 無効 | 既定値を展開し、外部の tree source をインライン化した正規化済み設定も表示。 |
| `--write-effective PATH` | なし | 再読込できる実効 TOML を保存。 |
| `--resources` | 無効 | 木の件数、storage 見積り、メモリ上限の情報も表示。 |

```sh
./solvers validate river.toml --format json --resources --write-effective effective.toml
```

検証だけで solve はしません。メモリ見積りの上限超過はここでは表示され、solve 時に確保が拒否されます。[入力リファレンス](Input-Reference-ja)も参照してください。

## `tree`

```text
solvers tree CONFIG [--node NODE]... [--format human|json]
```

| オプション | 既定 | 意味 |
|---|---|---|
| `--node NODE` | `root` | 履歴または `/` 区切りの action label。複数回指定可能。`all` は全 action node。明示 selector なら chance、terminal も選べます。 |
| `--format human|json` | `human` | 説明文または JSON の行。 |

```sh
./solvers tree river.toml --node root --format json
```

solve や run 作成をせずに public tree を構築します。各行は履歴、kind、street、actor、pot、action、子履歴、子 kind を持ちます。返された子履歴を次の selector に使えます。不明な selector は root に戻さずエラーにします。

## `line`

```text
solvers line CONFIG [--moves COMMA-LIST] [--format human|json]
```

| オプション | 既定 | 意味 |
|---|---|---|
| `--moves COMMA-LIST` | 入力の `spot.line` | 行動順の明示 token 列で置換。例: `c,x,x,x,x,x`。空文字列なら卓の初期状態。 |
| `--format human|json` | `human` | 説明文または JSON。 |

```sh
./solvers line river.toml --format json
```

卓と line だけを再生し、range、board、tree、solver 設定は検証しません。次の手番と合法な入力を表示します。bet/raise 金額は追加額ではなく、その street の投入総額です。`complete` は postflop 開始状態を表し、入力全体が有効という意味ではありません。

## `solve`

```text
solvers solve CONFIG --out DIR [--threads N] [--memory SIZE] [--max-time DUR]
```

| オプション | 既定 | 意味 |
|---|---|---|
| `--out DIR` | 必須 | 新しい run ディレクトリ。既存の非空ディレクトリは通常拒否されます。 |
| `--threads N` | 入力の設定 | worker thread 数を上書き。 |
| `--memory SIZE` | 入力の設定 | メモリ予算を上書き。bytes 整数、`KiB`、`MiB`、`GiB`、`auto`（物理 RAM の 80%）。 |
| `--max-time DUR` | 入力の設定 | 累積計算時間の予算を上書き。例: `2s`、`15m`。 |

```sh
./solvers solve river.toml --out runs/river --threads 1 --memory 256MiB --max-time 2s
```

上書き値は `run.toml` に記録します。`solution.sol`、run のメタデータとログ、有効なら checkpoint を出力します。iteration/時間上限での exit 0 は品質目標達成を意味しません。[結果と出力](Results-and-Output-ja)も参照してください。

## `resume`

```text
solvers resume RUN [--out DIR] [--threads N] [--memory SIZE]
    [--max-time DUR] [--checkpoint-interval DUR]
```

`RUN` は run ディレクトリまたは自己完結した `.ckpt` checkpoint です。`solution.sol` ではありません。

| オプション | 既定 | 意味 |
|---|---|---|
| `--out DIR` | 元のディレクトリ | 元を更新せず、新しい空ディレクトリへ分岐。 |
| `--threads N` | 保存済み設定 | worker thread 数を上書き。 |
| `--memory SIZE` | 保存済み設定 | `solve` と同じ書式でメモリ予算を上書き。 |
| `--max-time DUR` | 保存済み設定 | 再開前の時間も含む累積予算。 |
| `--checkpoint-interval DUR` | 保存済み設定 | 定期 checkpoint 間隔。例: `1m`。 |
| `--max-sweeps N`, `--stop-target X`, `--evaluation-samples N`, `--evaluation-cadence N` | — | help に表示されますが heads-up postflop には適用できず、指定すると拒否されます。 |

```sh
./solvers resume runs/river --out runs/resumed --checkpoint-interval 1m
```

保存済みの iteration/品質上限まで続行します。この例は既に 100 iteration に達しているので、分岐先の出力を再生成するだけです。100 iteration を追加する操作ではありません。`solution.sol` と `run.json` を更新します。使用中の run への in-place 再開は exit 1 で拒否します。`--out` なら実行中の source を変更せず分岐できます。古い lock ファイルが残っているだけでは再開を妨げません。

最終 checkpoint の保存は `[run] final_checkpoint`（既定 `true`）に従い、CLI の上書きはありません。無効なら最後の定期 checkpoint から再開します。checkpoint がなければ `run.toml` から再 solve してください。

## `status`、`watch`、`runs ls`

```text
solvers status RUN [--format human|json]
solvers watch RUN [--from OFFSET] [--poll-secs SECS] [--format human|json]
solvers runs ls ROOT [--format human|json]
```

| コマンド / オプション | 既定 | 意味 |
|---|---|---|
| 共通: `--format human|json` | `human` | 説明文または JSON。`watch` の JSON は 1 event 1 行。 |
| `watch --from OFFSET` | `0` | `events.jsonl` の byte offset。続きから見る場合は `status` の `eventsOffset` を使用。 |
| `watch --poll-secs SECS` | `1` | poll 間隔。最小 0.05 秒。 |

```sh
./solvers status runs/river --format json
./solvers watch runs/river --from 0 --poll-secs 0.1 --format json
./solvers runs ls runs --format json
```

`status` は記録された状態と進捗を読みます。`watch` は run 停止まで event を追います。完了済み run なら既存 event を表示して終了します。`watch` を停止しても solve は止まりません。`runs ls` は `ROOT` 直下だけを一覧にします。再開可能という表示は成果物の互換性保証ではありません。

## `inspect` — 対話 explorer

```text
solvers inspect CONFIG [--iterations N] [--target-nash-conv X]
solvers inspect --sol PATH [--river-iterations N] [--river-target X]
```

| オプション | 既定 | 意味 |
|---|---|---|
| `--iterations N` | 入力の設定 | その場で解く場合の iteration 上限。 |
| `--target-nash-conv X` | 入力の設定 | その場で解く場合の NashConv 上限。utility 単位で、NashConv / 2 ではありません。 |
| `--sol PATH` | なし | solve せず保存済み `.sol` を開く。`CONFIG` とは排他。 |
| `--river-iterations N` | `500` | `.sol` 閲覧時、未保存 River を遅延再解決する iteration 予算。 |
| `--river-target X` | なし | その River 再解決の NashConv 上限。 |
| `--node NODE`, `--view VIEW`, `--actor SEAT`, `--samples N`, `--seed N`, `--br-traversals N` | `root`, `node`, なし, `4096`, `1`, `20000` | help に表示される成果物ビュー用オプションですが heads-up explorer の操作には使いません。以下の対話コマンドを使ってください。 |

help に表示される `--view` の選択肢は `node`、`summary`、`strategy`、`range`、`ev` です。

```sh
./solvers inspect --sol runs/river/solution.sol
./solvers inspect river.toml --iterations 25
```

プロンプトでは次を使います。

| コマンド | 意味 |
|---|---|
| `show` | 現在の手番、action、全体頻度。 |
| `go <action-or-index>` | 子へ移動。chance node では card を指定。index は 0 始まり。 |
| `up`, `root` | 親または root へ戻る。 |
| `grid <action-or-index>` | class 別 action 頻度の 13×13 grid。 |
| `range oop`, `range ip` | 開始 range の weight。 |
| `eq` | 現 board と到達 range による、IP に対する OOP class equity。 |
| `combos AA` | 指定 class の combo 別確率。 |
| `ev` | root summary の EV、exploitability、NashConv、iteration 数。 |
| `help` | 対話 help。 |
| `quit`, `exit` | explorer を終了。 |

対話例: `show`、`go check`、`grid 0`、`combos AA`、`up`、`range oop`、`eq`、`ev`、`quit`。

iso 併合の chance deal は代表 card に `*` が付きます。member card への remap は未対応です。未保存 River の戦略・値は再計算値で、元の保存時の値ではありません。

## `export`

```text
solvers export SOLUTION VIEW [--node NODE]... [--format json|csv] [--output PATH]
```

`SOLUTION` は `solution.sol` で、checkpoint ではありません。

| オプション | 既定 | 意味 |
|---|---|---|
| `--node NODE` | `root` | root、履歴、`/` 区切り label、または `all`（保存済み全 action node）。複数回指定すると 1 回の読込みで指定順に行を連結。 |
| `--format json|csv` | `json` | 出力形式。 |
| `--output PATH` | 標準出力 | ファイルに保存。 |

| `VIEW` | 内容 |
|---|---|
| `summary` | root summary とメタデータ。 |
| `tree` | node の構造、action、子履歴。 |
| `actions` | 集計した action 頻度。 |
| `strategy` | combo 別 action 確率。 |
| `ev` | combo 別の値。 |
| `range` | range の weight。 |

```sh
./solvers export runs/river/solution.sol summary
./solvers export runs/river/solution.sol tree --node root
./solvers export runs/river/solution.sol actions --node root --node x --format csv --output actions.csv
./solvers export runs/river/solution.sol strategy --output strategy.json
./solvers export runs/river/solution.sol ev --output ev.json
./solvers export runs/river/solution.sol range --output range.json
```

`tree` の子履歴を selector に使えます。この例では履歴 `x` と label `check` のどちらでも最初の check 後の子を選べます。後続 street なら `check/check/Th` のように配牌 card を path に含められます。card と path は自分の木に存在する必要があります。

`tree` は action、chance、terminal node を扱えます。`actions`、`strategy`、`ev` は action node 専用です。不正な selector は exit 2 です。未保存 River の戦略・値は export できませんが、inspect では対話的に再解決できます。照会は開始 range の正 weight support だけが対象です。列、単位、保存値の制約は[結果と出力](Results-and-Output-ja)を参照してください。

## `compare`

```text
solvers compare LEFT RIGHT [--cross-game]
```

| オプション | 既定 | 意味 |
|---|---|---|
| `--cross-game` | 無効 | board、pot、stack、combo リスト、サイズ付き action の一致条件を緩和。木と保存 node の形状は一致が必要。 |

```sh
./solvers compare runs/river/solution.sol runs/resumed/solution.sol
```

戦略差、hand 別 EV 差、両方の root summary を JSON で出力します。通常は木、保存 node 集合、board、pot、effective stack、席別 combo、action label の一致が必要です。range weight の違いは許容します。比較できない組合せはエラーです。`--cross-game` は形式の互換性チェックを無効にはしません。

## `report`

```text
solvers report CONFIG [--boards LIST] [--boards-file PATH] [--output PATH]
```

| オプション | 既定 | 意味 |
|---|---|---|
| `--boards LIST` | なし | 3、4、5 枚の board をカンマで区切る。 |
| `--boards-file PATH` | なし | 1 行 1 board。空行と `#` で始まる行は除外。 |
| `--output PATH` | 標準出力 | CSV 保存先。 |

```sh
./solvers report river.toml --boards "2c7d9hJsQs,2c7d9hJsQd" --output report.csv
```

board ごとに置き換えて solve し、root summary の CSV を 1 board 1 行で出力します。board 枚数は line の開始 street と一致する必要があります。入力の storage、thread、並列設定を使います。時間予算は board ごとに適用します。未使用 rule の警告は board 全体でまとめます。

## 終了コードと停止

| コード | 意味 |
|---|---|
| `0` | 成功。設定した予算での停止も含み、品質を保証しません。 |
| `1` | I/O などの失敗、使用中 run ディレクトリへの書込み・in-place 再開の拒否。 |
| `2` | CLI・入力・tree・line のエラー。`NLH001`〜`NLH005`、未対応の入力操作、不正な node selector を含む。 |
| `3` | 成果物・run データの破損、非互換、未対応。 |
| `75` | メモリや node 数などの資源上限。 |
| `130` | `solve` または `resume` の協調停止。 |

Ctrl-C を 1 回押すと計算境界での停止を要求します。Windows では Ctrl-Break も使えます。最終 checkpoint の保存は `final_checkpoint` に従います。2 回目は即時終了です。将来のバージョンで成果物が非互換になっても再 solve できるように `run.toml` を保管してください。

## 関連ページ

[ユーザーガイド](User-Guide-ja) · [GUI ガイド](GUI-Guide-ja) · [入力リファレンス](Input-Reference-ja) · [結果と出力](Results-and-Output-ja) · [サーバーと API](Server-and-API-ja) · [トラブルシューティング](Troubleshooting-ja) · [リリースノート](Release-Notes)
