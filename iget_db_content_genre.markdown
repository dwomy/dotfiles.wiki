## content_genre
コンテンツとジャンルのリレーション

```
CREATE TABLE `content_genre` (
 `content_id` int(10) unsigned NOT NULL DEFAULT '0',
 `genre_id` int(11) NOT NULL DEFAULT '0',
 `created` int(10) unsigned NOT NULL COMMENT '作成日時',
 `updated` int(10) unsigned NOT NULL COMMENT '更新日時',
 PRIMARY KEY (`content_id`,`genre_id`),
 KEY `content_genre_genre_id_genre_id` (`genre_id`),
 CONSTRAINT `content_genre_content_id_content_id` FOREIGN KEY (`content_id`) REFERENCES `content` (`id`) ON DELETE CASCADE,
 CONSTRAINT `content_genre_genre_id_genre_id` FOREIGN KEY (`genre_id`) REFERENCES `genre` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

コンテンツテーブルとジャンルテーブルをリレーションしている。
最終更新はずいぶん前なのでもう使用していないものと思われる。
