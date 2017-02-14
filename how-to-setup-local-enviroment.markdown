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
1. DB(mysql)にダンプデータを突っ込む
    - ダンプデータ
        - 2017/01/31時点　 STG環境(stgi.getmovie.jp)の/home/backup/temp/配下に置いてる
    - cms_condig.name = "base_url"のvalueをローカルのURLにしておく
1. 設定ファイルの確認
    - config/database.ymlにDB設定を記述
        - doctrineとslave1に接続するmysqlサーバの情報を記述
    - config/welox.ymlでis_productionは0にしておく
1. Apache側の設定
    - kobincms/web をDocumentRootにする
    - web配下は.htaccessできるようにAllowOverride Allで
1. symfony側での作業
    - cacheとlogディレクトリ配下は777に
    - ページとパーツの作成タスクを叩いてDBとテンプレートの同期をする
        - パーツ作成タスク: php symfony weloxcms:part-create
        - ページ作成タスク: php symfony weloxcms:page-create
1. フロントエンドと管理画面(/backend_dev.php/)にアクセスを確認


#### その他ポイント

- フロントエンドの各種ページは管理画面から作成&編集できるようになっている
- 管理画面に開発者モードでログインするには/backend_dev.php/dev/enterでログイン
- 簡単なPCのブラウザでのフロントエンド確認はUAをiPadにしてアクセス

#### メーカー向け管理画面のローカル環境構築

- [リポジトリ](http://gitlab.welox.jp/getmovie/getmoviemaker)からgitでソースを持ってくる
- 設定
    - ./config/const.phpを自身の環境にあわせて書き換え
1. Apache側の設定
    - ./publicをDocumentRootに
1. rootにある.htaccessを読み込まれるようにする
1. pearの必要パッケージインストール
    - Auth
    - Smarty
1. #352 のSQLを適用
1. makerテーブルにメーカーごとのID/PASSが設定されているので、それを利用してログイン

## ガラケー版

- 環境
    - PHP 5.1.6 
        - 多分オレオレフレームワーク
    - Mysql 5.0.77

1.  GetMovieFPのプロジェクトからgitでソースをもってくる。
1. DBの設定
    - public/class/commonDB.php を編集
        - commonDBクラスの宣言冒頭部分で接続情報を格納している箇所があるのでそこを環境にあわせて編集
1. DB(mysql)にダンプデータを突っ込む
    - ダンプデータ
        - 2017/02/14時点　 STG環境(stgi.getmovie.jp)の/home/backup/temp/配下に置いてる
1. ソースの調整（バッドノウハウともいう
    - テスト環境でアクセスしやすくする調整

```php
// アクセスデバイスを抽出する処理(public/common/get_device.php)で/*side7*/のコメントのルートに入れるように
diff --git a/public/common/get_device.php b/public/common/get_device.php
index 8dadccb..f326183 100644
--- a/public/common/get_device.php
+++ b/public/common/get_device.php
@@ -67,7 +67,7 @@ switch(true){
             $serialNumber ="D3C0sHe";
             $ua = "DoCoMo";
         }
-        if( $_SERVER['REMOTE_ADDR'] === "160.16.123.183")
+        if( $_SERVER['REMOTE_ADDR'] === "160.16.123.183" || $_SERVER['REMOTE_ADDR'] === "your local remote addr")
         {
             /*side7*/
             $serialNumber ="SIDE7ms";
```
1. Apache側の設定
    - public をDocumentRootにする
    - public 配下は.htaccessできるようにAllowOverride Allで
1. アクセス確認
    - フロントエンド
    - 管理画面 > adprg/


