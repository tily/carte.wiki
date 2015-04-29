Welcome to the carte wiki!

## MEMO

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

## TODO

* list
  * ページネートをクリックするとページネートが消えてしまうのを直したい
    * あと最初、最後のページのときボタンがでなくなる問題ある
    * << >> リンクもつけたい
  * loading アイコン表示、というか 9 つのカードを表示し、すべてに loading と表示
  * 検索対象の選択 (name or description)
  * タイトルタグへの反映
  * ~~アドレスバーへの URL 反映~~
  * ~~random の場合はページネートではなく更新ボタンにする~~
  * ~~ページネート~~
  * ~~random をリロードできない → seed 的なものを渡すようにするとよさそう~~
  * ~~Enter だけでなくボタンで検索をトリガー → きれいに並べるのめんどいので一旦やらない~~
  * ~~その場で編集できちゃってもいいかも、in place editor~~
  * ~~並び替え~~
  * ~~新規作成ボタン~~
  * ~~Enter で検索~~
* new/edit
  * タグ
  * バリデーション時のエラーメッセージのパディングが微妙に広い
  * バリデーションメッセージを英語に
  * ~~モーダルで背景部分をクリックしたときキャンセルの挙動にしたい → Modal に {...@props} を指定したら自動でそうなった~~
* show
  * not found 時の表示
  * 表示する項目が 8 個以下の場合の表示の仕方
  * ~~真ん中のカードを強調、左右の単語は薄く表示、マウスオーバーで色が濃くなる → とりあえず星マークをつけるにとどめた~~
  * ~~パーマリンク~~
  * ~~show するときに word の add イベントが発火しない~~
    * ~~別の collection にすり替わってしまっている？~~
