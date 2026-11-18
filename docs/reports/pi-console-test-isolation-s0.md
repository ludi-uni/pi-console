# pi-console Test Isolation S0

## Executive Summary

| Item | Result |
|---|---|
| **S0** | **PARTIAL** |
| Phase 1事故 / Incident A | 未解決事項を維持。過去の読取範囲・外部流出は未確定 |
| Phase 2事故 / Incident B | 未解決事項を維持。元設定の現在状態・復旧要否はUnknown |
| Phase 2 Apply / Restore | pi-consoleでは未実装・未接続。開発再開なし |

共通launcher、Preflight、Node permission＋I/O hook、管理されたNode child、合成canary負試験を実装した。**最終の単一入口で25 tests PASS / 0 FAIL / 0 SKIP**。通常のKit・互換性・選択したOrchestratorテストは、許可外I/O / process / network試行カウンターすべて0。

ただしTypeScript compilerの静的入力・metadata探索を現在のpolicy内で解決できず、**型検査はBLOCK**。全suite・browser・OS/native受入も移行していない。許可を一律に広げたり、隔離外で型検査を実行したりせず、最終版ではcompiler/test bodyを起動する前にexit 78とする。このためS0全体をPASSにしない。

今回の作業は委譲せず、Incident調査workerも起動していない。実ユーザー設定の内容・ハッシュ・前後比較・復元は行っていない。

## Incident Boundary

- **Incident A**：Phase 1初期fixtureが実Kit checkout全体をコピーした件。S0ではそのコピーや元設定を開かない。
- **Incident B**：Phase 2 workerが実ユーザー`models.local.json`への書込を報告した件。S0では元設定を調査・修復しない。
- 本報告のPASSは**今回の合成検証の限定範囲**だけであり、両Incidentの過去評価を変更しない。
- 参照したPhase 0 / 1 / 2報告書を保持した。事故ログ本文の再収集や、秘密の有無を確かめる追加読取は行わなかった。

開始時の状態：

| Repository | Branch / HEAD |
|---|---|
| pi-console | `main` / `0204efe24e08f368739bc85e12f5ab769be1a9f1` |
| ludi-agent-kit | `master` / `e2a584fd482c099ec8fa8c6181e56ec9e32cd740` |

dirty / untracked一覧を記録し、**既知の製品・テストsourceだけ**を開始状態として保存した。実設定やcredentialは証拠としてコピー・hash化していない。

## Changed Files

| Path | Change |
|---|---|
| `scripts/test-isolation.ps1` | 新規。正式なS0入口。Node起動前に親環境を消去し、必要なOS値だけでNode launcherを起動 |
| `scripts/test-isolation.mjs` | 新規。所有temp、合成環境・Kit、静的source manifest、Preflight、既存`node:test`の逐次起動、結果記録 |
| `scripts/test-isolation-preload.mjs` | 新規。テストmoduleを読む前に再Preflightとguardを設置。不合格はexit 78 |
| `scripts/test-isolation-boundary.mjs` | 新規。path/fixture検査、sync/async/fs.promises/FD/FileHandle/copy等の境界、Node child policy、network拒否 |
| `tests/test-isolation-s0.test.mjs` | 新規。合成canaryの負試験・許可内I/O・子process伝播の検証 |
| `tests/helpers/require-test-isolation.mjs` / `.d.mts` | 新規。隔離入口のassertionと明示static Kit root参照。env flag単独では合格しない |
| `tests/kit-setup.test.ts` | 共通入口を先頭import。hardcoded/環境探索による実Kit fallbackを除去。静的module欠落をSKIPしない |
| `tests/kit-compatibility.test.ts` | 共通入口の先頭import |
| `tests/orchestrator-settings.test.ts` / `orchestrator-models.test.ts` / `orchestrator-start.test.ts` / `orchestrator-decisions.test.ts` / `orchestrator-report-retry.test.ts` | 共通入口の先頭import。既存test bodyは維持 |
| `package.json` | 隔離用test scriptsを追加。通常`test`の既存列挙を残し、先頭preload gateで非隔離実行をfail closedにする |
| `docs/reports/pi-console-test-isolation-s0.md` | 本報告 |

**製品Backend、Settings UI、Phase 2 compatibility候補、Kit本体は変更していない。新依存なし。**

## Isolation Preflight

正式入口：PowerShell 7＋Node 24。実測環境はWindows / Node `v24.22.1`。

```powershell
pwsh -NoProfile -File scripts/test-isolation.ps1 -Suite initial
pwsh -NoProfile -File scripts/test-isolation.ps1 -Suite kit -KitCode D:\0_my_folder\ludi-agent-kit
pwsh -NoProfile -File scripts/test-isolation.ps1 -Suite orchestrator -KitCode D:\0_my_folder\ludi-agent-kit
```

