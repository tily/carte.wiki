Welcome to the carte wiki!

## TODO (v1.0.0)

* client のモデルを他のアプリケーションから require できるように
  * buildscript を require 'carte-client' ではなく require('carte-client').tasks にしたい
* スタイルをスタイルシートに切り出す
* バグ
  * carte-francais がやっぱり何かおかしい
  * force reload せずに #hoge(存在しない) -> #hogeb(存在する) に遷移させようとしても 404 のままになってしまう
  * don't close dialog を作った影響で edit がうまく動かなくなっている…
    * 一度 don't close dialog したあと edit するとその設定がのこっちゃってるっぽい
    * You created a card successfully. Let's create next one. が出ない

## スライドショー

* glyphicon film か video または font-awesome
* /slideshow
  * ?sort=random&tags=
  * hide=title
* 前面表示
* マウスオーバー or タップでメニューバーが出る
* 左右キーで移動
* x で普通のモードに戻る (Backbone.history.back())
* [Clueless on preloading collection from server using Backbone.js and Tastypie - Stack Overflow](http://stackoverflow.com/questions/7336383/clueless-on-preloading-collection-from-server-using-backbone-js-and-tastypie "Clueless on preloading collection from server using Backbone.js and Tastypie - Stack Overflow")
* http://stackoverflow.com/questions/13310581/pre-loading-backbone-collections
* http://blog.gazler.com/blog/2012/11/19/writing-a-demo-mode-in-backbone-by-overwriting-fetch-and-save/
* 先読みは 1 つ先まででよさそう
* 単語カードのようなイメージ

## TODO

* nbsp やめたい
* iPhone でナビバーが微妙に大きく、アイコンも上? にずれているように感じる
* header と content の間が少しあくようになってしまったので調整する
* クライアントサイドのテストも書きたい
* 500 エラーおきたときもエラー発生させたい
* develop ブランチ切る
* iPhone で検索フォームにフォーカスすると少し拡大されてしまうの直せないか？
* circle ci + docker でテストするようにする
* カードを単体で表示するモード
* phonegap で iPhone アプリ化
* 左右ボタンで次ページ前ページ移動
* infinite paging / autopagerize
* 背景色、文字色カスタマイズ (ヘッダ部分、カード内、カード外)
* クライアント
  * component に必要な props を定義する
* ちょっとした改善
  * タグが多すぎ、長すぎだと表示が乱れる
  * タイトルが長い場合に、タグの表示が下に寄ってしまうことあり
  * タグのスタイルもう少し分かりやすく
* 新機能
  * 検索フォームおよび作成・編集画面でのタグ補完
  * fort-da モード
    * タイトルまたは本文を隠してスライドショーするモード
    * title/content/both を隠すを切り替えられるようにする
    * 普通にスライドショーモードを実装してからその一部として fort-da を作る
    * 基本は、次、前、ループする 最後までいったら最初に戻る
    * スライドショーモードにして自動再生もできるようにする？
    * 前面に出る
  * 編集履歴表示
  * show でいくつかのモードを選べるようにする (atoz, lefts, rights, を atoz,latest,順に並べられるように)
    * ここに履歴表示も含めると良さそう
  * タグ一覧
  * タグリネーム
  * エクスポート
    * pdic 1 行形式？
  * クイズモード
    * /quiz?(/ と同じパラメーター + 問題数)
      * 問題がはじまり、終わったら点数の採点
      * まずは content を隠して title をあてさせる、かな
  * カードゲームモード
    * タブレット/iPad で使えるようにすると楽しそう
  * 下書き機能
* たいへんそう
  * markdown プレビュー
  * oembed 対応
  * マルチテナント化
  * ガチな pjax 対応 (twitter card とか対応できる)

## DONE

* クライアント
  * firefox でローディングアイコンがクルクル回らない

## CHOSE NOT TO DO

* collapse 再チャレンジ
* カードの高さを設定ファイルに切り出す (?)
  * UI で設定できるようにして cookie に切り出してもいいかも
* gzip 圧縮
  * thin + heroku でやるのは面倒そうなのでとりあえずいいや
* menu と pagination が離れているのがつらい
* iPhone のカード追加ボタンが変な位置にある -> とりあえずいいや
* モデルの fetch を react の中ではなく router の中でやる
* BASIC 認証対応 -> 利用者側で対応すればよい
* iPad から利用している場合は右下にページネートを表示しないほうがいい
* タイトルの Page: 1 を Page: 1/200 のようにしたい
* サーバーサイドを hubot + express にしたい
* サーバーサイド、regexp を /i で並び替えすべき
  * mongo の仕様的に難しい
* 画像をアップロードできるようにする、s3 つかってオブジェクトのパスをカードのレコードに保存
  * 普通に tumblr とか gyazo の画像 URL を貼るでいいんじゃないか…
* ページネートのところのページ数のところの幅を設定ファイルに切り出す
* タイトルにルビをつけたい

## MEMO

* brew services list/start/stop 便利
* brew update で brew 自体の更新、brew upgrade mongodb とかでパッケージの更新
* mac、boot2docker ip
* trello, google keep
  * trello や google keep があるから、自分は天国を作るための UI を開発することに集中していい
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