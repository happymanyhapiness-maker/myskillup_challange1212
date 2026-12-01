# 教材品質改修の試用版 受入結果

2026-12-01（日本時間）。教材制作担当の確認用。

| 項目 | 結果 | 確認内容 |
| --- | --- | --- |
| 入力と基準版 | PASS | 引継ぎhead `fae4a400d0b7eb3d2cfa236a99b4892ce99fbd06` の5ファイルを照合。公開main `43d5ea65104db4ac545594e2ccbd3021d2893e33` のHTMLとローカル基準HTMLのblobが一致。 |
| 教材構造 | PASS | A 222問（152置換、42維持、28追加、カテゴリ振替7）。B 25ケース46設問（20置換、2維持、3追加）。ID、カテゴリ、正答範囲、選択肢重複、解説数、表の行列を確認。 |
| ストーリー | PASS | 66話の埋込JSONと次話マップをバイト比較し、制作側の66話のJSONとも照合。全176リンクのIDを解決（A 145種、B 21種）。テーマ変更承認済み7問と確認待ち12問を指すリンクは0件。 |
| 選択・採点・画面 | PASS | Edge／PlaywrightでA 888選択肢、B 204選択肢をブラウザーDOM上で操作。選択後の正答と解説を確認。改訂224設問の正答と解説の順列、固定9択、表、通常・復習・模試・用語集、ストーリー単問・一括・読了・次話を確認。390px幅で全25ケースのページ幅を確認。 |
| 維持教材 | PASS | 旧A 42問、旧B 2ケースの表示データと旧用語集が一致。既存問題の実務補足を維持。原稿に実務補足や用語定義がない改訂問題では空の欄を表示しない。 |
| 合成履歴 | PASS | 維持42問の履歴を保持。同テーマ扱いを継続した133問は既存記録を保持し、学習済みのみ再確認を付与。承認済み7問の履歴を退避し、追加28問とともに未学習。正答で再確認解除、誤答時は保持、同日復習制約、新しい模試での正答時に累計・連続正解を増やさずに解除。 |
| 障害時と復元 | PASS | 読了と連続学習を保持。旧通常・模試セッションと日替わりを退避し試用版で再出題。履歴閲覧・全キー復元・再移行・正常な新セッションの再読込を確認。不正JSON、バックアップ失敗、読み戻し不一致、進捗書込失敗時に停止する。試用領域外の値は不変。 |
| 引継ぎの同テーマ分類 | FAIL | 指定145問のうち12問で旧版と改訂版の学習目標が異なる。該当IDの旧履歴があれば書き込み前に停止。試用版では12問の改訂原稿も確認できる。 |
| IPA公式サンプル | PASS（正答・維持） | Aのキーはア・ウ・エ、Bはウ・オで一致。旧版の表示と出典を維持。A問3の表の箇条書き化、Bの表・解答群の画面用整形を確認。B問1は原典の設問末尾にある「最も」が現行アプリでは省かれている。全文の一字単位の突合は未実施。 |
| 教材の根拠 | 一部確認 | 新旧の正答論点とBのシナリオを確認。Aの代表値、リフト、線形計画、分散、組合せ、確率、割合と、Bの客単価、応答時間、結合後売上、平均と中央値、効果比較、PoC費用を検算。法令を問う代表設問は原典を確認。 |
| 残る受入項目 | 未実施 | 全設問の全誤答の独立した第三者査読、全176リンクの学習目標との意味の完全照合、全技能例の網羅性、難易度実測、スマートフォン実機。 |

