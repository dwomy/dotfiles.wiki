通知関連まとめ
・git関連の通知：緑色
　・gitlabからの通知
　　From = gitlab  
　　hook = pushイベントのみ
　　room = getmovie(ポップアップあり), notification 
　　file = /home/htdocs/115.30.19.163/GetMovieSP/pushEventsHook.php
　・ステージングサーバーからの通知
　　From = staging server 
　　hook = commit及びpullイベント
　　room = getmovie(ポップアップあり), notification , Log_staging
　　file = /home/htdocs/stgi.getmovie.jp/post-commit.php (commit通知)
　　file = /home/htdocs/stgi.getmovie.jp/post-merge.php (pull通知)
・Pivotal trackerの通知：黄色
　From = Pivotal 
　hook = ストーリーに関するイベント全て（新規作成、編集、ステータス変更、削除・・）
　room = notification(ポップアップあり)
　file = なし pivotal trackerのproject→setting→integrationsで設定
・Emailの通知：赤色
　From = メールの差出人
　hook = 受信のみ
　＊通知がくるまで最大で１０分程度のタイムラグがあるっぽい。email→gmail→zapier→hipchatのため、この仕様のままだと改善は難しいか。
　room = getmovie(ポップアップあり)
   file = なし 
　　　  email→gmailは長根さんに設定してもらった
            gmail→hipchatはzapierで設定