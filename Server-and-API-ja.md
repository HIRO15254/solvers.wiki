[English](Server-and-API-en) | 日本語

# サーバーとHTTP API

`solversd`は`solvers`を子プロセスとして起動し、実行待ちキューを管理して、runファイルと同梱GUIを配信します。計算自体は行いません。v0.1.0の配布物はheads-up postflop solver専用で、Preflop solverと`derive`は含みません。

## サーバーを起動する

展開した配布ディレクトリで実行します。

```sh
./solversd --runs runs --open
```

Windows PowerShellでは`.\solversd.exe --runs runs --open`を使います。以下の`./solvers`も`.\solvers.exe`に読み替えてください。配布物の`start-gui.cmd`と`start-gui.sh`は、自身のディレクトリからこの起動コマンドを実行します。

終了するにはdaemonの端末でCtrl+Cを押します。計算を保存して止める場合は、先にGUIまたはAPIでcancelし、`canceled`になるまで待って`resumable: true`を確認してください。daemonの終了が子プロセスへのcheckpoint要求になるとは限りません。

| フラグ | 既定値 | 意味 |
|---|---|---|
| `--runs DIR` | `runs` | 全runを保存するルート。相対パスの基準は作業ディレクトリ |
| `--bind ADDR` | `127.0.0.1:38127` | 待受アドレスとポート。loopback以外にはTLSが必須 |
| `--tls-cert PEM` | なし | PEM証明書チェーン。秘密鍵も必要 |
| `--tls-key PEM` | なし | PEM秘密鍵。証明書も必要 |
| `--solver PATH` | 隣の`solvers`、次にPATH上の`solvers` | 起動するsolver実行ファイル |
| `--cache-dir DIR` | 上書きなし | 各runに渡すマシンキャッシュの場所 |
| `--max-concurrent N` | `1` | 同時実行数。`0`は`1`として扱う |
| `--token TOKEN` | `SOLVERSD_TOKEN`、なければ新しい乱数 | APIのbearer token。フラグが最優先 |
| `--ui DIR` | daemonの隣の`ui/`（`ui/index.html`が存在する場合） | GUIの静的ファイル。明示指定が優先 |
| `--open` | 無効 | 待受開始後にtoken付きGUI URLを開く |
| `-h`, `--help` | — | helpを表示 |
| `-V`, `--version` | — | バージョンを表示 |

UI探索の基準は作業ディレクトリではなく実行ファイルの場所です。UIがなければAPI専用になります。UIなしの`--open`は待受開始前にexit 2で失敗します。ブラウザーの起動失敗は警告だけで、daemonは継続します。

## 認証とtokenの管理

起動時に待受アドレス、runルート、`token:`が表示されます。UIがある場合は次の行も表示されます。

```text
gui: http://127.0.0.1:38127/#token=YOUR_TOKEN
```

GUIはこのURLで開きます。fragmentから受け取ったtokenは、そのoriginのlocalStorageに保存され、APIの認証ヘッダーに使われます。token、URL、端末出力、スクリーンショットを他人に渡さないでください。tokenを持つ人はjobの投入・停止・結果のダウンロードができます。daemonがtokenをクライアント設定ディレクトリへ自動保存することはありません。tokenを再指定しなければ、再起動時には新しい乱数が生成されます。

すべての`/v1`リクエストに次のヘッダーが必要です。

```http
Authorization: Bearer YOUR_TOKEN
```

UIがある場合、API以外のGET/HEADは認証なしで静的ファイルを配信します。`/`は`index.html`です。拡張子のない未知のパスはGUIへfallbackし、拡張子付きの存在しないファイルは404になります。`index.html`には`Cache-Control: no-cache`が付きます。UIがなければ、API以外もルーティング前に認証が必要です。専用のhealth endpointはありません。認証付き`GET /v1`を使ってください。

## キュー、停止、再起動

`--max-concurrent`を超えたrunはFIFOキューで待機します。同時に動く全runのRAMを確保できる場合だけ同時実行数を増やしてください。

永続状態はrunディレクトリです。別のデータベースはありません。同じ`--runs`で再起動すると過去の結果を参照できます。待機中のrunは起動時に再投入されます。プロセスが消えたrunは`interrupted`として表示され、自動再開されません。summaryが`resumable: true`の場合だけ、明示的にresumeしてください。

