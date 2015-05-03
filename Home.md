Welcome to the carte wiki!

## TODO

* バグ
  * タグが多すぎ、長すぎだと表示が乱れる
  * タグの表示が下に寄ってしまうことあり
  * `http://carte-heaven.herokuapp.com/#/<h1>aaa</h1>` パーマリンク見れない
    * / で別のところにルーティングされているっぽい
  * ページ数が多い場合にページネートリンクが乱れる (cartes-francais)
    * markdown 対応を入れたらなんか carte-francais がおかしくなった
  * カードの数が少ないときに random が表示されない
    * カードの数が少ないときではなく、レコード数からサンプルして id を割り出しているため、一度削除してしまった要素が見つからず返却されないことがある
* サーバー
  * random のときも name, description を指定できるように
  * サーバーサイド、regexp を /i で並び替えすべき
  * carte-francais で初級っぽい単語にタグをつけたい
  * JS をクライアントにキャッシュさせる
* クライアント
  * iPad から利用している場合は右下にページネートを表示しないほうがいい
  * ログ出力まともに
  * フォームからのタグによる検索
  * 作成・編集画面でのタグ補完
  * フィードアイコンつける
  * 404 ハンドリング
  * 編集履歴表示
  * A to Z や Latest も押したらリロードしてほしい (他の誰かが更新しているかもしれない)
  * タイトルの Page: 1 を Page: 1/200 のようにしたい
* スタイル
  * iPhone のカード追加ボタンが変な位置にある
  * iPhone で左右の padding がせまい
  * markdown でリストをもう少し左に寄せたい
  * firefox でローディングアイコンがクルクル回らない
* カスタマイズ
  * more デザインカスタマイズ
  * Apple Touch アイコンつけたい
  * モデルのバリデーション設定を config に切り出す
  * BASIC 認証対応
* リファクタリング
  * モデルの fetch を react の中ではなく router の中でやったほうがいいかも
* ややたいへん
  * docker 対応
  * oembed 対応
  * markdown プレビュー
* たいへんそう
  * サーバーサイドを hubot + express にしたい
  * マルチテナント化
  * ガチな pjax 対応 (twitter card とか対応できる)
  * view を使い回すためにサーバーサイドも node.js にしたほうがよさそう
  * 画像をアップロードできるようにする
    * s3 つかってオブジェクトのパスをカードのレコードに保存
* 応用
  * carte-francais で初級っぽい単語にタグをつけたい
  * quiz mode みたいのほしい
    * /quiz?(/ と同じパラメーター + 問題数) → 問題がはじまり、終わったら点数の採点
      * まずは content を隠して title をあてさせる、かな
  * カードゲームモード
  * 忘れてそうな単語を忘却曲線にあわせて質問してくれるモード
* 意味不明
  * wiki にも git みたいなタグをつけたい

## DONE

* サーバー
  * rake から利用できるタスク (analyze, export, import, reset) を追加
  * タグを 4 つ以上追加できないようにバリデーションを追加
  * 11 文字以上のタグを追加できないようにバリデーションを追加
* クライアント
  * title タグに設定されるパラメーター名の先頭を大文字に
  * config.json でアイコンのリンク先 URL、モデルの API リクエストパスを指定できるように
* その他
  * ページネートを react component として別ファイルに切り出し
  * モバイルから利用している場合は右下にもページネートを表示するように

## LINK

* [detect ipad/iphone webview via javascript - Stack Overflow](http://stackoverflow.com/questions/4460205/detect-ipad-iphone-webview-via-javascript)
* [Color / 2C21A6 / Visa logo blue :: COLOURlovers](http://www.colourlovers.com/color/2C21A6/Visa_logo_blue)
* [rackt/react-autocomplete](https://github.com/rackt/react-autocomplete)
* [hashdog/mongoid-simple-tags](https://github.com/hashdog/mongoid-simple-tags)
* [Add-ons | React](https://facebook.github.io/react/docs/addons.html)
* [Two-Way Binding Helpers | React](https://facebook.github.io/react/docs/two-way-binding-helpers.html)
* [Random record from MongoDB - Stack Overflow](http://stackoverflow.com/questions/2824157/random-record-from-mongodb)
* [olahol/react-tagsinput](https://github.com/olahol/react-tagsinput)
* [react-font-awesome](https://www.npmjs.com/package/react-font-awesome)