* edit
  * ~~put しているときにこれを使う [Ladda for Bootstrap 3 UI](http://msurguy.github.io/ladda-bootstrap/) → これではないけどやった~~
  * ~~編集モーダルダイアログにする~~
  * ~~ニョーンと伸びて広々と編集できるみたいにする → モーダルにするのでやらない~~
  * ~~専用 edit ページも用意する？ (new と共通の文字が大きなもの) →最終的にはモーダルにしたいのでとりあえず却下~~
  * ~~編集モードに入ったとき、他のものが編集モードだったらキャンセルさせる → モーダルにするので不要~~
  * ~~編集時は検索が行えないようにする → モーダルにするので不要~~
  * ~~バリデーションと実際の保存~~
  * ~~PUT している間は name, description の入力フォームを無効化する~~
* 配布
  * API 部分 (gem)
    * ~~フィードで title とか description も必要だな~~
    * ~~mongoid.yml の渡し方を検討 → config.ru の中でクラスを上書き~~
    * いくつかの設定をオプションとして切り出したい
    * ~~public フォルダを指定できるように~~
    * ~~index.html の haml 化 → やらない~~
  * UI 部分 (npm or bower)
    * いくつかのオプションを渡せるようにしたい
      * とりあえずタイトルタグぐらい？
      * browserify-data
    * ~~API と同じリポジトリでいける？ → やってみた~~
    * ~~gulp carte で public/app.js を出力できるようにする → した~~
* その他
  * 応用
    * カードゲームモード
    * 忘れてそうな単語を忘却曲線にあわせて質問してくれるモード
    * quiz mode みたいのほしい
  * 速度改善
    * インデクスはる
    * collection add イベントでいちいち描画しなおしてるせいで表示おそい気がする
  * サーバーサイドを hubot + express にしたい
  * wiki にも git みたいなタグをつけたい
  * カード内スクロール (scropsy?)
  * markdown 対応
    * やるならプレビューにもチャレンジ
    * CodeMirror
    * https://github.com/joelburget/react-live-editor
    * https://github.com/ForbesLindesay/react-code-mirror
  * docker 対応
  * 編集履歴表示
  * フィード
  * ~~リポジトリ名を dictionary から carte に変更~~
  * ~~word(name, description) を card(title, content) に変更~~
  * ~~word と model の変数名の統一~~
  * ~~ネーミング~~
    * ~~dictionary~~
    * ~~dictiki~~
    * ~~(le) dictionairre~~
    * ~~petit~~
    * ~~情報カード~~
    * ~~carte (フランス語でカード)~~
  * ~~紙の辞書みたいに調べた単語の前後の単語も閲覧できるようになってるとよさそう~~
  * ~~右上の + リンクが微妙に上寄りなのを直す → 普通に nav 属性を使うようにしたい~~
  * ~~最初に表示したときに route イベントが発生しない件 → Backbone.history.start() を componentDidMount でやったらうまくいった~~
  * ~~なぜか /:name にルーティングされなくなってしまった → '/:name': 'show' ではなく ':name': '' に戻したらうまくいった~~
  * ~~react のコンポーネントに key 属性をつける → ループで Component を生成しているところに key 属性をつけたら react の警告が出なくなった~~
  * ~~# ではなく #/ でルーティングする~~
  * ~~新規作成ページが /new だと new という単語が登録できない →URL を振らずモーダルで実装する~~
  * ~~マウスホバーでツールバーが表示されるようにする~~
  * ~~gulp watch 動くようにする→VM ではなく Mac 上で実行したら動いた~~
  * ~~最近追加された言葉、最近更新された言葉、ランダム、へのリンク~~
  * ~~削除できないようにするか、削除したときにも履歴を残す~~

## 応用

* キハヌジ語
* ジャバ
* 天国
* relayr 2

## 参考

* [Transferring Props | React](https://facebook.github.io/react/docs/transferring-props.html)
* [React.jsとBackbone.jsを組み合わせて実践してみた結果 - Qiita](http://qiita.com/derui@github/items/864113f694b77eca685d)
* [clayallsopp/react.backbone](https://github.com/clayallsopp/react.backbone)
* [React + Backbone Router — React Tutorials — Medium](https://medium.com/react-tutorials/react-backbone-router-c00be0cf1592)
* [javascript - $ is not a function. Backbone, jQuery and Browserify - Stack Overflow](http://stackoverflow.com/questions/19528559/is-not-a-function-backbone-jquery-and-browserify)
* [todomvc/app.jsx at gh-pages · tastejs/todomvc](https://github.com/tastejs/todomvc/blob/gh-pages/examples/react-backbone/js/app.jsx)
* [Browserify: それはrequire()を使うための魔法の杖 - Qiita](http://qiita.com/cognitom/items/4c63969b5085c90639d4)
* [browserify をはじめてみる - Please Sleep](http://please-sleep.cou929.nu/trying-browserify.html)
* [Browserify + GulpでクライアントのJavaScript / CoffeeScriptでrequire | EasyRamble](http://easyramble.com/browserify-gulp-require.html)
* [gulpとBrowserifyでJSをビルドしてみた - Qiita](http://qiita.com/seanchas_t/items/96fbb63e5fe36f94a42e)
* [ruby on rails - Fetch "previous" document with mongoId - Stack Overflow](http://stackoverflow.com/questions/5433868/fetch-previous-document-with-mongoid)
* [Watchifyでbrowserifyを差分ビルド - Qiita](http://qiita.com/mizchi/items/b59a6c27558d238658c6)
* [gulp-watchify/gulpfile.js at master · marcello3d/gulp-watchify](https://github.com/marcello3d/gulp-watchify/blob/master/examples/simple/gulpfile.js)
* [Use Watchify v0.8.1 to prevent issue in Gulp process · Issue #20 · greypants/gulp-starter](https://github.com/greypants/gulp-starter/issues/20)
* [gulp-watchify/gulpfile.js at master · marcello3d/gulp-watchify](https://github.com/marcello3d/gulp-watchify/blob/master/examples/simple/gulpfile.js)
* [robrich/gulp-if](https://github.com/robrich/gulp-if)
* [Watchifyでbrowserifyを差分ビルド - Qiita](http://qiita.com/mizchi/items/b59a6c27558d238658c6)
* [Using Watchify with Gulp for fast Browserify build](https://truongtx.me/2014/08/06/using-watchify-with-gulp-for-fast-browserify-build/)
* [Using gulp + browserify + watchify + coffeeify tries to retranspile javascript instead of coffeescript - Stack Overflow](http://stackoverflow.com/questions/29558802/using-gulp-browserify-watchify-coffeeify-tries-to-retranspile-javascript-i)
* [javascript - Watchify update event never fires - Stack Overflow](http://stackoverflow.com/questions/27619248/watchify-update-event-never-fires)
* [will_paginate/mongoid.rb at master · mislav/will_paginate](https://github.com/mislav/will_paginate/blob/master/lib/will_paginate/mongoid.rb)
* [[CSS]たった3行のスタイルシートで高さ不明の要素に対して天地中央に配置するテクニック（IE9にも対応） | コリス](http://coliss.com/articles/build-websites/operation/css/css-vertical-align-anything-by-sebastian.html)
* [reactjs - show or hide element in react.js - Stack Overflow](http://stackoverflow.com/questions/24502898/show-or-hide-element-in-react-js)
* [padrino-json/padrino_json.rb at master · letmein/padrino-json](https://github.com/letmein/padrino-json/blob/master/lib/padrino_json.rb)
* [javascript - Bootstrap modal in React.js - Stack Overflow](http://stackoverflow.com/questions/28241912/bootstrap-modal-in-react-js)
* [rest - Backbone Send Post data encoded as query string - Stack Overflow](http://stackoverflow.com/questions/11416449/backbone-send-post-data-encoded-as-query-string)
  * 結局サーバー側を修正した
* [ActiveRecord::Callbacks](http://api.rubyonrails.org/classes/ActiveRecord/Callbacks.html)
* [Boolean element attributes (disabled, checked, etc.) in JSX · Issue #961 · facebook/react](https://github.com/facebook/react/issues/961)
* [React Bootstrap](http://react-bootstrap.github.io/index.html)
* [Similarly, I'm looking for a way to use react with HAML. I just can't give it up... | Hacker News](https://news.ycombinator.com/item?id=8958825)
* [情報カードケース｜フランス語の単語22000](http://ameblo.jp/mots22000/entry-11870431002.html)
* [CSS display property](http://www.w3schools.com/cssref/pr_class_display.asp)
* [How to display a list inline using Twitter's Bootstrap - Stack Overflow](http://stackoverflow.com/questions/10906341/how-to-display-a-list-inline-using-twitters-bootstrap)
* [How to create a React Modal(which is append to `<body>`) with transitions? - Stack Overflow](http://stackoverflow.com/questions/28802179/how-to-create-a-react-modalwhich-is-append-to-body-with-transitions)
* [backbone-paginator/backbone.paginator](https://github.com/backbone-paginator/backbone.paginator)
* [Class: Array (Ruby 2.2.0)](http://ruby-doc.org/core-2.2.0/Array.html#method-i-sample)
* [reactjs - React.jsのProp - Qiita](http://qiita.com/koba04/items/bc13d1f42964278ae14e)
  * prop と state の使い分けの話
* [Class Name Manipulation | React](https://facebook.github.io/react/docs/class-name-manipulation.html)
  * classSet()
* [Unknown component? ・ Issue #38 ・ facebook/react-devtools](https://github.com/facebook/react-devtools/issues/38 "Unknown component? ・ Issue #38 ・ facebook/react-devtools")
  * displayName
* [davidguttman/cssify](https://github.com/davidguttman/cssify)
* [rack でカレントディレクトリを公開する - tricknotesのぼうけんのしょ](http://tricknotes.hateblo.jp/entry/20110727/p1)
* [node.js で絶対パスや相対パスを取得する方法 - latest log](http://uupaa.hatenablog.com/entry/2014/06/30/191818)
* [Bootstrap CSS Animate Loading Icon Button snippet - IX40JtAdD8](http://www.bootply.com/128062)
* [Query String Node.js v0.12.2 Manual & Documentation](https://nodejs.org/api/querystring.html)
  * browerify からも使えた
* [Confusing error message when passing non string, non component class to React.createElement · Issue #3478 · facebook/react](https://github.com/facebook/react/issues/3478)
  * TypeError: type.toUpperCase is not a function というエラーになったがそれでも分かりづらいと思う
* [Backbone.js - model.save() not firing a PUT request - Stack Overflow](http://stackoverflow.com/questions/17223356/backbone-js-model-save-not-firing-a-put-request)
* [What events are triggered when calling fetch() on a Backbone.js collection? - Stack Overflow](http://stackoverflow.com/questions/5264247/what-events-are-triggered-when-calling-fetch-on-a-backbone-js-collection)
  * sync