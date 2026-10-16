[English](GUI-Guide-en) | 日本語

# Web GUI ガイド

v0.1.0 の配布版向けのガイドです。GUI の表示は英語です。ブラウザーで操作し、計算はローカルの `solversd` と `solvers` が行います。配布版は heads-up postflop solver のみで、Preflop solver と `derive` は含まれません。

## 起動と接続

1. 配布アーカイブ全体を書き込み可能なフォルダーへ展開します。実行ファイル、`ui/`、起動スクリプトの配置を変えないでください。
2. Windows は `start-gui.cmd` をダブルクリックします。macOS/Linux は展開先で `sh start-gui.sh` を実行します。OS ごとの手順は[利用ガイド](User-Guide-ja)を参照してください。
3. 起動したターミナルを開いたままにします。既定のブラウザーが開き、run は展開先の `runs/` に保存されます。
4. ブラウザーが開かなければ、ターミナルの `gui:` の後に表示される URL を、`#token=...` を含めてすべてコピーし、ブラウザーで開きます。

token は run へのアクセスを許可する秘密情報です。URL、token、token を含むログを共有しないでください。ブラウザーは接続先の origin ごとに token を保存します。安全なリモート接続を設定していない場合は、既定のローカル専用アドレスを使ってください。[サーバーと API](Server-and-API-ja)も参照してください。

サイドバー下部には接続先と **Connected**（接続済み）、**Unauthorized**（認証できない）、**Disconnected**（未接続）が表示されます。この部分（**Connection settings**）を押すと **Connect to daemon** が開きます。`solversd` が表示した token を **Token** に入力し、**Save** を押します。**Cancel** は保存せずに閉じます。この画面で変更するのは token であり、接続先アドレスではありません。再起動で token が変わったら、新しい `gui:` URL を開くか、ここで更新します。**Protocol mismatch** が出る場合は GUI と daemon の版が異なります。同じリリースのファイルを使ってください。

サイドバーには **Setup**、**Runs**、**Results**、**Guide** があります。ブラウザーを閉じても daemon は停止しません。GUI の利用を終えてから起動ターミナルを閉じてください。保存済み run はディスクに残ります。

## Setup

1 つの入力文書を編集します。タブは **Table**、**Start**、**Range**、**Tree**、**Solver** の 5 つです。直接切り替えるほか、**Next: Start**、**Next: Range**、**Next: Tree**、**Next: Solver** で順に進めます。卓の図、**Validation**、ツリーのプレビューは右側に表示されます。狭い画面では編集欄の下に並びます。

### 名前と卓のプレビュー

卓の上の名前は、局面名、run 名、保存する TOML の名前を兼ねます。空欄なら placeholder の自動名を使います。run ID とファイル名では、空白などファイル名に適さない文字を `_` に置換し、重複する run 名には接尾辞を付けます。

卓のプレビューは line を再生した状態です。board、button、fold した席、stack、pot、effective stack、SPR、残る 2 人の **OOP**（先に行動）と **IP**（後に行動）を表示します。元の卓は 3 人以上でも構いませんが、solve の開始地点は postflop の street 冒頭で、残るプレイヤーは必ず 2 人です。

### Table

| 項目 | 設定内容 |
|---|---|
| **Players** | 元の卓の人数。 |
| **Same for all** | 共通の **Stack (BB)**、0.5 BB の SB、**Ante** の **None**・**Everyone**・**BB ante**。 |
| **Per seat** | stack、blind、ante を preflop の行動順にカンマ区切りで入力。不均等 stack、異なる SB、straddle に使います。 |
| **Kind: cash** | **Rake rate**、**Rake cap (BB)**、任意の **Rake condition**。率は小数で、5% なら `0.05` です。 |
| **Kind: tournament** | 賞金と field の設定。賞金ダイアログでは preset と行ごとの編集を使えます。 |

**Same for all** に戻すと、不均等 stack や特殊な blind を共通設定に置き換えます。**cash** / **tournament** を変えると他方の key を外し、同じ画面内で戻すとその値を復元します。単位や制約は[入力リファレンス](Input-Reference-ja)を参照してください。

### Start

卓の 2 席を選び、残るプレイヤーを指定します。**Pick a history** から single-raised pot や 3-bet pot などの経緯を選び、開始 street とそれ以前の postflop の進行を指定します。preset の金額は固定です。別の額にする場合は **Line** を編集します。

line を直接組み立てることもできます。

- **Line** を編集するか、次のプレイヤーを示す破線の badge を押して、その席の合法な action を開きます。
- bet / raise は追加額ではなく、その street の投入総額を BB で指定します。
- 過去の action badge を押すと、その action の直前まで戻ります。自動的に補われた fold の一部は薄く表示されます。
- **Board** を編集するか、**Choose** で flop、turn、river の順に選びます。line が到達した street より先の card は薄く表示され、検証・solve・保存では無視します。後で line を伸ばすと使えます。

