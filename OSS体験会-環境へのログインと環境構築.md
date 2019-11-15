### 環境へのログイン

```sh
ssh [ユーザ名]@[対象サーバー]
```

### ログイン後、環境準備から起動まで

必要に応じてディレクトリを作ったり、というのは自由に（ただし /home/[ユーザ名] の内部に限る）

1. `git clone [Forkした自分のリポジトリのURL]`
   - 例: `git clone https://github.com/someone-user/Looks-yum.git`
1. `cd Looks-yum`
1. `bundle install --path vendor/bundle`
1. `bundle exec rails db:create`
1. `bundle exec rails db:migrate`
1. `bundle exec rails db:seed`
1. `bundle exec rails s  -b 0.0.0.0 -p [割り当てられたポート番号]`
   - 例: `bundle exec rails s -b 0.0.0.0 -p 3101`

#### …で、参照は？

共有サーバー 133.18.55.46 を利用しているなら、例えば http://133.18.55.46:3101 のような感じ（ポート番号は指定した自分のものに変更）