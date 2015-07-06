## content_comic_dojin_genre
コンテンツテーブルと同人コミックジャンルのリレーションテーブル

```
CREATE TABLE `content_comic_dojin_genre` (
 `content_id` int(10) unsigned NOT NULL DEFAULT '0',
 `comic_dojin_genre_id` int(11) NOT NULL DEFAULT '0',
 `created_at` int(10) unsigned NOT NULL,
 `updated_at` int(10) unsigned NOT NULL,
 PRIMARY KEY (`content_id`,`comic_dojin_genre_id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```
バックエンドのcontentsアクションのexecuteComicDojinUpdate()で取得を行っているが、それ以外では一切使用されていない。
おそらくリレーションしているだけだと思われるが、必要がなければ削除するべき。
