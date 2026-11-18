# pi-console Phase 2-V0 Verification Partition

## Executive Summary

| Item | Result |
|---|---|
| **Verification Partition** | **PASS** |
| **Class L** | **PASS**（追加論理14件＋Owner / HTTP / Recovery 3件） |
| **Class N** | **NOT CERTIFIED**（今回未実行、以前の6 FAILを保持） |
| **Class U** | **NOT CERTIFIED**（静的型検査のみ、browser未実行） |
| **Phase 2** | **BLOCK維持** |
| **Incident A / B** | **未解決** |
| **Live execution** | **未実施** |

Class Lの17件と既存S0回帰25件を同じ正式入口で実行し、**42 PASS / 0 FAIL / 0 SKIP、exit 0**。隔離TypeScriptもPASS。

本番Apply / Restore gateはOFFのまま。製品候補・Kit・S0 I/O boundaryは変更していない。Native試験を成功mock・削除・SKIPへ置き換えていない。元のstorage 8 groupsとNative helperは**byte-identical**で保持した。

**このPASSは検証分離の受入であり、実Kit保存・durability・Phase 2製品の受入ではない。**

## Native fsync制約の根拠

公式資料：Node.js **v24.22.1**, [Permissions / File System Permissions](https://nodejs.org/download/release/v24.22.1/docs/api/permissions.html#file-system-permissions)。今回このpublic資料を取得し、該当記述を確認した。

> When the permission model is enabled these operations are disabled and throw `ERR_ACCESS_DENIED`, regardless of how the descriptor was obtained.

同じ段落は対象に`fsync` / `fdatasync`、対応する`FileHandle` methods、および同期版を含むと明記する。これらは既に開かれたFDに作用し、path単位の`--allow-fs-read` / `--allow-fs-write` grantへ結び付けられない。

したがって：

- `fsyncSync`の拒否は既存S0のPermission Modelと整合する**既知制限**である。
- path単位のwrite許可を増やして解消する対象ではない。
- Kitの保存ロジックの不具合と断定しない。
- 以前の`fsyncSync(numeric FD) / ERR_ACCESS_DENIED`を再現する追加Native実験はしていない。
- permissionの全開放、audit modeへの置換、S0解除、`fsync`成功mock、Kitの同期削除は行っていない。
- Kit保存成功・Native ACL・durabilityは未認定のまま。

公式資料はPermission Modelをtrusted codeの誤操作を防ぐ「seat belt」と説明し、悪意あるcodeへのOS sandbox保証ではないとも明記する。Class Nに独立OS隔離が必要な理由でもある。

## 変更ファイル

| Path | Change |
|---|---|
| `tests/helpers/setup-api-double.ts` | 新規。既存`createKitSetupBridge`のtest DIを使用するClass L用の純粋なKit API double。実Kit moduleはimportせず、Native保存・ACL・fsyncを実装しない |
| `tests/kit-setup-logic.test.ts` | 新規。元8 groupsの論理契約を独立した14 testsで検証。結果分類はapply / restore合計20 synthetic cases |
| `tests/kit-setup-owner.test.ts` | Recoveryの準備だけ変更。`ReportRecoveryStore.save()`ではなく所有領域へ合成JSONを配置し、実reader / quiescence判定を検査 |
| `scripts/test-isolation.ps1` | 既存suite選択へ`phase2-logic`追加 |
| `scripts/test-isolation.mjs` | 固定Class L file listを追加。既存`jose`静的許可をこのsuiteで再利用。旧combined `phase2` selectorはtest import前にexit 78で拒否。結果にL / N / Uの区分を記録 |
| `docs/reports/pi-console-kit-phase2-verification-partition.md` | 本報告 |

新しいtest framework / sandbox / server / broker / VM / OSユーザーは作っていない。依存追加なし。

開始時にpi-console `main / 0204efe24e08f368739bc85e12f5ab769be1a9f1`、Kit `master / e2a584fd482c099ec8fa8c6181e56ec9e32cd740`を確認。dirty / untracked一覧と既知sourceを保存した。

記録43 source filesのうち今回対象外40 filesはhash一致、予期しない差異0。既存untracked欠落0、予期しないtracked変更0。Native test / helper、製品候補、Kit sourceは不変。Kit statusは既存untracked reports 2件だけ。`git diff --check` PASS（既存CRLF警告のみ）。hash対象はsourceであり、実設定やcredentialではない。

## Storage 8 groupsの分類

下表の「現在結果」は**前回の8 groupsの結果**。今回これらの原本は実行していない。混在groupの論理assertionは新しいL試験で検査し、Native成功を前提とするassertionは原本へ残す。

| Group | Purpose | Class | Kit依存 | 現在結果 | 次の扱い |
|---|---|---|---|---|---|
| G1 `real Kit synthetic storage: migration, canonical update, no-op and exact Full Source receipts` | receiptとfresh validation、実migration / update / noop / mtime / backup | L + N | 実storage | FAIL | receipt / 結果契約はL/G1。実保存・mtime・backup・source遷移はNとして保留 |
| G2 `Easy storage keeps execution disabled; Logfare requires opt-in; missing writer exports cannot issue receipts` | selection / opt-in / execution=false / export不足、実Easy保存 | L + N | 実Easy storage、後半double | FAIL | forwarding / export拒否はL/G2。実Easy保存はN。KitのLogfare選択規則は既存read-only回帰の範囲だけ |
| G3 `real Kit synthetic backups: fresh restore preview, canonical restore and explicit legacy restore` | Backup ID / Restore receipt、実backup・Canonical / Legacy復元 | L + N | 実storage | FAIL | ID / receipt / API応答分類はL/G3。実backup・restore・ディスクsource遷移はNで保留 |
| G4 `owner, separate approvals, exact digest/revision/identity and one-use receipts reject before writes` | owner / 二重承認 / exact tokens / one-use、最後の実保存成功 | L + N | 拒否契約＋実storage成功終端 | FAIL | L/G4で成功応答をAPI double化し承認・TTL・一回性を検証。実保存成功はNで保留 |
| G5 `source drift, refresh, latest preview, expired owner and changed Kit identity invalidate approval` | source / identity / owner変更による拒否 | L | 実read-only Kit、mutation未到達 | PASS | 原本は保持。L/G5でBackendがopaque revisionとidentityを再確認する契約を独立検証 |
| G6 `active/persisted recovery and concurrent duplicate requests cannot enter storage` | quiescence / duplicate gate、並行1件目の実保存成功 | L + N | guard DI＋実storage成功終端 | FAIL | L/G6とOwner / Recovery groupで検証。実保存終端はNで保留 |
| G7 `invalid Canonical, invalid backup paths and restore drift are fail-closed` | input / blocked source / restore競合、実保存したsourceの破損と復旧拒否 | L + N | 実storageで準備したsourceに依存 | FAIL | Backendの拒否契約はL/G7。実source生成・backup / restore競合はN。invalid sourceのread-only拒否は既存回帰でも維持 |
| G8 `uncertain commit, thrown mutation and failed fresh readback are never success or auto-retried` | unverified分類 / 再送禁止 | L | read-only Kit＋mutation double | PASS | L/G8の純API doubleへ論理検証を分離。原本も保持 |

G2 / G4 / G6も最終的には実`applySetup`成功を要求していたため、原本全体を「純L」として実行しない。`assertLegacyKitConfiguration`自体はread-only gateだが、その前提となる実migration / restoreをL成功へ置き換えていない。

元の6 FAILは消えていない。`tests/kit-setup-storage.test.ts`と`tests/helpers/synthetic-setup-kit.ts`は変更前後のhashが一致し、test削除・SKIP追加・期待値の成功固定化は0。旧combined selectorは明示的に非0で閉じ、新しいClass L suiteは原本をimportしない。

## Class L実行結果

正式入口：

```powershell
pwsh -NoProfile -File scripts/test-isolation.ps1 -Suite phase2-logic -KitCode D:\0_my_folder\ludi-agent-kit
```

| Target | Result |
|---|---|
| 新規Class L論理test | **14 PASS / 0 FAIL / 0 SKIP** |
| 既存Owner / HTTP / Recovery追加groups | **3 PASS / 0 FAIL / 0 SKIP** |
| **追加Class L合計** | **17 PASS** |

検証内容：

- owner不在 / 別owner、独立した`approved` / `cooperatingWriters`、許可外inputを拒否。
- exact plan digestとFull Source base revisionをKit APIへそのまま渡す。M1表示revisionによる代用は拒否。
- Apply / Restoreの操作別receipt、一回消費、最新Preview、show / options / validateによる無効化。
- TTLは期限直前を許可、期限到達を拒否。test内で`Date.now`を一時制御してfinallyで復元し、製品clock APIは変更しない。
- source revision / Full Source revision / plan digest drift、synthetic root / package / commit変更をmutation API前に拒否。
- busy / quiescence false / quiescence例外で拒否。待機中のowner失効も再確認。
- 同一操作のin-flight重複拒否。pollingや実Orchestratorを使用しない。
- ID-only backup応答、Restore Previewからの別承認、invalid backup path、blocked-source API応答を処理。
- `success` / `no-op` / `rejected` / `conflict` / `committed-but-unverified` / `failed`の6分類。
- throw / malformed / fresh readback失敗を非成功へ分類し、同receiptを再使用してもAPI mutation countが1から増えないことを確認。
- default OFFに相当するtest compositionでは、ownerがいてもreceipt発行・storage API到達なし。

14番目までのtestは、既存test DI（rootResolver / loader / idle / quiescent / mutationsEnabled）だけを再利用する。新しい製品compositionやHTTP/env enable入口は追加していない。

**API doubleの`success`や`canonical` / `legacy-record`というsource modeは、外部API応答に対するBackend論理契約だけを意味する。** doubleはin-memory responseを変えるだけで、Canonical / backup fileを作らないことも確認した。独自保存engineを作っていない。

結果分類matrixはApply / Restoreで各10 cases、計20 cases。これは14 tests内のcase数であり、追加20 testsとして二重計上しない。

追加2 processの拒否カウンターはそれぞれI/O / process / networkすべて0。`writeRequests=293 / 12`は許可内のsynthetic package metadataやreader fixtureの作成・cleanupであり、実Kit保存件数ではない。

## Owner / HTTP / Recovery検証

従来未実行だった3 groupsを実行できた。

1. **既存owner API**：メモリ内で生成したsynthetic RS256 key / JWTとlocal key callbackを使用。実credentialやJWK networkを使わない。freshだが未登録のprincipal、偽造brand、失効 / revoke後のleaseを拒否し、登録済みownerだけを許可。
2. **Mock HTTP契約**：Readable requestとmock responseだけで実行。Origin / admin header / same-origin条件・重複Host、operation / method / body size、未認証Local Owner laneを確認。実HTTP listener・Pi認証・Local Owner profileは起動しない。
3. **Recovery reader**：空のsynthetic workspace / sessions pathと所有recovery directoryだけを使用。idle、orphan workspaceのpending record、record除去、破損JSONでquiescenceのfail-closedを確認。

元のRecovery準備は`ReportRecoveryStore.save()`を呼び、その実装は`FileHandle.sync()`を含んでいた。Class Lではこれを呼ばず、同じreaderが読む形式の完全合成JSONを直接配置した。**Recovery writer、Native同期、crash耐久性の検証にはならない。** 製品のsave実装は変更していない。

## S0回帰

`phase2-logic`入口は同じS0 Preflight / guardと固定された既存回帰file listも実行する。

| Check | Result |
|---|---:|
| S0 Preflight / I/O / managed child | 6 PASS |
| Phase 1 Backend Show / Options / Preview / Validate | 7 PASS |
| Canonical / Legacy compatibility / 未認定Start・Resume拒否 | 7 PASS |
| selected Orchestrator Settings | 1 PASS |
| selected Orchestrator Models | 4 PASS |
| **既存合計** | **25 PASS / 0 FAIL / 0 SKIP** |
| 追加Class L | **17 PASS** |
| **実行合計** | **42 PASS / exit 0** |

4件のfailed-Preflight childでbody実行0、managed descendantsへの境界伝播も維持。S0負試験のI/O 43 / process 11 / network 8は、所有canaryに対する意図した拒否である。通常の6統合process（追加L 2＋既存4）の拒否カウンターはすべて0。

Synthetic HOME / USERPROFILE / AgentDir / Console data / TEMP、明示static Kit module、Native permission、preload、I/O guard、network / 未管理process拒否を維持。許可範囲の追加拡大やguard解除はない。`jose`の静的許可は前回のphase2用範囲を新selectorへ移しただけ。

## Isolated TypeScript

```powershell
pwsh -NoProfile -File scripts/test-isolation.ps1 -Suite typecheck
```

**PASS / TypeScript 5.9.3 / exit 0 / diagnostics 0**。

Compiler前のPreflight成立、compiler中のI/O / process / network拒否0、write要求0、static source / 合成data不変。検査条件や製品ソースを変更していない。元Native test fileも型検査の入力として読むだけで、test bodyは実行しない。

最終typecheck root：`C:\Users\leade\AppData\Local\Temp\pi-console-test-s0-TLCQZ1\`

## Class N未認定項目

**NOT CERTIFIED。今回のNative test実行は0。** 以前の6 FAILは既知制限による歴史的結果として保持する。今回のL suiteにNative FAILが出なかったことを、Native PASSとは数えない。

保留対象：実Kit Apply / Backup / Restore、Native ACL / ownership、FD同期、stage / rename / readback、実Canonical migration、実Legacy Record復元、Native障害時recovery、実ファイルのnoop / mtime・bytes不変。

受入に必要な設計条件：

- **独立OS境界**：隔離VM、十分に隔離された非特権専用OSユーザー、または同等のsandbox。実HOME / Pi / Console data / credential / backup / run DBへアクセスできないことを事前に確認する。
- 実Kit checkout全体を共有・コピーしない。許可された静的実装artifactだけをread-onlyで提供し、local configurationを含むhost checkout / profile / shared folderを露出しない。
- HOME / AgentDir / Console data / backup / sessionsは完全合成。異常時も実ユーザー環境へfallbackしない。
- 外部networkと既存host service / Piへの到達を遮断し、書込を隔離領域に限定。環境変数やNode hookだけでOS隔離済みと判断しない。
- その境界の中でNative ACL / ownershipを実際に検証し、`fsync` / rename / readbackを利用可能にする。S0のPermission Modelをその場で解除する入口は追加しない。
- 既存Native helperにはACL / ancestor metadataのunit doubleが残るため、それだけではNative受入にならない。将来の認定fixtureは実ACL等を使い、`fsync`を成功mockしない。
- 保存成功・競合・noop・backup選択・restore・不確定commit・障害recoveryを、同じ合成sourceと正確なapproval tokensで検証する。
- Native同期APIが利用できたことだけで、power-loss耐久性やstrict CASまで保証しない。OS / filesystem / Node / Kit版本と保証範囲を記録する。

今回は条件整理のみ。VM / OSユーザー / sandbox / brokerの作成、Native許可実験、Kit / Pi変更は0。

## Class U未認定項目

**NOT CERTIFIED**。必要な静的検証としてUIの型検査とsource不変を確認しただけで、browserは起動しない。

未認定：Preview表示、Apply承認checkbox、Restore Preview / Backup ID、Conflict / committed-but-unverified表示、disabled stateの操作、既存Settingsとの共存、focus / source変更時の破棄、多重clickやnetwork不明時の表示。

Class Lの結果分類・receipt拒否を、画面操作の合格として流用しない。Browser実行境界の別受入後に、source-only UI＋合成API responseで検証する必要がある。Production buildも今回の対象外。

## 本番gate OFFの確認

- `server/index.ts`の`createKitSetupBridge({mutationsEnabled:false,...})` literalを確認。
- 既存BridgeのdefaultはOFF、receipt発行・新4操作にgateがあり、通常HTTP / env / UIから切替できる入口は追加していない。
- UIの`canCommit=storageEnabled&&ownerAuthorized...`とdisabled処理は変更していない。
- 新Class LのOFF caseと既存Phase 1 regressionで、ownerが存在してもstorage API未到達を確認。
- `mutationsEnabled:true`は既存のtest DIに対してだけ使用し、loaderは純API doubleを返す。本番compositionをONにしていない。

本番候補・Legacy fail-closed・owner境界・exact token・Execution Ready=falseを含む対象外40 source filesは開始時と同じ。`tests/kit-setup-storage.test.ts` / Native helperも同じbytesのまま。

## 実設定・credentialへのアクセス有無

今回管理した検証経路で、実ユーザー設定read / write、実credential取得・hash、実backup / Pi session / 実Run DB読取は0。実Kit Native mutation、実HTTP server、アプリLLM / Logfare API呼出も0。

- API double用package metadata、Recovery record、authorityはすべて合成。JWT署名keyは新規生成したメモリ内synthetic keyで、値を出力・保存していない。
- 元のローカル設定やIncidentコピーは調査せず、実データをfixtureへ取り込んでいない。
- 正式S0入口以外でテストを実行していない。公式Node資料のpublic fetchは仕様調査であり、隔離test processのnetworkとは別である。testからの外部通信は0。
- managed read-only review childは限定static sourceだけを読み、テスト・Kit・Piを実行していない。分類は親が実際のNative依存箇所（G2 / G4 / G6の成功終端、Recovery saveの同期）を照合して確定した。
- OS全体や無関係processまで監査したという主張ではない。

証拠root：`C:\Users\leade\AppData\Local\Temp\pi-console-p2v0-0a68ac50-0d92-4640-b097-03cd341664ef\`

主要metadata：`before-code.json` / `before-untracked.json` / `before-status.txt` / `originals/`、`class-l-first.log`、`typecheck-summary.log`、`preservation.json`。Class L実行rootは`C:\Users\leade\AppData\Local\Temp\pi-console-test-s0-FghaOn\`で、`result.json`は`classL:PASS / classN:NOT CERTIFIED / classU:NOT CERTIFIED / nativeTestsExecuted:0`を明示する。

## 既知Incidentの状態

**Incident A / Bは未解決のまま。** 本分離とClass Lの成功は、過去のコピー・読取・書込を取り消さず、過去read 0を遡って認定しない。元設定・credential・backupの内容、部分値、hashを新たに取得していない。調査・復旧・秘密変更は別承認の対象。

Phase 1 PARTIAL、S0 PARTIALをこの分離だけで全体PASSへ変更しない。Phase 2はNative / UI受入未完了のためBLOCKを維持する。

## 次の最小作業

**本報告の受入判断。検証分離は完了したため、ここで停止する。**

今後の再開条件を分ける：

1. **論理候補の開発**：別の明示承認の範囲で、S0とClass Lを使って進められる。Native保存を前提にしない。本番gateはOFF。
2. **Native受入**：独立OS隔離の設計・権限・network遮断・static artifact・synthetic sourceを先に承認する。環境作成や試験は今回自動開始しない。
3. **UI受入**：browser実行境界を別途受け入れ、Class Uを検証する。
4. **本番Apply / Restore有効化**：Class N / Uを含む統合受入と、別の明示的有効化承認が必要。V0のPASSは有効化承認ではない。

Native実験、VM / OSユーザー作成、browser、Kit変更、実設定調査・復旧、Logfare live、Easy Run、push / publish / release / deployは行わない。

**Verification Partition: PASS / Class L: PASS / Class N: NOT CERTIFIED / Class U: NOT CERTIFIED / Phase 2: BLOCK維持 / Incident A・B: 未解決 / Live execution: 未実施。**
