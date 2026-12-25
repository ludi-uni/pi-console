# pi-console Phase 2-N2 — Native Execution Boundary Qualification

## Executive Summary

**N2: BLOCK。現 Sandbox は Host から隔離されているが、現在の Guest 実行主体では Native 試験の書込みを合成 root に強制できない。** `wsb exec --run-as ExistingLogin` は `WDAGUtilityAccount` の実効 Administrator だった。既存 writer が要求する `pwsh.exe` も、当該 Guest の PATH と既定の PowerShell 7 配置先では見つからず、実体を資格化できなかった。今回の作業は設計・静的確認と読取り専用 metadata 観測で止めた。

## Current Sandbox Identity

- Console `main` / `0204efe24e08f368739bc85e12f5ab769be1a9f1`：tracked dirty 29件、untracked 1421件（個別ファイル展開）。Kit `master` / `e2a584fd482c099ec8fa8c6181e56ec9e32cd740`：tracked dirty 12件、untracked 3件。既存の差分を確認。Kit の下記18 source files に Git status 差分なし。`git diff --check` exit 0。製品の `server/index.ts:53` は `mutationsEnabled:false`。S0 は変更せず、今回再実行していない。
- `wsb list --raw`：指定の `98cebe0d-dcae-4dfe-9dd5-b18c4e69c1b6` 1件。E0.2 config SHA256 `D9F31999DC18AE0E8D7BC13FCA1CD94071C3EF647C8FE12189D68E3CC7FB48E0`。Networking / Clipboard Disable、Host 共有1件 `ReadOnly=true`、Guest 側 `C:\E02-Input`。
- Guest metadata marker `48831`（`40000 + 8831`、WSB client exit 0）：非 loopback route、default route、外部 Up adapter、SMB mapping、network drive は0。`C:` は固定 NTFS。既存作業 root と Node の祖先に reparse point なし。共有 canary SHA256 `7E627B10BA04E29B5B5F503082DABAF9BEF751B06F9FCAA23DE258380C85A579` は既知値と一致。今回は write-open を再試行せず、[N1](pi-console-phase2-n1-native-storage-acceptance.md) の拒否観測と今回の設定・bytes 照合を区別する。既存作業 root に紐づく Node / Edge の残留0。

## Native Writer Requirements

- `adapters/pi/lib/setup.mjs:148,161` の `applySetup` / `restoreSetup` が入口。fresh な plan を既存 code で再計算し、`approved:true`、`cooperatingWriters:true` と exact `planDigest`・Full Source `baseRevision` が必要。Console の test composition で Owner / Kit identity と操作別の一回限りの receipt を扱う。直接 Kit API を呼ぶだけでは Console receipt を検証したことにならない。本番 GUI / HTTP は使わない。
- `setup-store.mjs` は AgentDir 配下の `ludi-agent-kit/configuration/config.json` を正本、兄弟ディレクトリ `configuration-store` に `writer.lock`、`backups/backup-<UUID>/manifest.json`、`stage-<UUID>/ludi-agent-kit/configuration/config.json` を置く。read / list / `lstat` / `fstat`、排他的 `openSync('wx')`、write / `fsyncSync(number)` / close、mkdir、rename、再読込、cleanup を要する。lock / backup / staging の同期と digest・revision 照合は維持する。
- stage の bytes と意味を検証し、rename 後も source digest・意味・context・mode・ACL を検証する。no-op は lock / backup 作成前に返る。書込みが成立しなかった拒否は `blocked`、rename 後または結果が曖昧な場合は `committed-but-unverified`。自動 rollback なし。backup、途中で止まった backup の残骸、cleanup 失敗で残る private stage や stale lock は監査対象。協調 writer の契約であり strict CAS ではない。
- `setup-private.mjs` は祖先を `lstatSync` し、symbolic link 判定、通常 file / directory 以外、複数 hardlink の file を拒否。全 reparse tag や確認後の差替えまで完全に防ぐ保証ではない。Console は Kit root の解決時に `realpath`、Restore 入力に ID allowlist、commit 入力に有限のキーと 64 桁 hex の照合を適用。Kit 側も backup ID を許可形に限定し、manifest 内の source context・列挙された入力 path・digest を照合する。パス検査は OS 境界の代わりにしない。

