#### [ローカル環境構築](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/how-to-setup-local-enviroment)

### スマートフォン版
#### [サーバ情報](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/iget_server)
#### [管理画面](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/iget_backend_page)
#### [各種ツール](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/iget_tools)
#### [機能](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/functions)
#### [データベース](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/iget_db)
#### [よくある依頼への対応方法](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/iget_howto)
#### [TODO:メーカー向け管理画面(maker.getmovie.jp)](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/maker_getmovie_jp)
#### TODO:改修と本番反映までの手順
#### TODO:トラブル時の調査指針

### ガラケー版
#### [サーバ情報](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/Feature_phone_Server)
#### TODO:改修と本番反映までの手順
#### TODO:トラブル時の調査指針


#### スマートフォン版
##### [管理画面](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/abount-i.getmovie)
##### [サーバ情報](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/about-i.getmovie)
##### [ツール](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/about-i.getmovie)


#### [ガラケー版](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/abount-getmovie)


マイページ
　メインフォルダ
　　取得順、新着順、マイベスト順とあるが、マイベスト順だけテンプレートが違う。
　　マイベスト順は、{# マイベスト一覧 #}というタグが使えるだけで、ほとんど先方でデザインができない状態になっている。　　ここを修正しない限り、このページのデザイン変更はこっちの作業になってしまう。
　　なお、{# マイベスト一覧 #}のソース内容はあまりにひどいのでリファクタリングを放棄した。

ゲーム購入確認スクリプト仕様
条件
・user agentにdeviceIdが含まれていること
・アクセス時に、パラメータでapp_noを付加すること
例：http://~~/content/gamePurchaseCheck?app_no=10004

結果
・ERROR01 invalid deviceid
device idに該当する会員がいない
・ERROR02 app_no not found
該当するapp_noが存在しない
・ERROR03 purchase history not found
購入履歴が存在しない
・OK
問題なし

リンク
[git](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/git)
[Pivotal_trakcer](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/Pivotal_Tracker)
[Notification](http://gitlab.welox.jp/getmovie/getmoviesp/wikis/notification)