cancelは協調停止です。UnixではSIGINT、Windowsでは子のprocess groupへCtrl-Breakを送ります。実行中のjobは計算境界で止まり、checkpointを保存して`canceled`になります。cancel直後の応答はまだ`running`の場合があるため、run summaryをpollしてください。Windowsでconsoleを持たないdaemonはCtrl-Breakを送れない場合があり、その場合は成功ではなく`internal`を返します。

**v0.1.0の待機中cancelの注意:** 待機中jobをcancelするとメモリー上のキューからは除去されますが、応答と保存済みmanifestは`queued`のままになることがあります。daemonを再起動すると、そのjobが再投入される場合があります。この応答を永続的な停止状態と解釈しないでください。checkpoint付きの停止を確実に残すには、実行開始後にcancelし、`canceled`になるまで待ってください。

## リモート接続

bearer tokenを平文HTTPでネットワークへ公開しないでください。`0.0.0.0`を含め、loopback以外へのbindはTLSの両フラグなしでは拒否されます。firewallでも接続元を制限してください。

### TLSを使う

一時的な自己署名証明書の例です。OpenSSLを別途用意し、`solver.example.test`をクライアントから接続するサーバー名に置き換えてください。

```sh
openssl req -x509 -newkey rsa:2048 -sha256 -nodes -days 30 -keyout server-key.pem -out server-cert.pem -subj "/CN=solver.example.test" -addext "subjectAltName=DNS:solver.example.test"
./solversd --bind 0.0.0.0:38127 --tls-cert server-cert.pem --tls-key server-key.pem --runs runs
```

秘密鍵は安全に保管してください。`https://solver.example.test:38127/`へ接続し、表示されたtokenを入力します。クライアント側で自己署名証明書を明示的に信頼するか、信頼されたCA発行の証明書を使ってください。curlでは`--cacert server-cert.pem`を使い、証明書検証を常用で無効化しないでください。未指定アドレスへのbind時に表示される`gui:` URLはloopbackのhostです。別マシンからは実際のサーバー名に置き換えます。

### 公開TLSの代わりにSSH tunnelを使う

サーバー側daemonは既定のloopbackで待ち受けます。クライアント側で次を実行します。

```sh
ssh -N -L 38127:127.0.0.1:38127 user@server
```

クライアントの`http://127.0.0.1:38127/#token=YOUR_TOKEN`を開くか、そのアドレスへAPIリクエストを送ります。ローカルポートが使用中なら、`-L`の最初のポートとローカルURLを変更してください。遠隔区間はSSHで保護されますが、APIのtoken認証は必要です。

## HTTP APIリファレンス

protocol versionは`1`です。JSON本文には`Content-Type: application/json`を付けます。以下の成功応答は、job作成・cancel・resumeも含めてHTTP **200**です。artifactダウンロードとCSV形式のsolution view以外はJSONを返します。フィールド名は原則camelCaseですが、CLI出力の透過応答では元の表記を維持します。

`{id}`はrun IDです。省略可能な`runId`には、パスではなく単一の安全なパス要素を指定します。既存の名前は使えません。省略するとdaemonが割り当てます。送るのはクライアント側のパスではなくTOML本文です。configは自己完結させてください。ファイル参照がある場合は、ローカルで`solvers validate INPUT --write-effective effective.toml`を実行してinline化し、そのファイルの本文を送信します。

### Endpoint一覧

本文欄の「—」はリクエスト本文なしです。

| methodとpath | JSONリクエスト本文 | 成功応答 |
|---|---|---|
| `GET /v1` | — | `{protocolVersion, cliVersion, maxConcurrentRuns}` |
| `POST /v1/validate` | `{ "configToml": "...", "resources": false }` | `{effectiveConfigToml, summary}`。`resources`は任意で、public treeのリソース見積もりを要求 |
| `POST /v1/line` | `{ "configToml": "...", "moves": ["c", "x"] }` | wrapperなしのline cursor。`moves`省略/nullはconfigのline、`[]`は卓の初期状態から開始 |
| `POST /v1/tree` | `{ "configToml": "...", "nodes": ["root"] }` | wrapperなしのpublic tree行配列。`nodes`省略/空配列はroot。solveとrun作成は行わない |
| `GET /v1/runs` | — | `{ "runs": [RunSummary, ...] }` |
| `POST /v1/runs` | `{ "configToml": "...", "runId": "river-demo" }` | `{runId, state}`。stateは`running`または`queued`。`runId`は任意 |
| `GET /v1/runs/{id}` | — | `RunSummary` |
| `GET /v1/runs/{id}/events?from=OFFSET` | — | `{events, nextOffset, terminal}`。offsetはbyte位置、既定`0` |
| `GET /v1/runs/{id}/artifacts` | — | `{ "artifacts": [{ "name": "solution.sol", "bytes": 1265 }, ...] }`。サイズは例 |
| `GET /v1/runs/{id}/artifacts/{name}` | — | wrapperなしのartifact本体 |
| `GET /v1/runs/{id}/solution/{view}` | — | exportのJSON。`?format=csv`でCSV、`node=SELECTOR`の繰り返しでnodeを選択 |
| `POST /v1/runs/{id}/cancel` | — | `RunSummary`。終了済みrunは`conflict`。前述の停止に関する注意も参照 |
| `POST /v1/runs/{id}/resume` | — | `{runId, state}`。`resumable: true`が必要。それ以外は`conflict` |