## Dependency / Source Manifest Candidate

`adapters/pi/lib/setup.mjs` と fixture が参照する `lib/maintenance-exec.mjs` を起点に、リテラル import / re-export を静的にたどった **Kit source 18ファイル**。この範囲で観測した外部 import は Node built-in のみ（`node:child_process`、`node:crypto`、`node:fs`、`node:os`、`node:path`、`node:url`）。これは採用候補であり、実行用 manifest は未作成・未搬入。

- `adapters/pi/lib/`: `setup.mjs`, `setup-store.mjs`, `setup-private.mjs`, `setup-candidate.mjs`, `config-source.mjs`, `effective-config.mjs`, `model-registry.mjs`, `package-install.mjs`。
- `lib/`: `agents.mjs`, `config-view.mjs`, `language-policy.mjs`, `maintenance-exec.mjs`, `maintenance.mjs`, `orchestrator/permissions.mjs`, `orchestrator/policy.mjs`, `registry.mjs`, `resolve.mjs`, `routing.mjs`。
- 別枠で合成 fixture の package metadata、routing、models、decision / maintenance policy、agent 定義を生成する。任意の `*.local.json` は固定の合成 fixture として明示するか、存在しないことを記録。実 checkout の設定・個人 cache は使わない。
- Console 側の候補は `server/adapters/orchestrator/setup.ts`、`configuration-gate.ts` と必要になる静的依存、`tests/kit-setup-storage.test.ts`、`tests/helpers/synthetic-setup-kit.ts`。既存8 groups の補助は S0 を前提とし、Windows ACL subprocess / 祖先 metadata を double にするケースを含む。そのまま別境界で実行できる、または実 ACL を認定できるとは扱わない。将来の writer 受入前に Console 推移依存、承認された test 入口、実 ACL の証拠を別途確定する。FD probe には Kit / Console source 自体を搬入しない。

## Guest Execution Identity

読取り専用の `WindowsIdentity` / `WindowsPrincipal.IsInRole(Administrator)` で、今回観測した主体は `WDAGUtilityAccount`、実効 Administrator **true**、SYSTEM **false**。`ExistingLogin` は現在の既存ログインを使うだけで、専用非管理者 token を指定する経路ではない。WSB CLI のもう一方の `System` は採用しない。将来の Node や子の token は未観測。既存作業 root の owner SID はこの主体と不一致。管理者 token であることを、任意の対象 path で ACL 書換え成功を確認したという意味にしない。`Set-Acl` や追加の子プロセス起動試験は行っていない。

## Guest Filesystem Permissions

`C:\Windows\Temp` の ACL metadata に、ローカル Administrators に対する適用対象の `CreateFiles` Allow ACE があった。これは root 外にも許可候補がある具体例であり、書込み実測や全 ACL の実効アクセス計算ではない。合成 root の ACL、環境変数、作業 directory の固定だけでは、同じ token による絶対 path や子プロセスの書込みを制限できない。Guest 内の広域 write / ACL 操作 / 子の起動を拒否する既存の強制境界は確認できていない。Host 共有の ReadOnly とネットワーク遮断は別の隔離条件として維持する。

## Node Runtime Boundary

