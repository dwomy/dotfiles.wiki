## member_favorite
お気に入り

```
CREATE TABLE `member_favorite` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `member_id` int(11) NOT NULL COMMENT 'Member id',
 `content_id` int(10) unsigned NOT NULL COMMENT 'Content id',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 UNIQUE KEY `member_id_content_id_index_idx` (`member_id`,`content_id`),
 KEY `member_id_idx` (`member_id`),
 KEY `content_id_idx` (`content_id`),
 CONSTRAINT `member_favorite_content_id_content_id` FOREIGN KEY (`content_id`) REFERENCES `content` (`id`) ON DELETE CASCADE,
 CONSTRAINT `member_favorite_member_id_member_id` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

会員IDとコンテンツIDをひもづけるお気に入りコンテンツテーブル。
1対多のリレーションをしているだけ。