npm aliases：`test:isolation`、`test:kit:isolated`、`test:orchestrator:isolated`。Kit rootを渡す場合は、例えば`npm run test:kit:isolated -- -KitCode <absolute checkout>`。親の`NODE_OPTIONS`等の状態が不明なときは、上記の**直接PowerShell入口**を使用する。

1. PowerShell bootstrapが`ProcessStartInfo.Environment.Clear()`で継承を消去。`SystemRoot` / `WINDIR` / 最小PATH / launcher用TEMPのみでNodeを開始する。APIキー、token、HOME、Pi設定、`NODE_OPTIONS`、`NODE_PATH`をNode起動前に持ち込まない。
2. Node launcherはbootstrap入口・環境キーを確認。新規の所有temp `pi-console-test-s0-*`とrandom nonce付きowner recordを作る。テストはまだimportしない。
3. `data/`下へHOME / USERPROFILE、APPDATA、LOCALAPPDATA、TEMP / TMP、Pi agent / sessions、Console data、合成Kitを作る。これらは親の値を再利用しない。
4. sourceとdataを分離し、fixture宣言と許可された初期Kit file構成、path整合、symlink / junctionを検査。不明・欠落・曖昧な入力は拒否する。
5. test processのenvをallowlistで新規構築。任意の親envをspreadしない。
6. 各test processのpreloadで同じ条件を再検証し、guardを設置。その後だけ実test moduleをimportする。

owner record / sealed policy / native permission / 正規path / 実I/O guardを組み合わせる。nonceやenv flagだけを隔離の根拠にはしない。

Node CLIの`--test`探索がpreloadより前に行われる挙動を避けるため、所有領域の小entry moduleから、guard設置後に対象testをimportする。テストの登録・assertion・TAP実行は既存の**`node:test`標準harness**であり、独立したtest engineを作っていない。test fileごとに新しい制限付きNode processで逐次実行し、hook/envの汚染を次のfileへ持ち越さない。

## Fixture and Kit Reference

- Kit data：launcher所有の完全合成rootのみ。初期fixtureには合成宣言、package metadata、最小のfake source-inspectorを置く。
- Kit implementation：`-KitCode`で明示したrootの`lib/**/*.mjs`、`adapters/pi/lib/**/*.mjs`とpackage metadataだけ。checkout全体、`routing`の実設定、local settings、credential、backup、run DBをfixtureへコピーしない。
- 正式なKit suiteはstatic rootが未指定・版不一致・必要module不在なら開始しない。installed KitへのfallbackやSKIPはない。
- Phase 1 Backend testは`staticKitCode()`から実装moduleを参照し、設定sourceは自分の合成fixtureを引き続き使う。
- テスト中にenvを変更しても、許可外のdata read/writeは共通guardで拒否される。Pi resolverが実環境を探そうとしても、実設定値の読取を許可しない。

プロトタイプや過去Incidentのfixtureは再利用せず、各runで新しい所有rootを作る。

## File I/O Boundary

### Allowed

- `data/`下の合成fixture read/writeとテスト所有TEMP出力。
- 明示manifestにある静的source fileのread。
- 必要な静的directoryのmetadataと、許可sourceだけに絞ったdirectory listing。

### Enforced

- `fs` sync / callback / `fs.promises`のread/writeを、元APIへ渡す前に検査。
- `open`のflagsを判定し、FDのread/write権限を追跡。未登録FDは拒否する（stdout/stderrへの出力は別扱い）。
- `FileHandle`のmethodも境界を通す。
- `cp` / `copyFile` / `rename`の両端を検査。recursive copyはlinkを含むtreeとdereference指定を拒否。
- `mkdir` / `rm` / `unlink` / stream / file URL / Buffer path等を検査。
- symlink / junction / hardlinkの新規作成をtest APIで拒否。data pathの既存linkも利用前に拒否。
- 通常のESM / require loadにも同期module hookを置き、JSON importによるdata read迂回を拒否。
- `syncBuiltinESMExports()`により、Kitのnamed ESM importsも境界へ結ぶ。
- Node permissionのread/write scopeを併用。writeは所有`data/`に限定。worker / native addon権限は与えない。

静的sourceの全祖先はlauncherが起動前に検査する。制限付きprocessではimmutable source manifest・file自体と、所有data root以下を再検査する。外部processとのsymlink置換競争に対する厳密CASを主張しない。

**実ユーザー設定・credentialへのアクセスを試す負試験は行っていない。** 外側canaryもすべてlauncher所有の合成データである。

## Child Process Isolation

