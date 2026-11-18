# pi-console Phase 2-N3-R0 — Evidence Recovery

## Instance availability

`wsb list --raw` は exit 0。対象 `98cebe0d-dcae-4dfe-9dd5-b18c4e69c1b6` と完全一致する稼働中のインスタンスが1件あった。インスタンスの存在は確認できたが、Guest 内ファイルの現在の存在・可読性は未確認。

`wsb --help` には Guest-private ファイルを直接取得する読取り専用サブコマンドがない。`list` は存在確認のみ、`share` は Host から Guest への共有、`connect` はリモートセッションの開始、`exec` は Guest コマンド実行。既存 E0.2 ReadOnly 共有の対象 stage は入力専用で、対象 JSON の既存コピーは見つからなかった。承認された既存の読取り専用経路を確認できなかったため、`exec` や新しい経路を試さず停止した。

## Evidence inventory

| 対象 | N3で記録された由来 | R0取得 |
|---|---|---|
| `C:\N3-7b1692c1\ps\verification\result.json` | Guest 内の起動診断、結果・プロセス件数 | 未取得 |
| `C:\N3-7b1692c1\ps\verification\before.json` | Guest-private root の実行前インベントリ | 未取得 |
| `C:\N3-7b1692c1\ps\verification\after.json` | Guest-private root の実行後インベントリ | 未取得 |

[既存のN3報告書](pi-console-phase2-n3-native-runtime-qualification.md) が示す Guest の保存先は、Host の同名パスとは別。Host の既知の証拠 root `%TEMP%\pi-console-N3-7b1692c1`（配下を含む）、既存共有の N3 入力 stage、Host の同名パス、および repo の N3 関連資料を確認した。対象3件の複製は確認できなかった。これは Host 全体の探索結果ではない。

## Recovered file hashes and provenance

取得0/3。対象 JSON の SHA256・取得方法・取得後の完全性検証はいずれも該当なし。Host の `ps-wsb.json`（`34110`）と `ps-audit-marker.json`（`46707`）は既存の集約記録であり、対象 JSON やそのハッシュの代用にはしない。

## Process, module search and filesystem findings

| 項目 | 既存の集約記録から確認できること | UNKNOWN / 保存されていないこと |
|---|---|---|
| 子プロセス | 直接の子の開始イベントが1件以上。N3 終了時の観測範囲で対象の残留0 | 正確な件数は未回収。保存済みラッパーは PID / 親 PID をメモリ内で照合し、個々の識別情報、実行ファイル、引数、時刻を `result.json` に書かない |
| PowerShell | N3 では 7.7.0、固定実体 `C:\N3-7b1692c1\ps\input\pwsh\pwsh.exe`、合成 HOME `C:\N3-7b1692c1\ps\home` と一致。モジュール探索範囲の検査は不成立 | 起動後 `PSModulePath` の実測値や実ロード元は保存されていない。探索パスの追加・置換や個人モジュールの実読込みは判定不可 |
| Filesystem | 証拠ファイルを除く新規5項目。合成 `home` / `appdata` / `temp` 配下。集約記録上、同じ比較範囲で既存ファイルの変更・削除なし | 個別 path・種別・size・SHA256 は未回収。作成時刻、書込み元プロセス、合成 root 外の全 write は判定不可 |

いずれも N3 当時の集約結果で、R0 で Guest の現在状態を実測したものではない。

## Unresolved items

対象3件が現在も Guest に保持されているか、正確な子プロセス件数、5項目の内訳は未確認。子プロセスの正体と `PSModulePath` 不一致の原因は、対象ファイルを回収できたとしても、そのファイルだけでは確定できない。N3 Runtime の安全判定は更新しない。

## Additional observations for R1

まずオペレーターが既存の検証済み export を提示できるか、または対象3件だけの回収経路を別途承認できるか判断する。回収できた場合は、出所・取得方法・ファイル別 SHA256 を記録し、`result.json` で件数、前後スナップショットで個別差分を確認する。

別途承認された観測が必要なら、短命な子を含む PID / 親 PID・実体・限定した引数・開始終了時刻、起動前後の `PSModulePath` と実ロード元、差分の個別 path・種別・size・hash・書込み主体を取得する。環境全体や無関係な個人情報は取得対象にしない。R0 から R1 / R2 を自動開始しない。

## Final classification

**BLOCK。** インスタンス消失による `UNRECOVERABLE` ではない。対象インスタンスは存在するが、承認範囲内で対象3件を取得できる経路が確認できず、取得を試みるには未承認の操作が必要。

Guest コマンド、新規 Sandbox 起動、PowerShell 7 / Node / Native writer の再実行、共有・権限の変更は行っていない。既存証跡は変更せず、本報告書のみ追加した。`server/index.ts:53` の本番 `mutationsEnabled:false` を確認。S0 / U2 / Class U / Class L の既存認定は変更なし。**Class N は NOT CERTIFIED（BLOCK 維持）、FD Sync Probe は NOT RUN。**
