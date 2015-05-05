Welcome to the carte wiki!

## TODO

* 下にもう少しだけスペースが欲しい
* 連続作成
* タグ一覧、タグのリネーム
* フィードの出力を markdown から HTML に変換
* 背景色、文字色カスタマイズ
* アイコンが public/images/icon.png 固定なのを直したい
* index.html とか css もクライアント側で出すようにしたい
* apple touch icon
* 全カードの数をどこかに表示したい
* バグ
  * アイコンに外部リンクが指定されていてもリロードが走ってしまう
  * タグが多すぎ、長すぎだと表示が乱れる
  * タイトルが長い場合に、タグの表示が下に寄ってしまうことあり
  * ページ数が多い場合にページネートリンクが乱れる (cartes-francais)
    * markdown 対応を入れたらなんか carte-francais がおかしくなった
* クライアント
  * component に必要な props を定義する
  * ログ出力まともに
  * 作成・編集画面でのタグ補完
  * 編集履歴表示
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
  * マルチテナント化
  * ガチな pjax 対応 (twitter card とか対応できる)
  * view を使い回すためにサーバーサイドも node.js にしたほうがよさそう
* 応用
  * fort-da モード
    * タイトルまたは本文を隠してスライドショーするモード
  * クイズモード
    * /quiz?(/ と同じパラメーター + 問題数)
      * 問題がはじまり、終わったら点数の採点
      * まずは content を隠して title をあてさせる、かな
  * カードゲームモード
    * タブレット/iPad で使えるようにすると楽しそう

## DONE

* サーバー
  * リンクがアクティブなときの色 (link_active_color) を config.json に指定できるように
  * モデルのバリデーションを環境変数で指定できるように
    * CARTE_TITLE_MAX_LENGTH/CARTE_DESCRIPTION_MAX_LENGTH/CARTE_TAGS_MAX_SIZE/CARTE_TAG_MAX_LENGTH
* クライアント
  * 1 度指定した tag, title が #/ に遷移しても残りつづけてしまうバグを修正
  * バリデーションエラー時にブルブル震えるエフェクトを追加

## CHOSE NOT TO DO

* モデルの fetch を react の中ではなく router の中でやる
* BASIC 認証対応 -> 利用者側で対応すればよい
* iPad から利用している場合は右下にページネートを表示しないほうがいい
* タイトルの Page: 1 を Page: 1/200 のようにしたい
* サーバーサイドを hubot + express にしたい
* サーバーサイド、regexp を /i で並び替えすべき
  * mongo の仕様的に難しい
* 画像をアップロードできるようにする、s3 つかってオブジェクトのパスをカードのレコードに保存
  * 普通に tumblr とか gyazo の画像 URL を貼るでいいんじゃないか…

## MEMO

* carte-francais で初級っぽい単語にタグをつけたい
* 忘れてそうな単語を忘却曲線にあわせて質問してくれるモード
* carte-server で全く別の UI を作る
* wiki にも git みたいなタグをつけたい
* ...@props というのは何の記法？ → https://facebook.github.io/react/docs/reusable-components.html Transferring Props というのに書いてあった
* [reactjs - React.jsでPropやStateを使ってComponent間のやりとりをする - Qiita](http://qiita.com/koba04/items/43200b6fd6e6f43f0d8d)
  * "Componentを設計する時はまずPropとしてI/Fを考えて、そのComponentが管理すべき値で変更されるものをStateとして定義します。 / つまりComponent間での親子の関係を意識して、親がStateを持っていて子にPropとして渡すというのが基本になります。（子は使うだけで管理しているのは親）"
* browserify の require で正しいパスを指定しているのに {} が返ってくる
  * 循環参照が原因だった ([javascript - Browserify require returns an empty object - Stack Overflow](http://stackoverflow.com/questions/26445828/browserify-require-returns-an-empty-object))
* [react-bootstrap ModalTrigger doesn't hide when the parent element is unmounted - Stack Overflow](http://stackoverflow.com/questions/28611583/react-bootstrap-modaltrigger-doesnt-hide-when-the-parent-element-is-unmounted)
  * "Turns out it was a misuse of React's "key" property. We gave the mapped objects integer keys, so when the render was called again, the same initial keys were given, which is why React thought it should reuse the same DOM element."
* carte という辞書のような Wiki のような情報カードのような Web アプリケーションを作っている
* contextualization
* bootstrap のリンクのスタイルの上書き、!important を指定するといいっぽい
* Backbone.history.start() はトップの component の componentDidMount の中でやるとうまくいった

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
* [daneden/animate.css](https://github.com/daneden/animate.css)