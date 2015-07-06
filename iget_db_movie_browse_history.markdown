## movie_browse_history
動画閲覧履歴

```
CREATE TABLE `movie_browse_history` (
 `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `content_id` int(11) NOT NULL,
 `member_id` int(11) NOT NULL,
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `content_id_idx` (`content_id`),
 KEY `member_id_idx` (`member_id`),
 KEY `memberId_contentId` (`member_id`,`content_id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```

動画の閲覧履歴を保存するテーブルかと思われるが、更新は2011年で止まっている。
現在は使用されていない。