- 正常test processは、同じpolicy / preload / native flags / 新規構築envでのみ開始する。
- testが必要とする子processは、固定した`process.execPath`と所有data内の`.mjs` entryだけを許可する。
- 子processにも同じPreflight / guard / flagsを強制し、現在の`process.env`を無条件に継承しない。
- 任意env override、`--no-permission`等のNode起動flag差替え、shell、fork、Python / PowerShell、worker thread、inherit stdio、junction経由cwd、不明なspawn optionをspawn前に拒否する。
- managed childのtimeoutは最大10秒。unknown processへ自動fallbackしない。
- 新しい開発worker・subagentへの委譲は0。

Nodeの`--allow-child-process`はguard済みの必要なNode childのために使用し、Node自身のSecurityWarningを抑制していない。このflagだけで子processが安全になるわけではない。JS側で引数・entry・env・cwdを検査しflagsを再付与している。

## Negative Tests

最終runの負試験は6 test groups。

| Case | Result |
|---|---|
| HOMEが合成外側環境を指す | Preflight拒否 |
| Pi AgentDir未指定 | Preflight拒否 |
| 未承認Kit fallback先 | Preflight拒否 |
| 合成Kitへ禁止された`models.local.json`を追加 | Preflight拒否（内容は合成） |
| `NODE_OPTIONS` / credential-like env | Preflight拒否 |
| guardに必要なnative起動条件なし | preload拒否、body 0 |
| sync / callback / promises / openによる外側canary read/write | 元API前に拒否 |
| file URL / Buffer / stream / FD / JSON import迂回 | 拒否 |
| 外側sourceのcp / copyFile、rename / mkdir / rm / unlink | 拒否 |
| junction経由read、link作成、recursive dereference copy | 拒否 |
| child envへの外側HOME指定 | spawn前拒否 |
| shell / Python / PowerShell / fork / worker / Node flag差替え | 起動前拒否 |
| network / DNS resolver / UDP / HTTP / TLS / fetch | 通信API実行前に拒否 |
| sync/async managed Node child内でのcanary read | 子でも拒否 |

実際の不合格Preflight processは**4件**、その後のbody実行markerは**0件**。純粋なPreflight関数の負試験も**6件**。無条件PASS / SKIPを隔離の根拠にしていない。

### Counters

最終S0負試験process：`deniedIO=41`、`deniedProcess=11`、`deniedNetwork=8`、`nodeChildren=2`。

managed descendants 2件はそれぞれ`deniedIO=1`、process/network拒否0。したがってこのrunの**意図した合成負試験**では、I/O拒否43件、process拒否11件、network API拒否8件を確認した。これらを実設定アクセス件数や実packet送信件数と混同しない。

通常の統合・回帰test process 4件は、いずれも上記3種類の拒否カウンターが**0**。成功したテストが裏で許可外アクセスを握り潰していても、そのrunをPASSにしない。

## Verification Results

正式入口での最終コマンド：

```powershell
pwsh -NoProfile -File scripts/test-isolation.ps1 -Suite orchestrator -KitCode D:\0_my_folder\ludi-agent-kit
```

| Target | Result |
|---|---|
| S0 Preflight / boundary / child tests | **6 PASS** |
| Phase 1 Backend `kit-setup.test.ts` | **7 PASS** |
| Phase 2 synthetic `kit-compatibility.test.ts` | **7 PASS** |
| Existing `orchestrator-settings.test.ts` | **1 PASS** |
| Existing `orchestrator-models.test.ts` | **4 PASS** |
| 合計 | **25 PASS / 0 FAIL / 0 SKIP、exit 0** |
| 初期合成Kit 3 filesのbytes | unchanged |
| 外側合成canary bytes | unchanged |
| 実ユーザー設定への意図的アクセス | **0**（負試験も合成canaryのみ） |
| 実LLM / Logfare / 外部API | 呼出なし |

この最終runで開始したNodeは、test process 5、失敗Preflight用4、managed descendant 2。PowerShellは正式bootstrapだけで、テストからのshell / Python / PowerShell / workerは0。

### Typecheck

隔離下での最初の型検査試行は、compilerのsource探索がpolicyに適合せず、`TS18003`と拒否カウンター2でBLOCKした。**製品コードの型エラーが確定したという意味ではない。**

静的許可をrepo全体へ広げたまま合格させず、compiler用の未受入policyを最終版から除去した。現在の以下の入口は、compiler / test bodyを起動せず**exit 78**を返す。

```powershell
pwsh -NoProfile -File scripts/test-isolation.ps1 -Suite typecheck
```

隔離外の`tsc`は実行していない。compilerの静的入力manifest / metadata探索の最小整理が残るため、総合判定はPARTIAL。

## Regression Impact

