[English](Release-Notes-v0.1.0-en) | 日本語

# v0.1.0 リリースノート（2026-10-16）

最初の公開版です。No-Limit Hold'emのheads-up postflop（flop・turn・river）を解くsolverを、Windows・macOS・Linux向けに配布します。

ダウンロード: [GitHub Releases v0.1.0](https://github.com/HIRO15254/solvers/releases/tag/v0.1.0)

## できること

- **厳密なpostflop solve**: 2人が残ったflop・turn・riverの局面を、指定したbet treeについてそのまま解きます。カードの抽象化はしません。
- **ブラウザーのGUI**: 局面の設定（Setup）、solveの進み具合と収束（Runs）、nodeごとの戦略とEV（Results）を見られます。
- **cashとトーナメント**: cashのchipEV（rakeも指定可）と、トーナメントのICMを扱います。
- **CLI**: 入力の作成・検証、solve、中断からの再開、結果の出力（戦略・EV・range・equity）、2つの解の比較、複数boardの集計ができます。
- **解の精度の表示**: solveの途中と最後に、解の精度（exploitability）を表示します。

## ダウンロードするファイル

| 環境 | ファイル |
|---|---|
| Windows | `solvers-0.1.0-x86_64-pc-windows-msvc.zip` |
| Windows（古いCPU） | `solvers-0.1.0-x86_64-pc-windows-msvc-compat.zip` |
| macOS（Apple Silicon、M1以降） | `solvers-0.1.0-aarch64-apple-darwin.tar.gz` |
| macOS（Intel） | `solvers-0.1.0-x86_64-apple-darwin.tar.gz` |
| Linux | `solvers-0.1.0-x86_64-unknown-linux-gnu.tar.gz` |
| Linux（古いCPU） | `solvers-0.1.0-x86_64-unknown-linux-gnu-compat.tar.gz` |

通常版で起動しない場合は、`-compat`版を使ってください。AVX2に対応していない古いCPU向けです。

起動の手順は、[README](https://github.com/HIRO15254/solvers/blob/main/README.jp.md)のクイックスタートにOSごとに書いてあります。

## 注意

- **未署名です**: Windowsでは警告が、macOSではGatekeeperによるブロックが出ます。READMEの手順で解除してください。
- **heads-up postflopだけです**: 2〜9人のPreflop solverは、この配布物に入っていません。ソースからbuildした場合だけ使えます（方式・品質とも暫定）。
- **メモリ**: 大きなtreeは数GB以上のメモリを使います。solveの前に、GUIの**Validation**に必要量が表示されます。
- **installerはありません**: 展開したフォルダーから直接起動します。

## 0.x系の互換性

- 入力形式`solvers.nlh/v1`が互換性の単位です。
- 解（`.sol`）とcheckpointの形式は、0.x系のminor versionごとに変わることがあります。古い形式は、解き直しを案内して読み込みを拒否します。

## 検証

- 公開前に、長時間の試験を含む受入試験を通しました。
- 6つのbuildそれぞれで、起動とsolveの動作確認をしました。
- Windows・macOSの実機で、ダウンロードから起動まで確かめました。
- 配布物の確認には、Releaseページの`SHA256SUMS`を使えます。

ライセンス: MIT OR Apache-2.0
