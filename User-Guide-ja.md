[English](User-Guide-en) | 日本語

# 利用ガイド — v0.1.0

## 解ける局面

heads-up postflop solverは、**2人が手に残る**ノーリミットホールデムのフロップ・ターン・リバーの開始時点を扱います。卓の設定と開始前の行動履歴には、すでにfoldした人も含められます。rakeあり・なしのcashと、ICM効用を使うtournamentに対応します。

best responseの評価は、**指定した行動の木とrangeの中で厳密**です。すべてのbet額を探索したり、相手のrangeを推定したりするものではありません。戦略は反復計算で求め、数値誤差もあります。収束指標が小さくても、指定した木やrangeが実戦を正しく表す保証にはなりません。ICMは卓と卓外fieldの合計15人までは厳密計算、16〜10,000人は決定的な数値積分を使います。

配布版にはPreflop solverと`derive`コマンドの機能は含まれません。

## ダウンロードと確認

[READMEのクイックスタート](https://github.com/HIRO15254/solvers/blob/main/README.jp.md#クイックスタート)に従い、[Releases](https://github.com/HIRO15254/solvers/releases/tag/v0.1.0)からarchiveと`SHA256SUMS`を取得します。archive名は`solvers-<version>-<target>[-compat]`です。

| 環境 | target / archive | CPU要件 |
|---|---|---|
| Windows x86-64 | `x86_64-pc-windows-msvc.zip` | 通常版はAVX2を含むx86-64-v3。`-compat.zip`はx86-64-v2 |
| Linux x86-64 | `x86_64-unknown-linux-gnu.tar.gz` | 通常版はAVX2を含むx86-64-v3。`-compat.tar.gz`はx86-64-v2 |
| macOS Apple Silicon | `aarch64-apple-darwin.tar.gz` | Apple M1以降 |
| macOS Intel | `x86_64-apple-darwin.tar.gz` | x86-64-v2。配布は1種類 |

compatも、すべての64-bit CPUで動くわけではありません。Windowsでは[Coreinfo](https://learn.microsoft.com/en-us/sysinternals/downloads/coreinfo)の`coreinfo -f`、Linuxでは`lscpu`のflagsでAVX2対応を確認できます。

展開前にhashを計算し、`SHA256SUMS`の**同じfilename**の値と比較します。一致しなければ実行しないでください。checksumはcode署名ではありません。

```powershell
Get-FileHash .\solvers-0.1.0-x86_64-pc-windows-msvc.zip -Algorithm SHA256
```

```sh
# Linux
sha256sum solvers-0.1.0-x86_64-unknown-linux-gnu.tar.gz
# macOS
shasum -a 256 solvers-0.1.0-aarch64-apple-darwin.tar.gz
```

**archive全体**を展開します。`solvers`/`solvers.exe`、`solversd`、`ui/`、launcherの相対配置を保ってください。Rust・Node.js・GPUは不要です。

v0.1.0は未署名です。信頼できる配布元とchecksumを確認した後に限り、Windows SmartScreenでは**詳細情報 → 実行**を使います。または、展開前にZIPのプロパティで「許可する」を選びます。macOSでは**システム設定 → プライバシーとセキュリティ → このまま開く**を使うか、展開先のフォルダーだけquarantine属性を除きます。

```sh
xattr -dr com.apple.quarantine /path/to/extracted-folder
```

OS全体のGatekeeperを無効化しないでください。[トラブルシューティング](Troubleshooting-ja)も参照してください。

### 動作要件

| 項目 | 要件・目安 |
|---|---|
| Windows | 64-bit Windows 10以降 |
| macOS | Apple Silicon: macOS 11以降、Intel: macOS 10.12以降 |
| Linux | x86-64、glibc 2.35以降。musl版・Linux ARM版の配布はありません |
| CPU | 上表の基準。GPU不要 |
| memory | 木・range・storage次第です。solve前に`validate --resources`で確認します。大きい木では数GiB以上必要になることがあります |
| disk | archive、展開先、runごとのsolutionとcheckpointの空き容量が必要です。木・保存street・圧縮次第で、一律の最小値はありません |
| GUI | 現行のWeb browser |

OSの下限はtarget・build環境の要件であり、各最古OSでの実機確認を意味しません。memory見積りはprocess全体の上限ではありません。木・rank table・thread作業領域のRAMも必要です。

## GUIで最初のsolve

1. Windowsでは`start-gui.cmd`を開きます。macOS/Linuxでは展開先で`sh start-gui.sh`を実行します。terminalは開いたままにします。
2. **Setup**に表示された例から始めます。**Table**・**Start**・**Range**・**Tree**・**Solver**を確認します。**Validation**のmemory見積りとwarningも確認してください。
3. **Solve**を押します。**Runs**で収束と保存状況を確認します。
4. **Results**で戦略とEVを見ます。

操作と編集方法の詳細は[GUIガイド](GUI-Guide-ja)を参照してください。

## CLIで最初のsolve

展開先でterminalを開きます。以下はmacOS/Linuxの表記です。**Windows PowerShellでは、すべての`./solvers`を`.\solvers.exe`に置き換えてください。** PATHへの追加は任意です。

```sh
./solvers config new --product p1 --template minimal --out spot.toml
```

`--product p1`はheads-up postflopのtemplateを選ぶための指定値です。小さいriverの例が生成されます。`spot.toml`をtext editorで開きます。最初はboard・range・treeを変えず、**既存の**`[solver.stop]`に`target`を追加してください。

```toml
[solver.stop]
target = "0.1%pot"
max_iterations = 100
```

同名のtableをもう1つ追加しないでください。続けて実行します。

```sh
./solvers validate spot.toml --resources
./solvers solve spot.toml --out runs/first --threads 2 --memory 512MiB --max-time 10s
./solvers export runs/first/solution.sol summary
```

新しくsolveするときは新しい出力directoryを指定します。上の例は配布相当binaryでvalidateとsolveを確認済みです。開始potは4 BBで、目標は0.004 BBです。100 iterationと時間の上限は安全予算であり、目標到達の保証ではありません。

別の局面では[入力リファレンス](Input-Reference-ja)に従い、卓・経済条件・行動履歴・board・range・treeを編集します。repositoryのexamplesは**archiveに同梱されていません**。オンラインの[小さいriverの例](https://github.com/HIRO15254/solvers/blob/main/examples/hu-postflop/river_small.toml)や[小さいturnの例](https://github.com/HIRO15254/solvers/blob/main/examples/hu-postflop/turn_small.toml)を参照できます。

## memoryと時間に収まる木にする

treeを変えたら`validate spot.toml --resources`を実行します。選択されたstorage、`memoryEstimateBytes`、`memoryLimitBytes`、`withinLimit`を確認します。validate成功だけではprocess全体のRAMが足りる保証にはなりません。

| 設定 | 使い方 |
|---|---|
| bet・raiseのsize数 | 特にflopのsizeを少なくして始めます。枝を増やすと後続の計算も増えます。最初はturn・river開始の方が小さくできます |
| `[solver] storage` | `auto`は収まれば`f32`、次に`i16-f32avg`を選び、`i16`は自動選択しません。`i16`は省memoryですが、量子化で収束が頭打ちになることがあります。`i16-f32avg`は平均戦略の累積を浮動小数点で保持しますが、regretの量子化は残ります |
| `--memory 2GiB` / `[run] memory` | OSと他のapplicationに余裕を残して予算を設定します。自動予算の既定は物理RAMの80%です。RSS全体の厳密な上限ではありません。自動選択のどちらも収まらない場合はexit 75で終了します |
| `--threads 2` / `[run] threads` | worker数です。増やせば必ず速くなるわけではなく、作業領域も必要です。他の作業中やmemory不足時には減らします |
| `--max-time 5m` / `[run] max_time` | 累積solve時間の上限です。計算の区切りで判定するため、停止と保存は即時ではありません |
| `[solver.stop] target` | cashなら`"0.1%pot"`、ICMなら`"0.1%prizes"`などの品質目標を指定します。経過時間だけでなく最後の測定値を確認します |

木を小さくすると、解くゲームも変わります。判断に使う前に重要なsizeの選び方を比較してください。flagは[CLIリファレンス](CLI-Reference-ja)、keyは[入力リファレンス](Input-Reference-ja)を参照してください。

## 停止と再開

solve中のterminalで**Ctrl-Cを1回**押すと、計算の区切りで協調停止します。保存が終わるまで待ってください。2回目は即時終了し、終了時の保存ができないことがあります。既定では最後の`checkpoint.ckpt`を保存します。`[run] final_checkpoint = false`は終了時のcheckpointを省きます。その場合は前の定期checkpointからのみ再開でき、checkpointが1つも無ければconfigから再solveします。`watch`中のCtrl-Cは監視だけを止め、solveは止めません。

```sh
./solvers status runs/first
./solvers resume runs/first --max-time 10m
```

再開は保存済みのiteration上限とtargetに向けて続けます。それらをリセットする操作ではありません。時間上限は**再開前を含む累積時間**です。別の問題にするためにゲーム・range・tree・solver設定を変えるなら、新しくsolveします。互換性を保った再開で編集できるのはrun設定とmetadataだけです。

## 収束と保存先を確認する

`NashConv`は、平均戦略に対して各playerが単独でbest responseに変えたときの利得の合計です。通常のheads-up exploitabilityは**NashConv / 2**で、targetもこの値に適用します。cashの`%pot`は、閲覧中のnodeのpotではなく**開始pot**に対する百分率です。ICMではBBや`%pot`ではなく賞金単位・`%prizes`を使います。

例えば開始potが4 BBなら、`"0.1%pot"`はNashConv / 2 ≤ 0.004 BBを意味します。summaryの`nash_conv`は**合計値**なので、targetと比べる前に2で割ります。rakeやICMありではゼロ和とは限りません。指定した木の中での単独逸脱の指標として読み、制限のないゲームでの保証と考えないでください。時間やiterationの上限で終わっても、品質目標に達したとは限りません。

GUI launcherの保存先は展開先のbinaryと同じ場所にある`runs/`です。CLIでは`--out`の指定先です。再開と履歴のため、runフォルダー全体を保管してください。

| file | 内容 |
|---|---|
| `run.toml` | overrideを反映した実効設定 |
| `solution.sol` | 閲覧・export用の戦略と値 |
| `checkpoint.ckpt` | 保存されている場合の再開用state |
| `progress.jsonl`, `events.jsonl` | 収束測定と状態変化の記録 |
| `run.json`, `manifest.json` | summaryとrunの状態 |

[結果と出力](Results-and-Output-ja)、[ServerとAPI](Server-and-API-ja)、[トラブルシューティング](Troubleshooting-ja)、[リリースノート](Release-Notes)も参照してください。
