# ローカルで改修/開発して検証＞リリースまで

※2017/05/09時点の手順です

### 1. まずは検証環境にあげる

    1. ローカルで作業完了する
    1. stagingブランチに作業内容を反映
        - ※管理画面から生成されるテンプレートファイルはcommit/pushしないでください、何故か管理されているけど対象外です)
    1. 検証用サーバー(stgi.getmovie.jp)のstagingブランチの検証環境(/home/htdocs/prodtesti.getmovie.jp)でpullする
        - sudo git pull origin staging
    1. http://prodtesti.getmovie.jp/の環境で確認
    1. クライアントに連絡して確認してもらう

### 2. クライアントから検証OKの連絡が来たら本番反映作業をする

    1. ローカルでmasterにstagingをマージする
    1. リモートにpush
    1. 本番環境(www1サーバー: i.getmovie.jp:22221の/home/htdocs/i.getmovie.jp)に入る
    1. pullして他のサーバーにソースを同期させる
       - sudo git pull origin master
       - sudo /root/bin/rsync.sh
        - ※不要なテンプレートが管理されているため、checkoutやresetなどテンプレートファイルが巻き戻るコマンドを打たないように注意


