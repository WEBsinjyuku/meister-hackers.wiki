# 環境導入ガイド

## ローカル環境(T.B.D.)

## PostgreSQLのインストール

```
brew install postgres
```

### rubyのインストール

rubyのバージョンは2.6です（注意!!)

rbenvを導入すると、rubyのインストールは楽です。

```
$ brew install rbenv ruby-build
$ rbenv install 2.6.0
```

### Railsほかツールを入れる

```
bundle install
yarn install
```

### database を作成、設定

```
rails db:create
rails db:migrate
rails db:seed
```

## Rails Server起動

```
rails s
```

## Docker環境(T.B.D.)
