# Random Reddit

ボタンを押すたびに、2013年〜現在に Reddit へ投稿された画像をランダムに1枚表示する静的サイト（`index.html` 1ファイル、サーバー不要）。姉妹サイト Random Imgur と同じ仕組み・デザイン。

- 画像の候補は Reddit 投稿アーカイブ [Arctic Shift](https://arctic-shift.photon-reddit.com/) から取得。`i.redd.it`（2016年〜）と `i.imgur.com` の画像投稿を対象に、ファイル名の先頭数文字をランダムに指定して絞り込む（前方一致）ことで、1回の問い合わせの結果がその年の中に散らばる
- 2013年〜今年の各年が均等に出るよう、問い合わせは「候補が一番少ない年」に向け、表示も「これまで使った回数が少ない年」から、直前と違う年を選ぶ。1回の問い合わせは1つの年・1つの取得元だけなので、遅い年（投稿の多い2020年代など）が他を待たせない。遅すぎた年は期間を短くし、失敗した年は少し間を置いて再挑戦する（諦めない）。絞り込みの文字数と期間は取得元・年ごとに自動調整
- URL の末尾に `?debug` を付けると、年ごとの問い合わせ数・時間切れ・候補数・表示数を画面左下に表示する
- ページを開くと裏で探索を始め、3枚見つかった時点で表示。以後も最大15枚を先読みしてキューに溜め、ボタンで即座に次を表示
- 削除済みの画像は除外（imgur は `removed.png` 161×81、i.redd.it は「If you are looking for an image, it was probably deleted.」の 130×60 画像（同じ縦横比で幅520px以下も含む）・読み込みエラー・極端に小さい画像）
- アーカイブが使えない間は 2→4→8…最大60秒の間隔で再接続を続け、その間は imgur の7文字ランダムIDで探索を続ける（この画像は Reddit 投稿とは限らない）
- 一定時間探索が進まなければ、見張り役が探索を立て直す
- `?debug` の表：年ごとのアーカイブへの問い合わせ数（req）・時間切れ（slow）・エラー（err）・平均応答時間（ms）・見つかった投稿（posts）・読み込み失敗（fail）・先読み成功（hit）・表示数（shown）・待機中の候補（pool）。表の上には今の設定と、アーカイブの最後のエラー（HTTP の状態と本文の先頭）も出す
- 未表示の候補ID（画像そのものではない）を localStorage に保存し、再読み込み時はそこから再開
- 操作：更新ボタン / Space / Enter / → で次へ、画像クリックで原寸表示、履歴ボタンでこれまでの画像を一覧
- 右上のメニュー（三本線）で表示を絞り込める。3つのグループから1つずつ選び、組み合わせ可（設定は localStorage に保存）。メニューを閉じた時点で適用し、先読み済みのものをすべて捨て、ローディングを挟んで探し直す。初期設定以外を選んでいる間はメニューボタンに紫の点が付く。絞り込み中は imgur のランダムID探索は使わない
  - Only（内容）
    - All：すべて
    - Meme：r/memes、r/dankmemes、r/me_irl、r/AdviceAnimals、r/wholesomememes
    - Anime：r/awwnime、r/Animemes、r/animenocontext、r/Animewallpaper、r/AnimeART
    - Dog：r/dogpictures、r/rarepuppers、r/puppies、r/corgi、r/goldenretrievers、r/dogswithjobs、r/shiba、r/lookatmydog
    - Cat：r/cats、r/catpictures、r/IllegallySmolCats、r/blackcats、r/catloaf、r/Catswithjobs、r/kittens、r/MEOW_IRL
    - Animal：Dog と Cat のすべてに加えて r/aww、r/Eyebleach、r/AnimalsBeingDerps、r/AnimalsBeingBros、r/AnimalsBeingJerks、r/birbs、r/Rabbits、r/foxes、r/Otters、r/sloths、r/redpandas、r/hamsters、r/Superbowl、r/zoomies、r/awwducational
    - Twitter：Reddit に直接リンクで投稿された Twitter のメディア。画像（`pbs.twimg.com/media/…`）、GIF（`video.twimg.com/tweet_video/…`、2014年6月〜）、動画（`video.twimg.com/ext_tw_video/…`・`amplify_video/…` の mp4、2015年〜）。Twitter のIDは時刻順でランダムではないため、ファイル名での絞り込みはせず、期間の長さだけを自動調整する（最初は30日から）
    - Archive β（実験中）：Internet Archive（Wayback Machine）が保存した Twitter のメディアの URL 一覧（CDX API、`pbs.twimg.com/media/`・`video.twimg.com/tweet_video/`・`ext_tw_video/`・`amplify_video/` の前方一致）から、ランダムなページを1つ取ってきて選ぶ。一覧は URL 順（Twitter では投稿時刻順）なので、ランダムなページ＝ランダムな時期。まず Twitter 上の本物を読み、消えていれば Archive の保存コピー（`web.archive.org/web/{日時}id_/{URL}`）を使う（リンク欄に「archive copy」）。Archive への問い合わせは同時に1件だけ。日付は動画なら ID から求めた投稿日、それ以外は Archive の保存日。NSFW の情報がないので、NSFW が Show の時だけ動く。接続できない時はローディング画面に理由を表示
  - Image / Video（種類）
    - Image + GIF：静止画と GIF（初期設定。音付き動画は含めない）
    - Image：静止画だけ
    - GIF：音なしのループだけ（`.gif` / `.gifv` / `.mp4`、Twitter の GIF）。Only が All の時は、問い合わせの大半を GIF 系サブレディット（r/gifs、r/HighQualityGifs、r/reactiongifs、r/perfectloops、r/BetterEveryLoop、r/woahdude）に向ける
    - Video：音付きの動画（Reddit は v.redd.it、2017年〜／Twitter は上記の mp4）。ブラウザ標準の操作バー付きで、音量・ミュートは次の動画にも引き継ぐ。動画は重いので先読みは4本まで（同時に読むのは2本、Twitter は3本）、1本見つかった時点で表示。音なしと分かっている v.redd.it の投稿（`has_audio: false` や GIF 扱いのもの）は除外
  - NSFW
    - Show：すべて
    - Hide：アーカイブで NSFW でないと分かっている投稿だけ
    - Only：NSFW の投稿だけ（アーカイブに `over_18=true` で問い合わせ、受け付けられなければ取得後に絞る）
  - 以前のドロップダウンの設定（Only GIF、Twitter Video など）は、初回読み込み時に新しい組み合わせへ引き継ぐ
- 動く画像は本体を読む：imgur の GIF は `.mp4`（`.gifv` の中身）を音なし・ループの動画として再生、i.redd.it の `.gif` はそのまま表示
- v.redd.it の動画は HLS（映像＋音声）で再生。Safari などは標準で再生し、それ以外のブラウザでは Video を初めて選んだ時に [hls.js](https://github.com/video-dev/hls.js)（jsDelivr）を読み込む。どちらも使えない場合は音なしの映像ファイルで再生し、リンク欄に「(no sound)」と表示
