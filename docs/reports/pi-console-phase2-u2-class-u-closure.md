# pi-console Phase 2-U2 — Class U Final Closure

## Executive Summary

**U2: PASS。Class U Core: PASS（指定 Windows Sandbox の Edge / Synthetic API 限定）。** R3-R6 の Browser bundle をバイト同一で再利用し、最終 Driver で既存 Case 0〜25 を順番に1回実行した。その後、同じ Browser bundle / Driver で独立した C1〜C4 を実行した。Class N は開始していない。

| Gate / 分類 | 今回の結果 |
|---|---|
| A — 環境・成果物・source | PASS |
| B — 既存 GUI 一括回帰 | **26 executed / 26 PASS / 0 FAIL / 0 SKIP** |
| C1 / C2 / C3 / C4 | **それぞれ PASS** |
| D — Class L / TypeScript | **今回 42 PASS / TypeScript PASS** |
| E — 残 coverage / 引継ぎ | PASS（下記に明記） |
| Class U Extended / Visual | **PARTIAL** |
| Class N / Phase 2 | **NOT CERTIFIED / BLOCK 維持** |
| Incident A / B、U1.6 Host 逸脱 | **未解決** |
| Live Execution | **未実施** |

## Revalidated Environment / Artifacts

- Console: `main` / `0204efe24e08f368739bc85e12f5ab769be1a9f1`。開始時 tracked dirty 29件、untracked 1418件（全ファイル展開）。Kit: `master` / `e2a584fd482c099ec8fa8c6181e56ec9e32cd740`、tracked dirty 12件、untracked 3件。両 HEAD を終了時に再照合し、既存の変更は破棄していない。
- 開始・終了の `wsb list --raw` は指定の `98cebe0d-dcae-4dfe-9dd5-b18c4e69c1b6` 1件。E0.2 `.wsb` の SHA256 `D9F31999DC18AE0E8D7BC13FCA1CD94071C3EF647C8FE12189D68E3CC7FB48E0` は既報と一致。Networking / Clipboard / vGPU / AudioInput / VideoInput / PrinterRedirection 無効、ProtectedClient 有効の設定、共有1件 `ReadOnly=true`。
- Guest で非loopback経路 / default route / 外部 Up adapter / SMB mapping / network drive がないこと、共有 canary の write-open 拒否と既知 hash を確認。終了時も経路・canary を再確認。管理 marker `32000` / `32400`。ProtectedClient 内部適用や全 OS I/O・packet 監査は認定外。
- Node 24.22.1（固定 exe SHA256 `D702DAA815EABBFF763C7D3808E235CF031CF2CA70211B56847BC72F51E240E5`）。Playwright Test / playwright / playwright-core 1.63.0、固定187ファイル manifest `CF80D7324B85111F543BA835C55577BF72C5AC581F182E4EC9BA5518780FAFB2`。esbuild-wasm 0.28.2、固定17ファイル manifest `0EB5992FA35D1655470B60F3F52B803789F1EEC969068730BFA8E571633F2B39`。各ファイルの hash / size を確認。
- 既存 Edge exe / DLL は Guest の R3-R6 identity に一致。実ブラウザーは Edge `157.0.4341.60`。Guest Node の環境は clear してから private HOME / APPDATA / TEMP / cache を設定し、各ケースは新しい Guest-private profile を使用。Browser download 無効、代替 Browser なし。
- R3-R6 Stage の Browser inputs / artifact、metafile、旧 Driver と実行 manifest を再照合。現 repo の `web/LocalOwner.tsx` は `8379141361D307C2ED66A1B27384BF67EEF3227C7E1506D4810FBB60D479F8D8`、`web/KitSetupSettings.tsx` は `FB53F18CFB9AF184E3E600689F77E2D54EE363FDC9AB3973C3E42328116DC435` で R3-R6 と一致。Browser staging 固有の `package.json` と `build-contract.json` は製品 manifest ではない。`server/index.ts:53` の本番 `mutationsEnabled:false` は保持。

## Current Browser / Driver Provenance

Browser は再ビルドせず、R3-R6 の 37 inputs / JS2＋CSS2 の受入済み成果物を再利用。R3-R6 の実行 manifest と比較して、今回提供した全 static HTML / JS / CSS と static manifest が同一バイトであることを確認した。failed 案内、LocalOwner の passive expiry、timer / stale response guard を含む。

| Artifact | SHA256 / fingerprint |
|---|---|
| Browser source fingerprint | `C7EB18915B99AC68F2C1D781E4A8B66830906E6B3D043D3764B5051A0ED79DF7` |
| Browser metafile | `8D9EBCF562751D2ADDE9A5251835F379A7DD9151D90DF3BA1F626A5A2CA7DFCB` |
| Browser artifact manifest | `2E1F5BCE59F23A5AE41CA472340B97F9E7C5CD48B54E99F05A146A31B4E12440` |
| U2 Driver source fingerprint | `4A2D41026AEF3FB6D90C5BDBC21BC371D8EE263C33E2410B1785E7BEEB41DA56` |
| U2 Driver | `DB528AAF99E9A1F17D01A2A30A1DDD5D08BE036015F4EFF693B4651105D3C617` |
| U2 Driver metafile | `4925F856526A4BCB43A59656B169AB400ECD6504A737AA9B33F7BEC2AC33847B` |
| U2 execution manifest | `9B39F66B8D5A6B44749CDEAAF93DA27198FACB708B66BD24FEDAD64E2BF19225` |

