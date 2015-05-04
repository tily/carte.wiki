Welcome to the carte wiki!

* 指針
  * だいぶ飽きてきたからクライアントサイドは放置して他にも使えるサーバーサイドを中心に作るようにしたい

## TODO

* タグ一覧、タグのリネーム
* config 切りだし
  * デフォルト値
    * carte/shared/default.json
      * ユーザーの config.json とのマージが必要
  * 項目
    * デザイン
    * メニュー表示を config.json で行えるように
      * #/ でアクセスしたときのデフォルトのパラメーターをつけるのもやりたい
    * モデルのバリデーション
    * apple touch icon?
    * アイコンが public/images/icon.png 固定なのを直したい
* index.html とか css もクライアント側で出すようにしたい
* 全カードの数をどこかに表示したい
* バグ
  * タグが多すぎ、長すぎだと表示が乱れる
  * タイトルが長い場合に、タグの表示が下に寄ってしまうことあり
  * ページ数が多い場合にページネートリンクが乱れる (cartes-francais)
    * markdown 対応を入れたらなんか carte-francais がおかしくなった
* サーバー
  * サーバーサイド、regexp を /i で並び替えすべき
* クライアント
  * css、cdn を使わないようにしたい
  * バリデーションエラー時にブルブル震えるエフェクト
  * component に必要な props を定義する
  * ログ出力まともに
  * 作成・編集画面でのタグ補完
  * 404 ハンドリング
  * 編集履歴表示
  * タイトルの Page: 1 を Page: 1/200 のようにしたい
* スタイル
  * タグのスタイルもう少し分かりやすく
  * iPhone のカード追加ボタンが変な位置にある
  * iPhone で左右の padding がせまい
  * markdown でリストをもう少し左に寄せたい
  * firefox でローディングアイコンがクルクル回らない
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
  * carte-server で全く別の UI を作る
  * carte-heaven のリンクの色を岩波文庫のピンク色にする
* 意味不明
  * wiki にも git みたいなタグをつけたい

## DONE

* クライアント
  * build, watch タスクを npm パッケージ側に埋め込むように
  * 現在の検索テキストがフォームに反映されるように
  * #tag1 でタグから検索できるように
  * + ボタンで 3 度目にカード追加しようとしたときに前の情報が残ってしまうバグを修正

## CHOSE NOT TO DO

* モデルの fetch を react の中ではなく router の中でやる
* BASIC 認証対応 -> 利用者側で対応すればよい
* iPad から利用している場合は右下にページネートを表示しないほうがいい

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
* [How to validate Array fields in Mongoid - Milovan Zogovic](http://zogovic.com/post/32932492190/how-to-validate-array-fields-in-mongoid)
* [javascript - How to refresh a page in a backbone application - Stack Overflow](http://stackoverflow.com/questions/8901574/how-to-refresh-a-page-in-a-backbone-application)
  * Backbone.history.loadUrl()
* [ruby - An Encoded forward slash is being handled as if it was un-encoded - Sinatra - Stack Overflow](http://stackoverflow.com/questions/24335687/an-encoded-forward-slash-is-being-handled-as-if-it-was-un-encoded-sinatra)
* [ruby on rails - Case-insensitive query criteria with MongoID - Stack Overflow](http://stackoverflow.com/questions/10523575/case-insensitive-query-criteria-with-mongoid)
* [HerokuのSinatraでBasic認証を使ってアクセス制限をかける - アインシュタインの電話番号](http://blog.ruedap.com/)
* [list of transforms · substack/node-browserify Wiki](https://github.com/substack/node-browserify/wiki/list-of-transforms)
* [browserify-css](https://www.npmjs.com/package/browserify-css)
* [caching - Disabling Chrome cache for website development - Stack Overflow](http://stackoverflow.com/questions/5690269/disabling-chrome-cache-for-website-development)
  * devtools でのキャッシュ有効/無効きりかえ