- 固定候補：`C:\R5R-Work-89751b36-47cd-4a8d-b85d-bea4c3df065c\runtime\node.exe`、version metadata `24.22.1`、SHA256 `D702DAA815EABBFF763C7D3808E235CF031CF2CA70211B56847BC72F51E240E5`。今回起動なし。将来は同一 executable の path / hash / version / ancestry と、実行主体に対する read/execute-only 保護を再照合する。
- 別承認の候補構成は、権限が検証済みの Guest token、固定の読取り専用 `probe.mjs` と script SHA256、合成 root 内の専用 cwd、有限の input/output manifest、外部経路なし、一回だけ。S0 enforce は変更しない。`--permission` なしの候補では Node の child-process gate（`--allow-child-process` の opt-in 境界を含む）もなくなるため、環境や argv の固定だけでは子を禁止・限定できない。
- 環境は継承せず `SystemRoot` / `WINDIR` / `COMSPEC`、有限 `PATH` / `PATHEXT`、合成 `HOME` / `USERPROFILE` / `APPDATA` / `LOCALAPPDATA` / `TEMP` / `TMP` / `PI_CODING_AGENT_DIR`、不要な compile cache の抑止に限定する候補。`NODE_OPTIONS`、`NODE_PATH`、実 credential、実 HOME は引き継がない。将来の writer は Kit `options.kit/env/home` を明示し、`piAgentDir()` の HOME fallback を使わない。環境値は強制境界ではない。

## Windows ACL Helper

既存 code は `spawnSync('pwsh', ['-NoLogo','-NoProfile','-NonInteractive','-EncodedCommand', …])` で同じ主体の PowerShell 7 を呼ぶ。UTF-16LE の固定 script と JSON stdin の `check` / `protect` を使用。限定環境を渡し、15秒 timeout、exit 0 かつ stdout `PRIVATE_OK` が必須。他は `PRIVATE_ACL_UNVERIFIED` で閉じる。helper は `Get-Acl` と owner / ACE の検査を行い、`Set-Acl` は新設の空 private directory にのみ行う。現 SID、SYSTEM、Administrators を許可し、既存 ACL を修復しない。必要なのは当該合成 path 上の ACL 読取りと、作成した directory に対する owner / DACL 設定権限であり、管理者起動を必須とする契約ではない。

Guest の `Get-Command pwsh.exe -CommandType Application -All` で候補0。`C:\Program Files\PowerShell\7\pwsh.exe` と x86 の同既定位置にもファイルなし。Guest 全域での不存在ではないが、正規 path・version・署名・hash・探索順を資格確認できないので **BLOCK**。metadata 観測に使用した Windows PowerShell 5.1 は代替にしない。Helper を起動・mock 化・導入していない。将来は出所と署名が確認済みの既存実体を事前 pin し、cwd、PATH、環境、モジュール解決を review したうえで正規実体しか選ばれないことを確認する。

## Synthetic AgentDir Layout

未作成の候補。`N` は事前に一意に確定した Guest-private NTFS の合成 root。`S` は別の read/execute-only staging。既存成果物を再利用先として書き換えない。

| 用途 | 候補 |
|---|---|
| 固定 runtime / source / entry | 固定 Node と `S\probe.mjs`。将来の writer 用 source は `S\kit`, `S\console` に分離 |
| cwd / HOME | `N\work`, `N\home`（`HOME` / `USERPROFILE`） |
| App data / temp / evidence | `N\appdata\roaming`, `N\appdata\local`, `N\temp`, `N\verification` |
| Synthetic AgentDir / Canonical | `N\agent`, `N\agent\ludi-agent-kit\configuration\config.json` |
| backup / stage / lock | `N\agent\ludi-agent-kit\configuration-store\{backups,stage-<UUID>,writer.lock}` |
| 単一 FD probe | `N\work\fd-sync.bin` のみ（事前不存在） |

将来の writer gate は架空 provider / model と合成 Canonical A/B を使い、Backup ID は合成 A/B への実保存で writer が生成した値を記録。revision・plan digest は fixture から正規 API が生成したものを厳密比較する。合成 Owner と操作別 Preview receipt を用い、pre/post manifest に予定する追加・変更・禁止パスを明記する。絶対 path は事前固定し、外部入力の任意 path、相対 traversal、junction / link、hardlink、root 外 temp / backup を拒否する既存条件と、祖先・対象の別途 metadata 照合を Gate に置く。新 resolver は作らない。

