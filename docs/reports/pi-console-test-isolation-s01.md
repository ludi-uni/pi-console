# pi-console Test Isolation S0.1

## Executive Summary

| Item | Result |
|---|---|
| **S0.1 Isolation** | **PASS** |
| **TypeScript** | **PASS**（TypeScript 5.9.3、compiler exit 0） |
| **S0全体** | **PARTIAL**（型検査BLOCKは解消。未認定test入口・全suite・workerの対応を今回拡張していない） |
| **Incident A / B** | **未解決状態維持** |
| **Phase 2** | **BLOCK維持**。Apply / Restore未実装、製品実装再開なし |

正式入口で実行できた。

```powershell
pwsh -NoProfile -File scripts/test-isolation.ps1 -Suite typecheck
```

最終結果：既存S0回帰 **25 PASS / 0 FAIL / 0 SKIP**、追加S0.1 **8 PASS / 0 FAIL / 0 SKIP**。typecheck入口では既存境界6件も再実行するため、その入口のテスト合計は14件。重複を除いた受入テストは33件である。

compilerの`deniedIO` / `deniedProcess` / `deniedNetwork` / `nodeChildren` / `writeRequests`はすべて0。静的入力と合成dataの内容・構成は不変。型検査条件や製品ソースは変更していない。

委譲、外部ダウンロード、追加install、隔離外の`tsc`実行は0。実設定・credential・backupは調査対象にしていない。

## 変更ファイル

| Path | Change |
|---|---|
| `scripts/test-isolation.mjs` | 既存typecheck BLOCKを隔離compiler起動へ置換。静的入力inventory、固定cwd、キャッシュ無効化、終了分類、前後のsource/data照合 |
| `scripts/test-isolation-boundary.mjs` | compiler policyがある場合だけ、検証済みdirectory metadataと確認済み不在情報を使用。未知の既存dataは拒否。write要求と安全な拒否理由を記録 |
| `scripts/test-isolation-preload.mjs` | 安全な固定形式の`S01_*`拒否コードも出力可能にする |
| `scripts/test-isolation-typescript.mjs` | 新規。現在のtsconfigの入力条件確認、静的依存inventory、compiler Preflight、終了分類。compiler自体はimportしない |
| `tests/test-isolation-s01.test.mjs` | 新規。合成負試験、実TypeScript診断control、キャッシュ無効化確認 |
| `docs/reports/pi-console-test-isolation-s01.md` | 本報告 |

`test-isolation.ps1`、既存S0負試験、`package.json`、lockfileは変更不要だった。製品Backend / Settings UI / Phase 2 compatibility候補 / Kit本体 / TypeScript製品ソース・型定義は変更していない。

## TS18003の原因

Gate Aでは、静的な`tsconfig.json`、TypeScript実装、S0の既存記録を確認した。隔離外compilerは起動していない。

TypeScript `_tsc.js`の`getAccessibleFileSystemEntries()`は、`fs.readdirSync(...,{withFileTypes:true})`が例外を投げると、例外を再送せず**空のfile/directory集合**を返す。`matchFiles()`はその結果から`include`を評価する。このため、directory列挙の拒否が「入力なし」のTS18003へ見える。

現在のS0 policyを変更しないmetadata-only probeでは、次を確認した。

| Probe | Result |
|---|---|
| repo rootのNative read permission | false |
| repo rootの`statSync` / `readdirSync` / `realpathSync` | 3操作とも拒否、理由`native-metadata` |
| `server` / `shared` / `web` / `tests`の同3操作 | 成功 |
| probe中のcompiler起動 | 0 |

したがって、現在のS0で特定した原因は**repo root metadataの不足により、include探索へ入れないこと**である。source fileだけの許可では足りない。

過去のS0試行はTS18003と拒否2件を記録しているが、操作別の拒否先を残していない。**当時の2件の厳密な内訳まで復元・断定したわけではない。** 今回は現在の境界で不足を再現し、その必要metadataを特定した。