IPA原典は [科目Aサンプル問題](https://www.ipa.go.jp/shiken/syllabus/henkou/2026/rcu1hd000000yulp-att/dm_kamoku_a_sample.pdf) と [科目Bサンプル問題](https://www.ipa.go.jp/shiken/syllabus/henkou/2026/rcu1hd000000yulp-att/dm_kamoku_b_sample.pdf)。

`security-5`・`format-a5` は匿名加工の基準とマスキングの扱い、`ethics-13` は個人情報の定義、`ethics-9` はGDPR第3条の域外適用、`ethics-5` は転載許諾と例外の扱いを確認した。[個人情報保護委員会の匿名加工情報編](https://www.ppc.go.jp/personalinfo/legal/guidelines_anonymous/) [同通則編](https://www.ppc.go.jp/personalinfo/legal/guidelines_tsusoku/) [EDPBのガイドライン](https://www.edpb.europa.eu/system/files/documents/files/file1/edpb_guidelines_3_2018_territorial_scope_after_public_consultation_en_1.pdf) [文化庁のFAQ](https://www.bunka.go.jp/seisaku/bunka_gyosei/kibankyoka/faq/index.html)

## 教材担当への確認事項

[topic-review.json](topic-review.json) に12問の新旧論点を記録した。旧テーマを問う原稿に戻すか、12問の旧履歴も退避して改訂版を未学習から始めるかの判断が必要。原稿と正答は引継ぎ時のまま。公式B問1は必要に応じて原典に合わせる範囲を確認する。

### 12問の判定依頼

旧版と改訂版の設問全文・全選択肢・正答・出題テーマの差・履歴移行の推奨案を [topic-review.json](topic-review.json) に収録した。下表は判断の要点。対象は科目Aの安定IDで、各IDを指すストーリーの関連リンクは0件。

| ID | 旧版で問う内容 | 改訂版で問う内容 | 改訂原稿を採用する場合の推奨 |
| --- | --- | --- | --- |
| `master-4` | 商品分類の一律運用による現場離れ | ガバナンス・マネジメント・アーキテクチャの区別 | 旧履歴を退避し、改訂版は未学習 |
| `master-8` | 変更承認の待ち時間と緊急性の調整 | 利用停止・保存・廃棄のライフサイクル | 旧履歴を退避し、改訂版は未学習 |
| `integration-2` | 部門別台帳の一元化と最新版の共有 | データプレパレーション | 旧履歴を退避し、改訂版は未学習 |
| `architecture-4` | 将来の変更に備えた柔軟な設計 | サブジェクトエリアモデル | 旧履歴を退避し、改訂版は未学習 |
| `modeling-2` | 構築前にデータを設計する意義 | クラス図の選択 | 旧履歴を退避し、改訂版は未学習 |
| `modeling-7` | 過度に複雑なモデルによる負担 | UMLの関連の多重度 | 旧履歴を退避し、改訂版は未学習 |
| `security-4` | 一律アクセス制限による回避行動 | リスク対応の分類 | 旧履歴を退避し、改訂版は未学習 |
| `security-8` | 過度なパスワード変更要求の弊害 | 機密性・完全性・可用性の区別 | 旧履歴を退避し、改訂版は未学習 |
| `governance-6` | ITガバナンスとデータガバナンスの区別 | データアーキテクトとデータエンジニアの役割 | 旧履歴を退避し、改訂版は未学習 |
| `governance-8` | 組織の成熟度に合わせた段階導入 | 連邦型での中央統制と部門固有項目 | 旧履歴を退避し、改訂版は未学習 |
| `quality-4` | 現場を外した一律入力体制の弊害 | プロファイリングとアセスメントの区別 | 旧履歴を退避し、改訂版は未学習 |
| `metadata-8` | メタデータ管理への業務部門の関与 | 登録率と正確率の計算 | 旧履歴を退避し、改訂版は未学習 |

各IDについて、改訂原稿を採用してテーマ変更とするか、旧版と同じ学習目標を測るよう原稿を再調整するかを判断してほしい。後者で同テーマと確認できれば、旧履歴の維持と学習済みへの再確認を推奨する。今回の推奨は教材レビュー用で、履歴移行の承認は別途必要。

## 再現

Private制作リポジトリのローカルコピーで実行する。ビルドは兄弟フォルダの `release-public-missions/index.html` と同じ場所にある配布用画像を参照する。HTMLは指定blobと一致したものを受け付ける。

```powershell
node quality-trial/build.mjs
$env:STORY_TEST_BROWSER='C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe'
node quality-trial/acceptance.mjs
node scripts/check-content.mjs
node --test scripts/check-content.test.mjs
node --test scripts/quiz-progress.test.mjs scripts/story-practice.test.mjs
node quality-trial/serve.mjs
```

既存の回帰検証は教材チェック16件と進捗・ストーリー関連演習14件が合格。ループバックで試用HTMLのHTTP 200を確認した。

初回は空の試用履歴から始まる。ページ下部「教材品質改修の試用版」から移行前の試用履歴を確認・復元できる。復元は移行後の試用記録を上書きする。合成履歴を用いた再現手順は上記の受入テストに含む。

受入テストのスクリーンショット2点は制作環境の `reports/quality-trial/` に保管。

## 差分ファイル

- `quality-trial/input/` に引継ぎ5ファイル、`quality-trial/topic-review.json` に再判定対象。
- `quality-trial/build.mjs` に教材マージ・検証とHTML生成、`runtime.js` と `panel.html` に試用保存と復元画面。
- `quality-trial/acceptance.mjs` に受入テスト、`serve.mjs` に同じPC専用の配信。
- `reports/quality-trial/` にこの記録と画像2点。生成物は `preview/quality-trial/index.html` と配布用画像。
- `SPEC.md` と `HANDOVER.md` に実装仕様と再開点。
