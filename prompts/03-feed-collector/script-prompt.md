# プロンプト：取得用のスクリプトを作る

Claude Code に渡して、スクリプトを作ってもらうためのプロンプトです。

```
情報源の公開フィードを読み、SNS運用ページに候補として追加する内容を作る Node.js のスクリプトを作ってください。

# 入力
- 運用ページの共有データ（candidates・posts・reviewRequests・meta）を保存したフォルダ。保存の形は <コレクション>/<ID>.json（1件1ファイル）
- 使い方：node <スクリプト> <入力フォルダ> <出力フォルダ>
- 読むフィード
  - note：https://note.com/【アカウント】/rss
  - YouTube：https://www.youtube.com/feeds/videos.xml?channel_id=【チャンネルID】
  - connpass：https://【グループ】.connpass.com/ja.atom

# 出力
- 新しい候補を、1件1ファイルで出力フォルダに書き出す（入力フォルダは変えない）
- 運用ページに書き込む一覧 batch-1.json, batch-2.json …（50件ずつ）。中身は、候補1件ごとに { "op": "set", "collection": "candidates", "doc_id": 候補ID, "file_path": 候補のファイル } を並べた配列
- 候補の項目：id, source, kind（article／video／event）, title, url, publishedAt, summary（400字まで）, fetchedAt。イベントは eventAt, eventEndAt, place, hashtag も
- 情報源ごとの取得状況 sources.json（運用ページの meta/sources にそのまま保存する）：成功か失敗か、取得した件数と新しい件数、最後に試した日時と成功した日時、失敗の理由

# 決まり
- すでにある候補と同じURL（utm_ などのパラメータを除いて比べる）は追加しない。既存の候補は書き換えない
- 候補のIDは、既存のIDと重ならないように付ける
- 日時は日本時間（+09:00）にそろえる
- connpassの開催日時と会場はフィードの本文から読み取り、フィードにないハッシュタグ・会場名はイベントページから補う。補えなくても候補は追加する
- YouTubeのフィードは一時的に404を返すことがあるので、間隔をあけて数回試す
- 取得に失敗した情報源は「取得失敗」と理由を記録し、推測で候補を作らない
- Node.js の標準の機能だけを使う（npm install しない）
```
