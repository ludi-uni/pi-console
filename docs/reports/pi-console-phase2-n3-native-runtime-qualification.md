# pi-console Phase 2-N3 — Native Runtime Qualification

## Executive Summary

**N3: BLOCK。** Microsoft Store 版 PowerShell 7 の配布元と有限 payload を確認し、指定 Guest に搬入した。固定 `pwsh.exe` は1回起動し、7.7.0 を返して exit 0 だったが、**予期しない子プロセスを観測**し、module 探索範囲とファイル差分も受入条件を満たさなかった。子プロセスの実体・動作を限定証拠から確認できず、安全境界の維持を判定できないため、この時点で停止した。独立した FD probe は未実行。

| 項目 | 判定 |
|---|---|
| PowerShell 7 Qualification | **PASS（搬入元と payload の資格確認に限定）** |
| PowerShell 7 Guest Runtime | **BLOCK** |
| FD Sync Probe | **NOT RUN** |
| Class N / Phase 2 | **NOT CERTIFIED / BLOCK 維持** |
| Class U Core | 既存 PASS 維持（Edge / Synthetic API 限定） |
| Class L / TypeScript | U2 の 42 PASS / PASS を維持。今回は未実行 |
| Incident A / B、U1.6 Host 逸脱 | 未解決 |
| Live Execution | 未実施 |

## Approved Risk Boundary

今回に限り、指定 Sandbox の `WDAGUtilityAccount`（実効 Administrator）と、固定 probe に限定した `--permission` なしの Node 起動が承認された。合成 root は指定先であり、Guest 内の全 write を OS が強制的に閉じ込めるものではない。実設定・credential・session・backup は搬入していない。承認された Node 起動は実際には使っていない。S0 の Permission Model は維持した。

## Sandbox Identity / Isolation

- 指定 instance `98cebe0d-dcae-4dfe-9dd5-b18c4e69c1b6` を開始・終了の一覧で確認。E0.2 `.wsb` SHA256 `D9F31999DC18AE0E8D7BC13FCA1CD94071C3EF647C8FE12189D68E3CC7FB48E0`。Networking / Clipboard Disable、Host 共有 ReadOnly。
- Guest の外部 Up adapter、非 loopback route / default route、SMB mapping、network drive がないことを preflight で確認。固定 `C:` は NTFS。共有 canary の write-open は拒否（書込みなし）。canary SHA256 `7E627B10BA04E29B5B5F503082DABAF9BEF751B06F9FCAA23DE258380C85A579`。preflight marker `34000`。
- Console `main` / `0204efe24e08f368739bc85e12f5ab769be1a9f1`、tracked dirty 29、untracked 1422。Kit `master` / `e2a584fd482c099ec8fa8c6181e56ec9e32cd740`、tracked dirty 12、untracked 3（個別 path）。証拠採取終了時、両 repo の status と tracked diff は保存開始時と一致。本番 `server/index.ts:53` は `mutationsEnabled:false`。

## PowerShell 7 Source / Provenance

既存の Host Microsoft Store 登録 `Microsoft.PowerShell` 7.7.0.0 x64（publisher Microsoft Corporation、`SignatureKind=Store`）を使用。既定 MSI 配置に `pwsh.exe` はなく、ユーザーの PATH alias は採用しなかった。

- 正規実体：`C:\Program Files\WindowsApps\Microsoft.PowerShell_7.7.0.0_x64__8wekyb3d8bbwe\pwsh.exe`。製品 version 7.7.0。Host Authenticode `Valid`、signer `Microsoft Corporation`。
- SHA256 `F2833E07A5A7D59153FFC63DB83BD6B62F6C63FFD8B5B5099A2FEADF6B605336`。
- 既存 Store package の `AppxBlockMap.xml`（SHA256 `886DE3F329524F5BC617DCC6E9111EAD4C695F1E11CCB1E9682792C552AD378C`）と全 payload の block hash / size が一致。パッケージ登録と既存 block map による照合であり、別の公式 ZIP / MSI と全バイト一致を独立確認したわけではない。Store 登録なしの起動は Gate C の検証対象。

## PowerShell 7 Package Manifest

1273 files / 309,528,354 bytes。有限 manifest SHA256 `1CE6E9726EAAC85C18F204EF72B42EDAC5336EA00E1560DECFD09AB1ABF1974F`。`hostfxr.dll`、`hostpolicy.dll`、`coreclr.dll`、managed DLL、`pwsh.deps.json` / `pwsh.runtimeconfig.json`、`Modules`、`LICENSE.txt`、`ThirdPartyNotices.txt` を含む。対象 payload と package 内祖先に symlink / junction 等の reparse point なし。Appx manifest 上、追加 package dependency の宣言はなく Windows.Universal の最小 build は 17763。これは全部の機能の互換性保証ではない。

既存 ReadOnly input の専用 `N3-7b1692c1` に配置し、Host copy、Guest 共有上の入力、Guest-private copy を per-file size / SHA256 で照合した。共有上からは実行していない。新規 download / install、postinstall、個別 DLL 補充なし。

## PowerShell 7 Guest Runtime Result

`C:\N3-7b1692c1\ps\input\pwsh\pwsh.exe` を固定絶対 path、`-NoLogo -NoProfile -NonInteractive -EncodedCommand` で **1回**起動。環境を clear し、合成 HOME / USERPROFILE / APPDATA / LOCALAPPDATA / TEMP、有限 PATH、payload 内の `PSModulePath` を渡した。確認 script は version／実体／HOME／module 探索範囲の結果のみ JSON で返す。実 ACL helper は呼んでいない。

