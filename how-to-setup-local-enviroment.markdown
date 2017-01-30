# ローカル開発環境の構築手順

## スマートフォン版

環境

- PHP 5.3.3
    - Symfony 1.3.6
- MySQL 5.5.28
- Apache 2.2.31

構築手順

1.  GetMovieSPのプロジェクトからgitでソースをもってくる。
    - 2017/1/24現在メインで使用しているブランチは以下
        - staging: ステージング環境用
        - master: 本番環境用
        - develop: 今後移行する予定だった新デザイン（現在はほぼ放置気味になっている
    - 基本的にstagingとmasterを持ってくればいいです
1. DB(mysql)にデータを突っ込む
    - TODO: ダンプデータを用意しとく
1. 設定ファイルの確認
    - config/database.ymlにDB設定を記述
        - doctrineとslave1に接続するmysqlサーバの情報を記述
    - config/welox.ymlでis_productionは0にしておく
1. Apache側の設定
    - [ソースファイルのルート]kobincms/web をDocumentRootにする
1 フロントエンドと管理画面(/backend_dev.php/)にアクセスを確認
1 ページとパーツの作成タスクでDBとテンプレートの同期をする
    - ページ作成タスク
    - TODO: パーツ作成タスク

### その他ポイント

- フロントエンドの各種ページは管理画面から作成&編集できるようになっている
- 管理画面に開発者モードでログインするには/backend_dev.php/dev/enterでログイン
- 簡単なPCのブラウザでのフロントエンド確認はUAをiPadにしてアクセス

## ガラケー版

1.  GetMovieFPのプロジェクトからgitでソースをもってくる。
1. 

