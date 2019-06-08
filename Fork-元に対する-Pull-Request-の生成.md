前提: Fork してきた自分のリポジトリに対し、反映用の差分を `git push` しておく

### Pull Request の生成手順

1. Pull Request を作る画面を表示(※)
   1. タブグループ（Code, Issues とかあるところ）の中の Pull requests タブをクリック
   1. 画面内の New pull request ボタンをクリック
   1. 右側(= 反映を要求する対象) に、改修を加えたブランチを選択
   1. Create pull request のボタンをクリック
1. Pull Request の表題と、説明を入力
   - 上部の入力フィールドには表題（改修の概要）を記述
   - 下部のテキストエリアには改修の詳細な説明を **任意で** 書く
1. 入力の完了後、 Create pull request ボタンをクリック

※同手順については `git push` をした際に、リポジトリのトップページに Compare & pull request のボタンが出てくるので、それを実行しても良い