validateは既定値を展開したTOMLとCLIの検証summaryを返します。line replayは卓とlineだけを検査し、solver入力全体は検証しません。応答は`moves`、`line`、`actions`、`street`、`pot`、`button`、`seats`、`complete`、`boardCards`、`players`、`next`、`terminal`を含みます。`next`はnullまたは`{seat, position, street, toCall, stack, wager, options}`です。各optionには`kind`、`token`、必要な`amount`/`min`/`max`が入ります。tokenと単位は[CLIリファレンス](CLI-Reference-ja)を参照してください。

tree行は`history`、`kind`、`street`、`actor`、`pot`、`actions`、`children`、`child_kinds`を含みます。solve前のendpointには`stored`がありません。selectorとsolution出力列は[結果と出力](Results-and-Output-ja)を参照してください。

### RunSummaryとevent page

| フィールド | 意味 |
|---|---|
| `runId`, `state` | IDと状態。`queued`、`running`、`completed`、`failed`、`canceled`、`interrupted` |
| `gameKind`, `configHash` | ゲーム識別子と正規化configの識別情報。新しい待機中runでは`pending`の場合がある |
| `configSchema` | 任意の入力schema |
| `completion`, `failure` | 任意の完了説明または失敗メッセージ |
| `progress`, `elapsedSecs` | 任意のiteration数と累積計算秒数 |
| `lastProgress` | 任意の最終raw進捗行。`iteration`、`elapsed_secs`、`expl_p0`、`expl_p1`、`nash_conv` |
| `eventsOffset` | 最後の完全なevent recordの直後のbyte offset |
| `resumable` | 現時点でcheckpointから再開できるか |

任意フィールドは未取得時に省略されます。Exploitabilityの表示には`lastProgress.nash_conv / 2`を使います。

eventはpoll型のpageで、**SSEではありません**。最初は`from=0`、次は応答の`nextOffset`を送ります。record数ではなくbyte offsetを保存してください。`terminal`はrunが停止したことを表します。各eventは`seq`、`unixMs`、`level`、`kind`に加え、kind別のフィールドを持ちます。`state`には`state`、`checkpoint`には`sweeps`、`stop`には`reason`、`notice`/`failure`には`message`が入ります。iterationベースの計算でもcheckpointのキー名は`sweeps`です。末尾の不完全なrecordは返しません。

### Artifactとsolution view

公開するのは契約上のファイルだけで、任意のファイルを配信する機能ではありません。配布版では、生成済みの`manifest.json`、`run.toml`、`run.json`、`progress.jsonl`、`events.jsonl`、`solution.sol`、`checkpoint.ckpt`、`stdout.log`などを取得できます。JSONは`application/json`、JSONL/logは`text/plain`、バイナリーは`application/octet-stream`です。

solution viewは`solution.sol`を使って`solvers export`へ委譲します。solutionがまだなければ`unavailable`です。

| `{view}` | JSONの形 |
|---|---|
| `strategy` | `{history, actor, combo, weight, probabilities}`の配列 |
| `actions` | `{history, street, actor, action, frequency}`の配列 |
| `range` | `{seat, combo, weight}`の配列 |
| `ev` | `{history, seat, combo, weight, ev}`の配列 |
| `tree` | `stored`を含むtree行配列 |
| `summary` | `board`、`pot`、`effective_stack`、`min_bet`、`iterations`、`ev_oop`、`ev_ip`、`expl_oop`、`expl_ip`、`nash_conv`、`storage`、`wall_secs`、`streets_stored`、`nodes`、`stored_nodes`を持つobject |

