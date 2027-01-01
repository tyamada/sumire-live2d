# 折原すみれ Live2D

『ためし部』折原すみれのLive2Dモデル、モーション、紹介映像、制作と検証の記録です。[紹介映像とダウンロード](https://tyamada.github.io/sumire-live2d/)

| モデル | モデルZIP | 制作・検証 |
| --- | --- | --- |
| 新規全身モデル v1 | [SDK 5.0 ZIP](development/independent-fullbody-v1/sumire-independent-fullbody-v1-sdk50.zip) | [版別の記録](development/independent-fullbody-v1/README.md) |
| 全身原画版 v14 | [SDK 5.0 ZIP](development/illustration-fullbody-v14/sumire-illustration-v14-sdk50.zip) | [版別の記録](development/illustration-fullbody-v14/README.md) |
| 全身原画版 v13 | [SDK 5.0 ZIP](development/illustration-fullbody-v13/sumire-illustration-v13-sdk50.zip) | [版別の記録](development/illustration-fullbody-v13/README.md) |
| VTube Studio開発版 v12 | [SDK 5.0 ZIP](v12-vts-tracking/sumire-v12-vtube-studio-sdk50.zip) | [版別の記録](v12-vts-tracking/README.md) |
| VTube Studio開発版 v11 | [SDK 5.0 ZIP](v11-vtube-studio/sumire-v11-vtube-studio-sdk50.zip) | [版別の記録](v11-vtube-studio/README.md) |

## 3Dボーン版 v2

掌返し、指節ごとの曲げ伸ばしと描画順を確認した開発データです。Windows Steam版 VTube Studioでの検証は元の修正コミット `f5dbe08c` の記録を掲載しています。[検証記録](development/3d-bone-v2/finger-depth-review.md) · [SDK 5.0ランタイム](development/3d-bone-v2/runtime/sumire-3d-bone-v2.model3.json)

[編集用CMO3](development/3d-bone-v2/source/sumire-3d-bone-v2.cmo3) · [分割PSD](development/3d-bone-v2/source/sumire-3d-bone-v2.psd) · [編集原本の出典と利用条件](development/3d-bone-v2/source/README.md) · [VTube Studio用ZIP（SDK 5.0）](development/3d-bone-v2/sumire-3d-bone-v2-vtube-studio-sdk50.zip)

ZIPのSHA-256は `4de09abc15b46529e743bb033ccda0537da4116c71eecd7180e42d35822a5fd7` です。

## 素体原画 第2稿　待機・手振り・掌返し

[原画と比較資料をダウンロード（ZIP、約37 MB）](development/base-barefoot/registered-v2/sumire-base-p01-p14-v2.zip)

待機1姿勢、手振り7姿勢、掌返し6姿勢を各8方向から描いた開発用の原画112図です。方向ごとに待機時の足元を固定しました。展開後に `compare.html` を開くと、左右キーで姿勢、上下キーで方向を切り替えて修正前後を比較できます。復帰は待機原画の再掲です。補間と実機再生は未検証です。

## 制服原画 v1　おじぎ 第1稿

[原画・比較資料一式をダウンロード（ZIP、68.6 MB）](development/uniform-v1/bow-v1/sumire-uniform-bow-240.zip)

構えから直立直前までの5姿勢を8方向・6部位に分けた開発用の原画240図です。展開後に `index.html` を開くと、素体と制服の初案・採用図を同じ全身画角で比較できます。生成指示、指先の位置、関節印の照合結果も収録しています。補間と実機再生は未検証です。

## 出典と利用条件

[利用条件とクレジット](LICENSE.md) · [SHA-256](SHA256SUMS) · [制作依頼原文](handoff-prompts.md)

移行元は [manga-prompt-kit の折原すみれ資料](https://github.com/tyamada/manga-prompt-kit/tree/113e50cfac9921575b2caa190121fb169c07a99a/live2d/sumire) です。編集用原本と旧版の資料は、版別の記録から移行元を参照できます。既存の紹介映像と配布ZIPは同じデータを収録しています。
