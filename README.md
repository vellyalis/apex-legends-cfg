# apex-legends-cfg — Apex Legends 視認性・AIM安定向け設定ファイル

Apex Legends で実際に反映される有効な項目だけに絞った設定集です。
敵の視認性・余計なエフェクト削減・AIMの安定性を最優先に構成しています。

## ファイルの役割（何を使うか）

| ファイル | 役割 |
|---|---|
| `configs/full/autoexec.cfg` | 有効項目 **26行**（`ranked` + 背景軽量化・視点安定・裏負荷/テレメトリ削減 7行追加） |
| `configs/ranked/autoexec.cfg` | **迷ったらこれ**。有効項目 **19行**（ブルーム除去2本＋メニュー系＋`fps_max "260"`） |
| `configs/low-risk/autoexec.cfg` | ゲーム内メニュー相当（`ARCHIVE` / `ARCHIVE_PLAYERPROFILE`）＋ `fps_max "260"` の **14行** |
| `configs/videoconfig.txt` | **映像の個別値の本命**。`stream_memory "0"` / `dynamic_streaming_budget "0"` / `mat_forceaniso "0"` / `r_decals "0"` / `r_lod_switch_scale "1.000000"` 等（43キー） |
| `pad-fix/` | パッド干渉対策と起動オプション案内 |

映像の個別値は **`videoconfig.txt` が管理元**（`autoexec.cfg` には重複させない）。

## 設定のポイント

