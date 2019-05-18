### 参加に必要なもの

1. 環境構築済み共有サーバーへの SSH ログインができる準備
   - Windows: [Tera Term](https://ja.osdn.net/projects/ttssh2/) とか
   - Unix 系: コンソール使えたら多分 `ssh` が使えるので問題ない
1. GitHub のアカウント ~~は割と前提極まりないけど~~

### 共有サーバーの IP アドレス

133.18.55.46

接続例: 接続向け情報は秘匿

```sh
ssh ユーザ名@133.18.55.46
```

### 環境構築の手順

暗黙的に Fork してきた自分用の Looks-yum リポジトリを、開発向けの位置に `git clone` してきて

```sh
bundle install --path vendor/bundle
``` 