Guest の既存 WASM CLI / build options で Driver を1回だけ生成（compiler exit 0、marker `30300`）。metafile は4 inputs / 1 output。Driver の外部 import は `node:fs/promises`、`node:path`、`node:crypto`、`node:url`、`node:assert/strict`、`@playwright/test` の許可集合内。Browser / Driver に Backend / Kit runtime の混入なし。18ファイルの execution manifest を両 Gate の実行前後に照合し、Gate 間の Driver / metafile / manifest hash も一致した（`32400`）。表の新規 hash は Guest 実ファイルと照合済み（`32410`）。

テスト変更は `tests/helpers/kit-setup-ui-{shared.ts,static-runner.mjs,u2-cases.ts}` に限定。Case 0〜25 の定義ブロックは R3-R6 の受入済み snapshot と一致。index・assertion・timeout は維持し、SKIP なし。旧ケースへの fixture 応答は変更なし。追加の完全合成 Backup ID は C2 のみ有効。追加ケースは Driver の range 選択 26〜29 に分離した。

## Existing 26-Case Consolidated Result

**Gate B: PASS。** `--case-range=0:25` の1回で index 順に全件実行。26 executed / 26 PASS / 0 FAIL / 0 SKIP、実 Node exit 0。未実行ケースなし。D1 PASS、予期しない static/API・外部 request・WebSocket・pageerror 各0。全 context が正常 close、今回所有の Edge 残留0。既存の D1 拒否プローブは意図した負の検査であり、予期しない request に含めない。合成 API のみ。marker `32200`。

基本 Apply / Restore、結果分類・異常系、Receipt / Identity / Revision / digest、Preview 失効、実 LocalOwner と expiry、Legacy / Canonical、390×844 / 1280×900 の DOM overflow 検査を同一 bundle で確認した。過去の個別 PASS を今回の回帰件数には使っていない。

## C1 Apply → Restore Approval Separation

**PASS（Case 26）。** `C1_APPLY_APPROVED` → `C1_RESTORE_NEEDS_PREVIEW` → `C1_RESTORE_NEEDS_OWN_APPROVAL`。合成 Owner / storage ON で Apply Preview の2つの承認を揃えた。バックアップ一覧から Restore に切り替えると旧 Preview・承認は消え、Restore 専用 Preview 前の commit 導線はない。専用 Preview 後も両承認は未選択で、どちらか一方だけでは Restore 不可。mutation request 0。

## C2 Backup ID Change Invalidation

**PASS（Case 27）。** `C2_BACKUP_A_APPROVED` → `C2_CHANGE_INVALIDATES_A` → `C2_B_REQUIRES_FRESH_PREVIEW_AND_APPROVAL`。A の Restore Preview と両承認を作成後、B を選ぶと旧 Preview / 承認 / commit 導線が消えた。B の Preview に B の正確な ID、base revision / plan digest を確認し、再度両承認が必要。A の receipt を B の操作に利用できる導線はなく、mutation request 0。実バックアップにはアクセスしていない。

## C3 Reauthentication Approval Invalidation

**PASS（Case 28）。** `C3_SESSION_A_APPROVED` → `C3_EXPIRED_A_UNMOUNTED` → `C3_SESSION_B_CANNOT_USE_A` → `C3_SESSION_B_REQUIRES_NEW_APPROVAL`。実 LocalOwner で session A に承認済み Apply Preview を保持した状態から、次の合成 status read の 401 で認証表示と Setup が消えた。同じ画面で完全合成 one-time claim により B を確立しても、A の Preview / receipt を使った commit 導線や承認が復活しなかった。B の新 Preview と2つの独立承認が必要。mutation request 0。これは再認証境界の検査であり、受動的期限切れは既存 Case 25 で別途確認した。

## C4 Unsupported Run / Resume

**PASS（Case 29）。** `C4_OWNER_READ_ONLY` → `C4_OWNER_STORAGE_ON`。実 LocalOwner の認証済み表示で storage OFF / 合成 ON の双方を確認。Setup は `Execution support: false`、`Certification: not-certified` と表示し、Easy 実行は無効と案内。対象 Setup / Owner 画面に操作可能な Run / Resume の button / link / menuitem や実行用 API request は確認されなかった。Setup API は show / options のみ、未知 API・想定外 POST・mutation 各0。既存の別機能や全製品画面の Run 認定ではない。

