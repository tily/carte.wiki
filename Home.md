Welcome to the carte wiki!

## TODO

* iPhone で左右の padding がせまい
* 編集履歴表示
* docker 対応
* 5 個以下のとき show ページがおかしい
* 404 ハンドリング
* ページネートを react component として別ファイルに切り出す
  * iPhone だったら右下にもページネート表示
* markdown 対応を入れたらなんか carte-francais がおかしくなった
* ページ数が多い場合にページネートリンクが乱れる (cartes-francais)
* タイトルをもう少しまともに
* サーバーサイドの mongoid 関連タスクを gem に切り出す
* show ページの左上にカードのタイトルを表示
* A to Z や Latest も押したらリロードしてほしい (他の誰かが更新しているかもしれない)
* firefox でローディングアイコンがクルクル回らない
* windows でスクロールが不要なときもスクロールバーが出てしまう
* モデルのバリデーション設定を config に切り出す
* JS をクライアントにキャッシュさせる
* 画像をアップロードできるようにする
  * s3 つかってオブジェクトのパスをカードのレコードに保存
* more デザインカスタマイズ
* iPhone のカード追加ボタンが変な位置にある
* カードへのタグ付け
  * タグによる検索
  * タグ補完
* Apple Touch アイコンつけたい
* ガチな pjax 対応 (twitter card とか対応できる)
  * view を使い回すためにサーバーサイドも node.js にしたほうがよさそう
* `http://carte-heaven.herokuapp.com/#/<h1>aaa</h1>` パーマリンク見れない
* サーバーサイド、regexp を /i で並び替えすべき
* カードの数が少ないときに random が表示されない
  * カードの数が少ないときではなく、レコード数からサンプルして id を割り出しているため、一度削除してしまった要素が見つからず返却されないことがある
* モデルの fetch を react の中ではなく router の中でやったほうがいいかも
* サーバーサイドを hubot + express にしたい
* wiki にも git みたいなタグをつけたい
* oembed 対応
* markdown プレビュー
* markdown でリストをもう少し左に寄せたい
* 応用
  * カードゲームモード
  * 忘れてそうな単語を忘却曲線にあわせて質問してくれるモード
  * quiz mode みたいのほしい
* ページネート に << >> リンクもつけたい
* マルチテナント化

## DONE

* サーバー
  * サーバーサイドの設定を settings ではなく settings.carte から読み出すように変更
  * リンクの色を link_color として config.json に切り出せるように
* クライアント
  * カードからはみ出た分はスクロールせず表示しないように
  * iOS の Safari からカード追加・編集ができるように

## LINK

* [detect ipad/iphone webview via javascript - Stack Overflow](http://stackoverflow.com/questions/4460205/detect-ipad-iphone-webview-via-javascript)
* [Color / 2C21A6 / Visa logo blue :: COLOURlovers](http://www.colourlovers.com/color/2C21A6/Visa_logo_blue)