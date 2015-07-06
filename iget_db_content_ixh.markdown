## content_ixh
コンテンツixhテーブル

```
CREATE TABLE `content_ixh` (
 `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `content_id` int(10) unsigned NOT NULL,
 `ixh` int(10) unsigned NOT NULL,
 PRIMARY KEY (`id`),
 KEY `id_idx` (`id`),
 KEY `content_id_idx` (`content_id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```
ソースを読む限りではガラケー版コンテンツとの整合性をとっているものと思われる。
contentテーブルとはcontent_idでリレーションする。