他の候補との区別：

- `tsconfig`自体は存在し、`extends` / `files` / `references`はない。
- `include`は4つのsource directory globと2つのroot `.ts` file。source directory本体の列挙は成功した。
- 型定義packageの許可も必要だが、これは入力発見後の解決段階の不足であり、TS18003と混同しない。
- S0はtest cwdを合成dataへ固定していた。S0.1のcompilerはrepo cwdと絶対`--project`を固定し、cwd不一致なら開始しない。
- rootの`vite.config.ts` / `playwright.config.ts`も既存source inventory外だったため、明示追加した。

## TypeScript入力探索の実際

既存tsconfigは次の条件である。

- `module` / `moduleResolution`: `NodeNext`
- `include`: `server/**/*.ts`、`shared/**/*.ts`、`web/**/*.tsx`、`tests/**/*.ts`、`vite.config.ts`、`playwright.config.ts`
- `types`: `node`、`vite/client`
- `lib`: `ES2022`、`DOM`
- `strict: true`、`skipLibCheck: true`、`noEmit: true`
- `extends` / `exclude` / `files` / `references` / `typeRoots` / `incremental` / `composite`: 指定なし

TypeScriptの元の`matchFiles`、NodeNext module/type-reference解決、package metadata解釈をそのまま使用する。CompilerHost差替えや独自language/package Resolverは作っていない。`include`をfiles一覧へ置き換えたり、`noResolve`を設定したりしていない。

metadata対策：

1. trusted launcherが、既存scanで発見した静的fileとdirectoryについてlink ancestryを検証する。
2. 明示directoryの実metadataとentryの名前・種類を起動前にsnapshotする。
3. compiler processはそのmetadata viewを使えるが、file内容のreadは従来どおり明示manifestに限定する。列挙結果も許可されたfile/directoryに限定する。現在のincludeに一致する実際の`.ts` / `.tsx`は既存scanがすべて列挙する。
4. TypeScriptが通常行う拡張子候補や未存在`package.json`のprobeには、実entry一覧で不在を確認できた場合だけENOENTを返す。**存在する未知fileを不在に偽装しない。**
5. NodeNext / standard-lib置換探索の祖先`node_modules`は、起動前metadataで**不在と確認できたnamespace 2件だけ**を不在として扱う。存在した場合は内容を探索せずBLOCKする。ユーザーHOMEのglobal package探索は追加しない。

これにより、repo全体のNative recursive read権限を追加せず、TypeScript自身の探索を成立させた。追加負試験で`process.permission.has('fs.read', repo) === false`のままroot metadataを利用できることを確認した。

## 新たに許可した静的入力

| 分類 | 方針 |
|---|---|
| Project source | 既存の明示source roots / extensionsを維持。rootの上記2 `.ts`だけ追加 |
| tsconfig / extends | `tsconfig.json`のみ。現在extendsなし。新しいextends等は黙認せずPreflight BLOCK |
| TypeScript compiler | 導入済みの`typescript/lib/tsc.js`、`_tsc.js`、`typescript.js`をread-onlyで許可 |
| 型定義 | project packageの宣言済みdependencies / devDependenciesと、導入済みdependency / peer / optional closureの`.d.ts` / `.d.mts` / `.d.cts`のみ |
| package metadata | 上記の実在するpackage範囲内の`package.json`のみ |
| directory metadata | 上記静的入力に必要な実在directoryの検証済みsnapshotのみ |
| 実設定・credential | 拒否 |
| 未知のdata file | 拒否 |

存在しないoptional / peer packageを推測で追加せず、repo外へfallbackしない。直接依存の欠落はPreflight BLOCK。既存scanを拡張しただけで、汎用探索engineは追加していない。

最終inventory：宣言済みpackage closure **127**、重複を除く静的file **1,290**。

| Kind | Unique files |
|---|---:|
| Project側の既存静的source / config | 434 |
| dependencyの型定義 | 719 |
| dependencyの`package.json` | 134 |
| compiler実装JS | 3 |

