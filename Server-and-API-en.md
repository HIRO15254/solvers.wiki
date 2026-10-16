English | [日本語](Server-and-API-ja)

# Server and HTTP API

`solversd` starts `solvers` child processes, manages a queue, and serves run files and the bundled GUI. It does not perform the calculations itself. The v0.1.0 downloads contain the heads-up postflop solver only; the Preflop solver and `derive` are not included.

## Start the server

Run from the extracted release directory:

```sh
./solversd --runs runs --open
```

In Windows PowerShell, use `.\solversd.exe --runs runs --open`. Likewise, use `.\solvers.exe` instead of `./solvers` in commands below. The release launchers `start-gui.cmd` and `start-gui.sh` run this command from their own directory.

Stop the daemon with Ctrl+C in its terminal. To preserve a running calculation, cancel it through the GUI or API first, wait for `canceled`, and confirm `resumable: true`. Do not assume stopping the daemon is a checkpoint request to its children.

| Flag | Default | Meaning |
|---|---|---|
| `--runs DIR` | `runs` | Root directory containing all runs; relative to the working directory |
| `--bind ADDR` | `127.0.0.1:38127` | Listening address and port; non-loopback requires TLS |
| `--tls-cert PEM` | None | PEM certificate chain; requires the key |
| `--tls-key PEM` | None | PEM private key; requires the certificate |
| `--solver PATH` | Sibling `solvers`, then `solvers` on PATH | Solver executable to launch |
| `--cache-dir DIR` | No override | Machine cache directory passed to runs |
| `--max-concurrent N` | `1` | Maximum simultaneous runs; `0` is treated as `1` |
| `--token TOKEN` | `SOLVERSD_TOKEN`, otherwise a new random token | API bearer token; explicit flag takes priority |
| `--ui DIR` | `ui/` beside the daemon, if `ui/index.html` exists | Static GUI directory; explicit flag takes priority |
| `--open` | Off | Open the token-bearing GUI URL after listening |
| `-h`, `--help` | — | Show help |
| `-V`, `--version` | — | Show version |

UI discovery uses the executable directory, not the working directory. Without a UI, the daemon is API-only. `--open` without a UI fails with exit 2 before listening. A browser launch failure only prints a warning; the daemon continues.

## Authentication and token safety

Startup prints the listening address, runs root, and `token:`. With a UI it also prints:

```text
gui: http://127.0.0.1:38127/#token=YOUR_TOKEN
```

Use that URL to open the GUI. The fragment supplies the token to the GUI; the GUI stores it in that origin's localStorage and sends it in API authorization headers. Keep the token, URL, terminal output, and screenshots secret. Anyone holding the token can submit jobs, cancel jobs, and download results. The daemon does not automatically save the token to a client settings directory. A newly generated token changes on restart unless you supply one again.

Every `/v1` request requires:

```http
Authorization: Bearer YOUR_TOKEN
```

When a UI is available, non-API GET/HEAD requests serve static files without authentication. `/` serves `index.html`; unknown paths without an extension fall back to the GUI, while missing files with an extension return 404. `index.html` has `Cache-Control: no-cache`. Without a UI, even non-API requests require authentication before routing. There is no separate health endpoint; use authenticated `GET /v1`.

## Queue, cancellation, and restart

Runs beyond `--max-concurrent` wait in a FIFO queue. Increase concurrency only when enough RAM is available for all simultaneous runs.

Run directories are the persistent state, not a separate database. Restart with the same `--runs` directory to see previous results. Queued runs are resubmitted on startup. Runs whose processes have disappeared are reported as `interrupted`; they are not automatically resumed. Resume explicitly only when the summary says `resumable: true`.

Cancel requests are cooperative: Unix sends SIGINT; Windows sends Ctrl-Break to the child's process group. A running job stops at a calculation boundary, writes a checkpoint, and becomes `canceled`. The immediate cancel response may still say `running`; poll the run summary. On Windows a daemon without a console may be unable to send Ctrl-Break and returns `internal`, not a successful cancellation.

**v0.1.0 queued-cancel caveat:** canceling a queued job removes it from the in-memory queue, but the response and stored manifest can remain `queued`. Restarting the daemon can submit that job again. Do not interpret that response as a persistent canceled state. For a durable checkpointed stop, cancel after the job starts and wait for `canceled`.

## Remote access

Never expose a plain-HTTP bearer token on a network. A non-loopback bind, including `0.0.0.0`, is refused without both TLS flags. Restrict firewall access to intended clients.

### TLS

For a temporary self-signed certificate, install OpenSSL separately and replace `solver.example.test` with the server name clients will use:

