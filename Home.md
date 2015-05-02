Welcome to the carte wiki!

## TODO

* carte-francais で初級っぽい単語にタグをつけたい
* フォームからのタグによる検索
* 作成・編集画面でのタグ補完
* add tag validation (tag length and tag list size)
* BASIC 認証対応
* フィードアイコンつける
* 編集履歴表示
* docker 対応
* 404 ハンドリング
* ページネートを react component として別ファイルに切り出す
  * iPhone だったら右下にもページネート表示
* バグ
  * markdown 対応を入れたらなんか carte-francais がおかしくなった
* ページ数が多い場合にページネートリンクが乱れる (cartes-francais)
* タイトルをもう少しまともに
* サーバーサイドの mongoid 関連タスクを gem に切り出す
* A to Z や Latest も押したらリロードしてほしい (他の誰かが更新しているかもしれない)
* firefox でローディングアイコンがクルクル回らない
* スタイル
  * iPhone のカード追加ボタンが変な位置にある
  * iPhone で左右の padding がせまい
  * markdown でリストをもう少し左に寄せたい
* JS をクライアントにキャッシュさせる
* 画像をアップロードできるようにする
  * s3 つかってオブジェクトのパスをカードのレコードに保存
* カスタマイズ
  * more デザインカスタマイズ
  * Apple Touch アイコンつけたい
  * モデルのバリデーション設定を config に切り出す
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
* 応用
  * カードゲームモード
  * 忘れてそうな単語を忘却曲線にあわせて質問してくれるモード
  * quiz mode みたいのほしい
* ページネート に << >> リンクもつけたい
* マルチテナント化

## DONE

## LINK

* [detect ipad/iphone webview via javascript - Stack Overflow](http://stackoverflow.com/questions/4460205/detect-ipad-iphone-webview-via-javascript)
* [Color / 2C21A6 / Visa logo blue :: COLOURlovers](http://www.colourlovers.com/color/2C21A6/Visa_logo_blue)
* [rackt/react-autocomplete](https://github.com/rackt/react-autocomplete)
* [hashdog/mongoid-simple-tags](https://github.com/hashdog/mongoid-simple-tags)
* [Add-ons | React](https://facebook.github.io/react/docs/addons.html)
* [Two-Way Binding Helpers | React](https://facebook.github.io/react/docs/two-way-binding-helpers.html)
* [Random record from MongoDB - Stack Overflow](http://stackoverflow.com/questions/2824157/random-record-from-mongodb)
* [olahol/react-tagsinput](https://github.com/olahol/react-tagsinput)