metadata snapshotは303 directories。compiler結果の`staticFiles:1417`は既存`add`処理の重複を含むentry数であり、重複除去後の数と区別する。全file内容をTypeScriptが読むという意味ではない。

必須seedはconfig、compiler entry、Node / Viteの型入口、ES2022 / DOM lib。manifest・実在確認に欠落があればcompiler前に拒否する。

## 許可しなかったdata領域

- 実Pi AgentDir / sessions、実HOME、実Console data、実Kit local configuration
- credential、auth、settings、`.env`、backup等のdata内容
- repo source directory内の任意JSON
- 許可されていないpackage metadata / 型定義 / 実行JS
- `node_modules`全体の無条件read、repo全体の無条件read
- symlink / junction / realpathによる許可root外への逸脱

静的dependencyの型定義は型検査入力であり、runtimeのpackage codeを実行しない。例外は固定した既存TypeScript compiler実装3 filesだけである。

metadata view・不在情報はtypecheck policyがある場合だけ使用する。通常S0 testの許可範囲は広げていない。

## Compiler起動方式

正式PowerShell bootstrapを再利用する。

1. `-NoProfile`のPowerShellが親envを消去してNode launcherを起動。
2. launcherが新規所有root、nonce、合成HOME / USERPROFILE / Pi AgentDir / sessions / Console data / TEMPを作る。
3. 静的入力inventoryとPreflight成立後、Native permission flags、既存preload、I/O guard付きのNodeを開始。
4. compilerのcwdは`D:\Develop\pi-console`、entryは導入済み`node_modules/typescript/lib/tsc.js`に固定する。
5. preload設置後の小entryが、cwd、config、必須静的入力、元config条件を再確認する。
6. その後だけ、元CLIへ`--noEmit --project <absolute tsconfig>`を渡してimportする。

networkと未管理processの拒否、sealed child envを維持した。追加install、独立server、別test engineはない。

TypeScript条件は元configから変更していない。`strict`、`include` / `exclude`、`skipLibCheck`、`noResolve`、型定義内容も変更なし。incremental / composite等のwrite-producing条件が将来入った場合はPreflight BLOCKする。

**Node compile cache**は`NODE_DISABLE_COMPILE_CACHE=1`をNode起動前から固定し、欠落時はPreflight BLOCKする。負試験では実Nodeの`enableCompileCache().status`が`DISABLED`であることも確認した。これはV8実装cacheの無効化であり、型検査条件の変更ではない。

## 隔離と型検査の独立判定

| Observed state | Isolation | TypeScript / exit |
|---|---|---|
| 境界成立、compiler正常終了、診断なし、副作用なし | PASS | PASS / 0 |
| 境界成立、実型診断あり | PASS | FAIL / 元compiler exit 1または2 |
| 入力不足、Preflight不成立、許可外I/O要求 | BLOCK | BLOCK / 78 |
| compiler起動不能 / timeout / 証拠不足 | BLOCK、Execution BLOCK | BLOCK / 78 |
| source / 合成data照合不一致 | BLOCK | 元のcompiler結果は残し、launcherは78 |

TS18003 / TS5058 / TS5083 / TS2688 / TS6053の静的入力不足も通常の型不整合と分けてBLOCKする。元診断は標準streamへ変更せず返し、報告用には診断コード・終了値だけ抽出する。製品診断のraw本文は報告証拠へ永続化しない。

本当に型エラーが出る完全合成controlを実TypeScript APIで検査し、**TS2322**を取得した。正常controlは診断0。この実診断と、exit / countersに対する分類assertionにより、型FAILを隔離FAILへ混同しないことを確認した。

## Negative Tests

追加S0.1は**8件PASS**。

