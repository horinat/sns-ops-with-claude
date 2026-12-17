# プロンプト：照合と反応の取り込みのスクリプトを作る

Claude Code に渡して、スクリプトを作ってもらうためのプロンプトです。

```
SNS運用ページの投稿が公開されたかを照合し、反応の数を取り込む Node.js のスクリプトを作ってください。

# 入力
- SNS運用ページの共有データ（posts と meta）を保存したフォルダ。posts/<投稿ID>.json と meta/<ID>.json（1件1ファイル）
- posts の各投稿：id, platform（X か Threads）, status, body, scheduledAt, textVersion, quoteOf, quotedUrl, publishedUrl, history
- Threads：アカウントの投稿一覧（Threads API の /me/threads）。トークンは環境変数から読む
- X：Googleスプレッドシート（Xの投稿ログ）を CSV で読む。URL は https://docs.google.com/spreadsheets/d/【シートID】/gviz/tq?tqx=out:csv&gid=【シートのgid】
  - 列：url, created_at, text, impression_count, like_count, retweet_count, reply_count, quote_count, bookmark_count
  - 引用符の中の改行や "" を含む CSV として読む

# 照合（スクリプト1）
- 対象：status が「公開済み」以外で、scheduledAt を過ぎた投稿
- 一致の条件：投稿の本文から URL・空白・「#」を除いた冒頭40文字が、公開された投稿の本文（同じように整えたもの）に含まれる
- 公開された投稿の URL が自社アカウントの形であること（Threads は https://www.threads.com/@【アカウント】/post/…、X は https://x.com/【アカウント】/status/…）
- 同じ公開 URL を2つの投稿に使わない
- 一致した投稿は、status を「公開済み」、publishedUrl を公開 URL にし、照合の方法と日時を history に残した内容を、出力フォルダに 1件1ファイルで書き出す
- 見つからない投稿は「確認できない」と記録する（未投稿とは判定しない）
- quoteOf の投稿が公開済みになったら、引用する側の quotedUrl に引用元の公開 URL を入れる
- 結果（投稿ごとの 一致／確認できない と理由）を meta/checks に追記する内容として書き出す

# 反応の取り込み（スクリプト2）
- Threads：公開済みの投稿（直近60日）について、投稿一覧から投稿 ID を調べ、インサイト（views, likes, replies, reposts, quotes, shares）を取得する
- X：公開済みの投稿について、publishedUrl の投稿 ID と同じ行を投稿ログから探し、数を写す（impression_count→views、like_count→likes、reply_count→replies、retweet_count→reposts、quote_count→quotes、bookmark_count→bookmarks）
- 空欄や数字でない値は「不明」（null）とし、0 とみなさない
- 取得できなかった投稿は前回の数を残し、理由を記録する。投稿ログの記録開始より前の X の投稿は「対象外」と数える
- 結果を meta/insights に保存する内容（投稿ID ごとの数と取得日時、Threads と X それぞれの成否とメッセージ）として書き出す

# 守ること
- X のサイト（x.com）と X 公式の埋め込み情報（oEmbed）にはアクセスしない。X について読むのは投稿ログのスプレッドシートだけ
- 読み取りだけ。SNS への投稿・いいね・返信などはしない。スプレッドシートにも書き込まない
- トークンは環境変数から読み、画面やログに出さない（エラーの文に混ざっても伏せる）
- 照合・取得の結果を JSON で標準出力に出す
```
