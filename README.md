# oc-voice-demo

**2025年10月18日の北星学園大学オープンキャンパス体験コーナー**
「Voice × Place Lab — Speak, See, Recommend」の説明ページ。

来場者が短く録音すると、AI が声のパターンから4つの感情（喜び・怒り・悲しみ・中立）の
割合を推定して見せる、という体験の**背景にある仕組みを説明する**ために作った。

公開先: https://aonoa68.github.io/oc-voice-demo/

## ページ

| | 中身 |
|---|---|
| [`/`](https://aonoa68.github.io/oc-voice-demo/) | **会話劇。**先生と生徒のやり取りで仕組みを説明する。サンプリング → フレーム → 特徴 → まとめ → 仕分け。HuBERT が768次元の「声の指紋」を作り、4つの確率を返すところまで |
| [`/flower/`](https://aonoa68.github.io/oc-voice-demo/flower/) | **花ジェネレーター。**感情の割合をパラメータにして SVG の花を生成する。WebAudio で音量・高さ・揺れを取る簡易版（学習器なし） |
| [`/hub/`](https://aonoa68.github.io/oc-voice-demo/hub/) | **ハブ。**当日配った NFC タグから開く入口。デモ・会話劇・研究資料・花への導線 |

## 当日の体験そのもの

- [voice2place](https://huggingface.co/spaces/ayaka68/voice2place) — 声の感情で「架空の場所」をレコメンド
- [emotion-flower](https://huggingface.co/spaces/ayaka68/emotion-flower) — 声の感情から花を生成

いずれも Hugging Face Spaces。

## 断っていること（ページにも明記）

- **医学的診断ではない。**見ているのは声の出し方のパターン（高さ・強さ・ゆれ・速さ）で、心を読んでいるわけではない
- **音声は保存しない。**ブラウザ内で処理する

## ライセンス

- コード（HTML/CSS/JS）: MIT © 2025 Ayaka Onohara → [`LICENSE`](LICENSE)
- メディア（アイコン・図・PDF）: CC BY 4.0 © 2025 Ayaka Onohara → [`LICENSE-media`](LICENSE-media)