| Group | Evidence |
|---|---|
| 必須static inputの欠落 | config / compiler / 型入口 / lib入口をmanifestから外した各Preflightを拒否。compiler starts 0 |
| tsconfig欠落・不正extends | 所有合成projectで実managed child 2件を拒否、compiler starts 0 |
| 許可外package metadata・型定義・禁止data filename | 所有canaryの`package.json` / `outside.d.ts` / `models.local.json`へのreadをAPI前拒否。存在しないrepo側禁止filenameへのreadも拒否 |
| source directory junction | 所有dataのjunctionを実inventory用metadata helperが拒否 |
| NODE_OPTIONS・network・write | 合成envの汚染拒否、child起動前拒否、fetchと外側canary write拒否 |
| source directory metadata | repo-wide Native readなしで実source entriesを発見、確認済み不在fileはfalse |
| compile cache | 実NodeでDISABLEDを確認。flag欠落はPreflight拒否 |
| 実型診断・終了分類 | 合成正常control診断0、不正control TS2322。Preflight / input / execution / denialを別分類 |

追加負試験processの最終カウンター：`deniedIO=6`、`deniedProcess=1`、`deniedNetwork=1`、`nodeChildren=2`。`writeRequests=9`は合成fixture作成・control更新・意図した拒否writeを含む。compilerのカウンターとは別である。

共通S0の実failed-Preflight process 4件でもbody 0を再確認した。負試験に実設定・実credential・実backupを使っていない。

## S0 Regression

正式入口：

```powershell
pwsh -NoProfile -File scripts/test-isolation.ps1 -Suite orchestrator -KitCode D:\0_my_folder\ludi-agent-kit
```

| Target | Result |
|---|---:|
| Isolation Preflight / I/O / Managed Child | 6 PASS |
| Phase 1 Kit Setup Backend | 7 PASS |
| Phase 2 Compatibility Synthetic Fixture | 7 PASS |
| 選択済みOrchestrator Settings | 1 PASS |
| 選択済みOrchestrator Models | 4 PASS |
| **合計** | **25 PASS / 0 FAIL / 0 SKIP、exit 0** |

通常の統合test process 4件の拒否カウンターはすべて0。これらのtestが合成fixtureを作るwriteは許可内であり、compiler write 0とは区別する。

既存の負試験6件は従来どおりI/O 41、process 11、network 8の意図的拒否を確認。managed descendants 2件も各I/O 1件を拒否した。SKIP化やtest body削除はない。

## Typecheck Result

最終正式実行：**TypeScript 5.9.3 / exit 0 / diagnostics 0**。

```json
{
  "isolation": "PASS",
  "typescript": "PASS",
  "compilerExit": 0,
  "diagnosticCodes": [],
  "counters": {
    "deniedIO": 0,
    "deniedProcess": 0,
    "deniedNetwork": 0,
    "nodeChildren": 0,
    "writeRequests": 0
  },
  "sourceUnchanged": true,
  "syntheticDataUnchanged": true
}
```

compiler本体の起動はPreflight後に1回。型エラー修正、tsconfig変更、対象file一覧の差替えは不要だった。

最終typecheck root：

