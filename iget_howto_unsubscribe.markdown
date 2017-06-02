ガラケー・スマホ共にclosedなissueを「配信停止」で検索かけると過去の作業issueと関連コミットが出てくるので参考にしてください。

## 対応方法・スマホ

/DOCUMENTROOT/lib/model/doctrine/Content.class.php
上記ファイル内のpublic static $nonActiveContentsに追加。
メーカーは$nonActiveMakersに追加。
依頼によっては「カート」「お気に入り」からも削除する必要有(#29,#30を参照)。
delete from cart where content_id in (コンテンツID);
delete from member_favorite where content_id in (ID);

www11iからDB接続してSQL流す
mysql -h 172.16.13.22 -u iget -p i_getmovie_jp
パスワードは cat kobincms/config/databases.yml を参照
トランザクション貼ってやろうね

## 対応方法・ガラケー
/home/htdocs/getmovie.jp/public/class/settingsClass.php
上記ファイル内のpublic static $nonActiveContentsに追加。
依頼によっては「お気に入り」から削除する必要有（カートは存在しない）
テーブルはfavorate
delete from favorate where movie_id in(ID);