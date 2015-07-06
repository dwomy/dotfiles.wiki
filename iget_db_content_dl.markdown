## content_dl
コンテンツダウンロード

```
CREATE TABLE `content_dl` (
 `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `content_id` int(11) NOT NULL,
 `member_id` int(11) NOT NULL,
 `downloaded_date` datetime NOT NULL,
 `del_flag` tinyint(1) NOT NULL,
 PRIMARY KEY (`id`),
 KEY `content_id_idx` (`content_id`),
 KEY `member_id_idx` (`member_id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```
コンテンツダウンロード済みかを会員ごとに保持しておくテーブル

ダウンロード完了時にアプリからフロントエンドのcontentアクション内
executeFileDownload()にアクセスがあり、登録される。
