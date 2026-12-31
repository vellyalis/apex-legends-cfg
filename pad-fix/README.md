# パッド設定がマウスエイムに影響する問題 — 原因と対策

> [!IMPORTANT]
> 本フォルダの内容（`-gamepad_ignore_local` および `pad_fix.py`）は **キーマウ専用** です。コントローラー（パッド）でプレイする場合はどちらも使用しないでください（パッドが反応しなくなる／パッド設定が最小化されます）。

## 結論（TL;DR）

**コントローラー（仮想デバイス含む）が一切接続されていない状態では、パッド設定がマウス感度やエイムアシストに影響することはありません。**

ただし、仮想パッドやアナログキーボードの XInput 機能などでゲーム側が「コントローラー接続中」と認識すると、裏でパッド処理が有効になります。

### 推奨する対策（ロック不要）

起動オプションに **`-gamepad_ignore_local`** を付けてください（**`-nojoy` は併用しないこと**）。

```text
+exec autoexec.cfg -novid -gamepad_ignore_local
```

> [!WARNING]
> **`-nojoy` を併用してはいけません。** `-nojoy` を付けると起動後のコントローラー検出が止まらないだけでなく、**`-gamepad_ignore_local` の効果まで無効化**されます。

---

## 影響が出る主なケース

マウスとキーボードだけを使っているつもりでも、以下のデバイス／ソフトがあるとゲーム側がコントローラー接続中と認識する場合があります。

- **Wooting 等のアナログキーボードの XInput モード**（WASD を Xbox コントローラーのスティックとして出力する機能）
- **仮想コントローラー系ソフト**（ViGEm / vJoy / DS4Windows / reWASD / Steam Input）
- **挿しっぱなしのパッド**（微細なスティックドリフトや誤入力）
- **フライトスティック等のゲームコントローラー**

マウス移動から一定時間（約 2 秒）はエイムアシスト側が反応しない仕組みになっていますが、そもそも不要なコントローラー検出を切る方が確実です。

---

## `-gamepad_ignore_local` を使うメリット

- 起動時およびプレイ中のコントローラー検出（XInput・PlayStation 系 HID 含む）をまとめて無効化できる
- `profile.cfg` / `settings.cfg` を読み取り専用ロックする必要がなく、通常のゲーム内メニュー変更が普通に保存される

---

## フォールバック: `pad_fix.py`（起動オプションを使わない場合のみ）

起動オプションに `-gamepad_ignore_local` を入れられない環境や、設定値そのものを最小化してロックしたい場合のみ、同梱の `pad_fix.py` を使ってください。通常プレイでは不要です（`profile.cfg` の ALC / アシスト設定が中途半端に ON のままになっている場合は、ゲーム内または手動で OFF に戻すのがおすすめです）。

```text
python pad_fix.py --dry       変更内容の表示だけ（書き込まない）
python pad_fix.py --apply     バックアップ → 36項目適用 → 読み取り専用ロック
python pad_fix.py --unlock    ロックだけ外す
python pad_fix.py --restore   初回適用前の状態に戻す（ロックも外す）
```

対象ファイル:
- `%USERPROFILE%\Saved Games\Respawn\Apex\local\settings.cfg`（2項目: `joystick`, `disable_mouselook`）
- `%USERPROFILE%\Saved Games\Respawn\Apex\profile\profile.cfg`（34項目: 倍率スカラー8 / アシスト5 / トグル4 / ALC詳細17）

※ 読み取り専用ロック中は解像度・バインド・感度変更も保存されなくなる点に注意してください。