line は flop・turn・river のいずれかの冒頭まで進み、2 人が残る必要があります。不正な action や board 不足は Validation に表示されます。

### Range

**OOP** / **IP** の席タブを選びます。**Range** の文字列を編集するか、**Paint weight** を選んで 13×13 のグリッドを塗ります。文字列とグリッドは同じ range を編集します。**Swap OOP and IP** は 2 人の range を交換します。class 数と、board に衝突する combo を除いた combo 数が表示されます。

line の変更で残る席が変わると、form が range を新しい席へ移すことがあります。通知を確認し、そのプレイヤー向けに直してください。key の移動だけでは range の中身は変わりません。TOML の直接編集では、この付け替えを行いません。

### Tree タブ: bet size

| 項目 | 意味 |
|---|---|
| **Size table** | street ごとの bet / raise menu を OOP・IP 別に指定。空白かカンマで区切り、空欄ならその action を作りません。 |
| **Script** | ツリーのルールを直接編集。サイズ表で表せないルールにも使います。 |
| **No donk bets** | 前の street の最後の aggressor に対する OOP の先打ちを禁止。 |
| **Re-raises are all-in only** | re-raise を all-in に制限。 |
| **All-in merge threshold** | size を all-in へ併合する閾値。 |
| **Add all-in at every node (include_allin)** | action menu に all-in を追加。 |
| **Flop limit / Turn limit / River limit** | street ごとの攻撃回数上限。 |

size の `33` は pot の 33%、`1bb` は 1 BB、`a` は all-in です。開始 street より前の行は薄く表示します。script をサイズ表で表せない場合、**Replace with the default size table** は元のルールを置き換えます。情報を保ったままの変換ではありません。詳しい size と script の文法は[入力リファレンス](Input-Reference-ja)を参照してください。

### Solver

| 区分 | 項目 |
|---|---|
| **Stopping** | **Target**、**Max iterations**、**Check every**、**Max time**。 |
| **Resources and output** | **Threads**、**Memory limit**、**Saved streets**、**Checkpoint interval**、**Checkpoint at the end**。 |
| **Algorithm** | **Schedule**、**CFR precision**、**Storage**。 |

`0.1%pot` などの Target は収束の閾値です。時間・iteration の上限により、目標へ到達する前に止まることもあります。**Check every** は `auto` または固定の iteration 間隔を指定します。**Saved streets** は `full` と `no-rivers` を選べます。`no-rivers` では保存しない river の戦略を GUI で表示できません。設定の詳細は [CLI リファレンス](CLI-Reference-ja)を参照してください。

### テンプレートと TOML ファイル

- **Load template** は同梱テンプレートの選択画面を開きます。選択すると文書全体を置き換えます。卓、line、board を確認できます。短い最初の run には `river_small` が適しています。テンプレートの明示的な局面名は外し、編集に追従する自動名を使えるようにします。
- **Edit TOML** は文書全体を色分け付きで開きます。もう一度押すと直前のタブへ戻ります。読める TOML に編集するたびに form へ反映し、form の編集は TOML を書き直します。TOML が不正な間、form は最後に読めた状態を保ち、**Solve** は使えません。
- form で編集すると comment や順序を書き直すことがあります。対応する入力欄のない key は保持し、editor の下に一覧表示します。複数行の tree script は triple single quote（`'''`）で囲みます。
- **Open TOML** はローカルの入力ファイルを Setup へ読み込みます。**Save TOML** は現在の入力をダウンロードします。ブラウザーのファイル操作であり、daemon 側のパスを指定する操作ではありません。

### Validation とツリーのプレビュー

編集するとサーバー側で自動検証します。**Validation** パネルには次を表示します。

- 検証結果、**Nodes**、**Terminals**、選ばれた **Storage**、**Memory estimate** とメモリ上限。メモリ見積りは計画の目安で、システム全体の使用量を保証するものではありません。
- 文書が valid でも出る warning。
- 該当する入力欄の error とタブの印。**Fix in** でそのタブを開けます。form に入力欄のない key は **Edit TOML** へ案内します。サーバーは一度に 1 件の検証 error を返します。
- 再検証する **Validate again** と、既定値を明示した正規化済み TOML を保存する **Save effective config**。

検証が通ると、別の **Tree** パネルに public game tree を表示します。これは計算済み戦略ではありません。子の action を押すと下り、**root** など path の badge を押すと戻ります。chance node では card を選べます。各 node は street、手番の席、pot、または terminal 状態を示します。

### 小さな局面で最初の solve

大きな flop のツリーから始めないよう、**Edit TOML** を押して文書全体を次の river 例に置き換えます。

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

**valid** になるまで待ちます。この例は 15 nodes、9 terminals です。**no stop target: runs until max_iterations or max_time** の warning は想定どおりです。小さい range と 16 iteration は操作を覚えるためのもので、一般的なポーカー戦略の推奨ではありません。