| 観測 | 結果 |
|---|---|
| version / 実体 / HOME | 7.7.0／固定 path 一致／合成 HOME 一致 |
| 実 exit / timeout / stderr | 0／なし／0 bytes |
| process-start trace / 残留 | 本体の開始を確認。**予期しない子あり**。観測した対象残留0 |
| module 探索範囲 | **BLOCK**。起動後の `PSModulePath` が専用領域内だけであることを確認できず。実個人 module をロードした証拠ではない |
| filesystem delta | 証拠ファイルを除き **予定外の新規 file / directory が計5件**。すべて合成 home / appdata / temp のいずれかの配下。予定差分ゼロの条件に不一致 |
| WSB runtime / audit marker | `34110` / `46707` |

子の実体・動作は保存した限定記録では確定できない。root 外への書込みや Host 共有変更が観測されたという意味ではないが、安全条件を確認できないため再起動、追加依存探索、別 `pwsh` での代用はしなかった。将来の writer は `spawnSync('pwsh')` を使うため、専用 payload directory を有限 PATH の先頭に置くだけでなく、cwd・探索順・module 探索・子の特定まで資格確認が必要。今回この解決を writer 経路で実測していない。

## Fixed Node Identity

`C:\R5R-Work-89751b36-47cd-4a8d-b85d-bea4c3df065c\runtime\node.exe`。Guest の metadata は 24.22.1、SHA256 `D702DAA815EABBFF763C7D3808E235CF031CF2CA70211B56847BC72F51E240E5`。祖先 reparse point なし。preflight と PowerShell runtime 前後の境界照合に含めた。Host / Guest の任意 Node 起動なし。

## FD Probe Source / SHA256

固定 ESM `fd-sync-probe.mjs` を事前レビュー。import は `node:fs` と `node:crypto` のみ。固定絶対 path `C:\N3-7b1692c1\fd\work\fd-sync.bin` を `wx` で作成し、24 bytes を書込み、数値 FD を同期し、close・readback・SHA256 照合を行う予定だった。子プロセス、ネットワーク、dynamic import、実設定へのアクセスなし。Host 原本と共有 copy の SHA256 は `4E98295B27EC670ED36C0AA08C75739D7386BD43ED1C430F9F7FB7AC87C904F8`。

## FD Probe Execution Result

**NOT RUN（起動0回）。** PowerShell 7 の独立した機能上の BLOCK だけなら継続できるが、今回は予期しない子の動作が未確認で安全条件を確定できなかったため、もう一方も開始しなかった。`fsyncSync` 成功・失敗の新規観測はない。

## Readback / File Hash Evidence

FD probe の予定 bytes は ASCII `N3 synthetic FD sync v1`＋LF、予定 SHA256 `CD9B91C52A1B7A3971A31E184DA8215B420A8C6084518B3B589415D65BC40CD7`。**これは期待値であり、ファイルの実測 readback ではない。** PowerShell 検証前後は Guest-private root の全ファイル hash / size とディレクトリ一覧を保存。固定 payload の変更は差分になく、Host staged payload の全 hash も終了時に再照合した。

## Side Effects / Residual Risks

PowerShell 起動後の固定 Node、共有 canary、対象共有 payload / manifest の hash、および外部経路の確認を通過した上で marker `34110` に到達した。Host 側も対象共有 bytes 不変。新規専用 stage と報告書、Guest-private evidence、上記の合成領域内差分を保持。外部通信の全 packet、Guest root 外の全 OS I/O、全プロセスの完全監査はしていない。Guest 管理者 token のリスクは残る。

証拠：Host `%TEMP%\pi-console-N3-7b1692c1`（`pwsh-manifest.json`、`run-runtime.ps1`、`preflight-result.json`、`ps-wsb.json`、`ps-audit-marker.json`、FD probe 原本、保存時 status / diff / S0 pins）。Guest `C:\N3-7b1692c1\ps\verification`（`before.json`、`after.json`、`result.json`。固定コマンド、実 exit、有限の診断・プロセス観測）。raw stack、環境 dump、credential は保存していない。

## Class L / TypeScript Preservation

S0 回帰は未実行。U2 の Class L 42 PASS／TypeScript PASS は既存履歴のまま。`scripts/test-isolation.ps1` と `scripts/test-isolation.mjs` は hash 同一、`git diff --check` exit 0。Kit、writer、製品コード、本番 gate を変更していない。

## Native Writer Remaining Prerequisites

PowerShell の許容する module 探索範囲と起動時の子を資格確認し、実 ACL helper の path・権限・挙動は別 Gate で検証する必要がある。単一 FD probe も未認定。既存 Native acceptance suite、実 Kit writer、Apply、Backup、Restore は未実行で、Class N の受入根拠はまだない。

## Next Smallest Action

保存済みの起動証跡を使って、予期しない子と module 探索範囲の不一致を特定できるか、まずオペレーターと判断する。証跡で足りなければ、子の実体と module 探索を安全に観測する限定再計画を承認に付す。FD probe を切り離して進める場合も、再開条件を確認してから実行し、自動再試行・Native writer 起動・本番有効化は行わない。
