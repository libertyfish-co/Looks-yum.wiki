### そもそも Fork の手順は？

1. Fork したい対象のリポジトリのページ(例: https://github.com/libertyfish-co/Looks-yum )を参照
1. 右上の Fork のボタンを押下
   - ダイアログ画面が出てきたら、自分のアカウント名のリンクを押下

→ 対象のリポジトリが、自分のアカウントの管理対象のリポジトリとして複製される

### Fork 元が更新されている際の、自分のリポジトリへの内容適用の手順は？

前準備として以下を行っておく（タイミングとしては作業用に手元に `git clone` してきたタイミングを推奨）

```sh
git remote add upstream [フォーク元のリポジトリ]
# 例: git remote add upstream https://github.com/libertyfish-co/Looks-yum.git
```

1. 前提: `git fetch upstream`
1. 例えば自分の改修作業中のブランチをチェックアウトしており、そこにフォーク元の master を結合する場合
   - `git merge upstream/master`

##### 参考

* [GitHubでFork/cloneしたリポジトリを本家リポジトリに追従する](https://qiita.com/xtetsuji/items/555a1ef19ed21ee42873)