ここでのJSONキーは実際の表記であり、summaryにはsnake_caseのキーがあります。rootを明示するには`node=root`を使います。selectorはURL復号（`+`はspace）され、繰り返し指定はその順でCLIへ渡されます。`node`省略時はCLIの既定選択です。`format=csv`で`text/csv`、既定は`application/json`です。不正selectorは`invalid-request`、未知のview名は`not-found`になります。

### エラー

```json
{"code":"unauthorized","message":"missing or invalid bearer token"}
```

| HTTP | `code` | 主な原因 |
|---|---|---|
| 400 | `invalid-config` | JSON本文の形式不正、TOML/config不正、line/tree拒否。CLIのstderrを`message`に保持 |
| 400 | `invalid-request` | 不正なsolution selectorやquery encoding |
| 400 | `config-not-self-contained` | run作成時にdaemonが解決できないファイル参照がある。実効TOMLを送る |
| 401 | `unauthorized` | bearer tokenがない、または不一致 |
| 404 | `not-found` | route/method、run、artifact名、solution viewが不明 |
| 409 | `conflict` | run IDの重複/不正、停止済みrunのcancel、再開可能checkpointのないresume |
| 409 | `unavailable` | 要求したartifactまたはsolutionが未生成 |
| 500 | `internal` | 子プロセス起動、I/O、出力parse/export、停止signal送信の失敗 |

## curlで試す

配布実行ファイルで小さなriver入力を作り、別の端末でdaemonを起動します。

```sh
./solvers config new --out river.toml
./solvers validate river.toml
./solversd --bind 127.0.0.1:38997 --token apitoken --runs api-runs
```

`apitoken`はローカル試験専用です。次のPowerShellスクリプトを`river.toml`の隣に保存し、そのディレクトリで実行します。WindowsではPowerShellのaliasを避けるため`curl.exe`と指定します。他の環境では同じJSONを`curl`で送ってください。

```powershell
$base = 'http://127.0.0.1:38997'
$auth = 'Authorization: Bearer apitoken'
$config = [string](Get-Content -Raw -Encoding UTF8 river.toml)
$utf8 = New-Object System.Text.UTF8Encoding($false)
$body = @{ configToml = $config; runId = 'river-demo' } | ConvertTo-Json
[IO.File]::WriteAllText((Join-Path $PWD 'request.json'), $body, $utf8)

curl.exe -sS -H $auth "$base/v1"
curl.exe -sS -H $auth -H 'Content-Type: application/json' --data-binary '@request.json' "$base/v1/validate"
curl.exe -sS -H $auth -H 'Content-Type: application/json' --data-binary '@request.json' "$base/v1/line"
curl.exe -sS -H $auth -H 'Content-Type: application/json' --data-binary '@request.json' "$base/v1/tree"
curl.exe -sS -H $auth -H 'Content-Type: application/json' --data-binary '@request.json' "$base/v1/runs"
curl.exe -sS -H $auth "$base/v1/runs"
curl.exe -sS -H $auth "$base/v1/runs/river-demo"
curl.exe -sS -H $auth "$base/v1/runs/river-demo/events?from=0"
curl.exe -sS -H $auth "$base/v1/runs/river-demo/artifacts"
curl.exe -sS -H $auth "$base/v1/runs/river-demo/artifacts/manifest.json"
curl.exe -sS -H $auth "$base/v1/runs/river-demo/solution/actions?node=root"
curl.exe -sS -H $auth "$base/v1/runs/river-demo/solution/actions?format=csv&node=root"
curl.exe -sS -X POST -H $auth "$base/v1/runs/river-demo/cancel"
curl.exe -sS -X POST -H $auth "$base/v1/runs/river-demo/resume"
```

共通の本文に含めた余分な`runId`はvalidate/line/treeでは無視されます。この小さな例は通常cancel前に終了するため、終了済みrunのcancel/resumeがHTTP 409になるのは正常です。短時間で実行中cancelを試すには、`max_iterations`を`100000000`へ変更し、`[run]`と`max_time = "2s"`を末尾に追加して、新しいrun IDで投入します。実行中にcancelし、`canceled`かつ`resumable: true`までpollしてからresumeしてください。時間制限は累積なので、再開後は2秒の残り時間まで計算します。

関連: [ユーザーガイド](User-Guide-ja)、[GUIガイド](GUI-Guide-ja)、[入力リファレンス](Input-Reference-ja)、[トラブルシューティング](Troubleshooting-ja)、[リリースノート](Release-Notes)。
