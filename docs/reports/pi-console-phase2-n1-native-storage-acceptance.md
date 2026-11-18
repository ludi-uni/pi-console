# pi-console Phase 2-N1 — Native Storage Acceptance

## Executive Summary

**N1: BLOCK。Gate B で停止。Class N: NOT CERTIFIED。** 固定 Node 24.22.1 の Permission Model は既存 writer が必須とする数値 FD の `fsyncSync` を禁止する。過去の拒否記録、現行コード、同版の Node.js 仕様が一致した。権限は変更せず、追加 probe や Native writer の実行は行っていない。

| Gate / 分類 | 今回の結果 |
|---|---|
| A — Sandbox / source / artifact | 事前照合済み。Native 入力の搬入・実行資格化なし |
| B — Native Runtime | **BLOCK** |
| C — Apply | **NOT RUN** |
| D — Backup / Restore | **NOT RUN** |
| E — Failure Matrix | **BLOCK（全項目 NOT RUN）** |
| F — Class L / TypeScript | **今回 BLOCK（停止規則により未実行）** |
| G — 保存前後照合 | **NOT RUN（Native 保存なし。事前の限定観測のみ）** |
| Class N / Class U Core | **NOT CERTIFIED / 既存 PASS 維持（Edge / Synthetic API 限定）** |
| Phase 2 | **BLOCK 維持** |
| Incident A / B、U1.6 未承認 Host 実行 | **未解決** |
| Live Execution | **未実施** |

## Baseline / Sandbox Identity

- Console `main` / `0204efe24e08f368739bc85e12f5ab769be1a9f1`。tracked dirty 29件、untracked 1420件（ファイル展開）。Kit `master` / `e2a584fd482c099ec8fa8c6181e56ec9e32cd740`。tracked dirty 12件、untracked 3件。Kit の writer を含む `adapters/pi/lib/` と `package.json` は Git status 上、差分なし。
- Sandbox は `98cebe0d-dcae-4dfe-9dd5-b18c4e69c1b6` の1件。E0.2 `.wsb` SHA256 `D9F31999DC18AE0E8D7BC13FCA1CD94071C3EF647C8FE12189D68E3CC7FB48E0` は既報と一致。
- 同一 Guest で外部 Up adapter、非 loopback route、default route、SMB mapping、network drive がないことを再確認。既存共有 canary の write-open は拒否され、前後の SHA256 は既知値 `7E627B10BA04E29B5B5F503082DABAF9BEF751B06F9FCAA23DE258380C85A579` と一致。Guest `C:` は固定 NTFS、既存 private 作業 root と Node の祖先に reparse point なし。管理確認 marker `33000`、WSB client exit `0`。
- Guest の既存 Node `24.22.1` はファイル version metadata と SHA256 `D702DAA815EABBFF763C7D3808E235CF031CF2CA70211B56847BC72F51E240E5` で照合。任意 Node 実行なし。
- 正式 S0 入口 `scripts/test-isolation.ps1` の固定 Node 選択と `scripts/test-isolation.mjs` の flags / suite 分離を静的確認。`server/index.ts:53` は本番 `mutationsEnabled:false`。`git diff --check` exit 0（既存改行 warning のみ）。

## Native Writer / Dependency Inventory

| 層 | 確認した実装 |
|---|---|
| Kit Setup entry | `adapters/pi/lib/setup.mjs`：既存 Apply / Restore API から保存計画・writer へ接続 |
| Writer | `adapters/pi/lib/setup-store.mjs`：承認と digest / revision の検査、freshness、協調 lock、backup、staging、rename、readback |
| Candidate / configuration | `setup-candidate.mjs`、`config-source.mjs`、`effective-config.mjs`。共有 `lib/` の routing、registry、policy、agents、maintenance、view、resolution に依存 |
| OS boundary | `setup-private.mjs`：リンクと複数 hardlink を拒否。Windows は `pwsh` の既存 ACL check / protect に依存 |
| Console acceptance | `tests/kit-setup-storage.test.ts`、`tests/helpers/synthetic-setup-kit.ts`、既存 Setup bridge。原本は実 Kit writer と合成ファイルを組み合わせるが、Windows ACL subprocess と Host 祖先 metadata はテストダブル |

