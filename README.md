# mastershots-blockouts

撮影術講座（YouTube・講師 KURO）で使った Blender のブロックアウトです。1話につき1フォルダ。
Blender blockouts from our Japanese cinematography tutorial series on YouTube (one folder per episode).

## ダウンロード / Download

- まとめて: [ZIP をダウンロード](https://github.com/nigo-studio/mastershots-blockouts/archive/refs/heads/main.zip)（緑の `Code` ボタン → `Download ZIP` でも同じ）
- 1つずつ: フォルダを開いてファイルを選び、右上のダウンロードボタン

## EP01 殴り倒す / The Knockdown — `EP01_knockdown/`

倒れる瞬間を、殴った側の体で隠す撮り方。人形2体（OKABE＝殴る側・JIN＝殴られる側）、24fps・144コマ（6秒）。

| ファイル | 中身 |
|---|---|
| `knockdown_cameras.blend` | 人形の動きと本番のカメラ2台。**CAM_U1＝技法あり**（85mm・殴る側の右肩越し・目の高さ 1.6m。3.6〜4.4秒で真下へ 0.35m まで下がり、もう倒れている相手を見せる）／**CAM_U2＝技法なし**（35mm・横から全身・固定） |
| `knockdown_witness_side_u1.blend` / `_u2` | 横から引いて見る版。本番カメラの箱・レンズ・写る範囲（四角錐）つき。U1 は高さの目盛り（1.6m・0.35m）つき |
| `knockdown_witness_top_u1.blend` / `_u2` | 真上から見る版 |

| File | Contents |
|---|---|
| `knockdown_cameras.blend` | The two mannequins' motion and both production cameras. CAM_U1 = with the technique (85mm, over the attacker's right shoulder at eye level; drops straight down to 0.35 m at 3.6–4.4 s). CAM_U2 = without it (35mm, locked-off side view) |
| `knockdown_witness_*` | Witness views (side / top) showing the production camera body, lens and frustum |

## 使い方 / How to use

1. **Blender 5.2 以降**で開く（5.2 で保存。古い版では開けないことがあります）/ Open in Blender 5.2 or later
2. `Space` で再生 / Press `Space` to play
3. `テンキー0` でカメラ視点。本番カメラを切り替えるには、アウトライナーで `CAM_U1` か `CAM_U2` を選んで `Ctrl + テンキー0` / Select `CAM_U1` or `CAM_U2` and press `Ctrl + Numpad 0` to look through it
4. 書き出し先は `.blend` と同じ場所の `render/` フォルダ / Renders go to `render/` next to the file

## 出典 / Source

技法は、クリストファー・ケンワーシー『マスターショット100』（吉田俊太郎訳・フィルムアート社）から取り上げています。本の文章・図版は含みません。ブロックアウトは自分たちで組んだものです。
The techniques come from Christopher Kenworthy's *Master Shots*. No text or figures from the book are included; the blockouts are our own.

## ライセンス / License

[CC BY 4.0](LICENSE)。改変・商用利用も可。使うときはクレジットを入れてください（例: `Blockout by NIGO Studio`）。
Free to use and adapt, including commercially, with credit (e.g. `Blockout by NIGO Studio`).
