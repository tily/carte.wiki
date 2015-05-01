## TODO

* iPhone から追加、編集できない
* Apple Touch アイコンできない
* ガチな pjax 対応 (twitter card とか対応できる)
  * view を使い回すためにサーバーサイドも node.js にしたほうがよさそう
* `http://carte-heaven.herokuapp.com/#/<h1>aaa</h1>` パーマリンク見れない
* js 側の title タグの更新がまだ carte 固定になっている
* サーバーサイド、regexp を /i で並び替えすべき
* 5 個以下のとき show ページがおかしい
* カードの数が少ないときに random が表示されない
* モデルの fetch を react の中ではなく router の中でやったほうがいいかも
* 404 ハンドリング
* ページネートをクリックするとページネートが消えてしまうのを直したい
  * あと最初、最後のページのときボタンがでなくなる問題ある
  * << >> リンクもつけたい
  * < > は固定で出す、ページ番号部分だけローディング状態にする
* docker 対応
* カードへのタグ付け
* 編集履歴表示
* サーバーサイドを hubot + express にしたい
* wiki にも git みたいなタグをつけたい
* 改行対応
* markdown 対応
  * やるならプレビューにもチャレンジ
  * CodeMirror
  * https://github.com/joelburget/react-live-editor
  * https://github.com/ForbesLindesay/react-code-mirror
* 応用
  * カードゲームモード
  * 忘れてそうな単語を忘却曲線にあわせて質問してくれるモード
  * quiz mode みたいのほしい