1. **`autoexec.cfg` の置き場所は `cfg\autoexec.cfg` が必須**
   - ゲームフォルダ直下の `autoexec.cfg` は読み込まれないため、必ず `cfg\` フォルダ内に配置する。
2. **有効に反映される項目のみを収録**
   - ゲーム側で制限・無効化されているコマンドは除外し、反映される項目だけを厳選している。映像の個別値は `videoconfig.txt` 側で管理する。
3. **`videoconfig.txt` の視認性・AIM安定方針**
   - `setting.stream_memory "0"`: テクスチャストリーミング予算を 0 にして背景テクスチャを平坦化し、敵の輪郭を浮き上がらせるとともに実践でのテクスチャ追い出し／再読込による負荷変動を防ぐ（2〜3GB の中間帯はマップ全体量より小さく実践で負荷が乱れやすいため非推奨。鮮明にしたい場合は 6〜8GB へ飛ぶ）。
   - `setting.dynamic_streaming_budget "0"`: `stream_memory "0"` と揃えて明示的にオフ。
   - `setting.mat_forceaniso "0"`: 異方性フィルタを最低値にし、TSAA オフ時の斜めの床・壁のチラつきを抑える（AIM・入力への影響はなし）。
   - `setting.r_decals "0"`: 弾痕・血の地面ノイズを完全除去（弾痕を残したい場合は `"128"`）。
   - `setting.r_lod_switch_scale "1.000000"`: 遠距離モデルが潰れすぎない既定値を維持。
   - `setting.map_detail_level "1"`: 既に最小値 `1`。
4. **`fps_max` は `260` 以下推奨**
   - `270` 前後でもバニーホップが失敗することがあるため、標準で **`"260"`** に設定している（エンジン上限は `300`）。実践でもフレームレートが安定する `240`〜`260` の範囲で調整する。
5. **キーマウ向けパッド対策は起動オプション `-gamepad_ignore_local`（パッド勢は入れない）**
   - キーマウ使用時のみ `-gamepad_ignore_local` を推奨（`-nojoy` を併用すると無効化されるため併用禁止）。詳細は [`pad-fix/README.md`](pad-fix/README.md)。
   - **パッド（コントローラー）使用者は `-gamepad_ignore_local` も `pad-fix/` も使用しないこと**（コントローラーが認識されなくなる／パッド感度が最小化されるため）。`autoexec.cfg` と `videoconfig.txt` 自体はそのまま使える。

## 使い方

### autoexec.cfg
1. 3つから選ぶ（迷ったら `ranked`、背景簡略化・視点安定・裏負荷削減まで入れるなら `full`）
2. 既存の `C:\Program Files\EA Games\Apex\cfg\autoexec.cfg` があれば退避（ルート直下に古い `autoexec.cfg` がある場合も退避）
3. **`C:\Program Files\EA Games\Apex\cfg\autoexec.cfg`** としてコピー（**管理者権限**）
4. EAアプリ（または Steam）の起動オプションを設定:
   - **キーマウ（通常解像度）**: `+exec autoexec.cfg -novid -gamepad_ignore_local`
   - **キーマウ（ストレッチ例 `1728x1080`）**: `+exec autoexec.cfg -novid -gamepad_ignore_local +mat_letterbox_aspect_min 1.0`
   - **パッド（通常解像度）**: `+exec autoexec.cfg -novid`
   - **パッド（ストレッチ例 `1728x1080`）**: `+exec autoexec.cfg -novid +mat_letterbox_aspect_min 1.0`
   - **任意: FOV をゲーム内上限（110）以上にする場合** — 上記の末尾に `+cl_fovScale <値>` を追加（目安: `1.55`＝110 / `1.63250`＝約114・`1728x1080` ストレッチ向け / `1.7`＝120）。個人の好みが大きいため `autoexec.cfg` には書かず、起動オプションまたは `profile.cfg` 側で指定する。
   - 注意点:
     - **パッド使用者は `-gamepad_ignore_local` / `-nojoy` を入れないこと**（コントローラーが反応しなくなる）
     - `+fps_max` は書かない（cfg 側の値が負ける）
     - キーマウで `-nojoy` を併用しない（`-gamepad_ignore_local` が効かなくなる）
     - `+m_rawinput 1` / `+mat_letterbox_aspect_goal 0` / `+mat_letterbox_aspect_max 0` は無効なので削除

### videoconfig.txt
1. ゲーム終了 → `%USERPROFILE%\Saved Games\Respawn\Apex\local\videoconfig.txt` を退避
2. コピーして **読み取り専用**にする（`attrib +R videoconfig.txt`）
3. 編集は `attrib -R` → 編集 → `attrib +R`（ファイル内の「いじり方」参照）

### パッド分離（キーマウ専用・パッド勢は不要）
- **キーマウ推奨**: 起動オプション **`-gamepad_ignore_local`**（`profile.cfg` / `settings.cfg` の読み取り専用ロック不要）
- **キーマウ用フォールバック**: 起動オプションを使わない場合のみ `pad-fix/pad_fix.py --apply`（詳細は `pad-fix/README.md`）
- **パッド使用者**: 上記はどちらも使わないこと（`pad_fix.py` はパッド側の感度・エイムアシストを最小化するキーマウ専用スクリプトのため）

## 戻し方

| 対象 | 戻し方 |
|---|---|
| autoexec | `cfg\autoexec.cfg` を消す（または起動オプションから `+exec autoexec.cfg` を外す）→ 次回起動から読まれなくなる。`ARCHIVE` / `ARCHIVE_PLAYERPROFILE` 印の項目は保存先に残るため、必要ならゲーム内設定で戻す |
| videoconfig | `attrib -R videoconfig.txt` → 退避ファイルを上書きコピー、または削除して起動（既定値で再生成） |
| パッド対策 | 起動オプションから `-gamepad_ignore_local` を外す（`pad_fix.py` 適用時のみ `python pad_fix.py --restore`） |

## 規約面（重要）

- **大会（ALGS）**: Year 2 のルールブックでは autoexec に書ける内容が5項目に限定されていた（`fps_max` / `mat_letterbox_*` / `setting.csm_enabled "0"` / カスタムレティクル）。現行（Year 5 / 6）は包括条項のみ（同梱 `evidence/rules/`）。
- **一般プレイ**: EA規約に「EAが明示的に認めていないファイル変更」を禁止する文言がある。厳格運用なら `low-risk` 版を使う。
- **自動化（マクロ・外部ツール・cfgチェーン）は不可**。本書の cfg には含まれない。

## 限界

- **FPS等の効果数値は未計測**（効果はハード/ドライバ/解像度依存）
- 将来のアップデートで挙動や制限が変わる可能性がある

## 収録物

| パス | 内容 |
|---|---|
| `configs/{full,ranked,low-risk}/autoexec.cfg` | 3バリアント（26 / 19 / 14 有効行） |
| `configs/videoconfig.txt` | 43キー・コメント付き（`stream_memory "0"` / `mat_forceaniso "0"` / `r_decals "0"`） |
| `pad-fix/` | パッド干渉対策とフォールバック `pad_fix.py` |
| `evidence/rules/` | ALGS ルールブック（Year 2 / 5 / 6）と config 記述スキャン |

## 免責

自己責任で使用してください。ゲームファイルの改変・DLL配置・メモリ書き込み・外部ツールは一切行いません（エンジン公式の `+exec` 経路と公式の設定ファイルのみ）。