header または **Solver** 下部の **Solve** を押します。run を作成し、**Runs** の詳細を開きます。大きなツリーを投入する前には、メモリ見積りを確認してください。

## Runs

一覧には **Status**、**Run**、**Line**、**iteration**、**NashConv / 2**、**Elapsed** を表示します。行を選ぶと詳細を開きます。

| 操作 | 用途 |
|---|---|
| **Search runs** | run ID、局面名、line、board を検索。 |
| **All** | 全状態を表示。 |
| **Running** | 待機中を含む、終了状態ではない run を表示。 |
| **Finished** | canceled や failed も含む終了状態を表示。成功した solve だけではありません。 |
| **Refresh** | 一覧を更新。 |
| **New run** | Setup へ戻る。 |

詳細には局面、board、iteration、経過時間、停止目標、資源、経済条件を表示します。**NashConv / 2** のグラフは iteration に対する評価値です。cash は開始 pot に対する割合、tournament の ICM は賞金総額に対する割合です。評価間隔は一定とは限りません。最初の評価が書かれるまでは点がありません。iteration や時間の上限に達しただけでは、目標達成を意味しません。

**Events** は状態変更、停止理由、checkpoint を表示します。**Artifacts** のファイル名を押すと、ブラウザーで保存します。run が生成したファイルから順に現れます。主なものは `run.toml`、`run.json`、`progress.jsonl`、`events.jsonl`、`solution.sol`、`checkpoint.ckpt`、`stdout.log` です。意味は[結果と出力](Results-and-Output-ja)を参照してください。

**Cancel** は停止要求です。**Stopping (saving)** は checkpoint / solution の保存中なので、ターミナルを閉じずに待ちます。再開できる停止済み run には **Resume** が表示されます。solution があれば **Results** で開けます。canceled にも利用可能な solution が保存されることがありますが、failed にはない場合があります。

## Results

### run の選択と移動

header の **Run** picker で選びます。終了した heads-up postflop の run が対象で、canceled や failed も含みます。閲覧には利用可能な `solution.sol` が必要です。

action-history card は開始 board と、ツリー内で選んだ経路を示します。**check** や **bet 1** などの action を押すと下ります。過去の card で別の action を選ぶと、その先の経路が変わります。chance node は利用可能な card を選びます。**Choose another card** でその選択へ戻れます。card が suit-isomorphic な group の代表になっている場合があります。**Terminal node (hand ended)** は手の終了です。別の経路を見るには過去の action を選びます。

### グリッドと詳細

13×13 のグリッドは対角が pair、右上が suited、左下が offsuit です。到達しない class は無効になります。class の値は到達 weight で集計しており、すべての combo の単純平均ではありません。

| view | 読み方 |
|---|---|
| **Strategy** | 手番のプレイヤーの action mix。セルの高さは相対的な到達 weight、色の幅は action の確率です。fold は青、check/call は緑、bet/raise は濃淡の赤です。 |
| **EV** | 手番のプレイヤーの class 別 EV を到達 weight で集計。局面の開始時点を基準にします。正は緑、負は赤、絶対値が大きいほど濃い色です。 |
| **Range** | 選んだ席の到達 weight。席タブで切り替えます。その node で最大の class を 100% として表示します。 |

**Overview** は action の頻度、重み付き combo 数、各プレイヤーの EV と combo 数を示します。**Hands** は選んだ class の combo 別戦略と EV です。到達する class をグリッドで押すと、その class を選んで **Hands** を開きます。combo 数は到達 weight の合計なので小数になることがあります。

**Export** は現在の node の **strategy CSV** をダウンロードします。**EV** や **Range** を選んでいても strategy です。ツリー全体の export ではありません。chance / terminal node や、戦略を保存していない node では使えません。

**Strategy is not stored for this node** は、その run が `no-rivers` を使ったことを示します。GUI はその river を再計算しません。[CLI リファレンス](CLI-Reference-ja)の `solvers inspect --sol` を使うか、**Saved streets: full** で新しく solve してください。Windows PowerShell では `./solvers` の代わりに `.\solvers.exe` で実行します。

## Guide と関連ページ

**Guide** は GUI 内蔵の英語操作ガイドです。目次のボタンで **Setup: the table and the name**、**Start: building the line**、**Range**、**Tree: bet sizes**、**Tree viewer**、**Validation**、**TOML**、**Runs**、**Results** へ移動します。入力の変更や run の開始をせずに操作手順を確認できます。

- [利用ガイド](User-Guide-ja): インストールと最初の操作。
- [入力リファレンス](Input-Reference-ja): range、line、size、solver 設定。
- [トラブルシューティング](Troubleshooting-ja): 起動・検証・メモリ・結果の問題。
- [リリースノート](Release-Notes): 配布範囲と変更点。
