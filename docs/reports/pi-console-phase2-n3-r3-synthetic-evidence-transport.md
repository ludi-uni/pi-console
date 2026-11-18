# pi-console Phase 2-N3-R3 — Synthetic Evidence Transport Qualification

## Sandbox Configuration Evidence

**Phase A: BLOCK — 出力共有の容量枯渇対策を確認できなかった。**

- `wsb list --raw` に表示されたのは既存 N3 インスタンス `98cebe0d-dcae-4dfe-9dd5-b18c4e69c1b6` のみ。既存インスタンスに対して一覧取得以外の操作なし。
- 既存 `e02.wsb` の SHA256 は `D9F31999DC18AE0E8D7BC13FCA1CD94071C3EF647C8FE12189D68E3CC7FB48E0`。設定上 `Networking=Disable`、`ClipboardRedirection=Disable`、`ProtectedClient=Enable`、マッピングは `C:\E02-Input` の1件のみ、`ReadOnly=true`。今回の実行時ネットワーク実測ではない。
- Host の実行トークンは非昇格。`fsutil quota query C:` は `Error 5: Access is denied.`（exit 1）。クォータが存在しないという結果ではなく、その有無・適用主体・書込み時の強制を確認できなかった。利用可能と確認された別の容量制限付き出力領域もなし。Host に空き容量があることや、固定スクリプトの出力を少量にすることは、Guest に書込み可能な共有の枯渇対策にはならない。
- 最初の未成立条件で停止。新しい `.wsb` 設定、出力ディレクトリ／マッピング、容量制限の構成、合成 fixture と期待値の固定、実行・終了手順のレビューは実施していない。権限昇格やクォータ変更も行っていない。

## Transport Execution Evidence

**NOT RUN。** 新規 Sandbox 起動0、Guest コマンド0、搬出試行0、既存 N3 原本の読取り0。PowerShell 7 Runtime、固定 Node、FD Sync Probe、Native writer、ACL helper、Apply／Backup／Restore は未実行。

## Host Validation Manifest

| 固定名 | 取得・検証 |
|---|---|
| `result.json` | NOT RUN |
| `before.json` | NOT RUN |
| `after.json` | NOT RUN |
| `manifest.json` | NOT RUN |

取得0/4。ファイル数・種別・サイズ、reparse point／hardlink／ADS、UTF-8／JSON、SHA256、共有外への保存と再ハッシュはいずれも未検証。合格用の manifest は作成していない。

## Shared Folder Isolation Result

**NOT RUN。** 書込み可能な出力共有を作成していないため、Guest からの到達とその終了は試験していない。既存 ReadOnly 入力マッピングは変更せず、既存 N3 インスタンスを停止していない。

## Remaining Risks

Guest の管理者は、公開先に固定4ファイル以外も書き込める前提。事後の名前、サイズ、ハッシュ検査は採否を決めるが、公開中の容量枯渇を防止しない。次の最小条件は、適用される容量上限または同等の枯渇対策を確認できる専用出力領域の提示。その後に限り、公開パス、固定期待値、1回限りの搬出処理、使い捨て Sandbox 固有 ID での到達終了手順を起動前にレビューする。今回は先へ進まない。

## Transport Qualification

**BLOCK（Phase A）。** 製品コード・既存証跡・設定は変更せず、本報告書のみ追加。`server/index.ts:53` の `mutationsEnabled:false` を確認。S0／U2／Class U／Class L の既存判定は変更なし。Class N は BLOCK、FD Sync Probe は NOT RUN。N3 原本回収へ自動移行しない。
