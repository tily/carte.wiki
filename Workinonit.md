Welcome to the carte wiki!

## スライドショー

* 同じページをループしてしまう？
* onKeyDown が残ってしまっている
* auto/hide を変えただけで cards を fetch してしまう
* iPhone で正常に次/前に行かない
* iPhone でスワイプの動作の反応がなにか悪い
* auto モードの実装

## TODO

* 全ページ数のバッジが微妙に上
* そろそろ componentWillMount とかが呼ばれるタイミングをちゃんと理解したほうがいい
* app.js.gz を提供するようにしたい…
* ビヨーンとならないようにする対応
  * [iPhoneのSafariで動くWebアプリを作ったときのメモ - 星屑日記](http://yuribossa.hatenablog.com/entry/20120510/p1) これじゃダメな気が
  * [[Web] スマートフォンのびよーんと伸びるスクロールの動きを止める方法 - YoheiM .NET](http://www.yoheim.net/blog.php?q=20120423)
* run Rack::Dicretory ではなく run lambda でいいっぽい
* cache.manifest 対応
  * [hillmanov/gulp-manifest](https://github.com/hillmanov/gulp-manifest)
  * [iPhoneで動かす業務用Webアプリ開発入門（5）：HTML5でiPhone用Webアプリをオフライン対応に (1/2) - ＠IT](http://www.atmarkit.co.jp/ait/articles/1104/18/news132.html)
* fetch -> fetching のやつ、モデル側に書きたい
* iPhone でアイコンだけを表示するように (?)
* force reload せずに #hoge(存在しない) -> #hogeb(存在する) に遷移させようとしても 404 のままになってしまう
* carte-francais がやっぱり何かおかしい
* models 切りだし失敗
* push 通知したい chrome, safari, firefox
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

* don't close dialog を作った影響で edit がうまく動かなくなっていたバグを修正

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

* / で public ディレクトリと index.html を配信するやつ、Rack::Static を use すればよくて run Rack::Directory.new ではなく run lambda {} でよかったので直した

```
map('/') do
  use Rack::Static, urls: [""], root: $config['root_dir'], index: $config['html_path']
  run lambda {}
end
```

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