- 製品Backend / UI / Kit source / Phase 2候補を変更していない。
- 選択した既存Orchestrator test 5件を、同じ境界で確認した。
- 既存test bodyは維持。関連7 test filesに共通entry assertionを追加し、Phase 1のstatic Kit参照だけを明示入口へ変更した。
- **通常の`npm test`は、非隔離なら先頭gateで意図的にBLOCKする。** 以前のtest列挙自体は削除していないが、未監査の全suiteを無条件に実行可能とはしない。これは安全上の実行契約変更であり、全回帰PASSではない。
- 全suite、未選択のStart / Decisions / Report Retry、browser、OS acceptanceをS0済みとは扱わない。直接test実行や既存の別test commandもS0検証として認定しない。
- developer用dev / start / build、依存関係は維持。新しいsandbox serverやtest DBはない。

## Evidence and Preservation

最終run：

`C:\Users\leade\AppData\Local\Temp\pi-console-test-s0-V42Lp2\`

- `owner.json` / `policy.json`：テストrootの所有情報・静的policy（credentialではない）
- `data/`：合成HOME / Pi / Kit / Console / TEMP
- `canary/`：許可data root外の合成負試験対象
- `execution.log` / `result.json`：25件の結果、カウンター、bytes不変

開始状態と集約ログ：

`C:\Users\leade\AppData\Local\Temp\pi-console-s0-evidence-ffa82075-4d5f-4b07-9ef3-089c27328c36\`

- `before-code.json` / `before-untracked.json` / `before-status.txt` / `originals/`
- `single-entry-final.log` / `typecheck-single-entry-block.log`
- `preservation.json`

開始時に記録したsource 30 filesのうち、今回のtest/package対象8 filesを除く**22 filesはSHA256一致、予期しない差異0**。既存untracked pathの欠落0。hash照合は既知sourceだけであり、実設定・credential・Incidentコピーのhashではない。packageはS0 script追加とpreload追加を取り除くと開始時JSONと一致する。Kit HEAD / statusも開始時と同じ。未追跡ファイル本文全体の再収集はしていない。

## Limitations

1. **OS sandboxではない。** 同じOSアカウントの別process、悪意ある任意コード、internal bindingを使う回避、未監査native APIまで拘束したとは主張しない。
2. 主対象は、通常のNode fs / module load / child_process / network APIと、今回実行したsource経路。native SQLite、別言語実行、browser OS process、WASI等の受入範囲を拡張していない。
3. Source manifestとowned rootはtrusted launcherが作る。外部processがpolicy/source/祖先を入れ替える競争、悪意ある同一ユーザーへの耐性、OS-wide monitoringは対象外。
4. Node 24 / PowerShell 7の機能を使用し、実測はWindows / Node 24.22.1。未対応環境で通常実行へfallbackしない。
5. 型検査、全suite、browser / native / OS acceptanceは未完了。必要な経路を認定できないときはBLOCKを維持する。
6. S0 launcherを経由しないdeveloper workerやshellは保護されない。今回は委譲なし。将来のworkerへこの保護が自動で伝播するとはしない。
7. 正式bootstrapより外側のnpm / shell / host環境そのものを監査したとはしない。正式な検証入口は`pwsh -NoProfile -File ...`である。

## Remaining Incident Response

Incident A / Bは未解決のまま。元設定の現在値、変更前後、復旧要否をS0の結果から推測しない。元ファイルの読取・部分値・hash取得・復元は今回0。事故調査workerも0。

過去の一時コピーはS0 fixtureとして使っていない。S0の所有tempはすべて新規合成であり、所有不明の一時ファイルを削除していない。実設定の復旧判断は利用者の別作業とする。

## Phase 2 Restart Conditions

S0の限定25件PASSだけではPhase 2を再開しない。

- compiler静的入力policyと必要な追加回帰を、安全境界を弱めず受け入れる。
- workerでテストする場合は、その開始プロセスも正式launcherへ接続し、guard外で実行されないことを別途確認する。
- Phase 2候補を再reviewする。S0はその製品機能の完成を認定しない。
- **Phase 2の別の明示承認**を得る。実設定の復旧承認とも分ける。

## Smallest Next Action

**compilerの静的入力・metadata探索だけを対象にした、隔離型検査入口の限定整備**が次の最小作業。全repo data readやunmanaged processを許可する修正はしない。再開前にその作業範囲を利用者が判断する。

現時点でS0の追加実行を停止する。Phase 2 Apply / Restore、Kit変更、live Orchestrator、Logfare live、実設定復旧、push / publish / deploy / releaseは開始しない。

**S0: PARTIAL / Incident A: 未解決事項維持 / Incident B: 未解決事項維持 / Phase 2 Apply・Restore: 未実装。**
