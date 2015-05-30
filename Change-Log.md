## v1.0.10 (2015-05-30)

* gzip app.js
* card link with [[]]
* refactoring: adapt client/views/flash to OverlayMixin (react-bootstrap)

## v1.0.9 (2015-05-26)

* list and edit tags
* fix bug: escape title in url
* fix total_entries style

## v1.0.8 (2015-05-23)

* show card in contexts (A to Z, Latest, Detail, History)

## v1.0.7 (2015-05-18)

* improve flash card mode
  * prevent vertical scroll on iPhone

## v1.0.6 (2015-05-17)

* improve flash card mode

## v1.0.5 (2015-05-16)

* fix bug in html5 cache manifest support

## v1.0.4 (2015-05-16)

* add html5 cache manifest support

## v1.0.3 (2015-05-16)

* disable gzip compression of app.js (didn't work well on heroku)

## v1.0.2 (2015-05-16)

* improve flash card mode (beta)
* gzip app.js on production build

## v1.0.1 (2015-05-14)

* add flash card mode (beta)

## v1.0.0 (2015-05-11)

* fix bug on "don't close dialog", introduced at v0.0.25

## v0.0.28 (2015-05-11)

* クライアント
  * v0.0.27 のバグ修正

## v0.0.27 (2015-05-11)

* クライアント
  * firefox でローディングアイコンがクルクル回らない
  * client のモデルを他のアプリケーションから require できるようにし、tasks は tasks.coffee に定義するように
  * スタイルのスタイルシート切り出し

## v0.0.26 (2015-05-10)

* クライアント
  * production のコードではログ出力がされないようにし、ログ出力自体もややまともに
  * 全カード数のスタイルを微修正

## v0.0.25 (2015-05-10)

* クライアント
  * カード新規作成時の連続作成のサポート

## v0.0.24 (2015-05-10)

* サーバー
  * PUT /cards/:title.json 時にバージョンが 1 つ分多く保存されてしまうバグの修正
    * 補正用コマンド
      * `History.all.each {|h| h.version -= 1; h.save! }`
      * `History.all.each {|h| puts h.version }`
  * GET /cards.json で version が返却されないバグの修正
* クライアント
  * 全カード数のスタイル修正 (ローディングアイコン追加)
  * firefox 以外でうまく検索できなくなっていたバグを修正
* 両方
  * カード内容からも検索できるように
## v0.0.23 (2015-05-09)

* クライアント
  * 全カードの数を検索結果ページに表示

## v0.0.22 (2015-05-09)

* サーバー
  * API で card id を出力しないように
  * Card#lefts,rights の改善
  * carte:console タスク追加
  * [[API]] ドキュメント整備
  * カード更新時に tags を history に保存するように

## v0.0.21 (2015-05-08)

* クライアント
  * firefox でカード追加・更新時に event is not defined が出てしまうバグを修正
* 両方
  * docker 対応

## v0.0.20 (2015-05-07)

* クライアント
  * ページネートのページ数表示の幅を微調整

## v0.0.19 (2015-05-07)

* クライアント
  * iPhone で見たときにも左右に適切なパディングを設定
  * タグの表示が下に寄りすぎていたのを修正
  * カード内のリストの左パディングを適切な値に

## v0.0.18 (2015-05-06)

* クライアント
  * タイトルとスタイルの微調整

## v0.0.17 (2015-05-06)

* 両方
  * v0.0.15 のバグフィックス

## v0.0.16 (2015-05-06)

* 両方
  * v0.0.15 のバグフィックス

## v0.0.15 (2015-05-06)

* サーバー
  * Gem のバージョンを package.json から読むように
  * /api ではなく / から API を提供するように
* クライアント
  * css を cdn ではなく app.js に含めるように
  * ビルド時に public フォルダへフォントをコピーするように
  * ローディング表示・エラー表示を react component に共通化
  * html をクライアントサイドでビルドするように
  * config.json で apple touch icon を指定できるように
  * config.json でアイコンのパスを指定できるように

## v0.0.14 (2015-05-05)

* サーバー
  * リンクがアクティブなときの色 (link_active_color) を config.json に指定できるように
  * モデルのバリデーションを環境変数で指定できるように
    * CARTE_TITLE_MAX_LENGTH/CARTE_DESCRIPTION_MAX_LENGTH/CARTE_TAGS_MAX_SIZE/CARTE_TAG_MAX_LENGTH
  * フィードのカード内容の出力を markdown から HTML に変換
* クライアント
  * 1 度指定した tag, title が #/ に遷移しても残りつづけてしまうバグを修正
  * バリデーションエラー時にブルブル震えるエフェクトを追加
  * icon_link に外部リンクが指定されていてもリロードが走ってしまうバグを修正

## v0.0.13

* 両方
  * コンフィグ切り出し、default と custom のマージ
* クライアント
  * 設定項目 menu_items, default_query 追加

## v0.0.12

* クライアント
  * build, watch タスクを npm パッケージ側に埋め込むように
  * 現在の検索テキストがフォームに反映されるように
  * #tag1 でタグから検索できるように
  * + ボタンで 3 度目にカード追加しようとしたときに前の情報が残ってしまうバグを修正
  * カード個別表示時の 404 エラーハンドリング

## v0.0.11

* サーバー
  * JS をクライアントにキャッシュさせる
* クライアント
  * フィードアイコンつける

## v0.0.10

* サーバー
  * order=random 時のランダムにカードを選ぶ処理を改善 (mongo の geospatial を使うように)
  * order=random 時も name, description を指定できるように
* クライアント
  * タイトル、A to Z、Latest、Random、ページリンクを押したときにカードがリロードされるように
    * Random 時の seed 廃止
* 両方
  * カードのタイトルに / が含まれた場合に表示できないバグを修正

## v0.0.9

* クライアント
  * リンク先が /#/ となっていた箇所をすべて #/ に修正

## v0.0.8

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

## v0.0.7

* クライアント
  * タグ機能のバグ修正

## v0.0.6

* サーバー
  * API の PUT /cards/:title.json で new_title を指定しないとタイトルなしのカードになってしまうバグを修正
  * タグ API 追加
* クライアント
  * 編集するとモーダルが閉じた直後の該当カードに古いカードの内容と新しいカードの内容の両方が表示されてしまうバグを修正
  * 基本的なタグ機能の追加
* その他
  * 5 個以下のとき show ページがおかしいと思っていたが大丈夫だった

## v0.0.5

* サーバー
  * サーバーサイドの設定を settings ではなく settings.carte から読み出すように変更
  * リンクの色を link_color として config.json に切り出せるように
* クライアント
  * カードからはみ出た分はスクロールせず表示しないように
  * iOS の Safari からカード追加・編集ができるように
  * 検索フォームをヘッダへ移動、個別単語表示ページで左上に単語名を表示

## v0.0.4

* クライアント
  * モーダルのタイトルを New/Edit のテキストから glyphicon アイコンに変更
  * ページ表示時に config.json に指定したタイトルが title タグに反映されるように
  * ページネートの改善 (ロード時も固定、最初と最後を行き来できるように)
  * 基本的な markdown のサポート
* サーバー
  * app.js の読み出しに File.read ではなく send_file を使うように
  * カードが 9 枚以下のとき、order=random 時で枚数 - 1 しか返却されないバグを修正

## v0.0.3 and earlier

* list
  * 検索対象の選択 (name or description)
  * ~~loading アイコン表示、というか 9 つのカードを表示し、すべてに loading と表示~~
  * ~~タイトルタグへの反映 → クソコードだがとりあえず実装した~~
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
  * ~~シングルページ内での 2 度目の new に失敗する (?)~~
  * ~~バリデーション時のエラーメッセージのパディングが微妙に広い~~
  * ~~バリデーションメッセージを英語に~~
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
  * 速度改善
    * minifty, gzip 圧縮
    * インデクスはる
    * collection add イベントでいちいち描画しなおしてるせいで表示おそい気がする
  * ~~カード内スクロール (scropsy?)~~
  * ~~フィード~~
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