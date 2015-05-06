Welcome to the carte wiki!

## TODO

* アイコンが public/images/icon.png 固定なのを直したい
* 背景色、文字色カスタマイズ (ヘッダ部分、カード内、カード外)
* クライアント
  * component に必要な props を定義する
  * ログ出力まともに
* ちょっとした改善
  * force reload せずに #hoge(存在しない) -> #hogeb(存在する) に遷移させようとしても 404 のままになってしまう
  * 下にもう少しだけスペースが欲しい
  * 全カードの数をどこかに表示したい
  * 連続作成
  * タグが多すぎ、長すぎだと表示が乱れる
  * タイトルが長い場合に、タグの表示が下に寄ってしまうことあり
  * タグのスタイルもう少し分かりやすく
  * iPhone のカード追加ボタンが変な位置にある
  * iPhone で左右の padding がせまい
  * markdown でリストをもう少し左に寄せたい
  * firefox でローディングアイコンがクルクル回らない
* 新機能
  * 検索フォームおよび作成・編集画面でのタグ補完
  * fort-da モード
    * タイトルまたは本文を隠してスライドショーするモード
  * 編集履歴表示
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
* たいへんそう
  * docker 対応
  * markdown プレビュー
  * oembed 対応
  * マルチテナント化
  * ガチな pjax 対応 (twitter card とか対応できる)

## DONE

* サーバー
  * Gem のバージョンを package.json から読むように
  * /api ではなく / から API を提供するように
* クライアント
  * css を cdn ではなく app.js に含めるように
  * ビルド時に public フォルダへフォントをコピーするように
  * ローディング表示・エラー表示を react component に共通化
  * html をクライアントサイドでビルドするように
  * config.json で apple touch icon を指定できるように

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