Kit writer SHA256 `0C8BACC87F093A7BEFFE683068285945480BEB034427AA82EAA47FAE29D4C672`、ACL helper SHA256 `F97B176F3FC5C7DCDD34C2587C679658901974626040E4CF003D6E0A50E13FB1`。この inventory は静的確認であり、実行用の推移依存 manifest を作成・搬入した証拠ではない。Kit checkout・依存・設定の搬入は0。

## Node Permission Model / fsyncSync診断

1. **過去の観測**：`phase2-native-metadata.log` を確認。Native 8 groups は 2 PASS / 6 FAIL。7件の Kit 結果が `blocked` / `ERR_ACCESS_DENIED`。fixture ごとの初回拒否6件は `fsyncSync`、`argumentKind:number`、`descriptor-or-unspecified`。ログは具体的な FD 番号・対象 path を保持していない。
2. **FD の由来**：`setup-store.mjs:122–136`。非 no-op の writer は最初に `openSync(..., 'wx', 0o600)` で排他的に `writer.lock` を開き、PID を書いてその FD を `fsyncSync` する。この順序では lock 同期が最初の該当箇所。後続の backup `manifest.json` と staging `config.json` の `durableWrite` も、それぞれが開いた数値 FD を同期する。歴史ログ単独では path を特定せず、lock はコード順序からの特定。
3. **許可設定**：`scripts/test-isolation.mjs:71` の既存 child flags は enforce の `--permission`、`--allow-child-process`、`--experimental-transform-types`、有限 `--allow-fs-read`、所有 `data` の `--allow-fs-write`。現在の正式入口は旧 combined `phase2` を拒否し、Class L と typecheck を分離する。Guest で権限を外した Native 経路は今回承認されていない。
4. **Node と OS の切り分け**：[Node.js v24.22.1 の公式仕様](https://nodejs.org/download/release/v24.22.1/docs/api/permissions.html#file-system-permissions) を再確認。Permission Model 有効時、FD がどう取得されたかを問わず `fsync` / `fdatasync`、同期版と対応 FileHandle API は `ERR_ACCESS_DENIED`。path grant を追加して解消する種類ではない。旧記録の保存先は当時の S0 所有合成 TEMP fixture であり、今回の Guest NTFS での実測ではない。今回候補の C: が NTFS であることは別に確認した。旧試験の ACL はダブルであり、実 Windows ACL の可否は未判定。既知の停止要因を ACL、NTFS、または writer 固有の不具合とは判定しない。
5. **同期・readback 契約**：lock、backup、staging の同期後、backup digest / 型と staging semantic / byte digest を検査し、rename 後は source digest・意味・context・mode・ACL を再検証する。曖昧な commit は `committed-but-unverified`、自動 rollback なし。同期後の writer 不具合の有無は未検証。協調 lock / 検出可能な drift の契約であり strict CAS や電源断耐性は保証しない。

旧ログの所在：`C:\Users\leade\AppData\Local\Temp\pi-console-phase2-resume-5c0baa04-23d0-47e7-b33d-307d52468828\phase2-native-metadata.log`。前段の仕様調査は [Phase 2-V0](pi-console-kit-phase2-verification-partition.md) を参照。

## Native Runtime Feasibility

**BLOCK。** 同じ enforce 設定で非 no-op の Apply / Restore に必須の FD 同期は成立しない。既存の実敗例と固定版の明示仕様で判定できるため、任意の再現 probe は0回。今回新たに `ERR_ACCESS_DENIED` が発生したとは扱わない。Permission Model 解除・audit mode 変更・許可拡大・同期の置換・ACL 緩和・別 Node / OS fallback は行っていない。

## Synthetic AgentDir構成

**未作成。** Guest-private NTFS 内の新規 root 候補は不存在と確認したのみ。HOME / AgentDir の切替、合成 Canonical、Provider / Model、revision / plan、backup ディレクトリの書込みは0。実 HOME / 実 AgentDir は使用していない。

## Actual Native Apply

**NOT RUN。** Preview / receipt 発行、承認、Native commit、Canonical readback は未実行。実 GUI・Backend の起動なし。

## Backup / Restore

**NOT RUN。** 新規 Backup ID、backup bytes / digest、Restore 専用 approval、実ファイルへの復元結果は得ていない。

## Conflict / Failure Matrix

| Scenario | 今回 |
|---|---|
| 不正 Canonical marker | NOT RUN |
| 古い baseRevision | NOT RUN |
| 不正 planDigest | NOT RUN |
| Approval 不足 | NOT RUN |
| 使用済み receipt | NOT RUN |
| 保存先への書込み拒否 | NOT RUN |
| Readback 検証不一致 | NOT RUN |
| 正常 no-op | NOT RUN |

Gate B により保存試験はすべて未実行。Gate E の書込み拒否は保存先 fixture に対する要件であり、Gate A の共有 canary の拒否で代用しない。論理試験の過去結果や writer の静的な分岐を今回の Native PASS に読み替えない。

## File Hash / Readback Evidence

今回得た hash は既存 source・固定 Node・共有 canary の照合用。各シナリオの保存前後の Canonical hash、readback hash、backup 変化の記録は該当なし。

## Backup / Staging / ACL

Backup / staging / lock は新規作成なし。合成ストレージの Owner / ACL 検証は未実施。原本の8 groups にある ACL ダブルでは実 ACL を認定できない。既存 writer は Windows の `pwsh` に依存し、その Guest 実体・使用条件の資格化も未実施。

## Native Test Group Results

**今回 0 executed / 0 PASS / 0 FAIL / 0 SKIP、8 groups NOT RUN。** 旧 2 PASS / 6 FAIL は履歴のまま。旧 PASS は承認失効と結果分類の検査であり、今回の Native commit の証拠ではない。試験原本・Kit の変更なし。

## Class L / TypeScript Regression

**今回 BLOCK（未実行）。** 最初の停止条件で終了するため正式 S0 の2コマンドは実行していない。U2 の Class L 42 PASS / TypeScript PASS は既存履歴として維持する。今回の `git diff --check` は exit 0。

## Side Effects / Security

今回の書込みは本報告書のみ。Sandbox の新規作成・終了、Kit / Console 製品実装変更、Host / Guest Node 実行、実設定・credential・session・backup へのアクセス、実 Backend・live 実行・公開操作はなし。Guest の観測は E0.2 の経路 / 共有 canary / 対象 path metadata / 既存作業 root に紐づく Edge / Node プロセス不在に限定。共有全ファイルの再監査、Guest の全 OS I/O 監査、ProtectedClient 内部動作の認定はしていない。既存証拠・成果物は保持し、Incident A / B と U1.6 の Host 逸脱を遡及認定しない。

## Remaining Unknowns

実 Guest ACL、Kit Windows ACL subprocess の実行可否、Apply / Backup / Restore の実ファイル動作、競合時の実書込み・readback 分類、stage / lock cleanup と副作用の実測は未認定。厳密な crash durability / 電源断耐性はこの合成受入の対象外。

## Next Smallest Action

**設計と追加承認のみを提案する。** S0 enforce は変更しない。Native writer 用には、指定 Sandbox のネットワーク遮断・ReadOnly 共有を保持し、さらに Guest OS のプロセス／ファイル境界で読み書きと子プロセスを制限する別プロファイルを設計する。書込み先を合成 root に限定し、固定 Node・有限 source manifest・署名確認済み ACL helper・実 ACL と副作用の監査方法を先に決める。Node enforce を Native 専用プロファイルで代替することと、その隔離・権限条件および一回限りの probe / acceptance 実行には個別の明示承認が必要。成立を確認するまでは実行せず、本番 gate は OFF のままとする。
