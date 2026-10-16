English | [日本語](Troubleshooting-ja)

# Troubleshooting — v0.1.0

Start with the exact error in the launcher terminal or CLI output. Keep that terminal open. For input problems, run `validate` again **after fixing the named field**. See [User guide](User-Guide-en) for the normal workflow.

Commands below use macOS/Linux syntax. In Windows PowerShell, replace `./solvers` with `.\solvers.exe` and `./solversd` with `.\solversd.exe`.

## The OS blocks the download

v0.1.0 is unsigned. First verify the archive against the matching filename in `SHA256SUMS` from the trusted [release](https://github.com/HIRO15254/solvers/releases/tag/v0.1.0). Do not bypass warnings for a mismatching or untrusted file.

| Symptom | Fix |
|---|---|
| Windows SmartScreen: “Windows protected your PC” | Choose **More info → Run anyway**. Alternatively, unblock the ZIP in Properties before extracting it. For an already extracted, verified folder, run `Get-ChildItem -Recurse \| Unblock-File` in PowerShell from that folder. |
| macOS Gatekeeper refuses to open the binary | After attempting to launch it, use **System Settings → Privacy & Security → Open Anyway**, or run `xattr -dr com.apple.quarantine /path/to/extracted-folder`. Apply it only to the trusted extracted folder, not the whole system. |
| Linux/macOS launcher is not executable | Run `sh start-gui.sh` from the extracted folder. Keep all archive files together. |

Do not disable Gatekeeper globally. A matching checksum is not a code signature.

## The program crashes immediately on an older CPU

An “illegal instruction” error or immediate termination before normal output can indicate an unsupported CPU. Standard Windows/Linux x86-64 downloads require **x86-64-v3, including AVX2**. Try the matching `-compat` archive and check its checksum before extracting it into a separate folder.

The compatibility download still requires **x86-64-v2**. It is not a fallback for every 64-bit CPU. Check the CPU and OS requirements in [User guide](User-Guide-en). Do not mix binaries from different archives.

## The GUI does not open

| Symptom | Fix |
|---|---|
| The launcher terminal reports an error | Read the message before closing it. Launch from a terminal if necessary: Windows `start-gui.cmd`; macOS/Linux `sh start-gui.sh`. |
| `--open requires --ui DIR or ui/index.html beside solversd` | Extract the entire archive again. Keep `ui/` beside `solversd`; copying only the executables is insufficient. An explicitly selected UI folder must contain the built assets. |
| Browser did not start, but `solversd` is listening | Copy the complete URL printed after `gui:` into a current browser. Browser-launch failure does not stop the server. The URL contains a secret token: do not share it. |
| Browser says connection refused | Keep the launcher terminal open. Check that the daemon is still running and use the URL from its current startup output, not an old bookmark. |
| Port 38127 is already in use | If it belongs to your running solver daemon, use that daemon's printed GUI URL. Otherwise stop your own conflicting process, or start the daemon on another loopback port as below. Do not terminate an unknown process blindly. |
| GUI loads but requests fail with an authorization error | Open the complete current `gui:` URL, including its token fragment. A fresh daemon can generate a new token. |

From the extracted folder, an alternative local port is:

```sh
./solversd --open --runs runs --bind 127.0.0.1:38128
```

Keep the `solvers` binary beside `solversd` so the daemon can locate it. Do not expose the local HTTP address to the network as a workaround. See [GUI guide](GUI-Guide-en) and [Server and API](Server-and-API-en).

## Out of memory or resource limit (exit 75)

```sh
./solvers validate spot.toml --resources
```

1. Check the selected storage, `memoryEstimateBytes`, `memoryLimitBytes`, and `withinLimit`.
2. Reduce bet/raise size counts, especially on the flop, or start on a later street.
3. Review `[solver] storage`: `auto` tries `f32`, then `i16-f32avg`. It does not choose `i16` automatically. Explicit `i16` uses less storage but quantization can prevent a tight target from being reached.
4. Reduce worker threads to reduce thread scratch space. Leave RAM for the OS and other applications; stop other solves if appropriate.
5. Raise `[run] memory` or `--memory` only if the machine has real headroom. This budget is **not a total process/RSS cap**. The tree, rank tables, and scratch space also consume RAM.

If the OS kills the process or reports an allocation failure, there may be no final checkpoint or exit 75. Resume only from a saved compatible checkpoint; otherwise solve again after reducing the workload. Check disk space and I/O errors too if saving fails.

A message mentioning “memory limit” or “resource limit” inside a **typed input validation error** still exits with 2. Actual resource-limit failures use 75. See [Input reference](Input-Reference-en).

## Validation fails (exit 2)

Read the diagnostic's key, line/script location, and explanation. Fix that item, then validate again. The code is a category, not a complete diagnosis.

| Code | Meaning / what to check |
|---|---|
| `NLH001` | Missing, unknown, or removed schema. Use `schema = "solvers.nlh/v1"` and a current template. |
| `NLH002` | Unknown key, wrong type, or a key not applicable to this input. Check spelling, table placement, and whether the option applies to the selected economics/solver. |
| `NLH003` | Invalid value, range, tree condition, size, or resulting action menu. Read any script location in the error. |
| `NLH004` | Invalid action line. Check tokens, action order, call amounts, and minimum legal raises. |
| `NLH005` | Unsupported starting situation. Check the street, board, and number of players remaining. The release accepts heads-up postflop starts only. |

Create a known-valid starting file with:

```sh
./solvers config new --product p1 --template minimal --out new-spot.toml
./solvers validate new-spot.toml --resources
```

Here `--product p1` is the literal selector for the heads-up postflop template. Do not overwrite your original input while investigating. Repository examples are not included in the archive; use the generated template or the online [river example](https://github.com/HIRO15254/solvers/blob/main/examples/hu-postflop/river_small.toml).

### Preflop input is rejected with `NLH005`

The downloads omit the Preflop solver and `derive` functionality. For this release, use a flop, turn, or river street start with exactly two players remaining and a matching board. Do not merely rename the schema or file extension. See [Input reference](Input-Reference-en).

## An old solution or checkpoint is rejected after upgrading (exit 3)

The input schema and binary version are separate compatibility boundaries. During 0.x releases, solution and checkpoint formats can change. v0.1.0 accepts `.sol` version 4 and checkpoint version 5; older formats are explicitly rejected.

Re-solve from a current valid configuration to create new artifacts. Renaming the old file does not convert it. An old run may still appear in the run list, and “resumable” may mean only that a checkpoint exists—not that the current binary can read it. Preserve the old files if you need them with their matching old binary.

For an unexpected incompatibility or corruption error, also check that the file was copied completely and belongs to the intended run. See [Results and output](Results-and-Output-en) and [Release notes](Release-Notes).

## The run directory is locked (exit 1)

An in-place resume is refused while another process owns the run. The diagnostic names the directory and recorded process ID. Wait for your solve to stop and finish saving, or fork from the available checkpoint into a **new, empty** directory:

```sh
./solvers resume runs/my-spot --out runs/my-spot-fork
```

A fork does not modify the source run. It resumes the available saved state, not unsaved in-memory progress. Do not delete `run.lock` to bypass an active owner. The OS releases the lock on process exit/crash; a leftover lock file alone does not block a run. For other exit-1 failures, inspect the file path, permissions, disk space, and I/O diagnostic.

## Remote daemon binding is refused without TLS

This is a security requirement, not a port error. A non-loopback bind requires **both** `--tls-cert` and `--tls-key`. Bearer tokens are required even on loopback. For access without daemon TLS, keep the daemon on loopback and reach it through an SSH tunnel or equivalent secure transport.

Do not bind plain HTTP to `0.0.0.0` or publish token-bearing GUI URLs/logs. See [Server and API](Server-and-API-en) for the complete setup.

## Exit-code summary

| Code | Meaning | Next step |
|---|---|---|
| 0 | Normal completion | Check convergence: a time/iteration ceiling is not proof of target attainment. |
| 1 | Other failure, including an active run lock | Read the diagnostic; check owner, paths, permissions, and I/O. |
| 2 | Input or command-usage error | Fix the named input/argument and validate. |
| 3 | Incompatible or corrupt artifact | Check the file; re-solve with the current config when formats differ. |
| 75 | Actual resource limit | Reduce the tree or adjust available resources. |
| 130 | Cooperative interruption | Wait for saving; resume from a saved checkpoint. |

For command details, see [CLI reference](CLI-Reference-en). If asking for help, include the binary version, OS/CPU, command, exact diagnostic/exit code, and a small reproducible input. Remove bearer tokens and private paths or ranges before sharing.
