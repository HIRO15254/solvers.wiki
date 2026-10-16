[English](Troubleshooting-en) | 日本語

# トラブルシューティング — v0.1.0

launcherのterminalやCLIに出た正確なerrorから調べます。terminalは開いたままにしてください。入力の問題は、**指摘された欄を直してから**validateをやり直します。通常の手順は[利用ガイド](User-Guide-ja)を参照してください。

以下のコマンドはmacOS/Linuxの表記です。Windows PowerShellでは`./solvers`を`.\solvers.exe`、`./solversd`を`.\solversd.exe`に置き換えてください。

## OSに起動を止められる

v0.1.0は未署名です。まず信頼できる[release](https://github.com/HIRO15254/solvers/releases/tag/v0.1.0)の`SHA256SUMS`で、同じfilenameのhashと一致するか確認します。不一致や出所不明のfileでは警告を回避しないでください。

| 症状 | 対処 |
|---|---|
| Windows SmartScreenの「WindowsによってPCが保護されました」 | **詳細情報 → 実行**を選びます。または、展開前のZIPのプロパティで「許可する」を選びます。確認済みの展開先なら、そのフォルダーのPowerShellで`Get-ChildItem -Recurse \| Unblock-File`を実行できます |
| macOS Gatekeeperがbinaryの起動を拒否する | 起動を試した後、**システム設定 → プライバシーとセキュリティ → このまま開く**を使います。または`xattr -dr com.apple.quarantine /path/to/extracted-folder`を実行します。対象は信頼できる展開先だけに限定してください |
| Linux/macOSのlauncherに実行権限がない | 展開先で`sh start-gui.sh`を実行します。archive内のfileはまとめて配置します |

OS全体のGatekeeperを無効化しないでください。checksumの一致はcode署名とは異なります。

## 古いCPUですぐcrashする

「illegal instruction」や通常の表示より前の即時終了は、CPU非対応の可能性があります。Windows/Linux x86-64の通常版は**AVX2を含むx86-64-v3**が必要です。同じOSの`-compat`版を選び、checksum確認後に別フォルダーへ展開してください。

compatも**x86-64-v2**が必要で、すべての64-bit CPU向けではありません。[利用ガイド](User-Guide-ja)のCPU・OS要件を確認してください。異なるarchiveのbinaryを混ぜないでください。

## GUIが開かない

| 症状 | 対処 |
|---|---|
| launcherのterminalにerrorが出る | 閉じる前に内容を確認します。必要ならterminalからWindowsは`start-gui.cmd`、macOS/Linuxは`sh start-gui.sh`を実行します |
| `--open requires --ui DIR or ui/index.html beside solversd` | archive全体を展開し直します。`ui/`は`solversd`の隣に必要で、実行fileだけのコピーでは足りません。UIのdirectoryを明示する場合もbuild済みのassetsが必要です |
| browserは開かないが`solversd`は待ち受けている | `gui:`の後に表示されたURL全体を現行browserで開きます。browser起動に失敗してもserverは止まりません。URLには秘密のtokenがあるため共有しないでください |
| browserで接続が拒否される | launcherのterminalを開いたままにします。daemonが動いているか確認し、古いbookmarkではなく今回の起動時に表示されたURLを使います |
| port 38127が使用中 | 自分のsolver daemonなら、その起動時に表示されたGUI URLを使います。それ以外は自分の競合processを止めるか、下の例で別のloopback portを使います。不明なprocessを不用意に終了しないでください |
| GUIは表示されるが認証errorになる | token部分を含む、今回の`gui:` URL全体を開きます。daemonを起動し直すとtokenが変わることがあります |

展開先で別のlocal portを指定する例です。

```sh
./solversd --open --runs runs --bind 127.0.0.1:38128
```

`solversd`が見つけられるよう、`solvers` binaryも隣に置きます。対処のためにlocal HTTPをネットワークへ公開しないでください。[GUIガイド](GUI-Guide-ja)と[ServerとAPI](Server-and-API-ja)を参照してください。

## memory不足・資源上限になる（exit 75）

```sh
./solvers validate spot.toml --resources
```

1. 選択storage、`memoryEstimateBytes`、`memoryLimitBytes`、`withinLimit`を確認します。
2. 特にflopのbet・raiseのsize数を減らすか、後のstreetから始めます。
3. `[solver] storage`を確認します。`auto`は`f32`、次に`i16-f32avg`を試し、`i16`は自動選択しません。明示的な`i16`は省memoryですが、量子化で厳しいtargetに届かないことがあります。
4. thread数を減らしてthread作業領域を減らします。OSと他のapplicationのRAMを残し、必要なら他のsolveを止めます。
5. 実際に余裕がある場合だけ`[run] memory`や`--memory`を増やします。この予算は**process全体・RSSの上限ではありません**。木・rank table・作業領域もRAMを使います。

OSにprocessを強制終了された場合やallocation失敗では、最後のcheckpointやexit 75が残らないことがあります。互換性のある保存済みcheckpointからだけ再開し、無ければ規模を減らして再solveします。保存に失敗した場合はdiskの空き容量とI/O診断も確認します。

**型付き入力error**の診断内に「memory limit」「resource limit」とあってもexit 2です。実際の資源上限errorが75になります。[入力リファレンス](Input-Reference-ja)も参照してください。

## validateが通らない（exit 2）

診断にあるkey・行やscriptの位置・説明を読みます。その箇所を直してから再validateしてください。codeは分類であり、それだけでは原因を特定できません。

| code | 意味・確認箇所 |
|---|---|
| `NLH001` | schemaの省略・未知・廃止。`schema = "solvers.nlh/v1"`と現行templateを使います |
| `NLH002` | 未知key・型の誤り・適用できないkey。綴り、tableの場所、経済条件やsolverに適用できるoptionか確認します |
| `NLH003` | 値・range・tree条件・size・最終action menuが不正。script位置があればそこも読みます |
| `NLH004` | 行動履歴が不正。token・行動順・call額・合法な最小raise額を確認します |
| `NLH005` | 対象外の開始局面。street・board・残player数を確認します。配布版はheads-up postflop開始だけが対象です |

有効な出発点を作るには、次を使います。

```sh
./solvers config new --product p1 --template minimal --out new-spot.toml
./solvers validate new-spot.toml --resources
```

`--product p1`はheads-up postflop templateを選ぶ指定値です。調査中に元の入力を上書きしないでください。examplesはarchiveに同梱されていないため、生成templateかオンラインの[river例](https://github.com/HIRO15254/solvers/blob/main/examples/hu-postflop/river_small.toml)を使います。

### Preflop入力が`NLH005`で拒否される

配布版にはPreflop solverと`derive`の機能はありません。このreleaseでは2人が手に残るflop・turn・river開始と、それに対応するboardを使います。schemaや拡張子だけを変えても解決しません。[入力リファレンス](Input-Reference-ja)を参照してください。

## 更新後に古いsolution・checkpointが拒否される（exit 3）

入力schemaとbinary versionは別の互換性単位です。0.xではsolution・checkpoint形式が変わることがあります。v0.1.0は`.sol` version 4とcheckpoint version 5を受理し、それより古い形式は明示的に拒否します。

現行の有効なconfigから再solveして新しい成果物を作ってください。file名を変えても変換にはなりません。古いrunが一覧に出たり、「resumable」と表示されたりしても、checkpointの存在を示すだけで、現行binaryで読めるとは限りません。対応する旧binaryで必要なら古いfileも保管します。

予想外の非互換・破損errorでは、copyが最後まで完了したか、意図したrunのfileかも確認します。[結果と出力](Results-and-Output-ja)と[リリースノート](Release-Notes)を参照してください。

## run directoryがlockされている（exit 1）

別processがrunを所有している間は、同じdirectoryへのresumeを拒否します。診断にはdirectoryと記録されたprocess IDが出ます。自分のsolveの停止と保存完了を待つか、利用できるcheckpointから**新しい空のdirectory**へforkします。

```sh
./solvers resume runs/my-spot --out runs/my-spot-fork
```

forkは元のrunを書き換えません。保存済みstateからの再開であり、未保存の計算途中のstateではありません。使用中の所有者を回避するために`run.lock`を消さないでください。processの終了・crashでOS lockは解放され、fileが残るだけではrunを妨げません。他のexit 1ではpath・権限・disk容量・I/O診断を確認します。

## TLSなしのremote bindが拒否される

portの問題ではなく安全のための要件です。loopback以外へのbindには**`--tls-cert`と`--tls-key`の両方**が必要です。loopbackでもbearer tokenは必要です。daemonでTLSを使わない場合はloopbackのままにし、SSH tunnelなどの安全な経路で接続します。

平文HTTPを`0.0.0.0`にbindしたり、tokenを含むGUI URLやログを公開したりしないでください。設定の詳細は[ServerとAPI](Server-and-API-ja)を参照してください。

## exit codeの要約

| code | 意味 | 次にすること |
|---|---|---|
| 0 | 正常終了 | 収束値を確認します。時間・iteration上限での終了はtarget到達の証拠ではありません |
| 1 | その他の失敗。使用中runのlockなど | 診断を読み、所有者・path・権限・I/Oを確認します |
| 2 | 入力・コマンドの使い方のerror | 指摘された入力・引数を直してvalidateします |
| 3 | 非互換・破損した成果物 | fileを確認し、形式が違うなら現行configから再solveします |
| 75 | 実際の資源上限 | treeを小さくするか、利用資源を見直します |
| 130 | 協調停止 | 保存を待ち、保存済みcheckpointから再開します |

コマンドの詳細は[CLIリファレンス](CLI-Reference-ja)を参照してください。質問するときはbinary version・OS/CPU・コマンド・正確な診断とexit code・小さい再現入力を添えます。共有前にbearer tokenや非公開のpath・rangeを取り除いてください。