```sh
openssl req -x509 -newkey rsa:2048 -sha256 -nodes -days 30 -keyout server-key.pem -out server-cert.pem -subj "/CN=solver.example.test" -addext "subjectAltName=DNS:solver.example.test"
./solversd --bind 0.0.0.0:38127 --tls-cert server-cert.pem --tls-key server-key.pem --runs runs
```

Keep the private key secret. Connect to `https://solver.example.test:38127/` and supply the printed token. Trust the self-signed certificate explicitly on clients, or use a certificate issued by a trusted CA. For curl, use `--cacert server-cert.pem`; do not routinely disable certificate verification. A `gui:` URL printed for an unspecified bind uses a loopback host; remote clients must replace it with the actual server name.

### SSH tunnel instead of public TLS

Keep the remote daemon on its default loopback address. From the client:

```sh
ssh -N -L 38127:127.0.0.1:38127 user@server
```

Then open `http://127.0.0.1:38127/#token=YOUR_TOKEN` locally, or use that address for API calls. If the local port is occupied, change the first port in `-L` and the local URL. The SSH connection protects the remote transport; the API still requires the token.

## HTTP API reference

The protocol version is `1`. Send JSON bodies with `Content-Type: application/json`. Successful API operations below return HTTP **200**, including job creation, cancel, and resume. Responses are JSON except artifact downloads and CSV solution views. Field names are generally camelCase; CLI output passed through by the daemon retains its original field names.

`{id}` is a run ID. Optional `runId` must be a single safe path component, not a path, and must not already exist. If omitted, the daemon assigns one. Submit TOML text, not a client-side path. Configurations must be self-contained: inline file-based inputs locally using `solvers validate INPUT --write-effective effective.toml`, then send that file's text.

### Endpoints

A dash in the body column means no request body.

| Method and path | JSON request body | Successful response |
|---|---|---|
| `GET /v1` | — | `{protocolVersion, cliVersion, maxConcurrentRuns}` |
| `POST /v1/validate` | `{ "configToml": "...", "resources": false }` | `{effectiveConfigToml, summary}`; `resources` is optional and requests a public-tree resource estimate |
| `POST /v1/line` | `{ "configToml": "...", "moves": ["c", "x"] }` | Line cursor object, without a wrapper; `moves` omitted/null uses the configured line, `[]` starts at the initial table state |
| `POST /v1/tree` | `{ "configToml": "...", "nodes": ["root"] }` | Public-tree row array, without a wrapper; omitted/empty `nodes` selects root; no solve or run is created |
| `GET /v1/runs` | — | `{ "runs": [RunSummary, ...] }` |
| `POST /v1/runs` | `{ "configToml": "...", "runId": "river-demo" }` | `{runId, state}` where state is `running` or `queued`; `runId` is optional |
| `GET /v1/runs/{id}` | — | `RunSummary` |
| `GET /v1/runs/{id}/events?from=OFFSET` | — | `{events, nextOffset, terminal}`; offset is a byte position, default `0` |
| `GET /v1/runs/{id}/artifacts` | — | `{ "artifacts": [{ "name": "solution.sol", "bytes": 1265 }, ...] }`; sizes vary |
| `GET /v1/runs/{id}/artifacts/{name}` | — | Raw artifact bytes, not a JSON wrapper |
| `GET /v1/runs/{id}/solution/{view}` | — | Exported JSON; append `?format=csv` for CSV, and repeat `node=SELECTOR` to select nodes |
| `POST /v1/runs/{id}/cancel` | — | `RunSummary`; terminal runs return `conflict`; see the cancellation caveats above |
| `POST /v1/runs/{id}/resume` | — | `{runId, state}`; requires `resumable: true`; otherwise `conflict` |

Validation returns normalized TOML with defaults expanded plus the CLI validation summary. Line replay only checks table/line state, not the complete solver input. Its object contains `moves`, `line`, `actions`, `street`, `pot`, `button`, `seats`, `complete`, `boardCards`, `players`, `next`, and `terminal`. `next` is null or `{seat, position, street, toCall, stack, wager, options}`. Each option has `kind`, `token`, and relevant `amount`/`min`/`max` fields; see [CLI reference](CLI-Reference-en) for tokens and units.

Tree rows contain `history`, `kind`, `street`, `actor`, `pot`, `actions`, `children`, and `child_kinds`. The pre-solve endpoint omits `stored`. Selectors and solution output columns are described in [Results and output](Results-and-Output-en).

### RunSummary and event pages

