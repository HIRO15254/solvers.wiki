English | [日本語](Release-Notes-v0.1.0-ja)

# v0.1.0 release notes (2026-10-16)

The first public release: a No-Limit Hold'em solver for heads-up postflop spots
(flop, turn, river), for Windows, macOS and Linux.

Download: [GitHub Releases v0.1.0](https://github.com/HIRO15254/solvers/releases/tag/v0.1.0)

## What it does

- **Exact postflop solving**: solves spots where two players see the flop, turn or river, for the bet tree you specify, without card abstraction.
- **Browser GUI**: set up a spot (Setup), follow progress and convergence (Runs), and browse strategies and EVs node by node (Results).
- **Cash and tournaments**: cash chipEV with optional rake, and tournament ICM.
- **CLI**: create and validate inputs, solve, resume interrupted runs, export strategies, EVs, ranges and equities, compare two solutions, and aggregate across boards.
- **Accuracy reporting**: the solver shows how accurate the solution is (exploitability) during and after a solve.

## Which file to download

| Platform | File |
|---|---|
| Windows | `solvers-0.1.0-x86_64-pc-windows-msvc.zip` |
| Windows (older CPUs) | `solvers-0.1.0-x86_64-pc-windows-msvc-compat.zip` |
| macOS (Apple Silicon, M1 or later) | `solvers-0.1.0-aarch64-apple-darwin.tar.gz` |
| macOS (Intel) | `solvers-0.1.0-x86_64-apple-darwin.tar.gz` |
| Linux | `solvers-0.1.0-x86_64-unknown-linux-gnu.tar.gz` |
| Linux (older CPUs) | `solvers-0.1.0-x86_64-unknown-linux-gnu-compat.tar.gz` |

If the regular build doesn't start, use the `-compat` build, which supports older CPUs without AVX2.

Step-by-step instructions for each OS are in the quick start of the
[README](https://github.com/HIRO15254/solvers/blob/main/README.md).

## Things to know

- **Unsigned binaries**: Windows shows a warning and macOS Gatekeeper blocks the app. The README shows how to allow it.
- **Heads-up postflop only**: the 2–9 player Preflop solver is not in these downloads. It is available only when you build from source, and its method and quality are still provisional.
- **Memory**: large trees can use several GB of memory or more. Before you solve, **Validation** in the GUI shows how much memory the solve needs.
- **No installer**: run the solver straight from the extracted folder.

## Compatibility during 0.x

- The input format `solvers.nlh/v1` is what stays compatible.
- The formats of solutions (`.sol`) and checkpoints may change in any 0.x minor release. Older formats are rejected, with a message telling you to solve again.

## Verification

- Before release, the full acceptance test suite passed, including the long-running tests.
- Each of the six builds was checked to start and solve.
- Downloading and starting the solver was tested on real Windows and macOS machines.
- To verify your download, use `SHA256SUMS` on the release page.

License: MIT OR Apache-2.0
