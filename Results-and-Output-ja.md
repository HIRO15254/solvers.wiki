[English](Results-and-Output-en) | 日本語

# 結果と出力

配布版v0.1.0のheads-up postflop solverの結果を説明します。Preflop solverと`derive`はダウンロード版に含まれません。

## 1. 結果を開く

solveはrun directoryへ結果を保存します。まずsummaryを読み、次に木と各nodeの戦略を確認します。

```sh
./solvers export runs/first/solution.sol summary
./solvers export runs/first/solution.sol tree
./solvers export runs/first/solution.sol actions
./solvers export runs/first/solution.sol strategy --format csv --output strategy.csv
./solvers export runs/first/solution.sol ev --format json --output ev.json
```

Windows PowerShellでは`./solvers`の代わりに`.\solvers.exe`を使います。pathは現在のdirectoryからの相対指定です。runの作成は[ユーザーガイド](User-Guide-ja)、画面での閲覧は[GUIガイド](GUI-Guide-ja)を参照してください。

小さい入力例は[river_small.toml](https://github.com/HIRO15254/solvers/blob/main/examples/hu-postflop/river_small.toml)と[turn_small.toml](https://github.com/HIRO15254/solvers/blob/main/examples/hu-postflop/turn_small.toml)です。repositoryの`examples/`は配布archiveに含まれません。fileを保存して検証し、新しいdirectoryへsolveします。

```sh
./solvers validate river_small.toml
./solvers solve river_small.toml --out runs/river
./solvers export runs/river/solution.sol summary
```

これらの例は16 iterationで停止します。書式確認用であり、精度を得るための推奨反復数ではありません。

## 2. run directoryのfile

| File | 用途 |
|---|---|
| `run.toml` | 既定値の展開・tree scriptのinline化を行った実効入力。再計算用に保管します。 |
| `manifest.json` | runのidentity、state、process ID、時刻、完了・失敗情報。状態変更時にatomic置換します。 |
| `progress.jsonl` | 評価境界ごとの数値進捗。1行1 JSONです。 |
| `events.jsonl` | 状態変更、notice、checkpoint、停止理由、失敗の追記専用記録。 |
| `run.json` | solve/resume区間終了のsummary。反復数と計算時間は累積値です。 |
| `solution.sol` | 閲覧・export用の平均戦略と値。計算再開用stateではありません。 |
| `checkpoint.ckpt` | `resume`用のsolver state。定期保存と、既定では終了時の保存を行います。 |
| `stdout.log` | serverが起動した子processのstdout/stderr。CLIから直接solveした場合は作られないことがあります。 |
| `run.lock` | process終了まで保持する排他OS lock用file。結果artifactではありません。 |

`run.lock`が残っていても実行中とは限りません。process終了・crash時にOSがlockを解放します。実行中の書込みを回避するために削除しないでください。

`[run] final_checkpoint = false`は停止理由によらず終了時checkpointを省きます。定期checkpointとsolutionの保存は止めません。再開できるのは最後に保存したcheckpointからです。checkpointが無ければ`run.toml`から再solveします。

### manifestとrun状態

manifestのkeyには`schemaVersion`、`runId`、`state`、`gameKind`、`configSchema`、`configHash`、`cliVersion`、`command`、`pid`、`createdUnixMs`、`startedUnixMs`、`finishedUnixMs`、`failure`、`completion`があります。任意の値はnullになることがあります。`cliVersion`はversion番号だけです。入力identityは`configSchema: "solvers.nlh/v1"`で、このsolverは`gameKind: "hu-postflop"`を記録します。

| State | 意味 |
|---|---|
| `queued` | serverが受理し、実行待ち。 |
| `running` | manifest上で計算中。 |
| `completed` | 正常終了。時間・反復予算到達も含み、精度の認定ではありません。 |
| `canceled` | 協調停止。再開前にcheckpointの有無を確認します。 |
| `failed` | 失敗。`failure`、events、server jobなら`stdout.log`を確認します。 |
| `interrupted` | 実行hostのreaderが、runningのmanifestに対応する所有processの消失を検出した状態。通常の完了ではなく導出状態です。 |

manifestの`completion`は数値上の停止理由ではありません。検証したriver runでは`completion: "completed"`でしたが、eventの停止理由は`reason: "max-iterations"`でした。

| stop eventの`reason` | 意味 |
|---|---|
| `target-reached` | 評価した停止指標が設定目標を満たした。 |
| `max-iterations` | 反復予算に到達した。 |
| `time-limit` | 時間予算に到達した。 |
| `cancelled` | 協調停止。stateの`canceled`とは綴りが異なります。 |

### progress、events、最終summary

`progress.jsonl`のkeyは次のとおりです。

| Key | 意味 |
|---|---|
| `iteration` | 累積完了iteration数。 |
| `elapsed_secs` | 累積計算秒数。 |
| `expl_p0`, `expl_p1` | OOP / IPが単独でbest responseへ変えた場合の利得。utility単位です。 |
| `nash_conv` | 両者の利得の和。 |

`check_every = "auto"`でtargetがある場合、評価間隔は適応的に変わります。等間隔と仮定しないでください。target無しのautoは25 iteration間隔、正の整数は固定間隔です。resume後は同じiterationの行が重複することがあり、評価履歴にはそのiterationの最後の行を使います。

eventsには`seq`（0から単調増加）、`unixMs`、`level`、`kind`と、種類別のfieldがあります。state eventの`state`、stop eventの`reason`、noticeの`message`、checkpoint eventの`sweeps`などです。このsolverの`sweeps`はiteration数です。resumeは既存streamへ追記します。readerは末尾の未完成JSONL行を完成まで無視します。

`run.json`のkeyは`kind`、`gameKind`、`configSchema`、`configHash`、`utilityUnit`、`iterations`、`wallSecs`、`evP0`、`evP1`、`explP0`、`explP1`、`nashConv`です。末尾の`0`はOOP、`1`はIPを表します。`utilityUnit`はcashで`BB`、ICMで`prizes`です。`configHash`は実効config全文を識別します。`wallSecs`は木の準備を除き、最終artifact出力前に測った累積計算時間です。process全体の経過時間とは異なります。checkpointの時間も最終summaryと異なる場合があります。

## 3. 精度と停止目標

solverは指定された有限betting tree上で平均戦略に対するbest responseを評価します。

- summaryの`expl_oop` / `expl_ip`、run summaryの`explP0` / `explP1`、progressの`expl_p0` / `expl_p1`は、各席が単独で戦略を変えた場合の利得です。
- `NashConv = OOPの利得 + IPの利得`です。
- 通常のheads-up exploitabilityは`NashConv / 2`です。
- `[solver.stop] target`は評価境界で`NashConv / 2 <= target`なら停止します。targetの既定値はありません。

cashの利得とEVはbig blind単位、ICMでは賞金単位です。targetの`%pot`は**開始pot**の百分率、`bb`はbig blind額、`%prizes`は賞金総額の百分率です。例えば開始potが5 bbなら`target = "0.1%pot"`は`NashConv / 2 <= 0.005 bb`を意味し、`NashConv <= 0.005 bb`ではありません。

検証したriver例は`nash_conv = 0.005069732666015625`でした。半分は約`0.002535 bb`で、開始pot 5 bbの約`0.0507%`です。ただし入力にtargetが無いため、停止理由は`max-iterations`でした。

rakeやICMなど一般和の設定では、平均値だけでなく各席の逸脱利得も確認してください。小さいNashConvは評価したprofileの性質であり、一般和で零和CFRの収束保証が付くわけではありません。精度は指定したrangeと木に対するもので、木から除いたbet sizeには保証しません。時間・反復上限への到達だけでは目標達成を判断できません。

## 4. 戦略・EV・range・equity

| 量 | 読み方 |
|---|---|
| 戦略確率 | nodeにおける特定2枚comboの各action確率。保存した平均戦略です。`0..1`で、百分率にするには100倍します。 |
| Action frequency | そのnodeのcombo weightで加重したaction確率。hand classの単純平均ではありません。 |
| Combo | `ThTd`などの特定の2枚。`TT` class全体ではありません。 |
| Range weight | comboの相対的な重み。百分率ではなく、合計1とも限りません。`range`は開始weight、node別viewは到達weightです。 |
| EV | 元のspot開始基準での期待utility。後続のwagerは費用に含みます。equityや単純な現在pot×勝率とは異なります。 |
| Equity | tieの取り分を含むshowdownの取り分（`0..1`）。reportの`oop_equity`はOOPのroot rangeで加重した値で、EVではありません。 |

pot・stack・action額はbbです。cash EVは開始potをdead moneyとして扱います。rake無しでは`EV(OOP) + EV(IP) = 開始pot`、rake有りでは開始potから期待rakeを引いた値です。両者のEVは互いの負値とは限りません。後続nodeでも、到達potや以前の投入額をEVへ足し戻さないでください。

ICM EVは終端ICM equityの期待値から開始potを除いた基準ICM equityを引いた値で、賞金単位です。その和をbb単位のpotと比較しないでください。

開始rangeで正weightのsupportだけをexportします。開始weight 0のcomboには保存slotがありません。後続nodeではboardで使えないcomboや到達しないcomboが消えたり、到達weight 0になったりします。weight 0の行はそのhandをplayする指示ではありません。support外の照会は空またはerrorとなり、意味のあるEV 0ではありません。

## 5. node名とselector

入力の`spot.line`とexportの`history`は文法が異なります。export履歴はplayer名・street区切り無しでtokenを連結します。rootの履歴は空文字列`""`で、`--node root`で選択します。

| 履歴token | 意味 |
|---|---|
| `x` | Check。 |
| `f` | Fold。 |
| `c` | Call。 |
| `rN` | Bet/raise。Nはactorのspot開始後の累計拠出（bb）で、street内のraise-to額ではありません。 |
| `[Th]` | そのcardを配るchance branch。 |
| `[dealN]` | 実cardを記録しないall-in runout。Nは同じ親の0始まりの子位置です。 |

額は0.001 bb gridの最短小数表記です。履歴例は`xr5c[Th]xx`です。`check/check/Th`のようなslash区切りのlabel pathも使えます。isomorphismで統合したchance labelは代表cardに`*`が付き、履歴は代表cardを使います。pathを推測せず、`tree.children`を次の`--node`へコピーしてください。

```sh
./solvers export runs/river/solution.sol actions --node root --node x --format csv
./solvers export runs/turn/solution.sol tree --node xx
./solvers export runs/turn/solution.sol strategy --node "xx[Th]"
```

turnのcommandは`turn_small.toml`を`runs/turn`へsolveした場合です。この例の`xx`はriver配牌のchance nodeですが、river例の`xx`はterminalです。`tree`はaction・chance・terminalを受け付けます。`actions`・`strategy`・`ev`にはaction nodeが必要です。未知selectorや非actionへの戦略・値照会はexit 2です。`--node all`は**保存済みaction node**で、全種類のnodeではありません。`--node`を繰り返すと指定順に結果を連結します。`summary`と`range`はselectorを使いません。

## 6. exportのfield・列一覧

既定は`--format json`です。`summary`は1 object、他のviewは行objectの配列を返します。CSVの列は以下のとおりです。配列のCSV cellは要素を`|`で結合し、JSONでは配列のままです。treeのnullは空cellになります。CSVの数値はJSONより丸められる場合があります。

### `summary`

CSV列順: `board,pot,effective_stack,min_bet,iterations,ev_oop,ev_ip,expl_oop,expl_ip,nash_conv,storage,wall_secs,streets_stored,nodes,stored_nodes`。

| Field | 意味 |
|---|---|
| `board` | 開始boardのcard。 |
| `pot`, `effective_stack`, `min_bet` | 開始pot、残り実効stack、最小bet。bb単位です。 |
| `iterations`, `wall_secs` | 累積iteration数・計算秒数。 |
| `ev_oop`, `ev_ip` | utility単位のroot EV。 |
| `expl_oop`, `expl_ip`, `nash_conv` | rootのbest-response利得とその和。半分にしたexploitabilityではありません。 |
| `storage` | 実際に使った計算storage。 |
| `streets_stored` | `full`または`no-rivers`。 |
| `nodes`, `stored_nodes` | 木の全node数と保存済みaction node数。 |

### `tree`

CSV列順: `history,kind,street,actor,pot,stored,actions,children,child_kinds`。

`kind`は`action`・`chance`・`terminal`です。`street`は順に行動street・配牌するstreet・終了streetを表します。`actor`（`oop`/`ip`）と`pot`（bb）はactionだけにあり、他はnullです。`stored`は戦略・値blockの保存有無で、chance・terminalではfalseです。`actions`・`children`・`child_kinds`は同じ配列位置で対応します。chanceのactionは配牌label、terminalの配列は空です。

### `actions`

CSV列順: `history,street,actor,action,frequency`。

1 actionにつき1行です。`action`は`check`・`bet 1`などの表示label、`frequency`はnodeの到達weightで加重した確率（`0..1`）です。

### `strategy`

CSV列順: `history,actor,combo,weight,probabilities`。

行動する席の1 comboにつき1行です。`weight`はnode到達weightです。`probabilities`はそのnodeの`tree.actions`（または`actions`の行）と同じ順の配列です。この配列内にはaction labelを繰り返しません。

### `ev`

CSV列順: `history,seat,combo,weight,ev`。

席・comboごとに1行で、`oop`・`ip`の両方を含みます。`weight`はnode到達weight、`ev`は平均戦略での保存済みcombo utilityです。best-response利得ではありません。

### `range`

CSV列順: `seat,combo,weight`。

両席の開始combo weightです。`--node`における条件付きrangeではありません。

## 7. 2つのsolutionを比較する

```sh
./solvers compare runs/left/solution.sol runs/right/solution.sol
```

JSONを出力します。通常はboard・pot・effective stack・席別combo一覧・size付きaction labelが一致し、木の形状と保存node・block形状も一致する必要があります。rangeのweightだけの差は許されます。`--cross-game`はspot・combo・actionのidentity条件を外しますが、構造上の互換性は必要です。対応付けに意味がある場合だけ使ってください。

| JSON field | 意味 |
|---|---|
| `nodes` | 比較した保存済みaction node数。 |
| `mean_strategy_l1` | action確率差の絶対値の和をcombo平均し、さらにnode平均した値。到達weightでは加重しません。 |
| `max_strategy_l1`, `max_strategy_node` | 上記node距離の最大値と履歴。L1は同じplayで0、action分布が交わらなければ最大2です。 |
| `mean_max_ev_delta` | 両席のcombo EV絶対差のnode内最大値を、node間で平均した値。 |
| `max_ev_delta`, `max_ev_node` | combo EV絶対差の最大値とnode履歴。 |
| `ev_oop`, `ev_ip`, `nash_conv` | root指標の2要素配列`[left, right]`。 |

EV差はcashでbb、ICMで賞金単位です。保存済みの量子化された値を比較します。最大差のnode履歴が空ならrootの場合があり、完全一致時も正の差が無い既定値として空になります。river solutionを自身と比較した結果、保存済み6 nodeの戦略差・EV差は0でした。

## 8. 複数boardのreport

`report`は既存solutionを読むのではなく、新たにsolveします。入力boardを置換し、lineを再生してboardごとのrootを集計します。board枚数はlineの開始streetに合わせます。時間上限はboardごとに適用します。

```sh
./solvers report river_small.toml --boards "Ks7h2d3c9s,Ks7h2d3c8s" --output boards.csv
```

先頭7列は`board,iterations,wall_s,nash_conv,ev_oop,ev_ip,oop_equity`です。単位は前述のとおりで、`wall_s`は秒、`oop_equity`は`0..1`です。後続の`freq_*`は、入力board順で最初に現れた順のroot action labelの和集合です。検証例では`freq_check,freq_bet_1`が続きます。frequencyは`0..1`です。空cellはそのboardにactionが無いことを表し、actionが存在して頻度0の`0`とは異なります。

reportは新たに計算したprofileを評価します。exportは量子化した保存profileを読むため、action頻度やhand EVの全桁が一致するとは限りません。

## 9. 精度・保存street・互換性

計算storageとsolution fileの量子化は別です。

| `[solver] storage` | 影響 |
|---|---|
| `auto` | 既定。memory上限に収まれば`f32`、次に`i16-f32avg`を選びます。`i16`は選ばず、両方収まらなければ失敗します。実効configには具体値を記録します。 |
| `f32` | regret・戦略累積ともf32。整数storage量子化はありません。 |
| `i16` | 両方をscale付きi16で保持します。storageは最小ですが、木によっては量子化で0.1% pot前後またはそれ以上に精度が頭打ちになります。 |
| `i16-f32avg` | regretはscale付きi16、戦略累積はf32。戦略累積の量子化は避けますが、regretの量子化は残り、任意の木での精度は保証しません。 |

`cfr_precision = "f32"`（既定）または`"f64"`はCFRの演算精度で、storageとは別です。評価・平均戦略の正規化・EV計算はf64です。浮動小数点誤差は残ります。

storageにかかわらず`.sol`の戦略はu16、値はblock scale付きi16へ詰めます。値の分解能はおよそblockのピーク値÷32767です。そのためsummary EVとhand EV集計に小さい差が出ることがあります。fileの量子化と計算の収束は区別してください。

`[output] solution_streets = "full"`（既定）は全action nodeの戦略・値を保存します。`"no-rivers"`はriverの戦略・値blockを省きます。保存範囲を減らす設定であり、計算する木からriverを除く設定ではありません。river開始なら`full`へ強制します。未保存戦略・値のexportは失敗しますが、`tree`ではそのnodeを辿れます。対話式`inspect`で未保存riverを再solveした結果は新しい計算であり、元の保存値ではありません。

v0.1.0のreaderはsolution形式version 4とcheckpoint version 5を受理します。以前のsolution version 1–3とcheckpoint version 1–4は変換せず拒否します。0.xではminor releaseでartifact形式が変わることがあります。入力の互換性単位は`solvers.nlh/v1`であり、artifact versionとは別です。solution・checkpointや埋込みconfigが拒否されたら、現在有効な入力から再solveしてください。`run.toml`を保管し、拡張子変更やbinary artifact編集で拒否を回避しないでください。

[入力リファレンス](Input-Reference-ja)、[CLIリファレンス](CLI-Reference-ja)、[ServerとAPI](Server-and-API-ja)、[トラブルシューティング](Troubleshooting-ja)、[リリースノート](Release-Notes)も参照してください。
