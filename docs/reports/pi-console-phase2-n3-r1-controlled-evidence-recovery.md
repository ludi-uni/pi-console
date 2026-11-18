# pi-console Phase 2-N3-R1 — Controlled Evidence Recovery

## Transport Qualification Result

**BLOCK（Phase A）。** `wsb list --raw` は exit 0、稼働中の一覧は `98cebe0d-dcae-4dfe-9dd5-b18c4e69c1b6` の1件のみで完全一致。Guest 内のファイルの現在の存在や可読性までは確認していない。

| 優先順 | 照合結果 |
|---|---|
| 既存の検証済み export | 既知の N3 Host 証拠 root と E0.2 の N3 入力 stage に対象 JSON の export なし。[R0](pi-console-phase2-n3-r0-evidence-recovery.md) の確認結果とも整合。既存の有限マーカー・digest 転記は、3ファイルの完全な byte export として検証された経路ではない |
| `wsb` の限定出力 | `wsb exec --help` ではコマンド実行、実行主体、作業ディレクトリ、`--raw` の JSON 形式のみ。ファイル取得・任意出力転送の機能なし |
| 標準出力 | [Microsoft Learn の Windows Sandbox CLI 仕様](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-cli#exec) は `exec` が終了コードを返し、process I/O は非対応と明記。`--raw` は標準出力の転送を有効にしない。対象の任意 bytes を欠落なく受け取れる出力仕様・サイズ上限は成立しないため不使用 |

終了コードで既知の有限情報を返す方式を、任意のファイル転送に拡張することはしなかった。新しいマッピング、Clipboard／Networking の変更、権限昇格、任意ディレクトリの export なし。Phase B は開始せず、Guest コマンドは **0回**。

## Recovery Manifest

Guest の固定取得元候補は以下の3件。取得 **0/3** のため、取得時刻・取得方法・byte length・SHA256・JSON parse はすべて未取得／未検証。ファイルが存在しないとは断定しない。

| 取得元候補 | 回収 |
|---|---|
| `C:\N3-7b1692c1\ps\verification\result.json` | NOT RUN |
| `C:\N3-7b1692c1\ps\verification\before.json` | NOT RUN |
| `C:\N3-7b1692c1\ps\verification\after.json` | NOT RUN |

Host の既存 `ps-wsb.json`（`34110`）と `ps-audit-marker.json`（`46707`）は集約記録であり、回収原本・原本のハッシュとして扱わない。既存の N3 証拠を上書きせず、本報告書のみ追加した。

## Recovered Evidence Analysis

回収済み JSON に基づく新規分析はなし。[N3](pi-console-phase2-n3-native-runtime-qualification.md) と R0 の集約記録が示す範囲のみ維持する。

- **Process:** 直接の子の開始イベントが1件以上、N3 終了時の観測対象残留0。正確な件数は **UNKNOWN**。個々の PID、親 PID、実行ファイル、引数、時刻を個別証拠として保存する実装ではなかった。
- **PowerShell:** 7.7.0、固定の `C:\N3-7b1692c1\ps\input\pwsh\pwsh.exe` と合成 HOME `C:\N3-7b1692c1\ps\home` の一致を N3 で観測。モジュール探索範囲の検査は不成立。起動後 `PSModulePath` の値は保存対象外で、探索パス・実ロード元は **UNKNOWN**。
- **Filesystem:** 集約記録上、新規5項目は合成 home / appdata / temp 配下。個別 path、file / directory、size、SHA256、個別の added / modified / removed 照合は未取得。生成物の原因は **UNKNOWN**。R1 で現在のプロセスやファイル状態を実測したわけではない。

## Remaining Unknowns

対象3件の現在の存在・完全性、子の正確な件数と実体、探索範囲不一致の原因、5項目の内訳と書込み主体は判定できない。Guest 内の安全性や Native Runtime の認定に読み替えない。

## R2 Assessment

まずオペレーターから既存の検証可能な export、または既存隔離を維持できる完全性検証付きの回収経路が提示できるか確認する。その経路が成立すれば、件数と差分の内訳を確認するためだけに Runtime を再起動する必要はない。子の実体・探索パスの実測値・書込み主体は元の記録にないため、それらが次の判定に必須なら別途承認された観測を検討する。**R2 は開始しない。**

## Final Classification

**R1: BLOCK。** 対象 Sandbox は稼働中だが、承認範囲内で3ファイルを欠落なく回収できる経路を確認できなかった。再試行なし。PowerShell 7 Runtime、Node、Native writer、ACL helper、FD Sync Probe、Apply / Backup / Restore は未実行。本番 `server/index.ts:53` の `mutationsEnabled:false`、S0 / U2 / Class U / Class L の既存判定を維持。Class N は BLOCK、FD Sync Probe は NOT RUN のまま。