| Field | Meaning |
|---|---|
| `runId`, `state` | ID and `queued`, `running`, `completed`, `failed`, `canceled`, or `interrupted` |
| `gameKind`, `configHash` | Game identifier and normalized configuration identity; newly queued runs can use `pending` |
| `configSchema` | Optional input schema |
| `completion`, `failure` | Optional completion description or failure message |
| `progress`, `elapsedSecs` | Optional iteration count and elapsed solve seconds |
| `lastProgress` | Optional last raw progress row: `iteration`, `elapsed_secs`, `expl_p0`, `expl_p1`, `nash_conv` |
| `eventsOffset` | Byte offset after the last complete event record |
| `resumable` | Whether a checkpoint can currently be resumed |

Optional fields are omitted when unavailable. Display Exploitability as `lastProgress.nash_conv / 2`.

Events are polled pages, **not SSE**. Start with `from=0`; use each response's `nextOffset` for the next request. Preserve the byte offset rather than counting records. `terminal` indicates that the run has stopped. Each event has `seq`, `unixMs`, `level`, and `kind`, plus kind-specific fields: `state` for `state`, `sweeps` for `checkpoint`, `reason` for `stop`, and `message` for `notice`/`failure`. The checkpoint field is named `sweeps` even for an iteration-based solve. Incomplete trailing records are not returned.

### Artifacts and solution views

Only contract-listed files are exposed; this is not an arbitrary file server. For the released solver these include `manifest.json`, `run.toml`, `run.json`, `progress.jsonl`, `events.jsonl`, `solution.sol`, `checkpoint.ckpt`, and `stdout.log`, when present. JSON files use `application/json`, JSONL/log files use `text/plain`, and binary artifacts use `application/octet-stream`.

Solution views delegate to `solvers export` and use `solution.sol`. No solution yet returns `unavailable`.

| `{view}` | JSON shape |
|---|---|
| `strategy` | Array of `{history, actor, combo, weight, probabilities}` |
| `actions` | Array of `{history, street, actor, action, frequency}` |
| `range` | Array of `{seat, combo, weight}` |
| `ev` | Array of `{history, seat, combo, weight, ev}` |
| `tree` | Tree row array, including `stored` |
| `summary` | Object with `board`, `pot`, `effective_stack`, `min_bet`, `iterations`, `ev_oop`, `ev_ip`, `expl_oop`, `expl_ip`, `nash_conv`, `storage`, `wall_secs`, `streets_stored`, `nodes`, `stored_nodes` |

JSON field names here are literal, including snake_case fields in the summary. `node=root` is a convenient explicit selection; selectors are decoded from URL encoding (`+` becomes space), and repeated selectors are passed in request order. Omit `node` to use the CLI defaults. Use `format=csv` for `text/csv`; the default is `application/json`. Invalid selectors return `invalid-request`; an unknown view name returns `not-found`.

### Errors

```json
{"code":"unauthorized","message":"missing or invalid bearer token"}
```

| HTTP | `code` | Typical cause |
|---|---|---|
| 400 | `invalid-config` | Malformed JSON/body, invalid TOML/config, rejected line/tree request; CLI stderr is retained in `message` |
| 400 | `invalid-request` | Invalid solution selector or query encoding |
| 400 | `config-not-self-contained` | Run creation references files the daemon cannot resolve; submit effective TOML |
| 401 | `unauthorized` | Missing or incorrect bearer token |
| 404 | `not-found` | Unknown route/method, run, artifact name, or solution view |
| 409 | `conflict` | Duplicate/invalid run ID, cancel of a stopped run, or resume without a resumable checkpoint |
| 409 | `unavailable` | Requested artifact or solution has not been produced |
| 500 | `internal` | Process start, I/O, output parsing/export, or cancellation-signal failure |

## Try the API with curl

First create a small river input using the release executable, then start a separate daemon terminal:

```sh
./solvers config new --out river.toml
./solvers validate river.toml
./solversd --bind 127.0.0.1:38997 --token apitoken --runs api-runs
```

`apitoken` is for local testing only. Save this PowerShell script beside `river.toml` and run it from that directory. Use `curl.exe` explicitly on Windows to avoid the PowerShell alias. On other systems, send equivalent JSON with `curl`.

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

Extra `runId` in the shared request body is ignored by validate/line/tree. The tiny example usually finishes before cancel: HTTP 409 is expected for cancel/resume of that completed run. To test active cancellation briefly, change `max_iterations` to `100000000` and append `[run]` with `max_time = "2s"` before submission under a new run ID. Cancel while running, poll for `canceled` and `resumable: true`, then resume. The time budget is cumulative, so the resumed run stops after the remainder of those two seconds.

See also: [User guide](User-Guide-en), [GUI guide](GUI-Guide-en), [Input reference](Input-Reference-en), [Troubleshooting](Troubleshooting-en), and [Release notes](Release-Notes).
