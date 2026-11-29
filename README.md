# Random Reddit

ボタンを押すたびに、2013年〜現在に Reddit へ投稿された画像をランダムに1枚表示する静的サイト（`index.html` 1ファイル、サーバー不要）。姉妹サイト Random Imgur と同じ仕組み・デザイン。

- 画像の候補は Reddit 投稿アーカイブ [Arctic Shift](https://arctic-shift.photon-reddit.com/) から取得。`i.redd.it`（2016年〜）と `i.imgur.com` の画像投稿を対象に、ファイル名の先頭数文字をランダムに指定して絞り込む（前方一致）ことで、1回の問い合わせの結果がその年の中に散らばる
- 2013年〜今年の各年が均等に出るよう、問い合わせは「候補が一番少ない年」に向け、表示も「これまで使った回数が少ない年」から、直前と違う年を選ぶ。1回の問い合わせは1つの年・1つの取得元だけなので、遅い年（投稿の多い2020年代など）が他を待たせない。遅すぎた年は期間を短くし、失敗した年は少し間を置いて再挑戦する（諦めない）。絞り込みの文字数と期間は取得元・年ごとに自動調整
- URL の末尾に `?debug` を付けると、年ごとの問い合わせ数・時間切れ・候補数・表示数を画面左下に表示する
- ページを開くと裏で探索を始め、3枚見つかった時点で表示。以後も最大15枚を先読みしてキューに溜め、ボタンで即座に次を表示
- 削除済みの画像は除外（imgur は `removed.png` 161×81、i.redd.it は「If you are looking for an image, it was probably deleted.」の 130×60 画像（同じ縦横比で幅520px以下も含む）・読み込みエラー・極端に小さい画像）
- アーカイブが使えない間は 2→4→8…最大60秒の間隔で再接続を続け、その間は imgur の7文字ランダムIDで探索を続ける（この画像は Reddit 投稿とは限らない）
- 一定時間探索が進まなければ、見張り役が探索を立て直す
- 未表示の候補ID（画像そのものではない）を localStorage に保存し、再読み込み時はそこから再開
- 操作：更新ボタン / Space / Enter / → で次へ、画像クリックで原寸表示、履歴ボタンでこれまでの画像を一覧
- 上部バーのドロップダウン2つで表示を絞り込める（組み合わせ可・設定は localStorage に保存）。切り替えるたびに先読み済みのものをすべて捨て、ローディングを挟んで探し直す。絞り込み中は imgur のランダムID探索は使わない
  - 左（内容）
    - All：すべて
    - Only GIF：動く画像だけ（`.gif` / `.gifv` / `.mp4`）。問い合わせの大半は GIF 系サブレディット（r/gifs、r/HighQualityGifs、r/reactiongifs、r/perfectloops、r/BetterEveryLoop、r/woahdude）
    - Only Video：Reddit の動画（v.redd.it、2017年〜）を音付きで再生。ブラウザ標準の操作バー付きで、音量・ミュートは次の動画にも引き継ぐ。動画は重いので先読みは4本まで（2本ずつ）、1本見つかった時点で表示。音なしと分かっている投稿（`has_audio: false` や GIF 扱いのもの）は除外
    - Only Meme：r/memes、r/dankmemes、r/me_irl、r/AdviceAnimals、r/wholesomememes
    - Only Anime：r/awwnime、r/Animemes、r/animenocontext、r/Animewallpaper、r/AnimeART
    - Twitter / Twitter Image / Twitter Video：Reddit に直接リンクで投稿された Twitter の画像（`pbs.twimg.com/media/…`）と動画（`video.twimg.com/ext_tw_video/…`・`amplify_video/…` の mp4、2015年〜、音付き・操作バー付き）。Twitter のIDは時刻順でランダムではないため、ファイル名での絞り込みはせず、期間の長さだけを自動調整する。「Twitter」は画像と動画を混ぜる（先読み8件）
  - 右（NSFW）
    - Show NSFW：すべて
    - Hide NSFW：アーカイブで NSFW でないと分かっている投稿だけ
    - NSFW only：NSFW の投稿だけ（アーカイブに `over_18=true` で問い合わせ、受け付けられなければ取得後に絞る）
- 動く画像は本体を読む：imgur の GIF は `.mp4`（`.gifv` の中身）を音なし・ループの動画として再生、i.redd.it の `.gif` はそのまま表示
- v.redd.it の動画は HLS（映像＋音声）で再生。Safari などは標準で再生し、それ以外のブラウザでは Only Video を初めて選んだ時に [hls.js](https://github.com/video-dev/hls.js)（jsDelivr）を読み込む。どちらも使えない場合は音なしの映像ファイルで再生し、リンク欄に「(no sound)」と表示