C1〜C4 は `--case-range=26:29` の1回で 4/4 PASS、実 Node exit 0、marker `32300`。各ケースの完了 Step を個別に再照合（`32400`）。D1 PASS。全ケースで予期しない request / pageerror / mutation 各0、正常 close、所有 Edge 残留0。C は UI の失効と操作境界を無送信で検査し、receipt の一回性と mutation DTO の exact identity / revision / digest は B の既存 Apply / Restore assert を保持して検査した。実 Backend 認可の代用ではない。

## First Failure

必須 Gate の FAIL なし。GUI の失敗診断、未実行ケース、修正後再実行、別 Browser fallback は該当なし。

## Class L / TypeScript Regression

指定の正式 S0 コマンドを `phase2-logic`、`typecheck` の順に各1回だけ実行。R3-R6 の資格確認済み OpenJS Node selector を使用し、Host の任意 Node / tsx / tsc / npx は使用していない。

- **Class L / S0: 42 PASS（6 preflight + 36論理）、0 FAIL / 0 SKIP、wrapper exit 0。** 論理 run の denied I/O・process・network・Node child はすべて0。意図した負の guard probes は別計上。失敗 preflight の test body 実行0、fixture / synthetic canary 不変、Native tests 0。
- **TypeScript: PASS、wrapper / compiler exit 0、compiler diagnostic 0。** Compiler の denied I/O・process・network・Node child・write request はすべて0。Compiler source / synthetic data 不変。Node の既存 permission flag に関する runtime warning は compiler diagnostic ではない。
- `git diff --check` exit 0（既存改行 warning のみ）。Kit の status を保存済み baseline と照合し差分なし。Kit・製品 source / 本番 gate / 既存共有構成の変更なし。

## Class U Core Acceptance

**PASS（Edge / Synthetic API 限定）。** A〜E が成立した。保存の基本操作、結果分類・異常系、receipt と exact identity/revision/digest、Preview invalidation、実 LocalOwner の期限・認証表示境界、Legacy / Canonical、指定 viewport の DOM、C1〜C4 を受け入れる。実ユーザー・実 storage / Backend や他ブラウザーの認定ではない。

## Deferred GUI Coverage

**Class U Extended / Visual: PARTIAL。** 以下は今回の未検証項目。静的確認やスクリーンショットの保存は GUI 実測・視覚 PASS に読み替えない。

- Restore の Before / After / Diff 全詳細。
- Private 情報省略警告の文言・見た目。
- 長い Model ID / digest / Diff / Warning / Restore の全状態を両 viewport で確認すること。
- Screenshot pixels の視覚的受入。
- 日本語 failed 案内の実表示（英語の既存 Case 13 とは別）。

## Security / Side Effects

既存 Sandbox、旧 artifact / 証拠、既存 dirty / untracked を保持。新規 Sandbox 作成・既存 Sandbox 終了・OS policy 変更なし。追加の書込みはテスト source、報告書、既存 ReadOnly 共有の専用搬入 stage、Host 証拠と Guest-private stage / profiles / 結果、および正式 S0 の管理下に限定。Host 共有への Guest 書込みなし。実ユーザー設定 read/write、credential / 実 session 取得、実 Backend、Kit Native 保存、LLM / Logfare live、Easy Run、依存追加・download / install、worker 委譲、push / publish / release / deploy は未実施。Incident A / B と U1.6 の未承認 Host 実行は未解決のままで、遡及認定しない。

証拠の保存先（削除・上書き不要）：

- Host: `C:\Users\leade\AppData\Local\Temp\pi-console-U2-231caf3b-64b7-47eb-bda8-3b4debbaa00b`。`source-pins.json`、`build-wsb.json`、`driver-digests-verified.json`、`gate-b-wsb.json` / `gate-c-wsb.json`、`final-guest-wsb.json`、各 S0 `*-managed-result.json` / `*-managed-execution.log`。初回の raw chunk 転記 `driver-digests.json` は符号変換不備のため証拠に採用せず、`driver-digests-verified.json` を使用。テストやビルドの再実行はしていない。
- Guest: `C:\R5R-Work-89751b36-47cd-4a8d-b85d-bea4c3df065c\U2-231caf3b-64b7-47eb-bda8-3b4debbaa00b`。`verification/` 内に provenance / metafile / execution manifest、`gate-b/` と `gate-c/` に `run-summary.json`、`process-result.json`、`gui-results/result.json`、D1 と各ケースの証拠を保存。

## Class N Handoff

次工程に必要な GUI 側の必須受入は成立した。**Class N: NOT CERTIFIED、Phase 2: BLOCK 維持。** Class U の証拠は Edge と合成 API に限り、Kit Native 保存・実認証・実行・本番 `mutationsEnabled:true` の根拠にしない。Extended / Visual の残りと未解決 incident を上記のまま引き継ぐ。

## Next Smallest Action

ここで停止する。次に必要なのは、オペレーターによる Class N の個別 scope・許可・停止条件の明示判断。Class N、Native 保存、本番 gate 変更、実設定調査、live 実行、公開操作を自動開始しない。
