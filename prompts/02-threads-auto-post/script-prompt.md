# プロンプト：投稿用のスクリプトを作る

Claude Code に渡して、スクリプトを作ってもらうためのプロンプトです。

```
Threads API で公式アカウントとして投稿する Node.js のスクリプトを作ってください。

# 入力
- SNS運用ページの共有データ（posts と reviews）を保存したフォルダ
- posts の各投稿：id, platform, status, body, scheduledAt, textVersion, checkItems, quoteOf, quotedUrl, publishedUrl
- reviews/<レビュアーID>：items.<投稿ID> = { verdict, textVersion, at }
- 保存の形：posts/<投稿ID>.json と reviews/<レビュアーID>.json（1件1ファイル）

# 投稿する条件（すべて満たすものだけ）
- platform が Threads、status が「公開済み」「予約済み」以外、publishedUrl が空
- 最新のレビュー判定が「OK」で、その判定の textVersion が投稿の textVersion と同じ
- checkItems が空で、本文がある
- quoteOf がある場合は quotedUrl が入っている（引用投稿として投稿する）。引用元は quotedUrl をアカウントの投稿一覧から探して投稿IDを調べ、quote_post_id で指定する
- scheduledAt を過ぎていて、過ぎてから6時間以内
- 直近3日のアカウントの投稿に、同じ本文（URL・ハッシュタグ・空白を除いて比べる）がない
- 1回の実行で最大3件

# 動き
- 投稿ごとに posted／skipped／failed と理由を JSON で出力する。posted のものには、運用ページの投稿ID、Threads の投稿ID（threads_publish の結果の id）、公開URL（permalink。取れなければ null）を含める
- 失敗しても、同じ実行の中では再試行しない（二重投稿を防ぐため）
- 投稿せずに判定だけ確かめる --dry-run を付ける
- トークンは環境変数から読み、画面やログに出さない
```
