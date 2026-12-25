# pi-console Phase 2-N3-R3-V1 — Fixed VHDX Transport Preflight

## Result

**V1: BLOCK（Phase A）。** Host の現在のトークンは実効 Administrator ではなく、`whoami /priv` に `SeManageVolumePrivilege` がなかった。`New-VHD` と `Mount-VHD` は利用可能なコマンドとして検出したが、それは仮想ディスクを接続できる権限の証拠ではない。[Windows の AttachVirtualDisk 仕様](https://learn.microsoft.com/en-us/windows/win32/api/virtdisk/nf-virtdisk-attachvirtualdisk)上、接続には同権限が必要。利用可能な承認済みの管理者実行経路を確認できないため、VHDX 作成前に停止した。昇格の試行、権限変更、代替経路への切替えは行っていない。

## Host capacity and VHDX

Host `C:` は NTFS、観測時の空き容量 `1,311,554,834,432 bytes`。これは空き容量の観測であり、専用 VHDX の固定割当てや試験中の容量予約の証拠ではない。VHDX の容量確定、作成、実割当て計測、マウント、初期化、フォーマット、`EvidenceOut` 作成はいずれも **NOT RUN**。既存ディスク、VHDX、パーティションに対する変更なし。

## Configuration and published paths

既存 `e02.wsb` の SHA256 は `D9F31999DC18AE0E8D7BC13FCA1CD94071C3EF647C8FE12189D68E3CC7FB48E0`。XML 上は `Networking=Disable`、`ClipboardRedirection=Disable`、`ProtectedClient=Enable`、`C:\E02-Input` の1件のみ `ReadOnly=true`。これは既存設定の静的照合であり、新規 Sandbox の実測ではない。公開先の実体がないため使い捨て用 `.wsb` は作成せず、新規設定の SHA256 はない。書込み可能な公開先は追加していない。

## Mapping, N3 preservation and cleanup

`wsb list --raw` は exit 0。表示されたのは既存 N3 `98cebe0d-dcae-4dfe-9dd5-b18c4e69c1b6` のみ。V1 が行った Sandbox 操作は Host からの一覧取得だけで、既存インスタンスに開始・停止・共有変更・Guest コマンドを行っていない。新規インスタンス起動0件。マッピング成立と共有への到達終了は **NOT RUN**。新規 Sandbox も VHDX もないため、片付け対象なし。

## Remaining risks and next step

次に必要なのは、オペレーターが別途承認する、対象を新規固定 VHDX 1件に限定した Host 管理者準備。準備が成立した場合に限り、実割当て・Host の安全余裕・公開フォルダーの実体を確認し、既存 E0.2 を維持した別設定を固定する。固定 VHDX は出力領域の消費を限定する候補だが、Host 側のログやスナップショット等まで制限しない。また、Sandbox が起動した事実や設定 XML の一致だけで、Guest からのマッピング成立を認定しない。Guest 観測が必要な場合は別承認とする。

今回は報告書のみ追加。製品コード、本番 `server/index.ts:53` の `mutationsEnabled:false`、既存認定は変更なし。Class N は BLOCK、FD Sync Probe は NOT RUN。合成 JSON 搬出、容量不足試験、Native Runtime、Node、Native writer は未実行。自動再試行や次段階の開始はしない。