`C:\Users\leade\AppData\Local\Temp\pi-console-test-s0-qthvb5\`

最終S0 regression root：

`C:\Users\leade\AppData\Local\Temp\pi-console-test-s0-4cGWIB\`

集約metadata：

`C:\Users\leade\AppData\Local\Temp\pi-console-s01-evidence-48299785-09c0-4923-9c06-15b17c2b59a0\`

主な証拠は`gate-a-metadata.log`、`typecheck-final-accepted.log`、`s0-regression-final.log`、`static-inventory-summary.json`、`preservation.json`。各rootの`compiler-result.json` / `result.json`も安全な集約結果である。

## Security / Side Effects

今回管理したprocessと対象I/O経路の観測：

| Item | Observed |
|---|---|
| 実ユーザー設定read / write | 0 / 0 |
| 実credential取得 | 0 |
| 外部API / LLM / Logfare呼出 | 0 |
| 実Kit checkout全体のcopy | 0 |
| 不明processの起動 | 0 |
| 未管理worker委譲 | 0 |
| 最終compiler write要求 | 0 |
| 最終compiler前後の静的入力・合成data | 不変 |

### Development findings

- 初期metadata probeの拒否は、意図したGate Aのdirectory metadata確認であり、compilerや実設定への試験ではない。
- 最初の追加負試験では、restricted helperが検証済みrootより上の祖先metadataまで再確認していた。compiler import前に拒否された。S0と同じく、trusted launcherで全祖先確認、restricted processでは検証済みrootまで再確認する方式へ修正した。
- 最初に通ったcompilerはexit 0・全拒否0だったが、合成data照合が不一致となりlauncherは78で停止した。所有`data/tmp/node-compile-cache/`にcache 1 fileを確認した（metadataのみ）。導入済み`typescript/lib/tsc.js`が`enableCompileCache()`を呼ぶことを静的sourceで確認した。
- これは許可内の合成TEMPへのnative cache writeであり、実設定へのwriteではない。内容を報告証拠へ収集せず、依頼で許可されたcache無効化を追加した。最終版ではengineのDISABLED確認と、data不変照合の両方がPASSした。
- **JS側write counterが0でもnative cache副作用があり得たため、counterだけで不変を判定していない。**

開始時：pi-console `main` / `0204efe24e08f368739bc85e12f5ab769be1a9f1`、Kit `master` / `e2a584fd482c099ec8fa8c6181e56ec9e32cd740`。dirty / untracked metadataを保存した。開始時source 37 filesのうち変更対象3 filesを除く**34 filesはhash一致、予期しない差異0**。既存untrackedの欠落0。Kit HEAD / statusも不変。`git diff --check`はPASS（既存CRLF警告のみ）。

hash対象は既知sourceと所有合成fixtureだけ。実設定・credential・実backup・実sessionをコピー・hash化していない。未知の一時領域を削除せず、Incidentの調査・復旧を行っていない。

## Remaining Limitations

- OS sandboxやOS全体の監査ではない。無関係なprocess、悪意あるinternal binding / native code、外部processによるsymlink置換競争を防いだとは主張しない。
- metadataは起動前snapshotであり、同時編集中のfilesystemの厳密snapshot / CASではない。既存S0のtrust boundaryを維持する。
- 現在のJSON tsconfigと入力形状を認定した。将来のextends、references、typeRoots、入力glob、resolution条件、cache-producing設定の拡張は黙認せずBLOCKする。
- metadata / 型定義inventoryは、宣言済みの導入済みdependency closureを単位とする有限の静的許可であり、言語上の最小file単位へ精密化する独自Resolverではない。
- repo祖先に外部`node_modules`が存在する環境は、内容を調べずBLOCKする。globalな型定義やpackageへのfallbackは認定しない。
- Windows / PowerShell 7 / Node 24.22.1 / TypeScript 5.9.3で確認。別runtimeへの安全なfallbackは追加しない。
- 全suite移行、browser / native / OS acceptance、未管理worker入口は未実施。通常の非隔離`npm test`のfail-closed契約は維持する。そのためS0全体の認定を今回の限定PASSへ統合せずPARTIALとする。
- Incident A / Bの過去の状態は、今回のPASSで解消・遡及認定しない。

## S0の次に必要な最小作業

**本報告の受入判断**。型検査入口について追加実装は不要で、ここで停止する。

将来必要なら、未認定test入口1つの接続範囲、またはtsconfig変更に対応する最小policy更新を別依頼で決定する。全suite移行、browser / native / OS acceptance、Phase 2 Apply / Restore、compatibility製品修正、Kit変更、実設定調査・復旧、実LLM / Logfare live、push / publish / deploy / releaseを自動開始しない。

**S0.1 Isolation: PASS / TypeScript: PASS / S0全体: PARTIAL / Incident A・B: 未解決状態維持 / Phase 2: BLOCK維持。**