## Side-Effect Audit Plan

開始前後で Sandbox ID・外部 route / adapter・共有 manifest / canary bytes、有限の source / executable pin、合成 root 全体の file / directory / link / ACL / owner・size / SHA256、既知の比較対象と起動プロセス一覧を照合する。将来の probe は対象1 file と事前宣言した記録以外の変更なし、意図した証拠 file と PID / 実 exit を保存し、Node／子の残留0を確認する。root 外への write の否定は有限の差分だけではできない。別承認時にも OS の拒否境界と観測範囲を区別し、全 OS I/O 監査と主張しない。

## Single FD Sync Probe Plan

**計画のみ。実行には別承認が必要で、現条件では開始不可。**

1. 同一 Sandbox、非管理者の実効 token、合成 root に限定される OS write 境界、読取り専用 inputs、外部通信禁止、子プロセスなしの条件を確認。固定 Node・entry・cwd・env・出力予定と scope を記録。不一致なら起動前に停止。
2. 別承認後、固定 Node を一度だけ起動。`N\work\fd-sync.bin` を `wx` で作成し、固定の少量 bytes を `writeFileSync(fd, …)`、数値 FD の `fsyncSync`、close、readback / SHA256 比較。Kit、ACL helper、Browser、Backend は使わない。
3. 親の観測期限は事前固定（候補30秒）。操作失敗、timeout、nonzero exit、bytes 不一致、root 外の異常変更、外部経路、子プロセスまたは残留を検知したら BLOCK。許可済みの自プロセス停止手段以外は使わず、証拠を保持して再試行・fallback しない。
4. 同期成功・bytes 一致・実 exit 0 と副作用条件がすべて揃った場合のみ **FD Sync Probe PASS**。Native Apply / Backup / Restore や実 ACL の合格ではない。

## Qualification Result

| 項目 | 判定 |
|---|---|
| A — 環境 | 観測範囲で整合 |
| B — writer | 静的要件・Kit の有限 source 候補を確認 |
| C — Guest OS 境界 | **BLOCK**：実効 Administrator。root 限定を強制できる主体なし |
| D — Node / child | **BLOCK**：Node pin 一致、`pwsh` 実体を未資格化。子の強制境界未確認 |
| E / F — synthetic 構成／probe | 設計のみ。作成・起動なし |
| N2 / Boundary Design / Static Qualification | **BLOCK / BLOCK / PARTIAL**（資格判定 Gate G は BLOCK） |
| Unrestricted Node Runtime / FD Sync Probe / Native Apply・Backup・Restore | **NOT RUN** |
| Class N / Phase 2 | **NOT CERTIFIED / BLOCK 維持** |
| Class U Core / Class L / TypeScript | 既存の限定 PASS / U2 の42 PASS / U2 の PASS を維持 |
| Incident A / B、U1.6 Host 逸脱 / Live Execution | 未解決 / 未実施 |

## Remaining Security Limitations

専用主体、権限制限、helper provenance、実 OS ACL、合成 root の強制境界、子の制限はいずれも認定していない。今回の Guest 実行は metadata を読む管理コマンドのみ。新たな user / policy / ACL / service / framework / Sandbox / install を作らず、実ユーザー設定には触れず、既存資料は保持した。変更は本報告書のみ。本番 gate OFF。厳密な CAS、電源断耐性、全 OS I/O 監査は対象外。

## Next Smallest Action

まず、**既に利用可能な非管理者の Guest 実行主体と、合成 root 外への書込みを OS が拒否する既存境界**をオペレーターが提示できるか判断する。通常 ACL の配置や PATH 固定だけでは不足。Native writer 用には、同じ境界で使用できる署名・hash が確認可能な既存 `pwsh` 実体も必要。提示できなければ BLOCK を維持し、管理者 token で代用しない。条件が成立した場合に限り、固定 Node の `--permission` なし起動と単一 FD probe に別途明示承認を求める。
